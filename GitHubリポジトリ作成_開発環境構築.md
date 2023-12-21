* GitHubリポジトリ作成する方法を調べる。
   * 作成したリポジトリにてSvelte Kitプロジェクトの環境構築を行う。
   * Svelte Kitプロジェクト配下にてTailwindCSS、daisyUIインストール及び設定を行い、開発環境を構築する。
      * フロントエンド側の開発環境を構築するのが目的である。 

## UIフレームワーク

### GitHubリポジトリ作成でのSvelte Kitプロジェクト環境構築

<details>
<summary>GitHubリポジトリ作成方法</summary>

#### ◾️Web UI からの新しいリポジトリの作成

① GitHubページの右上隅で **[+]** を選択し、**[New repository]** をクリックする。
<img width="1355" alt="新しいリポジトリ作成①" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/dbb4383f-a267-48c7-81f8-c77952a987f8">

② **[New repository]** をクリックすると新しくリポジトリを作成するページが表示される。
<img width="1355" alt="新しいリポジトリ作成②" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/6cc4e048-58a9-4e59-93de-9450a980a88e">

③ 各入力項目については、GitHub公式ドキュメントを参考にしてリポジトリを作成する。
* [Creating A NewRepository](https://docs.github.com/ja/repositories/creating-and-managing-repositories/creating-a-new-repository#creating-a-new-repository-from-the-web-ui) 

</details>

<details>
<summary>GitHubリポジトリ作成からPUSHまでGitコマンドライン</summary>

</details>

```
CSAMC-FVFDM030P3YW:Svelte-SampleApp mac-mr9v2j001$ npm create svelte@latest
Need to install the following packages:
  create-svelte@6.0.4
Ok to proceed? (y) y

create-svelte version 6.0.4

┌  Welcome to SvelteKit!
│
◇  Where should we create your project?
│    (hit Enter to use current directory)
│
◇  Directory not empty. Continue?
│  Yes
│
◇  Which Svelte app template?
│  SvelteKit demo app
│
◇  Add type checking with TypeScript?
│  Yes, using JavaScript with JSDoc comments
│
◇  Select additional options (use arrow keys/space bar)
│  Add ESLint for code linting, Add Prettier for code formatting, Add Playwright for browser testing, Add Vitest for unit testing
│
└  Your project is ready!

✔ Type-checked JavaScript
  https://www.typescriptlang.org/tsconfig#checkJs

✔ ESLint
  https://github.com/sveltejs/eslint-plugin-svelte

✔ Prettier
  https://prettier.io/docs/en/options.html
  https://github.com/sveltejs/prettier-plugin-svelte#options

✔ Playwright
  https://playwright.dev

✔ Vitest
  https://vitest.dev

Install community-maintained integrations:
  https://github.com/svelte-add/svelte-add

Next steps:
  1: npm install
  2: git init && git add -A && git commit -m "Initial commit" (optional)
  3: npm run dev -- --open

To close the dev server, hit Ctrl-C

Stuck? Visit us at https://svelte.dev/chat
```
**◾️ プロジェクト作成時に質問される設定項目**
1. Which Svelte app template? >> SvelteKit demo app
1. Add type checking with TypeScript? >> Yes, using JavaScript with JSDoc comments
1. Add ESLint for code linting? >> Yes.
1. Add Prettier for code formatting? >> Yes.
1. Add Playwright for browser testing? >> Yes.
1. Add Vitest for unit testing? >> Yes.
 


### Svelte Kitプロジェクトの起動動作確認
### 環境構築時、発生したエラーの原因調査及び解決方法まとめ
* `npm install`コマンド実行時、エラー発生

```
CSAMC-FVFDM030P3YW:Svelte-SampleApp mac-mr9v2j001$ npm install
npm ERR! code EBADENGINE
npm ERR! engine Unsupported engine
npm ERR! engine Not compatible with your version of node/npm: @sveltejs/vite-plugin-svelte@3.0.1
npm ERR! notsup Not compatible with your version of node/npm: @sveltejs/vite-plugin-svelte@3.0.1
npm ERR! notsup Required: {"node":"^18.0.0 || >=20"}
npm ERR! notsup Actual:   {"npm":"9.5.0","node":"v19.7.0"}

npm ERR! A complete log of this run can be found in:
npm ERR!     /Users/mac-mr9v2j001/.npm/_logs/2023-12-21T03_40_08_591Z-debug-0.log
```

