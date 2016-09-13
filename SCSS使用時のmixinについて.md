* [textHidden](#textHidden) テキストをエリア外に飛ばして非表示にする
* [flex](#flex) 要素をflexにする
* [bgHeight](#bgHeight) 高さをリキッドにする
* [gradient](#gradient) グラデーションを出力

<a id="textHidden"></a>
## textHidden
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
## flex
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
## bgHeight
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
## gradient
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