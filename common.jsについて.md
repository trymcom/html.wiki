よく利用する機能をあらかじめ実装しています。  
下記を参考に必要があれば利用して下さい。

* [fadeAlpha](#fadealpha) オンマウスで要素がフェードします。
* [accordion](#accordion) アコーディオン
* [tab](#tab) タブ
* [smoothScroll](#smoothscroll) スムーススクロール
* [pagetop](#pagetop) 指定位置でstaticクラスを付与
* [currentNav](#currentnav) ナビのカレント処理
* [rollover](#rollover) 画像のロールオーバー
* [popup](#popup) ポップアップウィンドウ
* [resizeFnc](#resizefnc) レスポンシブ時、画像を変更
* [altText](#alttext) レスポンシブ時、画像をテキスト化
* [share](#share) シェアボタン
* [uaFnc](#uafnc) ユーザーエージェントで分岐

## fadeAlpha
オンマウスで要素がフェードします。
```html
<a class="fadeAlpha" href="#"><img src="#" alt=""></a>
```

## accordion
アコーディオン
```html
<dl class="accordion">
 <dt>TOGGLE</dt>
 <dd>CONTENT</dd>
</dl>
```

## tab
タブ、tabNavにactiveクラスが付きます。
```html
<ul class="tabNav">
  <li><a href="#tab01">タブ1</a></li>
  <li><a href="#tab02">タブ2</a></li>
  <li><a href="#tab03">タブ3</a></li>
</ul>

<div id="tab01" class="tabBody">
  タブ1
</div>
<div id="tab02" class="tabBody">
  タブ2
</div>
<div id="tab03" class="tabBody">
  タブ3
</div>
```

## smoothScroll
スムーススクロール  
common.js を読み込むだけで動きます。

## pagetop
指定位置で「ページトップへ戻る」ボタン等にstaticクラスを付与します。

## currentNav
ナビのカレント処理。  
aaa_off.jpg、aaa_on.jpgでカレント画像置換も出来ます。

ディレクトリ単位
```html
<nav>
  <ul class="nav dr">
    <li><a href="/"></a></li>
    <li><a href="/about/"></a></li>
    <li><a href="/service/"></a></li>
  </ul>
</nav>
```

ページ単位
```html
<nav>
  <ul class="nav pg">
    <li><a href="/index.html"></a></li>
    <li><a href="/about/about.html"></a></li>
    <li><a href="/service/service.html"></a></li>
  </ul>
</nav>
```

## rollover
画像のロールオーバー  
aaa_off.jpg、aaa_on.jpgを用意すれば動作します。

## popup
ポップアップウィンドウ
```html
<a class="popup" href="#">ポップアップ</a>
```

## resizeFnc
ウィンドウリサイズ時に動作。主にレスポンシブで利用。
pc_aaa.jpgとsp_aaa.jpgをウィンドウが指定サイズになった時に自動的に置換など。

## altText
レスポンシブ時、画像をテキストに差し替えます。
```html
<img class="altText" src="#" alt="テキスト">
```

## share
各SNSへのシェアボタンを簡単に設置。
```html
<ul class="share">  
  <li class="facebookShare"><a href="">Facebook</a></li>
  <li class="googleShare"><a href="">Google +</a></li>
  <li class="pinterestShare"><a href="">Pinterest</a></li>
  <li class="twitterShare"><a href="">Twiiter</a></li>
  <li class="tumblrShare"><a href="">Tumblr</a></li>
  <li class="lineShare"><a href="">LINE</a></li>
</ul>
```

## uaFnc
ユーザーエージェントで分岐
```js
if( _ua.Mobile || _ua.Tablet ){
  //スマホ OR タブレットの場合
}
```