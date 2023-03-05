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

以下のインテグレーションのページにアクセスします。

https://vercel.com/integrations/mongodbatlas

<img width="640" src="https://user-images.githubusercontent.com/703759/222963670-cc983083-ce8f-4f00-9de9-89b5c1d2756b.png">

右上の [**Add Integration**] ボタンをクリックすると、以下のようなモーダルが表示されます。

<img width="640" src="https://user-images.githubusercontent.com/703759/222963704-15af7cdd-1a34-4f31-811a-68c7db1ab831.png">

[**Select a Vercel Scope**] から自分のVercelアカウントを選択し [**CONTINUE**] をクリックします。次に [**Select the Projects to which the Integration will be added:**] と表示されるので、 [**Specific Projects**] を選択して、プルダウンからチュートリアル用に作成したVercelプロジェクトを選択し、 [**CONTINUE**] をクリックします。最後にインテグレーションが要求する権限が表示されますので、確認して [**ADD INTEGRATION**] をクリックしてください。

インテグレーションを追加すると、MongoDB Atlasの画面に遷移します。ログインしていない場合はログインを行ってください。

以降は、Vercelのプロジェクトと連携するMongoDBサーバーの作成を行います。まず、以下のような表示になりますので、サーバーを作成する組織を選びます。デフォルトの組織が最初から選択されているので、 [**Continue**] をクリックします。

<img width="640" src="https://user-images.githubusercontent.com/703759/222964167-40d4424e-b825-4209-9a12-bae08f7641b7.png">

次に、接続しようとしているVercelのアカウントとMongoDB Atlasの組織が表示されますので、確認して [**I Acknowledge**] をクリックします。

<img width="640" src="https://user-images.githubusercontent.com/703759/222964315-d41748f8-3fa2-4868-b3fc-9ad9d0f324e1.png">

次に、接続するMongoDB Atlasのプロジェクトを聞かれます。今回、プロジェクトは開発環境用とは別に本番環境用のものを用意するため、 [**Project**] から [**Select an Atlas project**] を選択し、その下に表示される [**Create new Atlas Project**] をクリックします。

<img width="640" src="https://user-images.githubusercontent.com/703759/222964515-1c2eda97-d77a-4914-beba-84d6dba24609.png">

次の画面で、作成するMongoDBサーバーの設定を入力します。

<img width="640" src="https://user-images.githubusercontent.com/703759/222964644-1095059c-2188-4cfa-9be5-a0b680b59e50.png">

[**Database Location**] は、デフォルトでVercelのサーバーから近いものが選択されていますので、そのままにしておきます。また、クラスターの性能も [**M0 Sandbox**] が選択され変更できません。これは無料で使えるサーバーですので課金が発生することはありません。最後に、 [**Vercel Projects**] で本チュートリアル用に作成したVercelのプロジェクトを選択します。既に選択されている場合はそのままにしてください。 [**Create New Cluster and Return to Vercel**] をクリックすると、Vercelの画面に戻り、連携が完了します。

## 環境変数の設定手順<a id="envvar"></a>

Vercelのダッシュボードページにアクセスします。

https://vercel.com/dashboard

表示されるプロジェクトの中から、本チュートリアル用のプロジェクトをクリックします。

上部のタブから [**Settings**] をクリックし、左メニューから [**Environment Variables**] をクリックすると、以下のような画面に遷移します。この画面で環境変数を設定したり閲覧したりすることができます。

<img width="640" src="https://user-images.githubusercontent.com/703759/222965290-a5a7e62b-71cb-4eb5-b7b7-ec1696265c2a.png">

### 環境変数の閲覧・コピー

既存の環境変数は、ページ下部までスクロールすると表示されます。

<img width="640" src="https://user-images.githubusercontent.com/703759/222965395-bfee4cc9-b898-43c0-b7a3-71436a2aab32.png">

この例では、 `MONGODB_URI` という名前で環境変数1つ設定されています。変数の値は最初は隠されており、目のアイコンをクリックすると表示されます。表示された値をさらにクリックすると、クリップボードにコピーできます。

### 環境変数の追加

環境変数を追加するには、以下のフォームに入力します。

<img width="640" src="https://user-images.githubusercontent.com/703759/222965674-1292032b-a446-473e-8635-8259a3009b71.png">

[**Key**] に環境変数の名前、 [**Value**] に環境変数の値を入力します。 [**Environment**] はこの環境変数を使う環境を選択するものですが、本チュートリアルの範囲では全てにチェックを入れておいて構いません。 [**Save**] をクリックすれば、環境変数が追加されます。

なお、本文でも言及している通り、追加した環境変数は即座には反映されず、次のデプロイからアプリケーションに反映されるため注意してください。
