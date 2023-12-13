### Svelte KitプロジェクトでのTailwind CSS環境構築検証
```
CSAMC-FVFDM030P3YW:create-svelte mac-mr9v2j001$ npm install -D tailwindcss postcss autoprefixer

added 9 packages, and audited 162 packages in 2s

25 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
CSAMC-FVFDM030P3YW:create-svelte mac-mr9v2j001$ npx tailwindcss init -p

tailwind.config.js already exists.
Created PostCSS config file: postcss.config.js
CSAMC-FVFDM030P3YW:create-svelte mac-mr9v2j001$ git init && git add -A && git commit -m "Initial commit"
/Users/mac-mr9v2j001/Documents/GitHub/Svelte-example-app/create-svelte/.git/ 안의 기존 깃 저장소를 다시 초기화했습니다
[master 66cc111] Initial commit
 5 files changed, 176 insertions(+), 1 deletion(-)
 create mode 100644 postcss.config.js
CSAMC-FVFDM030P3YW:create-svelte mac-mr9v2j001$ npm install

up to date, audited 162 packages in 597ms

25 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
CSAMC-FVFDM030P3YW:create-svelte mac-mr9v2j001$ npm run dev -- --open

> create-svelte@0.0.1 dev
> vite dev --open


Forced re-optimization of dependencies

  VITE v4.5.1  ready in 7696 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h to show help

```

### Tailwind CSSサンプルコード作成及びフレームワーム反映動作確認

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/c0fe0212-484c-4fa9-bb33-f9c58f0153fe



### 環境構築がうまく行かなかった時の解決方法まとめ
* Tailwind CLI toolを使用したインストール方法の検証実施
   * The simplest and fastest way to get up and running with Tailwind CSS from scratch is with the Tailwind CLI tool. The CLI is also available as a [standalone executable](https://tailwindcss.com/blog/standalone-cli) if you want to use it without installing Node.js.
   * 12/8(金)時点_ビルドプロセスがうまくいかず、反映されなかった 
   * インストール方法の見直し
      * Installing Tailwind CSS as a PostCSS plugin is the most seamless way to integrate it with build tools like webpack, Rollup, Vite, and Parcel. 
```
CSAMC-FVFDM030P3YW:create-svelte mac-mr9v2j001$ npx tailwindcss -i ./src/app.css -o ./dist/app.css --watch

Rebuilding...

Done in 437ms.
^C
CSAMC-FVFDM030P3YW:create-svelte mac-mr9v2j001$ npx tailwindcss -i ./src/app.css

Rebuilding...
/*
! tailwindcss v3.3.6 | MIT License | https://tailwindcss.com
*/

```

### MEMO

◾️ 12/11 (月)時点_検証内容
* .svelteファイルにて、import文を使用及びtailwind取り込み検証。
* 反映されない為、引き続き原因調査及び検証を行う。

◾️ 12/12 (火)時点_検証及び設定修正内容
* 今何をしようとしているのか、目的を振り返る。
   * 「Svelte Kitプロジェクトにて、Tailwind CSSフレームワークを反映できるようにする」のが目的であり、そのための手段と方法を考える。
      * andalusia/gibraltarプロジェクト構成での設定ファイルなどを見直し。
      * package.jsonにて、Tailwind CLIを使用した設定などは見当たらず。
      * Tailwind CLIを使用したインストール方法ではなく、[PostCSSを使用したインストール方法](https://tailwindcss.com/docs/installation/using-postcss
)でTailwind CSSフレームワークを設定していることを判明。
         * [What is PostCSS？](https://postcss.org/docs/postcss-architecture)
         * [SvelteKitプロジェクトでのTailwind CSS設定方法](https://tailwindcss.com/docs/guides/sveltekit)のドキュメントあり。
* **設定修正内容**
   * Tailwind CSSのインストール方法見直し。 
      * ① PostCSSを使用したTailwind CSSインストール方法　`npm install -D tailwindcss postcss autoprefixer`にて設定。
      * ② svelte.config.js ファイルにて、vitePreprocess をインポートして、<style> ブロックを PostCSS として処理できるように設定。
         * 　Tailwind CSSフレームワーク反映確認済み。




