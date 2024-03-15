### Gitコマンドライン
* `git init`
   * ローカルリポジトリを作成する。コマンド実行したディレクトリの配下に、「.git」ディレクトリが自動作成される。
      * この作業でGitでバージョン管理をするための準備は完了となる。 
* `git add ファイルまたはディレクトリパス`
   * ワークツリーで作成したファイルをステージングエリアに登録する。
      * Gitのワークツリーとは、実際に作業をしているディレクトリのことを指す。
      * ステージングエリアとは、コミットするファイルを登録する場所のことを指す。
         * `git add .`: カントリディレクトリ配下のすべてのファイルを追加する。
* `git commit -m "first commit"`
   * ステージングエリアに登録したファイルをコミットする。
   * 「-m」オプションを付けると、コマンドラインから直接コミットメッセージを指定できる。
      * コマンドを実行するとコミットされてその結果が表示される。 
* `git branch -M main`
   * 作業中のブランチの名前をmainに強制変更する。
   * 「-M」オプションは、強制的にブランチ名を変更するというオプションである。
      * 現在のブランチ名が「main」以外の場合、強制的に「main」へ変更する為、コマンド実行時は注意が必要。
* `git remote add origin https://github.com/Paku-Soba/Svelte-SampleApp.git`
   * リモートレポジトリにGitのコード履歴をPushするためには、リモートレポジトリをローカル環境に登録する必要がある。
   * `error: origin 리모트가 이미 있습니다.`
      * 今回は、GitHub Desktopを使ってリモートリポジトリをローカル上に登録した状態の為、すでに存在していると表示。
* `git push -u origin main`
   * ローカルレポジトリのGitのコード履歴をリモートリポジトリへPushする。
   * 「-u」オプションは、「--set-upstream」オプションの省略形である。
      * 指定したリモートレポジトリのブランチを上流ブランチ(upstream)として設定する。
   * `origin`Push先のリモートリポジトリの名前、`main`Pushするブランチ名。 
      * ローカル上のmainブランチの上流ブランチにoriginのmainブランチを指定する。 
#### Gitのコード管理の流れ
```
リモートリポジトリ（Github）
　　　　↑ push　　 ← ココ
ローカルリポジトリ
　 　↑ commit
ステージ（インデックス）
　 　↑ add
作業中のディレクトリ
```
#### GitHubリポジトリ作成からPushまでの流れ
```
The default interactive shell is now zsh.
To update your account to use zsh, please run `chsh -s /bin/zsh`.
For more details, please visit https://support.apple.com/kb/HT208050.

CSAMC-FVFDM030P3YW:Svelte-SampleApp mac-mr9v2j001$ echo "# Svelte-SampleApp" >> README.md

CSAMC-FVFDM030P3YW:Svelte-SampleApp mac-mr9v2j001$ git init

/Users/mac-mr9v2j001/Documents/GitHub/Svelte-SampleApp/.git/ 안의 기존 깃 저장소를 다시 초기화했습니다

CSAMC-FVFDM030P3YW:Svelte-SampleApp mac-mr9v2j001$ git add README.md

CSAMC-FVFDM030P3YW:Svelte-SampleApp mac-mr9v2j001$ git commit -m "first commit"

// コミットされて結果が表示される。
[main (최상위-커밋) e3d2410] first commit
 1 file changed, 1 insertion(+)
 create mode 100644 README.md　

CSAMC-FVFDM030P3YW:Svelte-SampleApp mac-mr9v2j001$ git branch -M main

CSAMC-FVFDM030P3YW:Svelte-SampleApp mac-mr9v2j001$ git remote add origin https://github.com/Paku-Soba/Svelte-SampleApp.git

error: origin 리모트가 이미 있습니다.

CSAMC-FVFDM030P3YW:Svelte-SampleApp mac-mr9v2j001$ git push -u origin main

remote: Support for password authentication was removed on August 13, 2021.
remote: Please see https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories#cloning-with-https-urls for information on currently recommended modes of authentication.
fatal: Authentication failed for 'https://github.com/Paku-Soba/Svelte-SampleApp.git/'
```
* `git log`
   * コミット履歴を確認する。
   * コマンドを実行すると新しい順に
      * 「コミットハッシュ」「ユーザー名とメールアドレス（誰がコミットしたのか）」「コミットした日時」「コミットメッセージ」が表示される。  
```
CSAMC-FVFDM030P3YW:Svelte-SampleApp mac-mr9v2j001$ git log

commit 9cf74644213663ad8bfbbd130b67282f9fe77f5a (origin/main, origin/HEAD, main)
Author: Paku-Soba <77097783+Paku-Soba@users.noreply.github.com>
Date:   Wed Dec 20 16:39:43 2023 +0900

    [add] Create GitHub Remote repository

commit e3d241007f5fb879f298eff09400ce29d52fa64e
Author: Paku-Soba <77097783+Paku-Soba@users.noreply.github.com>
Date:   Wed Dec 20 16:32:11 2023 +0900

    first commit
```
* `git branch`
   * コマンドを実行すると作成済みのブランチ一覧と現在使用中のブランチ確認ができる。
```
mac-mr9v2j001@CSAMC-FVFDM030P3YW Svelte-SampleApp % git branch
* #InstallTailwind
  CreateSvelteKit
  main
```

※ `echo "# Svelte-SampleApp" >> README.md`: 「# Svelte-SampleApp」をREADME.mdに出力する。
* [【Linux】echoコマンドの使用方法](https://qiita.com/empty948/items/6031785e23d8fdbb1a5a#%E6%96%87%E5%AD%97%E5%88%97%E3%82%92%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E5%87%BA%E5%8A%9B)

### Git Hub

* [GitHub Introduction](https://docs.github.com/ja/get-started/quickstart/hello-world#introduction)
* [About Repositories](https://docs.github.com/ja/repositories/creating-and-managing-repositories/about-repositories)
* [Creating A NewRepository](https://docs.github.com/ja/repositories/creating-and-managing-repositories/creating-a-new-repository)
   * ローカルで作成したプロジェクトをGitHubリポジトリにPushる。
   * GitHubリポジトリからプロジェクトを作成しPushする。
     * 今回はGitHubリポジトリからブランチを作成して環境構築対応を行う。

### 参考記事
* [GitHubとは？](https://www.sejuku.net/blog/7901)
* [GitHubでリポジトリを作成した後に出てくるコマンドラインの説明](https://qiita.com/JetNel0/items/052e704ff747380a6c33)
* [GitHubを使って新規プロジェクト開発を始めるまで](https://qiita.com/daikideal/items/819f63e5f936bd5155fd)
* [【GitHub】リポジトリを作成する手順](https://zenn.dev/ymkn8crz/articles/0ce05e8a1e472e)
* [【Github】…or push an existing repository from the command lineとは何か？処理内容を実例で解説](https://prograshi.com/general/git/push-an-existing-repository-from-the-command-line/)
* [【Git初心者向け】リポジトリの作成からpushまでを解説](https://www.sejuku.net/blog/70775)


<details>
<summary>Compile Information Plan</summary>

### Compile Information
Try different ways to input / output information.

* PlanA
   * Information Gathering → Understanding the Content → Summarizing Relevant Information → Implementation

* PlanB
   * Implementation → Finding essential information → Understanding the Content → Implementation

→ In the case of PlanA, it is costly. Because information processing requires time and resources. 
<br>If there is a prerequisite knowledge of the technology, PlanB is more effective.Allowing for efficient progress in tasks.
<br>Input and Output are necessary to understand information. For information acquisition, both PlanA and PlanB are effective. Just Try it.

</details>

### 【課題】 Git履歴からブランチ運用について理解すること
◾️Git履歴
<img width="1848" alt="GItLog" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/8308ce8e-f553-4aba-a2d2-9bb5b1d65837">
* [ブランチ概要](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches#about-branches)
* [リポジトリ内でブランチを作成および削除する](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository)
* [プルリクエスト中でのブランチの比較について](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-comparing-branches-in-pull-requests
)



## 開発環境Git履歴まとめ
<details>
<summary>◾️1/25時点_開発環境Git履歴</summary>

<img width="1656" alt="0125_GitLog" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/5516ea57-3a0c-434b-9723-e665fcd5d1b3">

* CreateSvelteKitブランチ、#Install Tailwindブランチは、origin/mainブランチへマージ済み。
* 上記の二つのブランチをorigin/mainブランチへマージ状態で#FlowbiteSvelteブランチを作成。
* #TryThemブランチも同様。
   * daisyUI Themesの検証をまだ続けている為、origin/mainブランチへマージしていない。
   * #TryThem, #FlowbiteSvelteブランチにて、DarkModeの検証を行なっている。
</details>

<details>
<summary>◾️2/8時点_開発環境Git履歴</summary>
<img width="1419" alt="Git履歴" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/86a1a6ec-9314-4864-b414-be3a17c9d32f">

→ 現段階では技術検証実施中のブランチがメインとなる為、リポジトリの資産連携時、整理する必要有り。
</details>

<details>
<summary>◾️3/7時点_開発環境Git履歴</summary>

<img width="1592" alt="0307Gitlog" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/35441de5-30b8-4f32-b194-c7b093a3945b">

* サンプルコード実装ブランチ運用について
* #UIsampleCode ブランチで大まかなUIサンプルコード実装を進める。
   * 現段階でのブランチは、ほとんど検証状態のブランチな為 
   * 複数のブランチでサンプルコードを実装するより一つのブランチでまとめて実装した方が効率的であると判断。
   * 但し、実装したコード（修正含む）は、資産管理面から部品単位でこまめにpushするようにする。
      * 部品作りを優先して進めている為、Layout（Header,Main,Footer）どうするか、考える。 
      * アイコンSVG対応は、まとめて行う。 → XD開発用リンクからの対応がコストかかる場合、ライブラリ使用を検討する。
         * mainブランチへmargeする際、競合が発生することを認識しておく。
         * 競合解決等は、margeするタイミングで考える。  
</details>

<details>
<summary>◾️3/15時点_開発環境Git履歴</summary>
<img width="1544" alt="03151850" src="https://github.com/Paku-Soba/Svelte-example-app/assets/77097783/ae49ba80-0137-4ae2-a844-1472ba461733">

* #UIsampleCodeブランチにてコードリファクタリング対応を行なっている。
   * ブランチ状況は3/13時点と変わらない状況である。
</details>

## 3/13時点_ブランチ状況まとめ

| No.  | ブランチ名|用途|状態|備考|
| ------------- | ------------- | ------------- | ------------- |------------- |
| 1 |main|Defaultブランチ|最新版状態|-|
| 2 |#TryThem|daisyUIライブラり検証ブランチ|daisyUIのThemes検証状態|daisyUIの他の技術も検証可|
| 3 |#FlowbiteSvelte|FlowbiteSvelteライブラり検証ブランチ|FlowbiteSvelteのモード変換検証状態|Flowbiteも検証可|
| 4 |#PrelineUI|PrelineUIライブラリ検証ブランチ|PrelineUIライブラリ設定が必要な状態|ライブラリが必要であれば、使用可|
| 5 |#UIsampleCode|UIサンプルコード実装ブランチ|mainブランチへマージ済み状態|サンプルコード実装するブランチとして利用可|
