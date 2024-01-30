Svelte Dark Mode - Flowbite

Flowbite SvelteライブラリのDark Mode検証を行う。

https://flowbite-svelte.com/docs/components/darkmode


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
      * importしたコンポーネントを全体に反映させる。 
      * svelteファイル内でコンポーネントを使用している。 

https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/ce51283a-0f56-4864-b145-92a037bb66ba


