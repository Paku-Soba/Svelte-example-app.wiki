### Svelte KitプロジェクトでのTailwind CSS環境構築検証


　**◾️ Tailwind CSSインストール及び設定方法手順**

① SvelteKitプロジェクト　配下にて
   * `npm install -D tailwindcss postcss autoprefixer`
   * `npx tailwindcss init -p` 
      * PostCSSを使用したTailwind CSSインストールコマンドを実行する。

② 「svelte.config.js」　設定ファイルにて
   * `import { vitePreprocess } from '@sveltejs/kit/vite';`
      * 　vitePreprocessをインポートする。
      * <style> ブロックを PostCSS として処理できるように設定する。

③ 「tailwind.config.js」　設定ファイルにて
   *  `content: ['./src/**/*.{html,js,svelte,ts}'],`
      * 本プロジェクトで使用するすべてのテンプレートファイルへのパスを追記する。

④ 「./src/app.css」ファイルを作成する。
* `@tailwind base;　@tailwind components;　@tailwind utilities;`
   * Tailwindの各レイヤーに@tailwindディレクティブを追記する。

⑤ 「./src/routes/+layout.svelte」ファイルを作成する。
* `import '../app.css';`
   * 新しく作成したapp.cssファイルをインポートする。

⑥ `npm run dev -- --open`コマンドを実行、プロジェクトを起動しフレームワーク反映を確認する。
   * PostCSSを使用したインストール及び設定方法は、公式ドキュメントを参考にする。
      * [Setting up Tailwind CSS in a SvelteKit project.](https://tailwindcss.com/docs/guides/sveltekit)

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
* .svelteファイルにてTailwind CSSクラスを使用したソースコードを作成。
* ブラウザ上にてTailwind CSSでスタイリングしたページの動作を確認済み。

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/c0fe0212-484c-4fa9-bb33-f9c58f0153fe

<details>
<summary>Tailwind CSSサンプルコード</summary>

* src/routes/tailwindcss/+layout.svelte
```
<div>
    <div class="my-5 py-5 px-5">
        <slot/>
    </div>
</div>
```
* src/routes/tailwindcss/+page.svelte
```
<script>
    let title = 'Get started with Tailwind CSS';
    let subTitle = {
        No01:'Tailwind CSS works by scanning all of your HTML files, JavaScript components, and any other templates for class names, generating the corresponding styles and then writing them to a static CSS file.\n' +
            '                It\'s fast, flexible, and reliable — with zero-runtime.',
        No02:'Installing Tailwind CSS as a PostCSS plugin is the most seamless way to integrate it with build tools like webpack, Rollup, Vite, and Parcel.',
    };
    let setUpValue = {
        No01:'① Install Tailwind CSS',
            Explanation01:'Install tailwindcss and its peer dependencies via npm, and create your tailwind.config.js file.',
        No02:'② Add Tailwind to your PostCSS configuration',
            Explanation02:'Add tailwindcss and autoprefixer to your postcss.config.js file, or wherever PostCSS is configured in your project.',
        No03:'③ Configure your template paths',
            Explanation03:'Add the paths to all of your template files in your tailwind.config.js file.',
        No04:'④ Add the Tailwind directives to your CSS',
            Explanation04:'Add the @tailwind directives for each of Tailwind’s layers to your main CSS file.',
        No05:'⑤ Configure your template paths',
            Explanation05:'Run your build process with npm run dev or whatever command is configured in your package.json file.',
        No06:'⑥ Configure your template paths',
            Explanation06:'Make sure your compiled CSS is included in the ＜head＞(your framework might handle this for you), then start using Tailwind’s utility classes to style your content.',
    };

</script>

<!-- TailwindCSSを使用したサンプルコード作成 -->
<div class="h-full px-5">
    <div class="h-full w-full p-4 box-border rounded-md shadow-lg shadow-red-500/50 bg-stone-50">
        <div class="mx-16 my-10">
            <h1 class="px-5 font-bold text-5xl text-red-500">{title}
            </h1>
        </div>
        <div class="mx-20">
            <h2 class="font-mono font-medium text-1xl text-stone-600">{subTitle.No01}
            </h2>
        </div>
        <div class="mx-20 my-5">
            <p class="font-mono font-medium text-1xl text-stone-600">{subTitle.No02}
            </p>
        </div>
        <div class="mx-12">
            <div class="border-b rounded-full border-red-300"></div>
        </div>
        <div class="mx-20 my-5">
            <p class="py-2 font-semibold text-2xl text-red-400">{setUpValue.No01}
            </p>
            <p class="font-mono font-medium text-1xl text-stone-500">{setUpValue.Explanation01}
            </p>
        </div>
        <div class="mx-20 my-5">
            <p class="py-2 font-semibold text-2xl text-red-400">{setUpValue.No02}
            </p>
            <p class="font-mono font-medium text-1xl text-stone-500">{setUpValue.Explanation02}
            </p>
        </div>
        <div class="mx-20 my-5">
            <p class="py-2 font-semibold text-2xl text-red-400">{setUpValue.No03}
            </p>
            <p class="font-mono font-medium text-1xl text-stone-500">{setUpValue.Explanation03}
            </p>
        </div>
        <div class="mx-20 my-5">
            <p class="py-2 font-semibold text-2xl text-red-400">{setUpValue.No04}
            </p>
            <p class="font-mono font-medium text-1xl text-stone-500">{setUpValue.Explanation04}
            </p>
        </div>
        <div class="mx-20 my-5">
            <p class="py-2 font-semibold text-2xl text-red-400">{setUpValue.No05}
            </p>
            <p class="font-mono font-medium text-1xl text-stone-500">{setUpValue.Explanation05}
            </p>
        </div>
        <div class="mx-20 my-5">
            <p class="py-2 font-semibold text-2xl text-red-400">{setUpValue.No06}
            </p>
            <p class="font-mono font-medium text-1xl text-stone-500">{setUpValue.Explanation06}
            </p>
        </div>
        <div class="flex mx-20 mb-10 items-end justify-end">
            <button class="px-4 py-2 opacity-100 rounded-lg bg-blue-500 hover:bg-blue-600 text-white shadow-lg shadow-blue-500/50">
                <a href="https://tailwindcss.com/docs/installation/using-postcss"> Follow Me →</a>
            </button>
        </div>
    </div>
</div>

```
</details>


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




