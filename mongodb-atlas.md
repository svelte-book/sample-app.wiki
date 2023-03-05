# MongoDB Atlas

## アカウント登録

MongoDB Atlasのアカウントをお持ちでなければ、以下のURLにアクセスしてアカウント登録してください。メールアドレス・パスワードでの登録と、Google, GitHubアカウントでの登録がありますが、どちらでも構いません。

https://account.mongodb.com/account/register

## サーバー作成

MongoDB Atlasの管理画面にログインしていない場合は、以下にアクセスしてログインします。

https://account.mongodb.com/account/login

初回アクセスの際は以下のようなアンケートが表示されますので、適宜入力してください。

<img width="640" src="https://user-images.githubusercontent.com/703759/222953341-9bf95884-2dcc-4db6-a534-8fdf6f388fb4.png">

### サーバー作成

以下のような画面が表示される場合、中央の [**Build a Database**] をクリックします。

<img width="640" src="https://user-images.githubusercontent.com/703759/222953551-cf7649fa-eb9a-4ec1-9811-d2c478a9d8ec.png">

以下の画面から、新しいMongoDBサーバーを作成します。

<img width="640" src="https://user-images.githubusercontent.com/703759/222954040-0fca468b-6967-4ecc-9f57-7dec76ee9d73.png">

選択肢は以下のものを選択します。

* インスタンスの種類（ページ上部）: [**M0 (Free)**]
* Provider: どれでもOK（以下では [**AWS**] を選択したとして進めます）
* Region: どれでもOK（お住まいの地域と近いものがおすすめです。以下では [**Tokyo (np-northeast-1)**] を選択したとして進めます）
* Name: `Cluster0` のままでOK

最後に、 [**Create**] ボタンをクリックすると、サーバーが作成されます。

### セキュリティ設定

以下のような画面に遷移しますので、サーバーのセキュリティに関する基本設定を行います。

<img width="640" src="https://user-images.githubusercontent.com/703759/222954283-948bdcfc-cab6-4633-8548-5018f702636d.png">

まず、[**① How would you like to authenticate your connection?**] の部分は以下のように入力します。

* 種類: [**Username and Password**] を選択（デフォルト）
* Username: `svelte_ec` と入力
* Password: 入力欄横の [**Autogenerate Secure Password**] を押してパスワードを自動生成し、 [**Copy**] を押してクリップボードにコピーしておく

[**Create User**] ボタンをクリックすると、MongoDBサーバーのユーザーが作成されます。以降はここで作成したユーザー名・パスワードでこのサーバーにアクセスすることになります。パスワードは後から参照することができないため、先程クリップボードにコピーしたものは一旦どこか安全なところ(*1)に控えておいてください。

(*1): 手元の適当なテキストファイルなど。なお、やってしまいがちな良くない例はブラウザのアドレスバーに貼り付けてしまうことです。検索キーワードとして外部に送信されてしまう可能性があるため避けてください。

次に [**Where would you like to connect from?**] の部分ですが、下部の [**IP Access List**] の部分に自動的に自分のIPアドレスが表示されているはずです。

<img width="640" src="https://user-images.githubusercontent.com/703759/222955173-f5cd490c-d14e-4680-beda-934006a1eae8.png">

もし表示がない場合は、以下の手順で追加してください。

* アクセス元: [**My Local Environment**] を選択（デフォルト）
* IP Address: 入力欄横の [**Add My Current IP Address**] を押して自分のIPアドレスを自動入力
* [**Add Entry**] をクリック

最後に、ページの一番下の [**Finish and Close**] をクリックすればセキュリティ設定は完了です。モーダルが表示される場合は [**Go to Database**] をクリックしてください。

### アクセス情報の取得

以下の画面に遷移します。ここから、作成したMongoDBサーバーにアクセスするための情報を取得します。

<img width="640" src="https://user-images.githubusercontent.com/703759/222955520-a7f896d9-52f0-44f9-a944-47f9bc2fc604.png">

クラスター名（`Cluster0`）の横にある [**Connect**] ボタンをクリックすると、以下のようなモーダルが表示されます。

<img width="640" src="https://user-images.githubusercontent.com/703759/222955707-b826dc24-0f11-4bbb-a3ce-caf7ef129a1e.png">

[**Connect your application**] をクリックして、以下のような画面に遷移します。

<img width="640" src="https://user-images.githubusercontent.com/703759/222955730-9567f207-438e-4114-937a-c2628fb376f3.png">

[**Select your driver and version**] で、 [**Node.js**] と [**4.1 or later**] を選択します。すると [**Add your connection string into your application code**] の部分に以下のようなアクセス情報が表示されますので、これをコピーしてください（`cluster0.xxxxxx.mongodb.net` の部分は、サーバーによって変わります）。

```
mongodb+srv://svelte_ec:<password>@cluster0.xxxxxx.mongodb.net/?retryWrites=true&w=majority
```

`<password>` の部分を先程控えたパスワードで置き換えた上で、本文中で指示があるように `.env` ファイルに上記を記載してください。

これでMongoDB Atlasのセットアップは完了です。