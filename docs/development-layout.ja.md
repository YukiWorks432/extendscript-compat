# 開発用ファイルの配置

[English](development-layout.md) | 日本語（正本）

## 実装と配布

- src/: Node.jsで実行するビルド時の互換補正とRollup連携です。
- runtime-src/vendor/: 移植・改変した第三者コードです。取り込み元と変更点はランタイムのREADMEと第三者ライセンスを参照してください。
- runtime-src/polyfills/: Array・String・Objectごとの補完実装と既存関数の動作判定です。処理を共有するメソッドは同じファイルに置きます。
- runtime-src/polyfill-helpers.js: 数値・長さの変換とメソッド追加の共通処理です。
- runtime-src/install-polyfills.js: 適用順と適用済みの印を管理します。旧版と同じエンジンで使えるよう、既存の印を維持します。
- runtime-src/builtin-corrections.js・trim.js: ExtendScriptの組み込み関数に対する補正です。
- runtime/index.js: scripts/build-runtime.mjsで生成するES3・ASCIIの配布入口です。直接編集せず再生成してください。
- src/ponyfill-transform.js・ponyfill-definitions.js: Rollup用の標準API参照変換と補完範囲です。
- runtime-src/ponyfill-core.js: バンドル内の補完管理とホストを変更しないメソッド解決です。
- runtime/ponyfill.js: scripts/build-ponyfill.mjsが既存shimから導入処理を除いて生成する内部モジュールです。直接編集せず、scripts/build-runtime.mjsで両方の生成物を更新してください。
- runtime/number.js・unit-value.jsと型宣言: 手書きの公開APIです。runtime/全体が生成物ではありません。

利用側の読み込み方は変更しません。

## 検証と履歴

test/runtime/は後年のAPIの結合テスト、test/contracts/はNodeとAEで共用する実行可能な契約検証、test/types/は型宣言の利用例です。test/fixtures/には入力資料と比較用の旧版を置きます。

docs/evidence/には[検証記録の案内](evidence/README.ja.md)を置きます。結果の要約は実機検証文書やリリース文書へまとめ、全量のJSON、生成済みJSX、全スクリプトのハッシュ一覧は追加しません。日付、対象コミット・生成物、環境、条件、成否、既知の制限と、判断に必要な代表ハッシュを残します。

過去の原記録は案内からGitの固定コミットを参照できます。保存済みコードを書き換えたり、過去の結果を現行版での再実行として扱ったりしないでください。記録を保存したコミットと実際に検証したコミットは区別します。現在の自動テストが使う実機比較データはtest/fixtures/regexp-host-results/に置き、元の内容を維持します。

## 確認

node scripts/build-runtime.mjsで再生成し、pnpm checkで生成物の一致・整形・静的検査・型検査・契約を確認します。scripts/build-host-*.mjsはtmp/へ検証出力を作ります。配置変更だけで、過去の実機結果を新しい生成物の検証済み証跡として扱わないでください。

## 依存更新とセキュリティ監査

Dependabot による npm と GitHub Actions の通常更新PRは停止します。Dependabot アラートとリポジトリのセキュリティ更新設定は引き続き個別に管理します。従来のスケジュール、待機期間、グループ設定は切り戻し用に保持します。

Codex は毎日10:20 JSTに脆弱性を確認し、毎月1日に通常更新を確認します。通常更新は公開から7日以上経ったパッチ版を対象とし、セキュリティ修正は待機期間を設けずに対応します。

開発用の依存関係やロックファイルの変更など、利用者に届ける変更がなければ版番号を据え置きます。配布が必要な互換修正は [npm公開手順](npm-publication.ja.md) に従います。

CIでは依存導入前に `pnpm audit --audit-level=high` を実行します。開発用依存を含むロックファイル全体を監査し、重大度 high / critical の検出と監査サービスへの接続失敗を検査失敗にします。自動修正や検出結果の無視は行いません。

`dependency-audit.yml` は毎日09:48 JSTと手動実行で同じ監査を行います。GitHubホストの Ubuntu ランナーで依存パッケージのインストールやビルドをせずに検査します。結果は Actions の実行履歴で確認します。pnpm の固定版を更新するときは、このワークフローの版指定も合わせて更新してください。
