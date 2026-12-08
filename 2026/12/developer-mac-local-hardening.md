# 開発者Macのローカル環境ハードニング（認証情報を盗まれにくくする）

調査日: 2026-12-09

## 概要

2026年は、開発者の端末に置かれた認証情報（npm / GitHub のトークン、SSH 鍵、クラウドの認証情報など）を狙う攻撃が目立った年のようだ。npm の自己増殖型ワーム（Shai-Hulud 系、ChainDrop、Miasma など）は、install 時に実行されるスクリプトで端末や CI から認証情報を集め、奪った publish 権限で別のパッケージに感染を広げたとのこと。盗まれた開発者の認証情報が地下市場で流通している、という分析もある。

このメモは「ローカルの開発環境の無防備さを、現場でできる範囲で改善する」ための調査メモ。

- 対象: macOS 上の個人・チームの開発環境（Node.js 中心）
- 対象外: MDM・IdP・SaaS 管理基盤など、端末の外にある管理基盤が侵害されるケース。管理基盤から root でスクリプトを実行されると、ローカル側の工夫ではほぼ防げない。Black Hat USA 2025 では、MDM の認証情報を奪うと管理下の Mac 全体に横展開できる、という発表もあった。管理する側（情シス等）の領域として切り分ける

### 結論（先に）

ローカルで効くのは、次の3原則に集約できそう。

1. 信頼できないコード（依存パッケージの install、エディタ拡張、AI エージェントが実行するコマンド）を、自分の権限のまま直接動かさない
2. 鍵は「指を当てないと使えない」状態にする（Secure Enclave やハードウェアキー＋Touch ID）
3. 平文で長期間有効なトークンを置かない（短命化・最小権限・実行時注入）

費用対効果の高い順に並べると、次のような整理になりそう。

| 優先 | 施策 | コスト | チームに強制できるか |
| --- | --- | --- | --- |
| 1 | パッケージマネージャの設定をリポジトリにコミット | 小 | できる |
| 2 | GitHub 側で「他人の承認なしに main に入らない」状態にする | 小 | できる |
| 3 | SSH 鍵・署名鍵を Secure Enclave へ移す | 小〜中 | 個人の作業 |
| 4 | 平文トークンを撤去する | 中 | 個人の作業 |
| 5 | devcontainer や AI エージェントのサンドボックスで隔離する | 中〜大 | 一部できる |

## 調査内容

### 前提1: Nix の devShell 等は「隔離」ではない

Nix の devShell（devbox / flox 等も同様）は、ツールチェーンのバージョンを宣言的に揃える仕組みで、プロセスはホスト OS 上でそのまま動くとのこと。`~/.ssh` や `~/.aws` も普通に読める。再現性の道具としては有用だが、認証情報を守る目的で入れるものではなさそう。

### 前提2: Keychain に入れれば安全、ではない

- `gh` は既定でトークンを OS の資格情報ストア（macOS では Keychain）に保存し、使えない場合だけ平文ファイルに書くとのこと
- ただし `gh auth token` を実行するとトークンが標準出力に出る。自分の権限で動くマルウェアにも同じことができる
- Keychain で防げるのは「ファイルを丸ごと吸い出す」タイプの窃取まで、と考えておくのが安全そう。本命は原則1と2

### 1. パッケージマネージャの設定（リポジトリにコミットする）

個人の `~/.npmrc` ではなくリポジトリにコミットして、チーム全員に効かせるのがポイント。

#### npm

- npm 12（2026-07 リリース）で、依存パッケージの install 系ライフサイクルスクリプト（preinstall / install / postinstall）が既定で止まるようになったとのこと。Git 依存とリモート URL（tarball）依存も、既定では解決しない
- 必要なものだけ `npm approve-scripts` で許可し、できた許可リストを `package.json` に入れてコミットする運用のようだ。許可は既定で正確なバージョンに固定される模様
- 公開からの待機日数 `min-release-age`（単位: 日、npm 11.10.0 で追加）は、npm 12 でも既定でオフ（null）とのこと。明示的に設定する

```ini
# .npmrc（プロジェクト直下に置いてコミットする）
min-release-age=3
```

- npm 12.2.3 で手元で試した結果（2026-12-09）
  - 公開から1日未満のバージョンを正確に指定すると、`ETARGET`（指定日時より前に該当バージョンなし）で失敗した
  - 範囲指定では、待機期間を過ぎた古いバージョンが選ばれた
- npm 11 以下を使い続ける場合は `ignore-scripts=true` も検討。ただし、ルートプロジェクト自身の pre / post スクリプトも止まる副作用がある（`npm run` などで明示的に実行するスクリプト本体は動く）
- 要確認: 公式ドキュメント（npm config、npm 12 の変更点）

#### pnpm

- 依存のビルドスクリプトは pnpm 10 から既定でブロックされ、pnpm 11 以降は未承認のビルドがあると install がエラーで止まるとのこと
- `minimumReleaseAge`（単位: 分）は pnpm 11 から既定で 1440（24時間）
- ただし Socket の検証では、明示的に設定しない場合は「ソフト」な扱いとのこと。新しすぎるバージョンを正確に固定指定すると、除外リスト（`minimumReleaseAgeExclude`）に自動で追記され、install が通ってしまうらしい。明示的に設定すると `minimumReleaseAgeStrict` が既定で有効になり、エラーで止まるとのこと
- `pnpm approve-builds` は、パッケージ名だけの許可（以降の全バージョンを許可する）を書くとのこと。バージョンまで固定したい場合は手で書く

```yaml
# pnpm-workspace.yaml（コミットする）
minimumReleaseAge: 4320   # 3日。明示的に設定すると strict になる
allowBuilds:
  esbuild@0.25.5: true    # バージョンを固定して許可する例
```

- pnpm 12.26.0 で手元で試した結果（2026-12-09）
  - `minimumReleaseAge` を明示した状態で、公開から1日未満のバージョンを正確に指定して `pnpm add` すると、拒否されて `package.json` も変わらなかった
  - 明示しない（既定のまま）と、同じ操作が成功し、`pnpm-workspace.yaml` の `minimumReleaseAgeExclude` にそのバージョンが自動で追記された（TypeScript の nightly で試したところ、プラットフォーム別の optional 依存も含めて8件）。Socket の検証結果と一致した
  - `allowBuilds` にバージョン付きで書いた `esbuild@0.25.5` はビルドが走り、許可していない `esbuild@0.25.6` は `ERR_PNPM_IGNORED_BUILDS` で止まった
- 拒否時のメッセージに「対話的に実行すれば承認できる」旨が出ていた。ターミナルから実行すると、その場で承認して通せてしまう可能性がある（要確認）
- バージョン付きの許可は、依存を更新するたびに承認し直す手間がかかる。パッケージ名だけの許可とのトレードオフになる
- 要確認: 公式ドキュメント（pnpm の supply chain security のページ）

#### lockfile との関係

- 公開待機（release age）が効くのは、どのバージョンを使うかを「解決」するときだけのようだ
  - pnpm: frozen な install（CI の既定）は解決を飛ばすので、年齢チェックはされないとのこと（Socket）
  - npm: 手元で試したところ、公開から1日未満のバージョンが入った lockfile に対して `npm ci` を実行すると、`min-release-age=3` があってもそのまま install された
- つまり役割分担は、既存の依存は lockfile、更新時は release age、install 時のコード実行はスクリプトの許可制、という形になりそう
- 待機期間をすり抜けたバージョンが lockfile に入ると、以降はチェックされない。PR で lockfile の差分（特に新しく入ったバージョン）をレビューする意味は残る

### 2. GitHub 側のゲート（署名必須だけでは止まらない）

「コミット署名鍵を Secure Enclave に入れて、ブランチで署名必須にすれば、自分の指がないと main に入らない」という考え方を見かけるが、調べると不十分そう。

- GitHub の API（GraphQL の `createCommitOnBranch`）で作ったコミットは、GitHub がトークン所有者に代わって自動で署名し、Verified になるとのこと（REST API で作った場合の扱いは要確認）
- つまり gh のトークンを盗まれると、攻撃者は API 経由で Verified なコミットを作れる。署名必須のルールではこれを止められない

効きそうなのは「他人の承認なしにはマージできない」状態を作ること。

- ルールセット（またはブランチ保護）で、PR と承認を必須にする
- 「最後に push した人以外の承認」を必須にする（Require approval of the most recent reviewable push）。PR の作成者は自分の PR を承認できないが、盗んだトークンで他人の PR にコミットを足し、そのトークンで承認する、という流れは承認必須だけでは塞げない。この設定はそこを塞ぐため
- 誰にもバイパスを許さない。ブランチ保護は既定では管理者に適用されないとのことなので、管理者のトークンが盗まれた場合に備えて、管理者にも適用する（ルールセットならバイパスリストを空にする）
- 署名必須にも、なりすましコミットを防ぐという別の意味はある

要確認: 公式ドキュメント（Available rules for rulesets、About protected branches）

### 3. 鍵を Secure Enclave に入れる（指を当てないと使えない鍵）

macOS Tahoe（26）では、OS の標準機能だけで Secure Enclave 上に SSH 鍵を作れるとのこと（以前は Secretive などの別アプリが必要だった）。秘密鍵は書き出せない設計で、`-t bio` を付けると生体認証が必須になるらしい。

```sh
# 鍵の作成（Touch ID 必須）
sc_auth create-ctk-identity -l ssh -k p-256-ne -t bio
sc_auth list-ctk-identities -t ssh

# ssh / ssh-add / ssh-keygen から使う（~/.zprofile 等に書く）
export SSH_SK_PROVIDER=/usr/lib/ssh-keychain.dylib

# ssh-agent に載せる（PIN は空でよいとのこと）
ssh-add -K -S /usr/lib/ssh-keychain.dylib
ssh-add -L   # GitHub 等に登録する公開鍵が出る
```

gist の本文とコメントから拾った注意点:

- 鍵の種類は `p-256-ne` を使う（OpenSSH が `p-384-ne` を扱えないため）
- `ssh-keygen -K` で手元にできる「秘密鍵」ファイルは鍵への参照で、鍵素材そのものではないとのこと
- Apple は Secure Enclave 鍵の attestation を提供しておらず、鍵そのものから「本当に Secure Enclave にあるか」は検証できないらしい
- Sequoia でも動いた、というコメントがある（要確認）
- 要確認: 使うたびに毎回 Touch ID を求められるのか、一定時間キャッシュされるのか
- 要確認: この鍵で Git のコミット署名ができ、GitHub で Verified になるか

代替手段:

- Secretive（Secure Enclave に鍵を作る。Touch ID / Apple Watch で認証）
- 1Password の SSH エージェント（鍵は保管庫の中。使うときに Touch ID）
- YubiKey などのハードウェアキー（`ed25519-sk`）

### 4. 平文トークンを撤去する

| 対象 | 確認すること | 置き換え先 |
| --- | --- | --- |
| GitHub CLI | `gh auth status` で保存場所を見る | 資格情報ストア（既定）。`--insecure-storage` は使わない |
| AWS | `~/.aws/credentials` に長期キーがないか | IAM Identity Center（`aws configure sso` / `aws sso login`）の一時的な認証情報 |
| npm の publish | `~/.npmrc` の `_authToken` | ローカルには置かず、CI の trusted publishing（OIDC）で publish する |
| その他の API キー | `.env`、シェルの rc ファイル | 1Password に移し、`op run` や Shell Plugins で実行時に渡す |

- npm 12 では、2FA をバイパスする granular access token の段階的な廃止も始まったとのこと
- 棚卸しには `gitleaks dir <path>` が使える（v8.19.0 以降のサブコマンド）。1Password の Developer Watchtower も、端末上に平文で置かれた開発者向けの認証情報を検出するとのこと

1Password CLI / Shell Plugins の認可モデルで気をつける点:

- 生体認証で承認すると、そのターミナルのウィンドウ（タブ）単位でセッションができる。10分間使わないか、12時間経つと切れるとのこと
- 公式ドキュメントでは、macOS と Linux では同じウィンドウのサブシェルにも認可が及ぶとされている。同じターミナルで直後に `npm install` を実行すると、その postinstall も認可を使えてしまう可能性がある（要確認）。install はシークレットを使うターミナルと分けたほうがよさそう
- アクセシビリティ権限を持つアプリは承認プロンプトを回避できる可能性がある、と公式が「受容しているリスク」に挙げている

### 5. 隔離: devcontainer と AI エージェント

#### 対象を絞る

全部をコンテナに寄せると、macOS でのファイル I/O 性能や IDE の設定の手間で、形だけになりやすい。まずは次の3つに絞るのが現実的そう。

- 依存パッケージの install・更新
- 知らないリポジトリのビルド・実行
- 権限確認をスキップさせた AI エージェント

#### devcontainer は既定でホストの認証情報を中に渡す

VS Code の Dev Containers 拡張は、既定で次のことをするとのこと。

- ローカルの `.gitconfig` をコンテナにコピーする
- ホストの Git 資格情報ヘルパーをコンテナから使えるようにする（HTTPS の認証が中でも通る）
- ホストの SSH エージェントを転送する

つまり、そのままではコンテナ内のコードがホストの GitHub 認証情報を使える。設定で一部は止められるが、それでも足りないという報告がある。

```jsonc
// VS Code のユーザー設定（devcontainer.json の customizations 側に書いて効くかは要確認）
{
  "dev.containers.gitCredentialHelperConfigLocation": "none",
  "dev.containers.copyGitConfig": false,
  "dev.containers.dockerCredentialHelper": false
}
```

- 報告によると、`gitCredentialHelperConfigLocation: "none"` は Git の設定への書き込みを止めるだけとのこと。ホスト側の IPC ソケット（`/tmp/vscode-remote-containers-ipc-*.sock`）は作られ、認証情報の要求に答え続けるらしい。`postStartCommand` でソケットを削除する回避策が紹介されている（要確認: 公式の対応状況）
- SSH エージェントの転送は、手順3で鍵を Secure Enclave に入れておけば、コンテナから鍵そのものは取れない。使うたびに Touch ID が出る設定なら、身に覚えのない署名要求にもプロンプトで気づける（キャッシュの有無は手順3の要確認事項）
- コンテナに入れるトークンは、そのリポジトリだけに権限を絞った fine-grained PAT にする

#### コンテナ実行環境の既定にも注意

- OrbStack は Docker 互換で、bind mount の性能がよいとされる。Linux マシン機能は Mac 側のホームを読み書きできる作りのようで、ホストとの連携を切った「isolated machine」も用意されている模様（要確認）
- Apple の container の「Container Machine」は、ホームディレクトリや `~/.ssh` を自動で共有する、と紹介されている
- VM やコンテナだから隔離されている、とは限らない。何がマウント・転送されているかを確認する

#### AI エージェント（Claude Code の例）

Claude Code には、シェルコマンドを OS の仕組みで囲うサンドボックス（macOS では Seatbelt）があるが、注意点が多い。

- 既定では無効
- 有効にしても読み取りは既定で広く、`~/.ssh` や `~/.aws/credentials` も読めるとのこと。明示的に拒否する必要がある
- 対象はシェルコマンドだけ。組み込みのファイル読み書きツール、hooks、ローカルの MCP サーバーなどは外側で動く
- プラットフォームが対応していない場合、既定ではサンドボックスなしで実行するとのこと
- ネットワークは許可ドメイン以外は確認または拒否になるが、権限確認をスキップするモード（bypassPermissions）では、許可リスト外のホストにも確認なしで通るとのこと。権限スキップはホストでは使わない

チームで使うなら、プロジェクトの `.claude/settings.json` にコミットしておく例:

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "credentials": {
      "files": [
        { "path": "~/.ssh", "mode": "deny" },
        { "path": "~/.aws", "mode": "deny" }
      ],
      "envVars": [
        { "name": "GITHUB_TOKEN", "mode": "deny" },
        { "name": "GH_TOKEN", "mode": "deny" },
        { "name": "NPM_TOKEN", "mode": "deny" }
      ]
    }
  }
}
```

- 公式の例は `~/.ssh` と `~/.aws/credentials`。`~/.npmrc` も拒否したくなるが、npm が設定ファイルを読めずに失敗する可能性がある（未検証）。トークン自体を置かない（手順4）ほうを優先したい
- より強くするなら `"filesystem": { "denyRead": ["~/"], "allowRead": ["."] }` でホームごと読めなくできるとのこと。ただし mise / nvm などでツールをホーム配下に入れていると、それも読めなくなるので、`allowRead` に追加が必要そう
- `denyRead` は組み込みの Read ツールには効かないとのこと。また、ユーザー設定に書くと `.` が `~/.claude` を指すため、プロジェクト側に置く
- 要確認: Keychain に入った認証情報（gh のトークンなど）にサンドボックス内のコマンドから到達できるか
- 要確認: 公式ドキュメント（Claude Code sandboxing）

### 6. 余力があれば

- アプリ単位で外向き通信を確認できるファイアウォール（Little Snitch など）で、node や python の想定外の通信に気づけるようにする
- VS Code 拡張・ブラウザ拡張の棚卸し

## 出典

攻撃の動向

- [ChainDrop npm Worm Analysis（Unit 42）](https://unit42.paloaltonetworks.com/chaindrop-npm-worm-analysis/)
- [Monitoring npm Supply Chain Attacks（Unit 42）](https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/)
- [The npm attack that turned provenance attestations into camouflage（The New Stack）](https://thenewstack.io/npm-supply-chain-worm-attack/)
- [What the Miasma campaign reveals about the new supply chain threat model（Tenable）](https://de.tenable.com/blog/what-the-miasma-campaign-reveals-about-the-new-supply-chain-threat-model-and-the-underground)
- [Black Hat USA 2025: Leveraging Jamf for Red Teaming in Enterprise Environments（資料）](https://i.blackhat.com/BH-USA-25/Presentations/USA-25-Cain-Mayer-Leveraging-Jamf-for-Red-Teaming.pdf)

devShell / devcontainer

- [NixOS & nixpkgs in 2026: reproducible dev environments without Docker（DEV）](https://dev.to/pickuma/nixos-nixpkgs-in-2026-reproducible-dev-environments-without-docker-38o1)
- [Standardized development environments explained（Flox）](https://flox.dev/blog/standardized-development-environments-explained/)
- [Sharing Git credentials with your container（VS Code 公式）](https://code.visualstudio.com/remote/advancedcontainers/sharing-git-credentials)
- [Disable credential sharing（microsoft/vscode-remote-release #9466）](https://github.com/microsoft/vscode-remote-release/issues/9466)
- [Dev container IPC channel still serves the host git credential（glunk-works/claude-workbench #720）](https://github.com/glunk-works/claude-workbench/issues/720)
- [Coding agents in secured VS Code dev containers（Daniel Demmel）](https://www.danieldemmel.me/blog/coding-agents-in-secured-vscode-dev-containers)
- [Devcontainers, Little Snitch, macOS TCC - protecting developer laptops（Arcjet）](https://dev.to/arcjet/devcontainers-little-snitch-macos-tcc-protecting-developer-laptops-3e7g)
- [OrbStack release notes](https://docs.orbstack.dev/release-notes)
- [Apple Container review（DEV）](https://dev.to/andrew-ooo/apple-container-review-a-native-docker-alternative-for-mac-3bo3)

パッケージマネージャ

- [npm config（npm Docs）](https://docs.npmjs.com/cli/v11/using-npm/config)
- [Upcoming breaking changes for npm v12（GitHub Changelog）](https://github.blog/changelog/2026-06-09-upcoming-breaking-changes-for-npm-v12/)
- [npm v12 Ships With Install Scripts Off by Default（Socket）](https://socket.dev/blog/npm-12)
- [npm 12 disables install scripts by default（The Hacker News）](https://thehackernews.com/2026/07/npm-12-disables-install-scripts-by.html)
- [pnpm（Socket Glossary）](https://socket.dev/glossary/pnpm)
- [Dependency Cooldown (Minimum Release Age)（Socket Glossary）](https://socket.dev/glossary/dependency-cooldown)
- [Mitigating supply chain attacks（pnpm 公式）](https://pnpm.io/supply-chain-security)

GitHub

- [Available rules for rulesets（GitHub Docs）](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
- [About protected branches（GitHub Docs）](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Commit changelog: createCommitOnBranch（GitHub Changelog）](https://github.blog/changelog/label/commit)
- [DataDog/commit-headless](https://github.com/DataDog/commit-headless)
- [gh auth login（GitHub CLI manual）](https://cli.github.com/manual/gh_auth_login)
- [gh auth token（GitHub CLI manual）](https://cli.github.com/manual/gh_auth_token)

鍵・認証情報

- [Native Secure Enclave backed ssh keys on MacOS（arianvp gist）](https://gist.github.com/arianvp/5f59f1783e3eaf1a2d4cd8e952bb4acf)
- [maxgoedjen/secretive](https://github.com/maxgoedjen/secretive)
- [1Password app integration security（1Password Developer）](https://developer.1password.com/docs/cli/app-integration-security)
- [About 1Password Shell Plugins security（1Password Developer）](https://www.1password.dev/cli/shell-plugins/security)
- [Secure developer secrets with 1Password（1Password Blog）](https://1password.com/blog/secure-developer-secrets-with-1password)
- [Configuring IAM Identity Center authentication with the AWS CLI（AWS Docs）](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
- [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks)

AI エージェント

- [Sandboxing（Claude Code Docs）](https://code.claude.com/docs/en/sandboxing)

## 備考

- 要確認事項のまとめ
  - pnpm を対話的に実行したとき、待機期間内のバージョンをその場で承認して通せてしまうか
  - Secure Enclave の SSH 鍵: 毎回 Touch ID か、キャッシュされるか。Git のコミット署名に使えるか
  - Dev Containers の IPC ソケット経由で認証情報が渡る問題の、公式の対応状況
  - 1Password CLI の認可が、同じターミナルで起動した子プロセス（postinstall 等）にも及ぶか
  - Claude Code のサンドボックス内から Keychain に到達できるか
- 依存の自動更新ツール（Renovate / Dependabot）側にも公開待機の設定があるようなので、合わせて揃えると一貫しそう（未調査）
- ここに書いた対策をすべて入れても、自分の権限で常駐されると完全には守れない（ブラウザの Cookie、Touch ID を押した瞬間への便乗など）。目標はゼロではなく、「一度に盗める量を減らす」「盗まれたものがすぐ失効する」こと
