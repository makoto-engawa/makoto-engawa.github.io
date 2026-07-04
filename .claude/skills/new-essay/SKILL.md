---
name: new-essay
description: 縁側だより（makoto-engawa.github.io）に新しいエッセイを公開するときの完全チェックリスト。エッセイの追加、essay-XX.html の新規作成、index.html 読みもの一覧・sitemap.xml の更新を伴う作業のときに必ず使う。
---

# 縁側だより 新エッセイ公開スキル

新しいエッセイ `essay-XX.html`（連番ゼロ埋め2桁）を公開するには、**3ファイルの連動更新**が必要。

## 公開チェックリスト

1. `essay-XX.html` を作成（**最新のエッセイをコピーして開始**。既存の最大番号+1）
2. `index.html` の `#essays`（読みもの）一覧の**末尾**に `essay-item` を追加
3. `sitemap.xml` に `<url>` を追加
4. ブラウザまたは `python3 -m http.server` で表示確認（**特に文字化けチェック**）

## 1. エッセイHTML（essay-XX.html）

CSSは各ページにインラインで持つ自己完結型。最新エッセイをコピーして以下を書き換える：

- `<title>エッセイタイトル — 縁側だより</title>`
- `meta description` / `meta keywords`（縁側,エッセイ,縁側だより＋季節語）
- OGP（og:url は `https://makoto-engawa.github.io/essay-XX.html`）と twitter:card（`summary`）
- `canonical`
- `.article-hero` の背景グラデーション：**エッセイごとに季節・情景に合わせた3色グラデに変える**
  （例：麦わら帽子＝`linear-gradient(155deg,#c8b89a 0%,#a89070 40%,#7a6450 100%)`）
- `.article-season`：`ESSAY XX　—　YYYY年　○○の頃に` の形式（全角スペース区切り）
- `<h1>` と本文（`.article-body` 内の `<p>`。引用は `.quote`）

### 文体・デザインの約束

- フォントは Noto Serif JP（明朝）、細めのウェイト。色は藍系（#1E3A4A / #2A4A5E / #8AAFC4）
- 静かで淡々とした随筆調。宣伝・リンク・広告は入れない
- **文字化けに注意**：ファイルは必ず UTF-8 で保存（過去に essay-01 で文字化け事故あり）

## 2. index.html の読みもの一覧

`#essays` セクションの一覧**末尾**（番号順）に追加：

```html
<a href="essay-XX.html" class="essay-item"><span class="essay-num">ESSAY XX</span><div><p class="essay-ttl">タイトル</p><p class="essay-lead">一覧用の短いリード文（本文の要約や書き出しの言い換え、60〜80字）</p><p class="essay-more">つづきを読む →</p></div></a>
```

1行で書く（既存の並びに合わせる）。

## 3. sitemap.xml

```xml
<url>
  <loc>https://makoto-engawa.github.io/essay-XX.html</loc>
  <changefreq>yearly</changefreq>
  <priority>0.8</priority>
</url>
```

エッセイは changefreq yearly / priority 0.8（トップは 1.0）。lastmod は使っていない。

## デプロイ

GitHub Pages のため `main` に push すると自動公開。Claude Code のセッションでは**指定された作業ブランチにのみ push**し、main へのマージはユーザーが行う。
