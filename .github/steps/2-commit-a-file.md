## ステップ 2: ファイルをコミットする

_ブランチを作成できました！ :tada:_

ブランチを作成すると、`main` ブランチを変更せずにプロジェクトを編集できます。ブランチができたので、いよいよファイルを作成して、最初のコミットをしてみましょう！

**コミットとは？**: _[コミット](https://docs.github.com/ja/pull-requests/reference/commits)_ は、プロジェクト内のファイルやフォルダーに対する一連の変更です。コミットはブランチの中に存在します。詳しくは、「[コミットについて](https://docs.github.com/ja/pull-requests/reference/commits)」を参照してください。

### :keyboard: アクティビティ: はじめてのコミット

以下の手順では、GitHub で変更をコミットする流れを順に説明します。コミットは、ファイルの追加・削除・名前変更や、ファイル内容の変更など、プロジェクトへの変更を記録します。この演習では、新しいブランチに新しいファイルを追加することが、変更のコミットになります。

> [!NOTE]
> `.md` は、Markdown ファイルを作成するためのファイル拡張子です。Markdown について詳しくは、ドキュメントの「[基本的な書き方と書式設定の構文](https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)」を参照するか、Skills の演習「[Markdown を使ったコミュニケーション](https://github.com/skills/communicate-using-markdown)」に取り組んでみてください。

1. リポジトリのヘッダーメニューにある **< > Code** タブで、新しいブランチ `my-first-branch` を選択していることを確認します。

2. **Add file** ドロップダウンを選択し、**Create new file** をクリックします。

   <img width="300" alt="Create new file オプションのスクリーンショット" src="../images/create-new-file-option.png">

3. **Name your file...** フィールドに、`PROFILE.md` と入力します。

4. **Enter file contents here** エリアに、次の内容をコピーします。

   ```
   Welcome to my GitHub profile!
   ```

   ![PROFILE.md ファイルを追加する画面のスクリーンショット](../images/add-profile-file.png)

5. 内容ボックスの上、右上隅にある **Commit changes...** をクリックします。ダイアログが表示されます。

6. GitHub がコミットメッセージを提案してくれますが、練習のために自分で設定してみましょう。**Commit message** フィールドに `Add PROFILE.md` と入力します。

   - **コミットメッセージ** と、任意の **詳細な説明**（Extended description）は、変更内容をわかりやすく伝えるのに役立ちます。これは、コミットに複数のファイルが含まれる場合に特に便利です。

   <img width="400" alt="コミットメッセージを付けて新しいファイルを追加するスクリーンショット" src="../images/commit-message-dialog.png">

7. このレッスンでは、ほかのフィールドはひとまず無視して、**Commit changes** をクリックします。

8. ファイルを変更したので、Mona がすでにあなたの作業のチェックを始めているはずです。少し待ちながら、コメント欄を見守ってください。Mona が進捗状況と次のレッスンを返信してくれます。


<details>
<summary>うまくいかない場合は？ 🤷</summary><br/>

フィードバックが届かない場合は、次の点を確認してください。
- `my-first-branch` ブランチを選択していることを確認してください。
- `PROFILE.md` ファイルが作成され、ルートフォルダーにあることを確認してください。

</details>
