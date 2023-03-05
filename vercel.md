# Vercel

## アカウント登録<a id="register"></a>

Vercelのアカウントをお持ちでない場合は、以下にアクセスしてアカウント登録してください。

https://vercel.com/signup

GitHub, GitLab, Bitbucketのアカウントで登録、またはメールアドレスで登録ができますが、本書を進める場合はGitHubでの登録をおすすめします。 [**Continue with GitHub**] ボタンをクリックして、画面の手順に従ってアカウント登録を完了してください。

## 新規プロジェクトの作成（GitHubリポジトリとの連携）手順<a id="link-github"></a>

Vercelにログインしていない場合は、以下にアクセスしてログインします。

https://vercel.com/login

以下のページにアクセスし、新規プロジェクトを作成します。

https://vercel.com/new

<img width="640" src="https://user-images.githubusercontent.com/703759/222961388-71f7e6e5-806a-4e62-a709-9ffdba4df563.png">

[**Import Git Repository**] の下にある [**Select a Git Namespace**] をクリックし、 [**Add GitHub Account**] をクリックすると、以下のようなGitHubのページに遷移します。

<img width="640" src="https://user-images.githubusercontent.com/703759/222961420-ea53e492-998d-4e55-b7b7-8de66c85730e.png">

ここでVercelとのリポジトリの連携方法や、VercelからGitHubに対してどのような操作が可能になるかが表示されます。連携方法については、[**All repositories**]（すべてのリポジトリを連携）を選択するか、 [**Only select repositories**]（選択したリポジトリのみを連携）を選択してこのチュートリアル用に作成したリポジトリを個別に選択してください。[**Install**] をクリックして、連携設定を完了します。

Vercelの画面に戻ると、以下のようにGitHubのリポジトリ名が表示されますので、チュートリアル用に作成したリポジトリの [**Import**] ボタンをクリックします。

<img width="640" src="https://user-images.githubusercontent.com/703759/222962917-d0626c5d-09ed-40b2-9da4-88b485a36d28.png">

次の画面ではプロジェクトの基本設定を行います。

<img width="640" src="https://user-images.githubusercontent.com/703759/222962957-3f7c99ea-037e-458f-9032-a8c1db6da509.png">

Vercelがリポジトリの内容から自動的に設定を入力するはずですが、もし [**Framework Preset**] で [**SvelteKit**] が選択されていなければ選択してください。 [**Deploy**] ボタンを押せば、Vercelへのデプロイが始まり、進捗状況が表示されます。問題なければ1分程度でデプロイは完了します。

これでプロジェクトの作成は完了です。

## MongoDB Atlasインテグレーションの連携手順<a id="link-atlas"></a>

_TODO_

* [https://vercel.com/integrations/mongodbatlas](https://vercel.com/integrations/mongodbatlas) を Add Integration する
* 途中でMongoDB Atlasのアカウントを聞かれるので、以前の手順で取得したアカウントを入力
* 接続先のプロジェクトを聞かれるので、先程作ったプロジェクトを指定
* 作られるDBはデフォルトでShared (Free)

## 環境変数の設定手順<a id="envvar"></a>

_TODO_