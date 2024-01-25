### Tailwind CSSプラグインとしてFlowbiteSvelte環境構築検証
　**◾️ FlowbiteSvelteインストール及び設定方法手順**

① SvelteKitプロジェクト配下にて
   * `npm i -D flowbite-svelte flowbite`
      * FlowbiteSvelteをインストールするコマンドを実行する。

② 「tailwind.config.js」設定ファイルにて
   *  `module.exports = {
content: ['./src/**/*.{html,js,svelte,ts}','./node_modules/flowbite-svelte/**/*.{html,js,svelte,ts}'],
  //...
  plugins: [require('daisyui', 'flowbite/plugin')],
};`
      * contentプロパティにflowbite-svelteモジュールを追記する。
      * プラグインとしてflowbiteを追記する。 

③ `npm run dev -- --open`コマンドを実行、プロジェクトを起動フレームワーク反映を確認する。
   * FlowbiteSvelteインストール及び設定方法は、公式ドキュメントを参考にする。
      * [Install　Flowbite　Svelte](https://flowbite-svelte.com/docs/pages/introduction#Install_Flowbite_Svelte)

```
mac-mr9v2j001@CSAMC-FVFDM030P3YW Svelte-SampleApp % npm install

up to date, audited 352 packages in 982ms

84 packages are looking for funding
  run `npm fund` for details

2 high severity vulnerabilities

To address all issues, run:
  npm audit fix

Run `npm audit` for details.
mac-mr9v2j001@CSAMC-FVFDM030P3YW Svelte-SampleApp % npm i -D flowbite-svelte flowbite

up to date, audited 352 packages in 1s

84 packages are looking for funding
  run `npm fund` for details

2 high severity vulnerabilities

To address all issues, run:
  npm audit fix

Run `npm audit` for details.
mac-mr9v2j001@CSAMC-FVFDM030P3YW Svelte-SampleApp % npm run dev -- --open

> svelte-sampleapp@0.0.1 dev
> vite dev --open

Re-optimizing dependencies because lockfile has changed

  VITE v5.0.10  ready in 7662 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help

🌼   daisyUI 4.5.0
├─ ✔︎ 2 themes added            https://daisyui.com/docs/themes
╰─ ★ Star daisyUI on GitHub     https://github.com/saadeghi/daisyui


🌼   daisyUI 4.5.0
├─ ✔︎ 2 themes added            https://daisyui.com/docs/themes
╰─ ❤︎ Support daisyUI project:  https://opencollective.com/daisyui


🌼   daisyUI 4.5.0
├─ ✔︎ 2 themes added            https://daisyui.com/docs/themes
╰─ ❤︎ Support daisyUI project:  https://opencollective.com/daisyui

3:52:01 PM [vite] ✨ new dependencies optimized: @neoconfetti/svelte
3:52:01 PM [vite] ✨ optimized dependencies changed. reloading

```