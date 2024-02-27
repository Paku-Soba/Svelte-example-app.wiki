### daisyUI themes
* daisyUIのthemesを使って画面のLight/Dark_Modeの技術検証を行う。
* [config](https://daisyui.com/docs/config/)
* [themes](https://daisyui.com/docs/themes/)
   * [theme-generator](https://daisyui.com/theme-generator/)
   * Components 
      * [theme-controller](https://daisyui.com/components/theme-controller/)
         * [Using a toggle](https://daisyui.com/components/theme-controller/#theme-controller-using-a-toggle)
         * [Svelte DaisyUi Light & Dark Theme Switcher](https://www.google.com/search?q=daisyui+theme+changer&rlz=1C5GCEM_en&oq=&gs_lcrp=EgZjaHJvbWUqCQgAECMYJxjqAjIJCAAQIxgnGOoCMgkIARAjGCcY6gIyCQgCECMYJxjqAjIJCAMQIxgnGOoCMgkIBBAjGCcY6gIyCQgFECMYJxjqAjIJCAYQIxgnGOoCMgkIBxAjGCcY6gLSAQkzMjY2ajBqMTWoAgiwAgE&sourceid=chrome&ie=UTF-8#fpstate=ive&vld=cid:7aeec68c,vid:EuLS-k1ZSqA,st:0)
            *  Adding The theme Controller Switch Button 
* How to use daisyUI themes?
   * To use a theme, add its name in tailwind.config.js and activate it by adding data-theme attribute to HTML tag:
   * tailwind.config.jsファイルにthemesを追加
   * HTMLタグにdata-themを記載
* Theme Controller コンポーネント
   * ThemeControllerでモード変換は可能
   * 色は反映されない為、反映仕組み調査
      * 色の指定方法も合わせて調査（文字、線など画面要素の変更含む。）

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/2a4c13fb-db1c-4224-8795-c58def02076b

◾️ Themes設定修正内容
* tailwind.config.jsファイルにてdaisyUI themes設定方法修正
* 変更前
   * Tailwind configのthemeプロパティにthemesを記載 
```
export default {
  content: ['./src/**/*.{html,js,svelte,ts}'],
  theme: {
    extend: {},
    themes: ["cupcake", "dark", "cmyk"],← ここでthemesを記載した
  },
```
* 変更後
   * daisyUIのthemesを反映させる為には、daisyUI configとして記載する必要がある
```
export default {
  content: ['./src/**/*.{html,js,svelte,ts}'],
  theme: {
    extend: {},
  },
  plugins: [require("daisyui")],

  // daisyUI config (optional - here are the default values)　← daisyUI configとしての設定記載
  daisyui: {
    themes: true, // false: only light + dark | true: all themes | array: specific themes like this ["light", "dark", "cupcake"]
    darkTheme: "dark", // name of one of the included themes for dark mode
    base: true, // applies background color and foreground color for root element by default
    styled: true, // include daisyUI colors and design decisions for all components
    utils: true, // adds responsive and modifier utility classes
    prefix: "", // prefix for daisyUI classnames (components, modifiers and responsive class names. Not colors)
    logs: true, // Shows info about daisyUI version and used config in the console when building your CSS
    themeRoot: ":root", // The element that receives theme color CSS variables
  },　
}
```


https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/762901b2-3984-4d06-a526-634ea00530a5

* +page.svelteファイルにてモード変換のスイッチボタンを実装した場合
   * そのページのみモード変換となる。
```
<input type="checkbox" value="aqua" class="toggle theme-controller"/>
```
* ページ全体にモード変換を反映させる場合
   * app.htmlファイルにてモード変換のスイッチボタンを実装する必要がある。

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/188866e7-80ef-4433-a2c0-a89e1a110f66



### 【課題】How to add a new color to daisyUI themes？
* Light/Dark_Mode変換に色指定の可能性あり。
   * 指定の色設定にコストがかかる場合、他のライブラリ検証もしくはdaisyUI themes中での使用を検討する。 
      * daisyUI themesを使用する場合、themesによって色だけではなくUIも異なる。(ボタンや入力フォームなど)

https://daisyui.com/blog/how-to-add-new-colors-to-daisyui/

[Extending themes](https://daisyui.com/blog/how-to-update-daisyui-4/#4-extending-themes)

* [TailwindCSSでダークモード](https://azukiazusa.dev/blog/tailwindcss-dark-mode/)
   * https://tailwindcss.com/docs/dark-mode
* [Svelte Dark Mode - Flowbite](https://flowbite-svelte.com/docs/components/darkmode)⭐️
   * Flowbiteライブラリ試してみる。
   * [Install Flowbite Svelte](https://flowbite-svelte.com/docs/pages/introduction#Install_Flowbite_Svelte)
* [Preline UI Dark Mode](https://preline.co/docs/dark-mode.html#dark-mode-switcher) 
   * [Preline UI Installation](https://preline.co/docs/index.html) 
* [Tailwind CSS ベースのUIフレームワークまとめ](https://zenn.dev/kkeisuke/scraps/c3d668e6388676)
* [Tailwind CSS のテンプレートサイト【まとめ】](https://qiita.com/Masahiro111/items/f7d6ad8280ae92717f0f)
* [【厳選】おすすめのTailwind CSSの便利ツール・プラグイン14選](https://blog.cohu.dev/tailwind-css-tools)
   * headlessui ：Svelteでの使用例ソースコードなし。
   * Konsta UI ：WEBよりアプリUIデザインコンポーネント。iOS & Material Design themes
* 目的を見失わないこと。
   * Don't get distracted by emotions and lose sight of purpose.
The emotion is just emotion, not a fact.
 

◾️ 今後の進め方
1. daisyUI themes「Extending themes」で何がどこまでできたか試した内容をまとめる。
<br>※ 時間かかりそうな為、2と並行して進める。
1. 順次、他のライブラリを試していく。
<br>※ ライブラリの検証は、ライブラリごとにブランチを作成して行う。
1. 現段階では、デザインがまだ上がってない為、使用できそうな技術検証を続けてみる。
1. デザインができたらどの技術を使用するか判断する。

MEMO
* デザイン上がったタイミングで検討すること
    * Switch Buttonのデザインは、ライブラリごとに異なる。
    * toggle, swap, icons
* 2/13時点_モード変換検証状況
    * daisyUI themes反映なし(色反映なし、白黒）→ daisyUI機能なのか、TailwindCSSなのか確認必要。
       * daisyUI themes設定ではなく、Tailwind configのthemeプロパティにthemesを記載した為
       * TailwindCSSのデフォルトモード変換の可能性が高い。
    * daisyUI themes反映あり
    * daisyUI themesカスタマイズ検証中
    * Preline UIライブラリ設定見直し中
    * flowbite-svelteライブラリは検討から外す
* 2/19時点_2/26（月）からの動き確認。
    * お休み明けにデザインレビュー説明会実施。
        * どのようなイベントが発生するか確認。
        * デザインに関する質問はまとめて、テキストで阿久津さんへ確認で問題なし。
            * 阿久津さんへ確認後、ライブラリ調査・選定
            * ライブラリ選定・技術検証時のやり取りは阿久津さんと実施
    * UI実装進捗状況に合わせて期日は調整していく認識。

　→ 現段階でのモード変換技術検証も阿久津さんに合わせて確認してから進めた方が無駄なコストがかからず効率的な為、
デザインレビュー実施後、質問まとめて確認する時、技術検証どうするか考える。
* 2/26(月)時点_モード変換について、阿久津さんへ確認
   * [ライト/ダークモード切り替えは、優先度低い。](https://credit-saison.slack.com/archives/C058TPMRMJS/p1708932787725269?thread_ts=1705541826.270319&cid=C058TPMRMJS) 
   * ニーズがある場合、対応が発生する可能性あり。
      * よって、現段階では検証及び実装はしない。
 