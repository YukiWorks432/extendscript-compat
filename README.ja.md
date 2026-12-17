# extendscript-compat

[English](README.md) | 日本語（正本）

Adobe ExtendScript向けに、ビルド時の不具合補正と実行時の互換機能を提供するライブラリです。

- 式の優先順位、`switch`をまたぐ`continue`、正規表現のハイフン、`for`初期化部分の`in`演算子をビルド時に補正します。
- Rollupの`extendscriptCompat()`は補正後のES3構文を自動検査し、不適合ならビルドを停止します。
- 明示的な読み込みにより、JSON・ES5・ES6と後年の一部メソッドを補完し、`parseInt`と3つの文字列メソッドを実行時に補正します。
- Rollupのponyfillモードでは、対応APIをホストへ追加せず、バンドル内だけで補完します。
- `UnitValue`の減算と`null`比較には、明示的な補助APIを提供します。

下の例では、通常のJavaScriptで`true`になる式が、After EffectsのExtendScriptでは`false`になります。生成済みコードへ括弧を追加し、意図した演算順序を保ちます。

![isAdminがtrue、isOwnerとisReadyがfalseのとき、AEでは補正なしでfalse、補正ありでtrueになる比較](https://raw.githubusercontent.com/YukiWorks432/extendscript-compat/main/docs/images/readme/logical-precedence.ja.png)

<details>
<summary>比較したコード</summary>

<!-- prettier-ignore -->
```js
var isAdmin = true;
var isOwner = false;
var isReady = false;

// 補正前のコード。AEでの結果はfalse。
var enabled = isAdmin || isOwner && isReady;

// 補正後の生成コード。AEでの結果はtrue。
var enabled = isAdmin || (isOwner && isReady);
```

</details>

[1.2.1の変更点](docs/releases/1.2.1.ja.md)、[1.2.0の変更点](docs/releases/1.2.0.ja.md)、[1.1.0の変更点](docs/releases/1.1.0.ja.md)、[1.0.0の移行・検証結果](docs/release-1.0.0.ja.md)を確認できます。

## インストール

Node.js 22以降が必要です。

```sh
pnpm add -D extendscript-compat
```

## Rollupへの組み込み

Rollup 4のホスト用ビルドで、圧縮・include展開・互換コードの追加後、JSXBin化の前に配置します。

```js
import { extendscriptCompat } from "extendscript-compat/rollup";

export default {
  input: "src/index.js",
  output: { file: "dist/script.jsx", format: "iife", sourcemap: true },
  plugins: [
    // Babel、Terser、include展開など
    extendscriptCompat(),
    // 必要ならJSXBin化
  ],
};
```

後続の生成器や圧縮器が括弧を除去すると、優先順位の保護は失われます。直接利用できるAPIや補正の条件は[ビルド時の互換補正](docs/build-compatibility.ja.md)を参照してください。

## 実行時の補正

アプリケーションや依存ライブラリの初期化前に読み込みます。JSON・ES5・ES6と後年の一部メソッドの補完、および4関数の不具合補正を適用します。以下の利用側コードをRollupなどでまとめて実行します。

```js
import "extendscript-compat/runtime";

parseInt("a?", 16); // 10
```

たとえば、`parseInt("a?", 16)`は未補正のAfter Effectsでは`175`を返します。実行時補正を読み込むと、無効な文字`?`の手前までを解析し、`10`を返します。

![parseInt("a?", 16)はAEの実行時補正なしで175、読み込み後は期待どおり10になる比較](https://raw.githubusercontent.com/YukiWorks432/extendscript-compat/main/docs/images/readme/parse-int.ja.png)

この入口は組み込み機能を追加・置換し、同じエンジンを使う他のスクリプトにも影響します。`UnitValue`の演算や比較は自動では補正されないため、`subtractUnitValues`と`isNull`を該当箇所で使ってください。読み込み順と制限は[実行時の互換補正](runtime/README.ja.md)を参照してください。

ホストの組み込みを変更せずに同じ書き方を使う場合は、Rollupを`extendscriptCompat({ runtime: "ponyfill" })`に切り替えます。`map`・`filter`・`reduce`・`bind`などのES5補完も自動変換し、既存の`/runtime`読み込みもホストへ適用しません。設定を省略すると従来の動作に戻ります。[変換する書き方と制限](docs/build-compatibility.ja.md#ponyfillモード)を参照してください。

## 対応範囲と文書

入力は通常のJavaScriptとして生成されたコードです。TypeScriptからJavaScriptへの変換や、ES3互換の構文への変換は別途必要です。E4Xや未展開のプリプロセッサー指示を含む生のJSXは対象外です。

実機確認の基準はAfter Effects 26.5x89 / ExtendScript 4.5.6です。JSONの解析・出力は、Illustrator 30.8.2 / ExtendScript 4.5.6とPhotoshop 27.11.0 / ExtendScript 4.5.12でも確認しています。Illustrator・Photoshopの他の機能は未確認です。

- [v1の公開契約と互換性方針](docs/public-contract.ja.md)
- [ビルド時の補正・診断とAPI](docs/build-compatibility.ja.md)
- [実行時補正とUnitValueの補助API](runtime/README.ja.md)
- [追加互換補正の実機検証](https://github.com/YukiWorks432/extendscript-compat/blob/main/docs/compatibility-host-validation.ja.md)・[組み込み関数の実機検証](https://github.com/YukiWorks432/extendscript-compat/blob/main/docs/runtime-host-validation.ja.md)
- [npm公開手順](https://github.com/YukiWorks432/extendscript-compat/blob/main/docs/npm-publication.ja.md)

日本語版が文書の正本で、英語版をGitHubとnpmで最初に表示します。内容に差異がある場合は日本語版を優先し、文書の変更時には対応する英語版も同じ変更で更新します。型定義の説明は英語を先頭に、日本語の正本を続けます。

MIT License。
