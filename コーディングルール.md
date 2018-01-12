## 目次

- [全般的なスタイルルール](#%E5%85%A8%E8%88%AC%E7%9A%84%E3%81%AA%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%83%AB%E3%83%BC%E3%83%AB)
    - [プロトコル](#%E3%83%97%E3%83%AD%E3%83%88%E3%82%B3%E3%83%AB)
- [一般的な書式ルール](#%E4%B8%80%E8%88%AC%E7%9A%84%E3%81%AA%E6%9B%B8%E5%BC%8F%E3%83%AB%E3%83%BC%E3%83%AB)
    - [インデント](#%E3%82%A4%E3%83%B3%E3%83%87%E3%83%B3%E3%83%88)
    - [余分な空白行を増やさない](#%E4%BD%99%E5%88%86%E3%81%AA%E7%A9%BA%E7%99%BD%E8%A1%8C%E3%82%92%E5%A2%97%E3%82%84%E3%81%95%E3%81%AA%E3%81%84)
    - [コメントを入れる](#%E3%82%B3%E3%83%A1%E3%83%B3%E3%83%88%E3%82%92%E5%85%A5%E3%82%8C%E3%82%8B)
    - [IDは最低限に](#id%E3%81%AF%E6%9C%80%E4%BD%8E%E9%99%90%E3%81%AB)
    - [大文字/小文字](#%E5%A4%A7%E6%96%87%E5%AD%97%E5%B0%8F%E6%96%87%E5%AD%97)
    - [文末のスペース](#%E6%96%87%E6%9C%AB%E3%81%AE%E3%82%B9%E3%83%9A%E3%83%BC%E3%82%B9)
- [HTMLのスタイルルール](#html%E3%81%AE%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%83%AB%E3%83%BC%E3%83%AB)
    - [HTMLのバリデート](#html%E3%81%AE%E3%83%90%E3%83%AA%E3%83%87%E3%83%BC%E3%83%88)
    - [セマンティックに書く](#%E3%82%BB%E3%83%9E%E3%83%B3%E3%83%86%E3%82%A3%E3%83%83%E3%82%AF%E3%81%AB%E6%9B%B8%E3%81%8F)
    - [マルチメディアの代替コンテンツ](#%E3%83%9E%E3%83%AB%E3%83%81%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%81%AE%E4%BB%A3%E6%9B%BF%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84)
    - [実体参照](#%E5%AE%9F%E4%BD%93%E5%8F%82%E7%85%A7)
    - [type属性](#type%E5%B1%9E%E6%80%A7)
- [HTMLの書式ルール](#html%E3%81%AE%E6%9B%B8%E5%BC%8F%E3%83%AB%E3%83%BC%E3%83%AB)
    - [全般的な書式](#%E5%85%A8%E8%88%AC%E7%9A%84%E3%81%AA%E6%9B%B8%E5%BC%8F)
    - [CSSのバリデート](#css%E3%81%AE%E3%83%90%E3%83%AA%E3%83%87%E3%83%BC%E3%83%88)
    - [IDとクラスの命名](#id%E3%81%A8%E3%82%AF%E3%83%A9%E3%82%B9%E3%81%AE%E5%91%BD%E5%90%8D)
        - [出来るだけ抽象度の高い名前をつける。](#%E5%87%BA%E6%9D%A5%E3%82%8B%E3%81%A0%E3%81%91%E6%8A%BD%E8%B1%A1%E5%BA%A6%E3%81%AE%E9%AB%98%E3%81%84%E5%90%8D%E5%89%8D%E3%82%92%E3%81%A4%E3%81%91%E3%82%8B)
    - [IDとクラスの命名スタイル](#id%E3%81%A8%E3%82%AF%E3%83%A9%E3%82%B9%E3%81%AE%E5%91%BD%E5%90%8D%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB)
    - [タイプセレクタの記述](#%E3%82%BF%E3%82%A4%E3%83%97%E3%82%BB%E3%83%AC%E3%82%AF%E3%82%BF%E3%81%AE%E8%A8%98%E8%BF%B0)
    - [ショートハンドプロパティ](#%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%83%8F%E3%83%B3%E3%83%89%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3)
    - [「0」と単位](#0%E3%81%A8%E5%8D%98%E4%BD%8D)
    - [小数点の頭の「0」](#%E5%B0%8F%E6%95%B0%E7%82%B9%E3%81%AE%E9%A0%AD%E3%81%AE0)
    - [フォントサイズの単位](#%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88%E3%82%B5%E3%82%A4%E3%82%BA%E3%81%AE%E5%8D%98%E4%BD%8D)
    - [URI値の引用符](#uri%E5%80%A4%E3%81%AE%E5%BC%95%E7%94%A8%E7%AC%A6)
    - [HEX形式のカラーコード](#hex%E5%BD%A2%E5%BC%8F%E3%81%AE%E3%82%AB%E3%83%A9%E3%83%BC%E3%82%B3%E3%83%BC%E3%83%89)
    - [CSSハック](#css%E3%83%8F%E3%83%83%E3%82%AF)
- [CSS書式ルール](#css%E6%9B%B8%E5%BC%8F%E3%83%AB%E3%83%BC%E3%83%AB)
    - [プロパティの記述順序](#%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%81%AE%E8%A8%98%E8%BF%B0%E9%A0%86%E5%BA%8F)
    - [Atom](#atom)
    - [Sublime](#sublime)
    - [ブロック単位のインデント](#%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF%E5%8D%98%E4%BD%8D%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%87%E3%83%B3%E3%83%88)
    - [クラスのネストは最小限にする](#%E3%82%AF%E3%83%A9%E3%82%B9%E3%81%AE%E3%83%8D%E3%82%B9%E3%83%88%E3%81%AF%E6%9C%80%E5%B0%8F%E9%99%90%E3%81%AB%E3%81%99%E3%82%8B)
    - [プロパティの終端](#%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%81%AE%E7%B5%82%E7%AB%AF)
    - [プロパティ名の終端](#%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E5%90%8D%E3%81%AE%E7%B5%82%E7%AB%AF)
    - [セレクタとプロパティの分離](#%E3%82%BB%E3%83%AC%E3%82%AF%E3%82%BF%E3%81%A8%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%81%AE%E5%88%86%E9%9B%A2)
    - [CSSルールの分離](#css%E3%83%AB%E3%83%BC%E3%83%AB%E3%81%AE%E5%88%86%E9%9B%A2)
- [CSSメタルール](#css%E3%83%A1%E3%82%BF%E3%83%AB%E3%83%BC%E3%83%AB)
    - [セクションごとにコメント（任意）を記述する。](#%E3%82%BB%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%94%E3%81%A8%E3%81%AB%E3%82%B3%E3%83%A1%E3%83%B3%E3%83%88%E4%BB%BB%E6%84%8F%E3%82%92%E8%A8%98%E8%BF%B0%E3%81%99%E3%82%8B)
- [ブレイクポイントについて](#%E3%83%96%E3%83%AC%E3%82%A4%E3%82%AF%E3%83%9D%E3%82%A4%E3%83%B3%E3%83%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- [jQueryプラグインの読み込みルール](#jquery%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E3%83%AB%E3%83%BC%E3%83%AB)
    - [一つのファイルにまとめる。](#%E4%B8%80%E3%81%A4%E3%81%AE%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E3%81%BE%E3%81%A8%E3%82%81%E3%82%8B)
- [jQueryの記述について](#jquery%E3%81%AE%E8%A8%98%E8%BF%B0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- [最後に](#%E6%9C%80%E5%BE%8C%E3%81%AB)
    - [「一貫性を持ちましょう。」](#%E4%B8%80%E8%B2%AB%E6%80%A7%E3%82%92%E6%8C%81%E3%81%A1%E3%81%BE%E3%81%97%E3%82%87%E3%81%86)


## 全般的なスタイルルール

### プロトコル

埋め込みリソースからプロトコル表記（http:,https:）を省略する。

```html
<!-- NG -->
<script src="http://www.google.com/js/gweb/analytics/autotrack.js"></script>

<!-- OK -->
<script src="//www.google.com/js/gweb/analytics/autotrack.js"></script>
```

## 一般的な書式ルール

### インデント

半角スペース2つ分でインデントする。  
タブを使ったり、タブとスペースを混在させるのはNG。

```html
<ul>
  <li>Fantastic</li>
  <li>Great</li>
</ul>
```

### 余分な空白行を増やさない

空白行を入れる場合基本的に1行にする。

```html
<!-- NG -->
<div class="block">

  <div class="item">
    <p>Text</p>
  </div>



  <div class="item">
    <p>Text</p>
  </div>

</div>

<!-- OK -->
<div class="block">

  <div class="item">
    <p>Text</p>
  </div>

  <div class="item">
    <p>Text</p>
  </div>

</div>
```

### コメントを入れる

ブロックごとにコメントを入れる。  
同じ要素が繰り返し続く場合もコメントを入れる。

```html
<!-- header -->
<header>

</header>
<!-- /header -->

<!--contents-->
<div id="contents">

  <!-- article -->
  <article>

  </article>
  <!-- /article -->

  <!-- article -->
  <article>

  </article>
  <!-- /article -->

</div>
<!--/contents-->

<!-- footer -->
<footer>

</footer>
<!-- /footer -->
```

### IDは最低限に
IDは他のスタイルで上書きが必要な場合に優先度が高く、!importantの原因となります。  
レイアウトに関わる部分、リンクが必要な部分、JSで利用する場合を除き、IDの付与は控えめにしましょう。

```html
<h2 id="title" class="works">タイトル</h2>
```

```CSS
#title {
  font-size: 2em;
  border-bottom: 1px solid #000;
}

.works {
  border-bottom-color: #f00; /* #titeが優先され、上書きできない */ 
}
```

### 大文字/小文字

小文字のみ使用する。alt属性など値が文字列の場合は除く。  

```html
<!-- NG -->
<A HREF="/">Home</A>

<!-- OK -->
<img src="google.png" alt="Google">
```

### 文末のスペース

文末のスペースを削除する。

```html
<!-- NG -->
<p>What?_</p> 

<!-- OK -->
<p>Yes please.</p>
```

## HTMLのスタイルルール

### HTMLのバリデート
可能な限り適切なHTMLを記述すること。  
そうでないとパフォーマンスが低下するような場合でない限りは、ちゃんと書く。  
[「W3C HTML validator」](http://validator.w3.org/nu/)などの検証ツールを使用する。

```html
<!-- NG -->
<title>Test</title>
<article>This is only a test.

<!-- OK -->
<!DOCTYPE html>
<meta charset="utf-8">
<title>Test</title>
<article>This is only a test.</article>
```

### セマンティックに書く

目的に応じてHTMLを記述する。  
見出しならhx要素、段落ならp要素、アンカーならa要素など目的に応じたHTML要素を使う（「HTMLタグ」という言い方は間違い）。  
リンクならa要素で書く。onclickのようなJavaScriptな振る舞いのものを要素の属性に入れない。

```html
<!-- NG -->
<div onclick="goToRecommendations();">All recommendations</div>

<!-- OK -->
<a href="recommendations/">All recommendations</a>
```

### マルチメディアの代替コンテンツ

マルチメディアの要素には、代替コンテンツを提供する。  
画像には、意味のある代替テキストをalt属性として、動画・オーディオコンテンツにはキャプションを記述する。  
装飾的な用途の場合など意味を持たない画像については、代替テキストは記述せずにalt=""とする。

```html
<!-- NG -->
<img src="spreadsheet.png">

<!-- OK -->
<img src="spreadsheet.png" alt="Spreadsheet screenshot.">
```

### 実体参照

不要な実体参照は使用しないこと。  
UTF-8においては、—（&mdash;）・”（&rdquo;）・☺（&#x263a;）のような文字は実体参照を使う必要はない。  
HTMLで特別な意味を持つ文字（ < や & など）は例外。

```html
<!-- NG -->
The currency symbol for the Euro is &ldquo;&eur;&rdquo;.

<!-- OK -->
The currency symbol for the Euro is “€”.
```

### type属性

CSSとJavaScriptのtype属性は省略する。  
HTML5ではデフォルトの言語として解釈されるため。

```html
<!-- NG -->
<link rel="stylesheet" href="//www.google.com/css/maia.css" type="text/css">

<!-- OK -->
<link rel="stylesheet" href="//www.google.com/css/maia.css">
```

```html
<!-- NG -->
<script src="//www.google.com/js/gweb/analytics/autotrack.js" type="text/javascript"></script>

<!-- OK -->
<script src="//www.google.com/js/gweb/analytics/autotrack.js"></script>
```

## HTMLの書式ルール

### 全般的な書式

ブロック要素・リスト要素・テーブル要素は改行してから記述し、それらの子要素にはインデントを入れる。  

```html
<blockquote>
  <p><em>Space</em>, the final frontier.</p>
</blockquote>

<ul>
  <li>Moe</li>
  <li>Larry</li>
  <li>Curly</li>
</ul>

<table>
  <thead>
    <tr>
      <th scope="col">Income</th>
      <th scope="col">Taxes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>$ 5.00</td>
      <td>$ 4.50</td>
    </tr>
  </tbody>
</table>
```

### CSSのバリデート

可能な限り適切なCSSを記述すること。
CSSバリデーターにバグがある場合や独自の構文を必要としない限りは、ちゃんと書く。
HTML同様W3C CSS validatorなどのツールで検証する。

### IDとクラスの命名

IDとクラス名にはちゃんと意味の分かる名前を使うこと。
見た目を反映したものやそれが何を表しているか不可解な名前ではなく、要素の目的や役割を反映した名前を付ける。

```css
/* NG: 意味が分からん */
#yee-1901 {}

/* NG: 見た目を表してる */
.button-green {}
.clear {}

/* OK: 役割を表してる */
#gallery {}
#login {}
.video {}

/* OK: 汎用的な名前 */
.aux {}
.alt {}
```

#### 出来るだけ抽象度の高い名前をつける。
例えば「dog」や「cat」というクラスをつける場合、  
もしかしたら「animal」という命名、あるいは  
「apple」や「orange」とつける場合「fruit」の方がふさわしいかもしれません。

### IDとクラスの命名スタイル

意味の分かる範囲でできるだけ短いIDとクラス名を使う。
短くしすぎて意味がわからなくなるようなのはNG。

```css
/* NG */
#navigation {}
.atr {}

/* OK */
#nav {}
.author {}
```

### タイプセレクタの記述

IDとクラス名にタイプセレクタは記述しない。
パフォーマンスを考慮して不要な子孫セレクタも避ける。

```css
/* NG */
ul#example {}
div.error {}

/* OK */
#example {}
.error {}
```

### ショートハンドプロパティ

可能な限りショートハンドでプロパティを書く。

```css
/* NG */
border-top-style: none;
font-family: palatino, georgia, serif;
font-size: 100%;
line-height: 1.6;
padding-bottom: 2em;
padding-left: 1em;
padding-right: 1em;
padding-top: 0;

/* OK */
border-top: 0;
font: 100%/1.6 palatino, georgia, serif;
padding: 0 1em 2em;
```

### 「0」と単位

値が「0」なら単位を省略する。

```css
margin: 0;
padding: 0;
```

### 小数点の頭の「0」

小数点の頭の「0」は省略する。

```css
font-size: .8em;
```

### フォントサイズの単位

フォントサイズはremで指定。  
テキスト間のmargin、paddingの単位はemまたはremを指定。

```css
margin-bottom; 1em;
padding-bottom; 1em;
font-size: 1.4rem;
```

### URI値の引用符

url()での指定において、""（ダブルコーテーション）や''（シングルコーテーション）などのURI値の引用符を省略すること。

```css
@import url(//www.google.com/css/go.css);
```

### HEX形式のカラーコード

HEX形式のカラーコードで3文字で表記できるものは3文字にする。

```css
/* NG */
color: #eebbcc;

/* OK */
color: #ebc;
```
### CSSハック

ユーザーエージェント別の対応のためにCSSハックを使う前に別の方法を試してみること。
CSSハックは、ユーザーエージェントごとの違いを吸収するためには簡単で魅力的な方法だけど、プロジェクト全体のコードの品質を落とすことにもなるので「最後の手段」として考えること。

## CSS書式ルール

### プロパティの記述順序

### Atom

Atomでは[csscomb](https://atom.io/packages/atom-csscomb)プラグインでソート可能。  
インストール後、プラグインの設定画面からConfigure presetをrecommendに設定。  
具体的な順序は下記を参照。

https://github.com/1000ch/atom-csscomb/blob/v2.0.4/recommend.json

### Sublime

Sublimeでは[csscomb](https://github.com/csscomb/sublime-csscomb)プラグインでソート可能。  
インストール後、Preferences -> Package Settings -> CSScomb -> Settings – User に下記を設定。

https://gist.github.com/leo-trym/1ba6f00cf8b66a147c463af8cbf38018

### ブロック単位のインデント

その階層がわかるようにブロック単位でコードをインデントする。

```css
@media screen, projection {
  html {
    background: #fff;
    color: #444;
  }
}
```

### クラスのネストは最小限にする

ネストが深くなると、レスポンシブでスタイルの上書きが上手くいかず、  
!importantの多様に繋がります。  
やむを得ない場合を除きネストは控えめにしましょう。

```SCSS
//NG
#wrap {
  #wrapInner {
    #page {
      #contents {
        #contentsInner {
          #main {
            section {
              margin-bottom: 50px;
              .item {
                .image {
                  float: left;
                }
                .text {
                  float: right;
                }
              }
            }
          }
        }
      }
    }
  }
}

//OK
section {
  margin-bottom: 50px;
  .item {
    .image {
      float: left;
    }
    .text {
      float: right;
    }
  }
}
```

ネストの深さは何回層までという決まりはありません。  
汎用的に使うクラスなら、浅いほうが良いですが、  
他のスタイルとバッティングしないように注意が必要です。

### プロパティの終端

すべてのプロパティの終端はセミコロンを書くこと。

```css
/* NG */
.test {
  display: block;
  height: 100px
}

/* OK */
.test {
  display: block;
  height: 100px;
}
```

### プロパティ名の終端

すべてのプロパティ名の終端にはコロンの後にスペースを入れること。

```css
/* NG */
h3 {
  font-weight:bold;
}

/* OK */
h3 {
  font-weight: bold;
}
```

### セレクタとプロパティの分離

別々のセレクタとプロパティは改行して書くこと。

```css
/* NG */
a:focus, a:active {
  position: relative; top: 1px;
}

/* OK */
h1,
h2,
h3 {
  font-weight: normal;
  line-height: 1.2;
}
```

### CSSルールの分離

別々のCSSルールは改行して一行間を空けて書く。

```css
html {
  background: #fff;
}

body {
  margin: auto;
  width: 50%;
}
```

## CSSメタルール
セクションのコメント

### セクションごとにコメント（任意）を記述する。

```css
/* =========================================================
 Level 1
========================================================= */
#adw-header {}

/* Level 2
--------------------------------------------------------- */
.adw-gallery {}

/* ----- Lavel 3 ----- */
section {}
```

## ブレイクポイントについて

ブレイクポイントを指定する場合は、サイズごとに分けて書く。  
明らかにその方が効率が良い場合を除き、ネストして書くのはNG。

```css

/* NG */
#header {
  width: 100%;
  padding: 0 2.5%;

  @media screen and (max-width: 768px) {
    position: fixed;
  }
}

#footer {
  width: 100%;
  padding: 0 2.5%;

  @media screen and (max-width: 768px) {
    background: #ccc;
  }
}

/* OK */
#header {
  width: 100%;
  padding: 0 2.5%;
}

#footer {
  width: 100%;
  padding: 0 2.5%;
}

/* =========================================================
 RESPONSIVE
========================================================= */

@media screen and (max-width: 768px) {

  #header {
    position: fixed;
  }

  #footer {
    background: #ccc;
  }

}
```

## jQueryプラグインの読み込みルール

### 一つのファイルにまとめる。

複数のプラグインファイルを読み込むときは、  
plugins.jsやplugins.cssにまとめて読み込む。ライセンス表記は消さない。  
scssを利用しているなら下記のようにインクルードする。

```scss
/* =========================================================
  Remodal
========================================================= */
@import "_remodal.scss";
@import "_remodal-default-theme.scss";

/* =========================================================
  Horizon Swiper
========================================================= */
@import "_horizon-swiper.min.scss";

/* =========================================================
  Flickity
========================================================= */
@import "_flickity.scss";

/* =========================================================
  Drawer
========================================================= */
@import "_jquery.mmenu.all.scss";
```

## jQueryの記述について

一つずつ関数にまとめて書く。  
$(function(){}) 内に直に書くのはNG。

```js
/* NG */
$(function() {

  //slider
  $('.slider').slider({
    'auto': false
  });

  //fadeIn
  $(window).on('load scroll', function(){
    $('.inView').each(function() {

      var ep = $(this).offset().top,
          sc = $(window).scrollTop(),
          wh = $(window).height();

      if (sc > ep - wh + 100) {
        $(this).addClass('inViewOn');
      }

    });
  });

});

/* OK */
/* ===============================================================
home scripts
=============================================================== */

  window.onunload = function(){};

  var Home = function(){};

  Home = {

    slider : function(){

      $('.slider').slider({
        'auto': false
      });

    },
    
    fadeIn : function(){

      $(window).on('load scroll', function(){
        $('.inView').each(function() {

          var ep = $(this).offset().top,
              sc = $(window).scrollTop(),
              wh = $(window).height();

          if (sc > ep - wh + 100) {
            $(this).addClass('inViewOn');
          }

        });
      });

    }

  }

  $(function() {

    Home.slider();
    Home.fadeIn();

  });
  ```

## 最後に

### 「一貫性を持ちましょう。」

コードを編集する前に、あなたは周りのコードを見て、そのスタイルに沿って書きましょう。算術演算子の前後にスペースがあるなら、あなたもそうすべきです。コメントの周りが#で囲まれているなら、そうすべきです。

スタイルガイドラインを持つことのポイントは、コーディングの共通の語彙を持つことです。ここでは、グローバルなスタイルルールを提示していますが、ローカルなルールも重要です。もしあなたが追加したコードのスタイルが、周りの既存のコードと大幅に異なっていると、他人がそのコードを触るとき、リズムが崩れてしまいます。このようなことは避けましょう。