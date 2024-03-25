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

<details>
  <summary>検証① Accordion UI動き</summary>

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/504e62ef-5e08-4551-a9f7-e31de16c4ea5

</details>

### ◾️ 検証② Table コンポーネント
* Svelte if文{#if}構文を使ってTable コンポーネントにアコディオンUIの動きを実装。
   * テキストデータをどこに配置するかによって表示箇所が異なる。
   * アコディオン動きで編集、削除アイコンの配置が固定されず、変わるところが気になるポイント。
      * 目的であるアコディオンUIの動きは実装できた為、アイコン配置の固定は後回しする。

<details>
  <summary>検証② Table コンポーネント動き</summary>

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/93f370f3-dc0f-4f8c-abc4-1afd657a99d4

</details>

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
* Table コンポーネント中にcollapse コンポーネントを使用し、再度動きを確認。
   * アコディオンUIの動きとしては一番自然なUIの動きである。
   * こちらの実装でもアコディオン動きで編集、削除アイコンの配置が固定されず、共に動くところが気になるポイント。
     * Tableコンポーネント中でのアコディオン使用の場合、`collapse-title`クラスは一つの列になる為、アイコンも同じ列として扱われる。
     * アイコン配置の固定は検証②と試す。

<details>
  <summary>検証③ Table コンポーネントの中にAccordion コンポーネント使用検証動き</summary>

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/ffb3d2ef-eb5d-4a82-95e5-1fde4ff38c48

</details>

→ 検証②と検証③にて、TableUIでの編集アイコンをクリックした時のinputUI表示検証を行う。
<br>※来週、阿久津さんよりデザイン修正連携してもらう時、ご意見を伺う。

### ◾️ Table編集inputUI表示検証
* Accordion UI検証②と検証③にてTable編集inputUI表示検証実施。
<details>
  <summary>検証② Table コンポーネント中で編集inputUI表示</summary>

* アコディオン動きで編集、削除アイコンの配置が固定されず、変わる点について
   * thタグにwidthサイズを指定することでアイコン配置固定ができた為、アコディオン動きで同時に動かなくなった。
   * 編集アイコンをクリックした時のinputUI表示は、Svelteのif文条件分岐を使用しinput要素を表示することができる。
   * 但し、input要素のサイズ調整のクラス指定が反映されない状況である。 

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/3076bf8a-46d9-4212-8cb2-410cbf508d41


</details>

<details>
  <summary>検証③ Table コンポーネントの中にAccordion コンポーネントを使用し、編集inputUI表示</summary>

* 検証②同様アコディオン動きで編集、削除アイコンの配置が固定されず、変わる点について
   * Table コンポーネントの中でのAccordion コンポーネントの場合、`collapse-title`クラスと`collapse-content`クラスが一つのrowとして扱われる為
   * アイコンも同じ列としてアコディオン動きと同時に動くように見える。
      * タイトル部分をクリックすると、アコディオンUIの動きになる。
* 検証③での編集アイコンをクリックした時のinputUI表示は可能。
   * `collapse-content`クラスで指定しているinput要素には問題なく入力内容の編集ができる。 
   * 但し、Accordion コンポーネントのアコディオン動きがinput要素のtype属性checkbox　指定で実現している為
   * タイトルでの編集input要素では、入力ができない状況である。→ 表示は可能だが、入力はできない状態。
      * タイトルでの編集input要素をクリックすると、アコディオン動きとして`collapse-content`クラスで指定しているディスプレイが閉じられる。

→ AccordionUIの動きと編集inputUIが自然に表示できるUI(案)を考える。

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/f9cac04b-89ec-4999-b4d9-88b06c2f8619


</details>

<details>
  <summary>UI(案)AccordionUIの動きと編集inputUI表示</summary>

* UI/UXを考える時、デザインの一貫性、統一性が肝となる。
   * プロンプト一覧画面での一部分のみではなく、阿久津さんがデザインした全体の大枠を考慮して考える。
   * プロンプト一覧画面にて、新しくプロンプトを作成する時のユーザーインタフェースinputUI表示は、ダイアログUIとなる。
      * また、履歴一覧画面での「要約の変更(再作成)画面」 も同様。ユーザーインタフェースはダイアログUI。
   * Table UIは、情報を一覧形式で表示しユーザーに一目瞭然見やすくするのが目的となる。
   * Accordion UIも同様、データのディスプレイが目的となり、ユーザーが情報へアクセスしやすくする。

→ デザインの一貫性を最優先としてUIを考慮した場合、プロンプトの編集inputUI表示もダイアログUIを使用した方が<br>ユーザーが操作する時コストかけず無意識に操作できると判断。
阿久津さんのご意見を伺う。


https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/f31ba7d0-40c7-4c70-b84b-9bce16c832a1

</details>

※検証用コードリファクタリング
* Accordion UI技術検証で実装したコードのリファクタリングを行う。
   * コード移管にコストがかかる為、検証の実装は検証ブランチを使用する。 

| No.  | 作成画面|デレクトリ |対応内容| 作業状況|
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 |プロンプト一覧画面 |src/routes/promptList/+page.svelte|Accordion UI、編集input表示のdialog UI移植|○|
| 2 |プロンプト一覧画面(検証用)  |src/routes/promptList01/+page.svelte|検証ブランチへ移管→ #TryThem|○|
