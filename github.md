# GitHub

## アカウント登録<a id="register"></a>

GitHubのアカウントをお持ちでない場合は、以下にアクセスしてアカウント登録してください。

https://github.com/signup

## リポジトリ作成<a id="repo"></a>

GitHubにログインしていない場合は、以下にアクセスしてログインします。

https://github.com/login

以下にアクセスして、新しいリポジトリを作成します。

https://github.com/new

<img width="640" src="https://user-images.githubusercontent.com/703759/222959084-d79b64f7-08c7-4387-bca7-beca72ecaed0.png">

[**Repository name**] に作成するリポジトリの名前を入力します。例えば、 `svelte-book-kit-tutorial` などとします。

[**Public**] を選択すると、公開リポジトリとなり、他の人にもコードが公開されます。 [**Private**] を選択すると非公開リポジトリとなり、コードは公開されません。本書の内容を進める上ではどちらを選択しても問題ありませんので、好きな方を選択してください。

他の項目はデフォルトのままでOKです。 [**Create repository**] をクリックすると、リポジトリが作成されます。

### アクセストークンの作成

作成したGitHubリポジトリにコードをプッシュするには、アクセストークンの作成が必要です。以下のページの [**fine-grained personal access token の作成**] の手順に従って、アクセストークンを作成してください。

[個人用アクセス トークンの作成 - GitHub Docs](https://docs.github.com/ja/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#fine-grained-personal-access-token-%E3%81%AE%E4%BD%9C%E6%88%90)

このとき、以下の2点を入力してください。

* もしリポジトリをPrivateで作成している場合、[**Repository access**] では、 [**All repositories**] を選択するか、 [**Only select repositories**] を選択した上で今回作成したリポジトリを選択してください。
* [**Repository permissions**] で、 [**Contents**] に対して [**Read and Write**] の権限を選択してください。

生成したアクセストークンは、作成直後のみコピーできます。以下のように `git push` の際に使用しますので、安全に保管しておいてください。

```
$ git push origin main
Username for 'https://github.com': {自分のGitHubユーザー名を入力}
Password for 'https://xxxxxxx@github.com': {アクセストークンを入力}
```

なお、もし失くしてしまったり有効期限が切れた場合は、同じ手順で再発行すれば問題ありません。