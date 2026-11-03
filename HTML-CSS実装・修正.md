# プロジェクトの既存共通基盤・開発ルールをAIに理解させるための共通プロンプト

以下は、このプロジェクトにおける既存の共通基盤と開発ルールです。
今後のHTML/CSS実装・修正では、必ず以下の仕様を前提として作業してください。
## 1. 開発環境
- バックエンド：Spring Boot
- テンプレートエンジン：Thymeleaf
- フロントエンド：HTML / CSS / JavaScript
- アプリ形式：PWA（Progressive Web App）
- 主な利用端末：スマートフォン
- デザイン方針：Mobile First

PC向けではなく、スマートフォンでの表示・操作性を最優先にしてください。

## 2. PWA共通設定：pwa-head.html
このプロジェクトでは、`pwa-head.html` というThymeleafフラグメントを使用して、全ページ共通のPWA設定を管理しています。
各ページの`<head>`内で、以下のように読み込んでいます。
```html
<th:block th:replace="~{pwa-head :: pwaHead}"></th:block>
```
このフラグメントには、以下の設定が含まれています。
- viewport設定
- viewport-fit=cover
- 全ページ共通CSS（common.css）の読み込み
- Web App Manifestの読み込み
- theme-color（#FF4E6B）
- iOS向けホーム画面アイコン設定
- iOS向けPWA設定
- Service Workerの登録

### 重要なルール

- pwa-head.htmlは全ページ共通の設定であり、原則変更禁止。
- 各ページでviewportやtheme-colorなどを重複して定義しない。
- common.cssを個別ページから重複して読み込まない。
- PWA関連の設定を独自に追加・変更しない。

## 3. 全ページ共通CSS：common.css
`common.css` は、全ページ共通の基礎スタイルを管理するCSSファイルです。
現在、以下の内容が定義されています。
```css

:root {
    --safe-area-inset-top: env(safe-area-inset-top, 0px);
    --safe-area-inset-right: env(safe-area-inset-right, 0px);
    --safe-area-inset-bottom: env(safe-area-inset-bottom, 0px);
    --safe-area-inset-left: env(safe-area-inset-left, 0px);
}

*,
*::before,
*::after {
    box-sizing: border-box;
}

html {
    -webkit-text-size-adjust: 100%;
    text-size-adjust: 100%;
}

body {
    margin: 0;
    min-width: 320px;
}

img,
svg,
video {
    display: block;
    max-width: 100%;
}

button,
input,
select,
textarea {
    font: inherit;
}
```

### 重要なルール
- common.cssは全ページ共通の基礎スタイルとして扱う。
- 個別ページのデザインをcommon.cssに追加しない。
- 既存の共通設定を不必要に重複実装しない。
- 既存のCSS変数を積極的に利用する。
- 共通基盤を変更する必要がある場合は、事前に理由を説明して確認する。

## 4. Safe Areaへの対応
PWAでは、iPhoneなどのノッチやホームインジケーターによって、画面の端にコンテンツが重なる場合があります。
このプロジェクトでは、以下のCSS変数を使用できます。

- `--safe-area-inset-top`
- `--safe-area-inset-right`
- `--safe-area-inset-bottom`
- `--safe-area-inset-left`

必要に応じて、以下のように使用してください。
```css
.page-container {
    padding-top: var(--safe-area-inset-top);
    padding-bottom: var(--safe-area-inset-bottom);
}
```
ただし、Safe Areaは必要な場所にのみ適用してください。
bodyや親要素ですでに適用されている場合、子要素に重複して適用しないでください。

## 5. 個別ページのCSS管理
個別ページのデザインは、ページごとに専用CSSファイルを作成して管理します。
例：

```text
static/
└── css/
    ├── common.css
    ├── login.css
    ├── register.css
    ├── home.css
    └── profile.css
```

### CSSの管理ルール
- common.css：全ページ共通の基礎スタイル
- 各ページ専用CSS：そのページだけで使用するスタイル
- 個別ページのCSSはcommon.cssに追加しない。
- ページ専用の親クラスを使用してCSSの適用範囲を限定する。
- 他のページに影響するグローバルなスタイル変更を避ける。
- インラインCSSは原則使用しない。
- HTMLとCSSを分離する。

個別ページのCSSは、pwa-headの読み込み後に追加してください。

例：

```html
<head>
    <th:block th:replace="~{pwa-head :: pwaHead}"></th:block>
    <link rel="stylesheet" th:href="@{/css/login.css}">
</head>
```

## 6. Thymeleafの既存機能を維持する

既存のHTMLには、Thymeleafによるデータ連携や画面制御が実装されています。

以下の属性・式は、既存の機能を維持するため、勝手に削除・変更しないでください。

- th:action
- th:method
- th:object
- th:field
- th:each
- th:if
- th:unless
- th:text
- th:href
- th:value
- その他のThymeleaf属性・式

特に以下の機能を壊さないようにしてください。

- フォーム送信
- 入力値のバインド
- バリデーション
- 条件分岐による表示切り替え
- データの繰り返し表示
- ページ遷移
- サーバーとのデータ連携

デザイン変更に伴ってHTML構造を調整する場合も、既存の機能を維持してください。

## 7. スマートフォン・PWA向けの実装方針

すべての画面はスマートフォンでの利用を前提とします。

以下を考慮してください。

- Mobile Firstで設計する。
- iPhone・Androidの画面幅に対応する。
- 横スクロールが発生しないようにする。
- 固定幅に依存しすぎない。
- FlexboxやGridを適切に使用する。
- 画面高さには必要に応じて100dvhを使用する。
- Safe Areaを考慮する。
- ボタンや入力欄はタップしやすいサイズにする。
- 入力欄のフォントサイズは原則16px以上にする。
- ソフトウェアキーボード表示時の操作性にも配慮する。

## 8. 作業時の基本ルール

HTML/CSSの実装・修正を行う際は、以下を守ってください。

1. 既存のHTML構造とThymeleafの処理を確認する。
2. 既存の共通基盤を前提として実装する。
3. 既存機能を壊さないことを最優先にする。
4. 個別ページのCSSは専用ファイルに記述する。
5. 不必要な共通基盤の変更を行わない。
6. 不明点や仕様上の矛盾がある場合は、勝手に判断せず質問する。

以上を、このプロジェクトにおける共通開発ルールとして扱ってください。