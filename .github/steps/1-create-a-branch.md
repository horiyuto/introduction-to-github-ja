## ステップ 1: ブランチを作成する

_「GitHub 入門」へようこそ！ :wave:_

**GitHub とは？**: GitHub は、バージョン管理に _[Git](https://docs.github.com/en/get-started/learning-about-github/github-glossary#git)_ を使うコラボレーションプラットフォームです。
GitHub は、[オープンソース](https://docs.github.com/en/get-started/learning-about-github/github-glossary#open-source) ソフトウェアを共有したり、コントリビュートしたりする場として広く使われています。

:tv: [動画: GitHub とは？（英語）](https://www.youtube.com/watch?v=pBy1zgt0XPc)

**リポジトリとは？**: _[リポジトリ](https://docs.github.com/en/get-started/learning-about-github/github-glossary#repository)_ は、ファイルやフォルダーを含むプロジェクトです。
リポジトリは、ファイルやフォルダーのバージョンを追跡します。詳しくは、GitHub Docs の
「[リポジトリについて](https://docs.github.com/ja/repositories/creating-and-managing-repositories/about-repositories)」を参照してください。

**ブランチとは？**: _[ブランチ](https://docs.github.com/en/get-started/learning-about-github/github-glossary#branch)_ は、リポジトリの並行したバージョンです。
デフォルトでは、リポジトリには `main` という名前のブランチが 1 つあり、これが正式なブランチとみなされます。
追加のブランチを作成すると、リポジトリの `main` ブランチをコピーして、メインのプロジェクトを妨げることなく安全に変更を加えられます。
多くの人は、プロジェクトのほかの部分に影響を与えずに特定の機能に取り組むために、ブランチを使っています。

ブランチを使うと、自分の作業を `main` ブランチから切り離すことができます。
つまり、あなたがコントリビュートしている間も、全員の作業は安全に保たれます。
詳しくは、「[ブランチについて](https://docs.github.com/ja/pull-requests/reference/branches)」を参照してください。

**プロフィール README とは？**: _[プロフィール README](https://docs.github.com/ja/account-and-profile/how-tos/profile-customization/managing-your-profile-readme)_ は、
簡単に言えば GitHub プロフィール上の「自己紹介」セクションで、GitHub.com のコミュニティに向けて自分自身についての情報を共有できます。
GitHub は、プロフィールページの一番上にプロフィール README を表示します。詳しくは、「[プロフィールの README を管理する](https://docs.github.com/ja/account-and-profile/how-tos/profile-customization/managing-your-profile-readme)」を参照してください。

![プロフィール README の例を示すスクリーンショット](../images/example-profile-readme.png)

### :keyboard: アクティビティ: はじめてのブランチ

1. 新しいブラウザータブを開き、新しく作成したリポジトリ（この演習のコピー）に移動します。このタブで手順を読みながら、2 つ目のタブで作業を進めてください。

2. リポジトリのヘッダーメニューにある **< > Code** タブに移動します。

   ![Code タブを強調したスクリーンショット](../images/code-tab-highlight.png)

3. **main** ブランチのドロップダウンをクリックします。

   <img width="300" alt="ブランチの選択を強調したスクリーンショット" src="../images/branch-selection-dropdown.png">

4. **Find or create a branch...** テキストボックスに、`my-first-branch` と入力します。

   > **メモ:** 次のステップに進むために、この名前がチェックされます。 :wink:

5. **Create branch: `my-first-branch` from main** というテキストをクリックして、ブランチを作成します。

   <img width="300" alt="ブランチ作成の候補を強調したスクリーンショット" src="../images/create-branch-prompt.png">

   - 作成したブランチに自動的に切り替わります。
   - **main** ブランチのドロップダウンメニューに、新しいブランチ名が表示されます。

6. ブランチが GitHub にプッシュされたので、Mona がすでにあなたの作業のチェックを始めているはずです。少し待ちながら、コメント欄を見守ってください。Mona が進捗状況と次のレッスンを返信してくれます。


<details>
<summary>うまくいかない場合は？ 🤷</summary><br/>

フィードバックが届かない場合は、次の点を確認してください。
- ブランチ名が正確に `my-first-branch` になっていることを確認してください。前後に文字を付け足さないでください。

</details>
