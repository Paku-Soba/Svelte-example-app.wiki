* GitHubリポジトリ作成する方法を調べる。
   * 作成したリポジトリにてSvelte Kitプロジェクトの環境構築を行う。
   * Svelte Kitプロジェクト配下にてTailwindCSS、daisyUIインストール及び設定を行い、開発環境を構築する。
      * フロントエンド側の開発環境を構築するのが目的である。 

## UIフレームワーク

### GitHubリポジトリ作成でのSvelte Kitプロジェクト環境構築

<details>
<summary>GitHubリポジトリ作成方法</summary>


</details>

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

