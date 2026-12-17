# npmへの公開手順

[English](npm-publication.md) | 日本語（正本）

初期版0.1.0は、式の優先順位補正とRollup 4への組み込みを提供し、2026年10月26日にnpmへ一般公開した。当初はGitHubリポジトリを非公開とし、npmの配布物にはsrcのJavaScript、型定義、README、MITライセンスを含めた。

2026年10月27日に、履歴・PR・Actionsログを確認してGitHubリポジトリも公開した。以後はMITライセンスの公開リポジトリとして運用し、利用者が実装・試験・変更理由を確認し、不具合報告や修正提案を行えるようにする。GitHubの公開範囲とnpmへの版の登録は別の操作として扱う。

## GitHubリポジトリの公開前確認

公開へ切り替える前に、現在のファイルだけでなく、リモートブランチ・タグ・PRから到達できる過去のコミット、PR本文・コメント・レビュー、Actionsの全試行ログ・検査注釈・保存成果物を確認する。公開すると過去のコードやActionsの実行履歴とログも閲覧可能になるため、認証情報、個人用パス、顧客データなどを含む場合は公開を止めて対処する。

2026年10月27日、基点コミットfa198c95fa7b3542100bf2cdc3d49b235c1bd6e4に対して、次を確認した。

| 対象    | 確認範囲                                                                                                  |
| ------- | --------------------------------------------------------------------------------------------------------- |
| Git履歴 | 全リモートブランチ・タグとPR #1〜#4の参照から取得した14コミット、88種類のファイル内容、著者・コミット情報 |
| PR      | #1〜#4の本文・差分・コミット情報。通常コメント・行コメント・レビュー投稿はいずれも0件                     |
| Actions | 13実行の全13試行、52ジョブ、148ログファイルと41件の検査注釈                                               |
| その他  | Issue・リリース・保存成果物はいずれも0件。公開への変更で無効になるプッシュルールセットも0件               |

Gitleaks 8.30.1の既定規則で、全履歴（--all --full-history）、PRなどの公開対象データ、展開した全ログを検査し、認証情報の検出は0件だった。著者情報、絶対パス、外部参照と実機証跡も文脈を確認した。著者メールは公開用のnoreplyアドレス、ログの絶対パスはGitHub管理の実行環境のものだった。関連する利用側への参照には、そのソースや設定を含めていない。公開を妨げる認証情報・個人用パス・顧客データは見つからなかった。

この件数は方針更新前の記録である。方針更新のPRと増分を含め、公開直前に15コミット、PR 5件、Actions 14実行・56ジョブ・200ログファイルを確認した。公開後は認証なしのGitHub APIでvisibilityがpublic、privateがfalseとなり、READMEとPRを取得できることを確認した。統合後の追加検査を含む最終結果はPR #5に記録している。取得した生ログや認証済みAPI固有の一時的な認証データは、文書や配布物へ転記しない。

## 初回npm公開の記録と手順

2026年10月26日の初回公開前確認では、extendscript-compatへのnpm照会は404だった。当時は名前が予約されていなかったため、公開直前に再確認する方針とした。取得済みになっていた場合は登録を止め、所有するnpmアカウントのスコープ配下への変更を検討していた。名前を変更する場合は、利用側の依存指定と使用例も同時に更新する。

### 初回公開までの順序

1. ライブラリと利用側の検証・独立レビューを完了し、公開するコミットを固定する。
2. GitHubリポジトリが公開方針に沿って公開されていること、npmの所有者、パッケージ名、MITライセンスを確認する。npmの一般公開パッケージにはsrcのJavaScriptと型定義も含まれる。出所証明を付ける場合は、公開リポジトリと対応するCIから登録する。
3. 公開準備のPRでprivateを削除し、publishConfig.accessをpublic、publishConfig.registryをhttps://registry.npmjs.org/にする。内容を確認したうえで統合し、そのコミットから再検証・再梱包する。開発段階で作ったprivate付きのtarballは公開に流用しない。
4. 初回は所有者がnpmへログインし、二要素認証を使って確認済みのtarballを登録する。登録後、別の空ディレクトリから導入し、本体とRollup用の入口を再確認する。
5. adobe-cepの同梱tarballをnpm依存へ置き換え、公開テンプレート側の導入PRを提出する。その後、Bolt-CEPへの統合を提案する。

初回登録は、二要素認証を有効にした所有者の端末で行う。実行するのは公開が承認され、固定コミットから梱包し直した後とする。

接続・登録情報・梱包内容の確認はpnpm 12.15.0で実行できる。初回公開では、このライブラリのディレクトリでnpm CLIへログインし、同じCLIから確認済みのtarballを登録する。ログイン後はnpm whoamiとpnpm whoamiの両方で所有者を照合する。

```sh
npm login
npm whoami
pnpm whoami
pnpm ping
npm profile get tfa --json
pnpm view extendscript-compat name version
pnpm install --frozen-lockfile
pnpm check
pnpm pack --pack-destination artifacts
npm publish ./artifacts/extendscript-compat-0.1.0.tgz --access public --registry=https://registry.npmjs.org/
pnpm view extendscript-compat@0.1.0 version dist.integrity
```

公開直前に固定コミット、梱包物のSHA-256、privateが含まれないこと、配布対象7ファイルを照合する。公開後はレジストリのdist.integrityと取得したtarballを照合し、空の利用側へ導入して公開APIとRollup連携を確認する。登録が受理された後の通信切断では、同じ版を再公開せず、先にレジストリ上の状態を確認する。

名前の照会で404になることは、公開時の名前の取得を保証しない。梱包物の一覧はpnpm pack --dry-run --jsonで事前確認する。初回公開時のfilesはsrc、README.md、LICENSEに限定したが、package.jsonなどnpmが自動的に含めるファイルも確認した。npm登録自体には料金のかからない公開パッケージを想定する。

## 継続的な公開方法

[`publish.yml`](../.github/workflows/publish.yml)の`Publish to npm`を手動実行する。mainへの統合だけでは公開せず、版番号は準備PRで更新する。正式版をnpmの`latest`へ登録・照合した後、同じ公開元コミットへ`v<version>`タグとGitHub Releaseを自動作成する。プレリリースは受け付けない。

GitHub側だけを補完・再試行する場合は、mainの`Sync GitHub Release`（`github-release.yml`）を公開済みの版番号で実行する。npmへの書き込みは行わない。npm配布物のSHA-512と出所証明、公開元のpackage.jsonを照合し、そのコミットの変更案内をReleaseへ掲載する。出所証明はnpmのHTTPS APIから取得した内容との整合性を確認するもので、署名の独立した暗号検証は行わない。

既存タグが異なるコミットを指す場合は停止し、移動・削除しない。既存の正式Releaseがあれば変更せず成功とする。タグ作成後にRelease作成だけ失敗した場合も同じ操作で再試行できる。過去版の補完では現在のmainへタグを付けず、npmの出所証明に記録されたコミットを使用する。出所証明やそのコミットの変更案内がない版は自動補完の対象外とする。GitHub側への書き込み権限は同期ジョブだけに与える。

### npm側の初回設定

公開準備が整ってから、npmの`extendscript-compat`の設定でTrusted Publisherを追加する。

| 設定項目             | 値                                           |
| -------------------- | -------------------------------------------- |
| 公開元               | GitHub Actions                               |
| Organization or user | `YukiWorks432`                               |
| Repository           | `extendscript-compat`                        |
| Workflow filename    | `publish.yml`（ディレクトリ名を含めない）    |
| Environment name     | 空欄（このワークフローでは環境を使用しない） |
| Allowed actions      | 直接公開する`npm publish`を許可              |

OIDCで認証するため、`NPM_TOKEN`や`NODE_AUTH_TOKEN`の登録、`npm login`は不要。公開ジョブだけに`id-token: write`を与え、検証用のCIは`contents: read`だけで動作する。公開にはGitHub管理のUbuntu、Node.js 24、npm 11.19.1を使用する。

Trusted Publisherにはnpm CLI 11.5.1以降とNode.js 22.14.0以降が必要。設定後の初回公開は2日以内に成功する必要があり、期限切れの場合は設定を削除して作り直す。設定の保存や`npm publish --dry-run`ではOIDCの認証成功を確認できず、初回の実公開で確認する。公開リポジトリから公開パッケージを登録するため、出所証明は自動生成される。[npmの設定と制約](https://docs.npmjs.com/trusted-publishers/)を参照する。

### 毎回の公開

開発用の依存関係やロックファイルの変更など、利用者に届ける変更がなければ版番号を据え置く。配布が必要な互換修正は、パッチ版の準備PRを統合する。承認済みの範囲でCodexが自動公開する場合は、`main` の `Publish to npm` に `version` と、検証済みの統合コミットの完全なSHAを `expected_sha` として指定する。公開後は、npmの配布物、タグ、GitHub Releaseを同じコミットと照合する。

1. 変更内容に応じて`package.json`の版を更新するPRを確認し、mainへ統合する。既存の版は上書きできない。
2. GitHubのActionsから`Publish to npm`の`Run workflow`を開き、ブランチに`main`、`version`に公開する版番号を指定する。たとえば`0.3.2`ならmainの`package.json`も`0.3.2`でなければならない。手動実行では`expected_sha`を省略できる。
3. 実行開始時のコミットSHAを確認する。そのSHAを検証・梱包・公開まで使い、実行中にmainが進んでも切り替えない。
4. 成功後、実行結果の要約にある版番号、コミットSHA、SHA-512の整合性値と、npmページの出所証明を確認する。

最初の事前確認では、`expected_sha`が指定されていれば実行元のSHAと照合し、不一致ならチェックアウト前に停止する。続いて入力と版番号の一致、未公開であること、現在の`latest`より新しい正式版であることを検査する。続いて既存のCIを再利用し、Ubuntu・WindowsとNode.js 22・24の4環境で依存関係の監査、`pnpm check`、梱包、空の利用側への導入を行う。導入確認では5つの公開入口、通常・圧縮時のRollup出力とソースマップ、型定義、同梱文書・ライセンスを検査する。

全環境が成功すると、公開ジョブが同じSHAから梱包して導入確認を行い、その`.tgz`を`npm publish`へ渡す。公開前に登録状態を再確認し、公開後はnpmの`latest`と`dist.integrity`、ダウンロードした配布物のSHA-512を照合する。同時実行は直列化し、実行中の公開を後続の実行で取り消さない。

npmが公開を受理してから照会結果へ反映するまで、数分かかることがある。公開後の照合では5分の待機期限を設け、版または`latest`が未反映の場合だけ10秒間隔で再照会する。登録済みのハッシュや取得した配布物の不一致、HTTPエラーなどは直ちに失敗とする。

### 公開しない検証と失敗時の確認

ローカルで配布物まで確認する場合は、リポジトリ直下で次を実行する。`check:package`はnpmで空の一時ディレクトリへ導入し、検証後にそのディレクトリを削除する。

```sh
pnpm install --frozen-lockfile
pnpm check
pnpm pack --pack-destination artifacts
npm run check:package
```

CIや梱包で失敗した場合は、修正をmainへ統合してから新しく手動実行する。公開コマンド以降で失敗した場合は、登録だけが成功している可能性があるため、先に`npm view extendscript-compat@<version> version dist.integrity`と`npm view extendscript-compat dist-tags`を確認する。実行ログのSHA-512と取得した配布物を照合し、同じ版を再公開しない。未登録なら原因を解消して再実行し、既存版の内容に誤りがあれば修正用の新しい版を準備する。

公開を受理した旨のログがある場合は、照会で版が見つからなくても再公開せず、反映を待つ。反映後、実行ログのSHA-512と一致する配布物を指定して`node scripts/npm-release.mjs verify <tarball>`を実行すれば、公開せずに照合だけをやり直せる。

レジストリへの照会失敗は未登録とは扱わず、公開を停止する。既存版を指定した再実行も公開前に停止する。After Effectsなどの実機確認はこのActionsに含まれないため、変更範囲に応じた出荷条件を別途満たす。

## 出荷条件

評価結果、短絡評価、副作用の順序、既存括弧、繰り返し適用、最小化後の出力、ソースマップ、梱包後の導入を検証する。After Effectsでの確認条件を明記し、IllustratorやPhotoshopなど未検証の製品を対応確認済みと表記しない。

最初の版は検証した用途へ適用範囲を限定する。補正内容の修正はpatch、後方互換のある補正追加はminor、入力条件や公開インターフェースの変更は次のminorとして扱い、0.xでは変更点を明記する。既存の版へ上書き公開しない。

1.x以降の公開入口、入力条件、診断、実行時の副作用と版更新は、確定した[v1の公開契約](public-contract.ja.md)に従う。1.0.0の出荷前に行う最終版の初回導入・利用側確認も同文書に記載する。公開契約の確定だけで出荷確認を完了扱いにしない。

## 参照

- [GitHubリポジトリの公開範囲と変更の影響](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility)
- [公開パッケージの作成と登録](https://docs.npmjs.com/creating-and-publishing-unscoped-public-packages/)
- [Trusted Publisherの設定と制約](https://docs.npmjs.com/trusted-publishers/)
- [出所証明の生成](https://docs.npmjs.com/generating-provenance-statements/)

- [pnpmによる梱包内容の事前確認](https://pnpm.io/cli/pack)
- [pnpmによる認証設定の確認](https://pnpm.io/cli/profile)

## 公開前後の確認

公開するコミットを固定した後、`pnpm check`、実機検証用の生成物のハッシュ照合、`pnpm pack`、空の利用側への導入を確認する。配布物には公開入口と型宣言、日英の利用文書、第三者ライセンスを含め、梱包時の一覧と`package.json`を照合する。

公開後は、通常入口・Rollup入口・runtime入口・number入口・unit-value入口のすべてを取得したパッケージから読み込む。runtimeは明示的に読み込むまで共有関数を置換せず、numberとunit-valueの入口は読み込みだけではホストのクラスや関数を変更しない。
