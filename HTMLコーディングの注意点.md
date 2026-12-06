# HTMLコーディングの注意点 ― AIと一緒に作るときのチェックリスト

- 作成日: 2026-12-06
- 参考: 池田泰延「AIで失敗しがちなHTMLコーディング」（MTDDC Meetup TOKYO 2026、2026-12-05）
  https://speakerdeck.com/clockmaker/261205-ai-slop
- 発表の指摘を実務で使える形に整理した。発表にない筆者の追記には **（補足）** と付けている。

---

## 0. 基本姿勢

- AIの出力は「それらしく」見えるが、**古い・冗長・過剰** になりがち。デザインも文章も「定番」に寄る。
- 生成したコードは、**自分で読んで説明できる状態** にしてから採用する。わからないところは動かして確かめる。
- 「〜を使わないで」と禁止リストだけ渡しても、AIは **別の定番表現に移るだけ**。禁止事項より、使ってよい色・書体・余白・対象ブラウザーなど、**具体的な仕様** を渡す。
- AIは大量のコードを出す。意味のないコードを減らすことが、レビューの負担を減らすことになる。

---

## 1. デザイン

| 避けたいもの | 理由・対処 |
|---|---|
| 片側だけの境界線＋角丸のカード | AIが作ったとすぐわかる定番の装飾。サイトの方針に合わせた装飾にする |
| 強い紫のグラデーション、半透明のカード | AI製デザインの定番。ブランドの配色トークンだけを使わせる |
| ベージュの背景＋赤茶の明朝体 | 「和風・上品」を頼むと出てくる定番 |
| 見出しやラベルに並ぶ絵文字 | 初心者っぽく見える。アイコンが必要ならSVGアイコンで統一する |
| いつも同じ色のラベル（バッジ） | 情報の分類に意味がある色だけを使う |
| 根拠のない数値（「満足度98%」など） | 事実でない数値は信頼を損なう。出典のある数値だけを載せる |
| 同じ案内の繰り返し（予約ボタンが3か所など） | 1ページ内での重複を整理する |

### 日本語の文字組み

AIは英語圏のサイトから多く学んでいるので、**英語向けの組版をそのまま日本語に当てはめがち**。

- 字間を広げすぎない（本文は `letter-spacing: 0`〜`0.05em` くらいが目安。**補足**）
- 語の途中で改行させない（「組み」が「組」と「み」に分かれる、など）

```css
/* （補足）見出しを文節単位で改行し、行の長さをそろえる */
h1, h2, h3 {
  word-break: auto-phrase; /* 対応はChromium系のみ。未対応のブラウザーでは通常の改行になる */
  text-wrap: balance;
}
```

`auto-phrase` が効かないブラウザーも考えるなら、見出しは `<wbr>` を入れたり、文節を `display: inline-block` の `<span>` で囲んだりして改行位置を指定する。

---

## 2. 文章（ライティング）

- **ポエム調の見出しやキャッチコピー** を避ける。何のページで、何ができるのかを具体的に書く。
- 「〜を、〜。」のように **読点で間をつくる構文** は、AIのコピーに多い言い回し。
- **ほかのページと同じ話や似た言い回し** になっていないか確認する（「自己紹介」と「作品一覧」で同じ説明を繰り返す、など）。
- 文章量を水増ししない。浅い内容を長く書くと、読み手には情報が多すぎるだけになる。
- AIの日本語は、以前は「うまい」と言われた。今は「AI臭い」と受け取られやすい。**一度は人の目で読み直す**。

---

## 3. CSS ― 古い書き方を今の書き方に

AIの学習データには昔のコードが多く、新しい構文はあまり使われない。

### 3-1. 色はスペース区切りで書く

```css
/* 避ける */
.overlay { background: rgba(0, 0, 0, 0.5); }

/* 推奨: rgba() は rgb() の別名。rgb() をスペース区切りで書く */
.overlay { background: rgb(0 0 0 / 50%); }
```

### 3-2. ネスト記法を使う

```css
/* 避ける: 同じセレクターを何度も書く */
.card { color: var(--ink); }
.card:hover { color: var(--accent); }

/* 推奨 */
.card {
  color: var(--ink);
  &:hover { color: var(--accent); }
}
```

（補足）ネストは深くしすぎない。2〜3階層までにとどめると読みやすい。

### 3-3. メディアクエリーはレンジ構文で書く

```css
/* 避ける: 600px〜601pxの間（600.5pxなど）がどちらの条件にも当たらない */
@media (max-width: 600px) { .grid { grid-template-columns: 1fr; } }
@media (min-width: 601px) { .grid { grid-template-columns: 1fr 1fr; } }

/* 推奨: 不等号で境界をすき間なく書ける */
@media (width <= 600px) { .grid { grid-template-columns: 1fr; } }
@media (width > 600px)  { .grid { grid-template-columns: 1fr 1fr; } }
```

### 3-4. スクロール連動はCSSで書く

読んだ位置を示す進捗バーのように、スクロールに合わせて動く表現は、JSで `scroll` イベントを拾って `style.width` を書き換えなくてもCSSだけで作れる。

```css
.progress { display: none; }

/* 未対応ブラウザーで、最初から伸びきったバーが出ないよう @supports で囲む */
@supports (animation-timeline: scroll()) {
  .progress {
    display: block;
    position: fixed;
    inset: 0 0 auto 0;
    height: 4px;
    background: var(--accent);
    transform-origin: 0 50%;
    animation: progress-grow linear both;
    animation-timeline: scroll(root);
  }
}

@keyframes progress-grow {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}
```

### 3-5. 細かすぎる数値を使わない

```css
/* 避ける: 手間をかけたように見えるだけで、意味のない数値 */
.card { transition: transform 0.31s ease; }
.card:hover { transform: scale(1.078); }

/* 推奨: 見た目の差がわからないなら、切りのいい値にする */
.card { transition: transform 0.3s ease; }
.card:hover { transform: scale(1.1); }
```

（補足）時間・余白・角丸などはカスタムプロパティ（`--duration-fast: 0.2s` など）にまとめ、値がばらつかないようにする。

---

## 4. HTML ― 標準の要素で書けることを自作しない

### 4-1. モーダルは `<dialog>` で作る

AIは `div.overlay` に `role="dialog"` と `aria-modal` を付け、開閉もフォーカス管理もJSで自作しがち。

```html
<!-- 推奨: HTMLの属性だけで開閉できる -->
<button type="button" command="show-modal" commandfor="settings-dialog">表示設定</button>

<dialog id="settings-dialog" closedby="any" aria-labelledby="settings-title">
  <h2 id="settings-title">表示設定</h2>
  <p>文字の大きさは「標準」です。</p>
  <button type="button" command="close" commandfor="settings-dialog">閉じる</button>
</dialog>
```

- `showModal()` で開く `<dialog>` は、背景の操作を止める、Escで閉じる、閉じたらフォーカスを戻す、といった処理をブラウザーに任せられる。
- `command` / `commandfor` は比較的新しい機能。`closedby` は対応がブラウザーによってばらつく。対象ブラウザーで動くか確認し、動かない環境があるなら、`showModal()` を呼ぶ数行のJSで代わりにする（7章を参照）。
- `<dialog>` に `aria-labelledby` で名前を付けるのは、ARIAの正しい使い方。

### 4-2. （補足）ほかにもある標準の要素

| 作りたいもの | 使う要素・属性 |
|---|---|
| 開閉するアコーディオン | `<details>` / `<summary>` |
| ポップオーバー、メニュー | `popover` 属性と `popovertarget` |
| ラジオボタンなどのまとまり | `<fieldset>` / `<legend>` |
| 進捗の表示 | `<progress>` |

---

## 5. アクセシビリティ ― `aria-*` を付けすぎない

WAI-ARIAは、要素の名前や状態を支援技術（スクリーンリーダーなど）に伝える仕様。**標準のHTMLで足りる場所にも、AIは `aria-*` を付けすぎる**。

> **No ARIA is better than Bad ARIA**（間違ったARIAを付けるくらいなら、付けないほうがよい）
> ― W3C WAI-ARIA Authoring Practices「Read Me First」

### 5-1. `<nav>` が1つなら名前は要らない

```html
<!-- 避ける: 「Main Navigation ナビゲーション」と二重に読み上げられる -->
<nav aria-label="Main Navigation">…</nav>

<!-- 推奨 -->
<nav>…</nav>
```

（補足）グローバルナビ、パンくず、フッターナビのように **`<nav>` が複数あるとき** は、`aria-label` で区別するのが正しい。

### 5-2. フォームのまとまりは `<fieldset>` / `<legend>` で表す

```html
<!-- 避ける: role と aria-labelledby / aria-describedby で関連を作り込む -->
<div role="group" aria-labelledby="theme-label">
  <span id="theme-label">テーマを選択</span>
  <input type="radio" id="light" name="theme" aria-describedby="light-desc">
  <span id="light-desc">ライト</span>
  …
</div>

<!-- 推奨 -->
<fieldset>
  <legend>テーマを選択</legend>
  <label><input type="radio" name="theme" value="light"> ライト</label>
  <label><input type="radio" name="theme" value="dark"> ダーク</label>
</fieldset>
```

### 5-3. （補足）ARIAを使ってよい場面

- 開閉ボタンの状態: `aria-expanded="true/false"`
- 今いるページのリンク: `aria-current="page"`
- あとから変わる通知（保存しました、など）: `aria-live="polite"`
- 名前のない要素への名前付け（同じ要素が複数ある `<nav>`、`<dialog>` など）

AIに「アクセシビリティに配慮して」と頼むと、かえってARIAを付けすぎることがある（発表では、Claude自身がこの点を認めた例が紹介されていた）。

---

## 6. JavaScript ― 要らない分岐を書かない

主要なブラウザーが対応済みの機能に、対応チェックやフォールバックは要らない。

```js
// 避ける
const supportsScrollTimeline =
  typeof CSS !== "undefined" &&
  typeof CSS.supports === "function" &&
  CSS.supports("animation-timeline", "scroll()");

// 推奨: 確かめるのはスクロール連動に対応しているかだけでよい
const supportsScrollTimeline = CSS.supports("animation-timeline", "scroll()");
```

```js
// 避ける
if ("ResizeObserver" in window) {
  new ResizeObserver(onResize).observe(list);
} else {
  window.addEventListener("resize", onResize);
}

// 推奨
new ResizeObserver(onResize).observe(list);
```

```js
// 避ける（Three.js）
const renderer = "gpu" in navigator ? new WebGPURenderer() : new WebGLRenderer();

// 推奨: WebGPUが使えない環境では、内部でWebGL 2に切り替わる
const renderer = new WebGPURenderer();
```

- **CSSやHTMLで書けることは、JSで書かない**（スクロール連動、モーダル、アコーディオンなど）。
- 分岐を残すなら、「この分岐はどのブラウザーのためにあるのか」を説明できること。

---

## 7. （補足）新しい機能を使うときの注意

「AIは古い書き方を出す」の裏返しとして、新しい機能を何も確かめずに使うのも危ない。

- **Baseline**（web.dev / MDN の表示）や **Can I use** で対応状況を確認する。
  - *Widely available*: 主要なブラウザーで2年半以上使える。基本はこれを使う。
  - *Newly available*: 主要なブラウザーがそろったばかり。古い端末の利用者が多いサイトでは注意する。
- 対応していないブラウザーでも **壊れずに一段簡素になるだけ** にする（`@supports` で囲む、JSでの代わりを用意する）。
- 対象ブラウザーは、プロジェクトの最初に決めてAIに伝える（10章を参照）。

---

## 8. 確認の手順

AIのコードが期待どおりに動くか、**不得意な分野でも自分で確かめる**。

- [ ] **キーボードだけで操作する**: Tab / Shift+Tab で順番どおりに移動するか。Enter / Space で押せるか。Esc で閉じるか。フォーカスの位置が見えるか。モーダルを閉じたら元のボタンにフォーカスが戻るか。
- [ ] **スクリーンリーダーで聞く**: Windowsは NVDA かナレーター（Ctrl+Win+Enter）、macOS / iOS は VoiceOver。同じ言葉が二重に読まれないか、ボタンの役割と状態が伝わるか。
- [ ] **（補足）表示を変えて見る**: 拡大200%、幅320px、ダークモード、OSの「視差効果を減らす」設定。
- [ ] **（補足）自動チェック**: Lighthouse や axe DevTools。ただし自動チェックで見つかる問題は一部だけなので、手作業での確認の代わりにはならない。
- [ ] **主要なブラウザーで確認する**: Chrome / Edge、Safari（iOSを含む）、Firefox。
- [ ] **文章を読み直す**: ページ内やページ間で重複していないか、根拠のない数値がないか。

---

## 9. AIフレンドリーなサイト

これからのサイトの品質は、次の3つ（発表のまとめ）。

1. **人が読みやすい**
2. **AIが機能を操作しやすい**
3. **AIに見つけてもらい、使ってもらえる**

- **WebMCP**: AIがサイトの機能を直接呼び出すための仕様案。画面を読み取ってクリックさせるより確実で、トークンも少なく済む。
  - 例: 予約サイトが「予約フォームに入力する」機能を出発地・到着地・日時を受け取るツールとして公開すると、「9月3日の朝7時台にパリからランスへ行く列車を予約して」という依頼をAIがそのまま実行できる。
  - 例: 記事サイトが `search_articles`（記事を探す）と `read_article`（本文を読む）を公開する。
  - まだ仕様案で実験段階。採り入れる前に最新の状況を確認する。
- **採点ツール**: Vercel の「Is Agentic」で、AIがサイトを読んで操作できるかを点数で確認できる（発表で紹介）。
- **（補足）** 意味に合ったHTMLと正しいラベルの付いたフォームは、スクリーンリーダーだけでなく、ブラウザーを操作するAIにも読み取りやすい。**アクセシビリティを整えることが、そのままAIフレンドリーにつながる。**

---

## 10. AIに渡す指示のひな形（補足）

禁止リストだけにせず、**使うものを具体的に** 書く。

```text
## 前提
- 対象ブラウザー: Baseline Widely available（Newly available を使うときはフォールバックを付ける）
- 言語: 日本語のサイト

## デザイン
- 色は次のトークンだけを使う: --ink / --paper / --accent / --muted（値: …）
- 書体: 本文 …、見出し …
- 余白は 4px 刻み、角丸は 4px / 8px のどちらか
- 絵文字、紫のグラデーション、片側ボーダー＋角丸のカードは使わない

## 日本語の組版
- 本文の letter-spacing は 0〜0.05em
- 見出しは語の途中で改行しない（word-break: auto-phrase と text-wrap: balance）

## CSS
- ネスト記法、メディアクエリーのレンジ構文、rgb() のスペース区切りを使う
- 数値は切りのいい値にする（0.3s、1.1 など）
- スクロール連動は scroll-driven animations で書き、@supports で囲む

## HTML / アクセシビリティ
- 標準の要素を優先する（dialog、details、fieldset/legend、popover）
- ARIA は標準のHTMLで表せない場合だけ使う

## JavaScript
- 対象ブラウザーが対応済みの機能に、対応チェックやフォールバックを書かない
- CSS / HTML で書けることは JS で書かない

## 文章
- 事実だけを書く。根拠のない数値、ポエム調のコピー、「〜を、〜。」構文、ページ間の重複は避ける
```

---

## 11. 公開前のチェックリスト

### デザイン・文章
- [ ] 定番の装飾（紫のグラデーション、片側ボーダー＋角丸、半透明のカード）に頼っていない
- [ ] 絵文字が並んでいない
- [ ] 根拠のない数値がない
- [ ] 同じ案内や言い回しが、ページ内やページ間で重複していない
- [ ] ポエム調や「〜を、〜。」構文のコピーになっていない
- [ ] 日本語の字間が広すぎず、語の途中で改行していない

### CSS
- [ ] `rgba()` やカンマ区切りの色指定が残っていない
- [ ] 同じセレクターの繰り返しをネストでまとめた
- [ ] `max-width: 600px` と `min-width: 601px` のような、1pxずらした組み合わせがない
- [ ] スクロール連動をJSで自作していない
- [ ] 意味のない細かい数値がない

### HTML・アクセシビリティ
- [ ] モーダル、アコーディオン、ポップオーバーを `div` とJSで自作していない
- [ ] `<nav>` が1つしかないのに `aria-label` を付けていない
- [ ] フォームのまとまりは `<fieldset>` / `<legend>` で表した
- [ ] キーボードとスクリーンリーダーで実際に操作して確かめた

### JavaScript
- [ ] 主要なブラウザーが対応済みの機能に、対応チェックやフォールバックが残っていない
- [ ] 残した分岐は、どのブラウザーのためかを説明できる

### 新しい機能
- [ ] Baseline / Can I use で対応状況を確認した
- [ ] 対応していない環境でも壊れない

---

## 参考

- 池田泰延「AIで失敗しがちなHTMLコーディング」MTDDC Meetup TOKYO 2026 ― https://speakerdeck.com/clockmaker/261205-ai-slop
- W3C WAI-ARIA Authoring Practices Guide「Read Me First」― https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/
- Baseline（web.dev）― https://web.dev/baseline
- Can I use ― https://caniuse.com/
- Modern Web Guidance（Google Chrome チームによる、ウェブ開発向けのAIスキル。発表で紹介）
