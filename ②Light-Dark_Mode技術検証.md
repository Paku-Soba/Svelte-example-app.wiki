### Svelte Dark Mode - Flowbite

* Flowbite SvelteライブラリのDark Mode検証を行う。
   * [Components darkmode](https://flowbite-svelte.com/docs/components/darkmode) 

```
<!-- src/routes/+layout.svelte -->
<script>
  import { DarkMode } from 'flowbite-svelte';
</script>

<DarkMode />
```

* ページ全体に反映されない状態
   * コンポーネントのみモード変換となる。
   * 使い方再度確認する。 
      * importしたコンポーネントをページ全体に反映させる。 
         * そもそも可能？ 
         * flowbite-svelte 公式ホームページにてDarkMode変換実装有り。 
            * DarkModeコンポーネント使用ではなく、Buttonタグを使用している。 
               * html　タグでの設定確認する。 
               * コンポーネントをimportしているファイル確認する。 
      * svelteファイル内でDark Modeへ変換するコンポーネントを使用している。 
         * Dark Modeへ変換するコンポーネントを使用している為、その部分のみ変換となるのは妥当。
         * 観点を変える必要がありそう。考える。
* 今回のLight/Darkモード変換技術として適切であるかどうかの観点から考える。
   * スイッチボタンをクリックした際、モード変換は全体に反映させる必要あり。 
   * Flowbite SvelteのDark Modeコンポーネント(=部品)の場合、全体ではなくコンポーネントのみモード変換となる為
      * Light/Darkモード変換技術として適切ではないと判断、検討する技術から外す。

→ これ以上コストかける必要性はない為、Flowbite SvelteライブラリのDark Mode検証は完了とする。 


https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/ce51283a-0f56-4864-b145-92a037bb66ba

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/b6318d0b-ef0a-4e6f-af88-d9e9a30bc39d



