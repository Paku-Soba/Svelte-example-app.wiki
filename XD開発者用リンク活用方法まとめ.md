## 目次
* [1. 画像](https://github.com/Paku-Soba/Svelte-example-app/wiki/XD%E9%96%8B%E7%99%BA%E8%80%85%E7%94%A8%E3%83%AA%E3%83%B3%E3%82%AF%E6%B4%BB%E7%94%A8%E6%96%B9%E6%B3%95%E3%81%BE%E3%81%A8%E3%82%81#1-%E7%94%BB%E5%83%8F)
* [2. pxサイズ](https://github.com/Paku-Soba/Svelte-example-app/wiki/XD%E9%96%8B%E7%99%BA%E8%80%85%E7%94%A8%E3%83%AA%E3%83%B3%E3%82%AF%E6%B4%BB%E7%94%A8%E6%96%B9%E6%B3%95%E3%81%BE%E3%81%A8%E3%82%81#2-px%E3%82%B5%E3%82%A4%E3%82%BA)
* [3. カラー](https://github.com/Paku-Soba/Svelte-example-app/wiki/XD%E9%96%8B%E7%99%BA%E8%80%85%E7%94%A8%E3%83%AA%E3%83%B3%E3%82%AF%E6%B4%BB%E7%94%A8%E6%96%B9%E6%B3%95%E3%81%BE%E3%81%A8%E3%82%81#3-%E3%82%AB%E3%83%A9%E3%83%BC)
* [4. 文字](https://github.com/Paku-Soba/Svelte-example-app/wiki/XD%E9%96%8B%E7%99%BA%E8%80%85%E7%94%A8%E3%83%AA%E3%83%B3%E3%82%AF%E6%B4%BB%E7%94%A8%E6%96%B9%E6%B3%95%E3%81%BE%E3%81%A8%E3%82%81#4-%E6%96%87%E5%AD%97)
## XD開発者用リンク活用方法
   * XD開発者用リンク活用方法まとめる。
      * [デザインスペックの表示および確認方法](https://helpx.adobe.com/jp/xd/help/inspect-design-specs.html)
      * コードスニペット
         * CSS コード
            * CSS コードを生成するには、XD アプリで共有／開発を選択し、「Web 用に書き出し」を選択してデザインスペックを公開する。
            * CSS スニペットセクションからデザインの CSS コードを表示してコピーできる。
            * コードスニペットをコピー＆ペーストするには、スニペットをクリックしたままドラッグし、コードエディターに切り替えて貼り付ける。
         * HTML コード
            * Lottie ファイルとビデオファイルの HTML コードを生成するには、XD アプリで共有／開発を選択し、「Web 用に書き出し」を選択してデザインスペックを公開する。
            * HTML コードは、プロパティインスペクターの HTML セクションからコピーできる。
            * コードスニペットをコピー＆ペーストするには、スニペットをクリックしたままドラッグし、コードエディターに切り替えて貼り付ける。

→ XD開発者用リンクからCSSコードをコピーして使えることもできるが、今回使用するライブラリは、Tailwind CSSの為、Tailwind CSS使用を優先する。


## 1. 画像

### ◾️XD開発者リンクより SVGダウンロードについて
* 3/7(木) 時点_アイコンのSVGダウンロードうまくいかない為、後回し。
   * まとめて対応する。  
      * ダウンロードできなかった原因について(※ 3/8(金) 時点_ 実装対応時、原因判明)
         * アイコンが画像としてデザインされている要素と画像ではない要素が混在していた為
         * デザインスペックタブに切り替えを行い、アイコンを選択しても「アセット」が表示されない要素も存在する。

→ 画像としてSVGダウンロードできないアイコンは、アイコンライブラリを使用する。
 
### ◾️画像の SVGダウンロード方法
1. 右レールの </> アイコンをクリックしてデザインスペックのタブに切り替える。
1. デザインスペックタブに切り替えて「アセット」を選択する。
1. ダウンロードする画像を選択し、「ダウンロード」ボタンをクリックする。
1. アイコン画像がSVGファイルでダウンロードされる。

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/4b0370e1-b106-494a-a366-c74854779332


## 2. pxサイズ
### ◾️pxサイズ 確認及び スタイリング指定方法
1. 右レールの </> アイコンをクリックしてデザインスペックのタブに切り替える。
1. デザインスペックタブに切り替えた状態で、pxサイズを確認するデザイン要素をクリックする。<br>※ 例） エラーダイアログ pxサイズ確認。
1. 右上の四角形 width、heightのpxサイズを確認する。
1. <style>タグにて、max-width、max-height プロパティを使用してpxサイズのCSSコードを書く。

```
<style>
.modal-box {
	max-width: 692px;
	max-height: 100px;
	}
</style>
```
https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/b9646290-e2c0-44e8-bee2-ffcafbf089d0

## 3. カラー
### ◾️GradationColor 確認方法
1. 右レールの </> アイコンをクリックしてデザインスペックのタブに切り替える。
1. デザインスペックタブに切り替えた状態で「アピアランス」を選択する。
1. 線型グラデーションカラーを選択するとカラーがコピーできる。
1. コピーしたカラーをtailwind.congif ファイルにてcolorsプロパティを使用し設定する。

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/075c99f4-2bb7-49fb-a29e-80fa9f1adb1a


### ◾️Tailwind CSSでの GradationColor 及び 文字間隔指定方法
1. [TailwindCSSの**gradientユーティリティ**](https://tailwindcss.com/docs/gradient-color-stops)を使用しグラデーションを実装する。
1. <header> タグにて、`bg-gradient-to-{グラデーション方向}`を指定、クラデーションとして表現する色を`from-{color}`、`to-{color}`ユーティリティで指定する。
1. 文字の間隔は、[TailwindCSSの**tracking-{size}ユーティリティ**](https://tailwindcss.com/docs/letter-spacing)を使用し実装する。
1. 今回の場合、headerのサイト名表記を`tracking-widest`クラスを使用し文字の間隔を実装。

```
...
<header class="bg-gradient-to-b from-headerColor02 to-headerColor01">
	<span class="px-5 py-2 text-white font-thin text-4xl tracking-widest">SCRIBE ASSIST</span>
</header>
...
```
* layout Header及びご利用にあたって画面実装
<img width="1465" alt="headerGradation" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/7cf8ee7b-46dd-493a-ae82-7d2f052361f2">

## 4. 文字
### ◾️文字のコピー方法
1. 右レールの </> アイコンをクリックしてデザインスペックのタブに切り替える。
1. デザインスペックタブに切り替えて「コンテンツ」を選択する。
1. コンテンツを選択すると文字のコピーができる。

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/360b28cd-5014-465c-b0e6-4c5ecca340c9


