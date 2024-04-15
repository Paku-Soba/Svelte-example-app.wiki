* [Tailwind CSS Tooltip - Flowbite](https://flowbite.com/docs/components/tooltips/)
   * [tooltip-light](https://flowbite.com/docs/components/tooltips/#tooltip-styles) 検証を行う。
      * 検証ブランチ#FlowbiteSvelte にてFlowbiteライブラり使用が可能か環境設定確認後、検証を行う。 
      * `data-tooltip-target `、`data-tooltip-style`が反映されない状況の為
         * [Svelte Tooltip - Flowbite](https://flowbite-svelte.com/docs/components/tooltip#Setup)コンポーネント検証を実施。
            * [tooltip#Placement](https://flowbite-svelte.com/docs/components/tooltip#Placement)
            * [tooltip#Tooltip_types](https://flowbite-svelte.com/docs/components/tooltip#Tooltip_types)

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/52a64e39-5b08-457e-8081-50a2c93dd64e


### プレビュー（文字起こし）画面での吹き出しUI
* flowbite-svelteコンポーネント使用
<img width="1509" alt="tooltips01" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/f6ba5d70-060d-493b-aa6b-9001a32ac544">
* CSSスタイルにて実装
<img width="1509" alt="tooltips02" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/23098400-aa96-4d94-87f0-c2a20534548f">


<details>
<summary>Svelteエラー</summary>

* code: 'ERR_MODULE_NOT_FOUND'
   * Cannot find module 'flowbite-svelte' モジュール読み込みのエラー発生。
   * `flowbite-svelte` 、`flowbite`を再度npmインストールを実施し、エラー解決。

<img width="1455" alt="flowbiteerror" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/f00b49b3-cb35-47b5-a16d-efbcde869895">

```
mac-mr9v2j001@CSAMC-FVFDM030P3YW Svelte-SampleApp % npm i -D flowbite-svelte

added 19 packages, removed 1 package, and audited 352 packages in 10s

84 packages are looking for funding
  run `npm fund` for details

2 high severity vulnerabilities

To address all issues, run:
  npm audit fix

Run `npm audit` for details.
mac-mr9v2j001@CSAMC-FVFDM030P3YW Svelte-SampleApp % npm i -D flowbite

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

  VITE v5.0.10  ready in 2102 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help

```
</details>
