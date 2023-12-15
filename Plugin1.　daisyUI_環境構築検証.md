### Tailwind CSSプラグインとしてdaisyUI環境構築検証
　**◾️ daisyUIインストール及び設定方法手順**

① SvelteKitプロジェクト配下にて
   * `npm i -D daisyui@latest`
      * daisyUIをインストールするコマンドを実行する。

② 「tailwind.config.js」設定ファイルにて
   *  `module.exports = {
  //...
  plugins: [require("daisyui")],
};`
      * プラグインとしてdaisyuiを追記する。

③ `npm run dev -- --open`コマンドを実行、プロジェクトを起動しフレームワーク反映を確認する。
   * daisyUIインストール及び設定方法は、公式ドキュメントを参考にする。
      * [Install daisyUI as a Tailwind CSS plugin](https://daisyui.com/docs/install/)

```
CSAMC-FVFDM030P3YW:create-svelte mac-mr9v2j001$ npm i -D daisyui@latest

added 4 packages, and audited 166 packages in 2s

26 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities

CSAMC-FVFDM030P3YW:create-svelte mac-mr9v2j001$ npm run dev -- --open

> create-svelte@0.0.1 dev
> vite dev --open



  VITE v4.5.1  ready in 7464 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h to show help

🌼   daisyUI 4.4.19
├─ ✔︎ 2 themes added            https://daisyui.com/docs/themes
╰─ ★ Star daisyUI on GitHub     https://github.com/saadeghi/daisyui

🌼   daisyUI 4.4.19
├─ ✔︎ 2 themes added            https://daisyui.com/docs/themes
╰─ ★ Star daisyUI on GitHub     https://github.com/saadeghi/daisyui

🌼   daisyUI 4.4.19
├─ ✔︎ 2 themes added            https://daisyui.com/docs/themes
╰─ ★ Star daisyUI on GitHub     https://github.com/saadeghi/daisyui
```

### daisyUIサンプルコード作成及び動作確認
* .svelteファイルにてdaisyUIコンポーネントを使用したサンプルコード作成。
* ブラウザ上にてTailwindCSS、daisyUIコンポーネントでスタイリングしたページの動作確認済み。

　**◾️使用した daisyUIコンポーネント**
      
* Components
   * Layout 
      * [Hero #hero-with-form](https://daisyui.com/components/hero/#hero-with-form)
   * Data display 
      * [Table #table-md](https://daisyui.com/components/table/#table-xs)
      * [Card #card](https://daisyui.com/components/card/#card)
      * [badge #outline-badge](https://daisyui.com/components/badge/#outline-badge)  
   * Data input
      * [Select #select-with-border](https://daisyui.com/components/select/#select-with-border)
   * Actions
      * [Modal #dialog-modal](https://daisyui.com/components/modal/#dialog-modal)
      * [Button #button](https://daisyui.com/components/button/#button) 
  