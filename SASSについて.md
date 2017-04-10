## 利用時の設定

サイトによってscssファイルが残っていても、cssで更新されていたり、紛らわしいケースが結構あるので、今後のルールを統一します。

1.今後、新しいサイトについては原則、scssで更新。

2.書き出し形式は「compressed」にする  
KOARAの場合、環境設定で変更してください。  
※ただし、既存のものは環境設定が優先されないため、個別に設定するか、一旦削除する必要あり。


compressedで出力されていた場合、scssで更新されているとわかると思うので、どちらを更新したら良いか判断しやすくなると思います。

## mixinについて
* [mq](#mq) メディアクエリ
* [textHidden](#texthidden) テキストをエリア外に飛ばして非表示にする
* [flex](#flex) 要素をflexにする
* [bgHeight](#bgHeight) 高さをリキッドにする
* [gradient](#gradient) グラデーションを出力
* [serif](#serif) MS明朝のアンチエイリアス対策

<a id="mq"></a>
### mq

メディアクエリ用ミックスイン。  
下記のように利用できます。

### Sass
```scss
/* 指定できる引数（必要に応じて _vars.scss にて増やせます）
 * sm = 340
 * md = 768
 * lg = 1024
 * xl = 1200
 */

/* サイズ未指定の場合 min-width 769px */
@include mq('min') {
 div {
   background: blue;
 }
}

/* min-width 321px */
@include mq('min', 'sm') { 
 div {
   display: block;
 }
}

/* サイズ未指定の場合 max-width 768px */
@include mq('max') {
 div {
   background: red;
 }
}

/* max-width 1024px */
@include mq('max', 'lg') { // 引数でサイズ指定可能
 div {
   background: red;
 }
}

/* サイズ未指定の場合 min-width 769px max-width 1024 */
@include mq('min-max') {
 div {
   opacity: .5;
 }
}

/* min-width 341px max-width 768px */
@include mq('min-max', 'sm', 'md') { // 引数でサイズ指定可能
 div {
   display: block;
 }
}
```

### CSS
```css
/* サイズ未指定の場合 min-width 769px */
@media screen and (min-width: 48.0625em) {
  div {
    background: blue;
  }
}
/* min-width 321px */
@media screen and (min-width: 21.3125em) {
  div {
    display: block;
  }
}
/* サイズ未指定の場合 max-width 768px */
@media screen and (max-width: 48em) {
  div {
    background: red;
  }
}
/* max-width 1024px */
@media screen and (max-width: 64em) {
  div {
    background: red;
  }
}
/* サイズ未指定の場合 min-width 769px max-width 1024 */
@media screen and (min-width: 48.0625em) and (max-width: 64em) {
  div {
    opacity: .5;
  }
}
/* min-width 341px max-width 768px */
@media screen and (min-width: 21.3125em) and (max-width: 48em) {
  div {
    display: block;
  }
}
```

<a id="textHidden"></a>
### textHidden
テキストをエリア外に飛ばして非表示にする

SCSS

```scss
div {
  @include textHidden;
}
```

CSS

```css
div {
  overflow: hidden;  
  text-indent: 100%;  
  white-space: nowrap;
}
```

<a id="flex"></a>
### flex
要素をflexにする

SCSS

```scss
div {
  @include flex;
}
```

CSS

```css
div {
  display: -ms-flexbox;
  display: -webkit-flex;  
  display: flex;  
  -ms-flex-wrap: wrap;  
  -webkit-flex-wrap: wrap;  
  flex-wrap: wrap;
}
```

<a id="bgHeight"></a>
### bgHeight
高さをリキッドにする

SCSS

```scss
//(幅, 高)
div {
  @include bgHeight(100, 500);
}
```

CSS

```css
div {
  padding-top: 500%;
}
```

<a id="gradient"></a>
### gradient
グラデーションを出力

SCSS

```scss
div {
  @include gradient(#ff00ff, #ff00cc, vertical);
}
```

CSS

```css
div {
  background: #ff00ff;  
  background: -moz-linear-gradient(top, #ff00ff 0%, #ff00cc 100%);  
  background: -webkit-gradient(linear, left top, left bottom, color-stop(0%, #ff00ff), color-stop(100%, #ff00cc));  
  background: -webkit-linear-gradient(top, #ff00ff 0%, #ff00cc 100%);  
  background: -o-linear-gradient(top, #ff00ff 0%, #ff00cc 100%);  
  background: -ms-linear-gradient(top, #ff00ff 0%, #ff00cc 100%);  
  background: linear-gradient(to bottom, #ff00ff 0%, #ff00cc 100%);  
  -ms-filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='#ff00ff', endColorstr='#ff00cc', GradientType=0);
}
```

※verticalで縦、horizontalで横、circleで円形になります。

<a id="serig"></a>
### serif
MS明朝のアンチエイリアス対策

SCSS
```scss
div {
  @include serif;
}
```

CSS
```css
div {
  font-family: "游明朝", YuMincho, "ヒラギノ明朝 ProN W3", "Hiragino Mincho ProN", "HG明朝E", "ＭＳ Ｐ明朝", "ＭＳ 明朝", serif;
  -ms-transform: rotate(0.028deg);
}
```