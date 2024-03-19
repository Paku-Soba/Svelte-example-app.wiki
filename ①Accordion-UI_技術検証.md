* 3つの方法でAccordion UIの技術検証を行う。
   * 検証①[Accordion UI](https://daisyui.com/components/accordion/)コンポーネント検証　 
      * 但し、阿久津さんのデザインとは変わる可能性あり。
   * 検証② Table コンポーネント検証　 
      * Table コンポーネントの中でAccordionUIの動きができるか検証。
   * 検証③ Table コンポーネントの中にAccordion コンポーネント使用を再度検証 
      * もしくは、Accordion コンポーネントの中にTable コンポーネントを使用する。
      * コンポーネントの使用箇所が間違っている可能性がある為、再度検証。

### ◾️ 検証① Accordion UI
* [collapse](https://daisyui.com/components/collapse/) コンポーネントを使ってAccordionの動きやデータのディスプレイはうまくできる状態。
   * 但し、collapse コンポーネントの中で `collapse-title`クラスは1つのみ使用できる為
      * 変更、削除アイコンの配置がうまくできない状況。
      * collapse コンポーネントを使用したプロンプト一覧画面の実装には限界があり。
      * 検証①での試しは終了とし、検証②と検証③でデザイン実現を試す。 

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/504e62ef-5e08-4551-a9f7-e31de16c4ea5

### ◾️ 検証② Table コンポーネント
* Svelte if文{#if}構文を使ってTable コンポーネントにアコディオンUIの動きを実装。
   * テキストデータをどこに配置するかによって表示箇所が異なる。
   * アコディオン動きで編集、削除アイコンの配置が固定されず、変わるところが気になるポイント。
      * 目的であるアコディオンUIの動きは実装できた為、アイコン配置の固定は後回しする。

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/93f370f3-dc0f-4f8c-abc4-1afd657a99d4


<details>
  <summary>Svelte エラーまとめ</summary>

* SyntaxError: Unexpected token 
   * 条件分岐エラー解決する。
      * Svelte if文の構文間違い。
      * {if}　→ {#if} #が必要。
<img width="1292" alt="error" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/753d8f9c-f734-4180-968e-2dd773ad5b0c">  

* div was left open
   * divタグが開いたままの状態、Svelteエラー発生。
      * divタグでの段落わけを行ったので、開いたままのタグの</div>閉じを追記してエラー解消。

<img width="1575" alt="div" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/fbd2ceac-bd90-4159-9e07-f437281cbef5">

</details>

### ◾️ 検証③ Table コンポーネントの中にAccordion コンポーネント使用検証

