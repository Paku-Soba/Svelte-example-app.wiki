* daisyUIのthemesを使って画面のLight/Dark_Modeの技術検証を行う。

#### daisyUI themes

https://daisyui.com/docs/themes/

https://daisyui.com/theme-generator/

https://daisyui.com/docs/config/

https://daisyui.com/components/theme-controller/

https://github.com/saadeghi/theme-change

[Svelte DaisyUi Light & Dark Theme Switcher](https://www.google.com/search?q=daisyui+theme+changer&rlz=1C5GCEM_en&oq=&gs_lcrp=EgZjaHJvbWUqCQgAECMYJxjqAjIJCAAQIxgnGOoCMgkIARAjGCcY6gIyCQgCECMYJxjqAjIJCAMQIxgnGOoCMgkIBBAjGCcY6gIyCQgFECMYJxjqAjIJCAYQIxgnGOoCMgkIBxAjGCcY6gLSAQkzMjY2ajBqMTWoAgiwAgE&sourceid=chrome&ie=UTF-8#fpstate=ive&vld=cid:7aeec68c,vid:EuLS-k1ZSqA,st:0)
 Adding The theme Controller Switch Button

https://daisyui.com/blog/how-to-add-new-colors-to-daisyui/

* How to use daisyUI themes?
   * To use a theme, add its name in tailwind.config.js and activate it by adding data-theme attribute to HTML tag:
   * tailwind.config.jsファイルにthemeを追加
   * HTMLタグにdata-themを記載
* Theme Controller
   * ThemeControllerでモード変換は可能
   * 色は反映されない為、反映仕組み調査
      * 色の指定方法も合わせて調査

◾️ 修正内容
* tailwind.config.jsファイルにてdaisyUI設定方法修正
* 変更前

* 変更後
https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/2a4c13fb-db1c-4224-8795-c58def02076b


  

