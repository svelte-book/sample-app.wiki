# Auth0

## アカウント登録

Auth0のアカウントをお持ちでない場合は、以下にアクセスしてアカウント登録してください。メールアドレスでの登録と、GitHub, Google, Microsoftアカウントでの登録がありますが、いずれでも構いません。

https://auth0.com/jp/signup

途中、以下のような画面が表示されたら、 [**AccountType**] は [**Other**] を選び、 [**I need advanced settings**] はチェックを入れないままで [**NEXT**] をクリックしてください。

<img width="640" src="https://user-images.githubusercontent.com/703759/224463920-3790473d-0b7f-479f-bd24-447d880dfa6d.png">

## アプリケーション作成と設定

Auth0の管理画面にログインしていない場合は、以下にアクセスしてログインします。

https://auth0.com/api/auth/login

以下のURLからAuth0の管理画面にアクセスします。

https://manage.auth0.com/dashboard/

### パスワードレス認証の設定

左メニューから [**Authentication**] > [**Passwordless**] をクリックすると、以下のようなパスワードレス認証の設定ページに遷移します。

<img width="640" src="https://user-images.githubusercontent.com/703759/224464767-2e62febd-dcfa-4ab3-9a0d-4d659693c7eb.png">

[**Email**] のスイッチをONにすると、以下のようなモーダルが表示されますので、何も変更せずに一度 [**Save**] ボタンをクリックします。

<img width="640" src="https://user-images.githubusercontent.com/703759/224464927-e591f177-eeda-4795-a8dd-ae7ced300200.png">

モーダルは開いたままで、上部の [**Applications**] タブをクリックします。 [**Default App**] の横のスイッチをONにして、 再度 [**Save**] ボタンをクリックします。

<img width="640" src="https://user-images.githubusercontent.com/703759/224464996-4ea821dd-b96d-4d1e-960d-8b181cd23fc2.png">

最後に、右上の「×」をクリックしてモーダルを閉じます。

### コールバックURLの追加

左メニューから [**Applications**] > [**Applications**] をクリックすると、以下のようなアプリケーション一覧ページに遷移します。

<img width="640" src="https://user-images.githubusercontent.com/703759/224464282-71a8a509-4a8b-41b5-b837-0d18871ee2da.png">

アカウント登録時に自動的に作成された [**Default App**] が表示されているはずですので、それをクリックします。開いたページをスクロールして、以下のような [**Application URIs**] の箇所を見つけます。

<img width="640" src="https://user-images.githubusercontent.com/703759/224464601-d17c97b5-8436-45be-acac-9a72406e1056.png">

[**Allowed Callback URLs**] の入力欄に `http://localhost:5173/api/auth/callback` を入力します。もし、複数のURLを追加したい場合は、 `http://localhost:5173/api/auth/callback,https://svelte-book-sample-app.vercel.app/api/auth/callback` というふうに `,` で区切って入力します。

その後、一番下までスクロールして [**Save Changes**] ボタンをクリックします。

### 認証情報の取得

上記の手順で開いた [**Default App**] の設定ページを一番上までスクロールすると、以下のような [**Basic Information**] の箇所があります。

<img width="640" src="https://user-images.githubusercontent.com/703759/224465149-fc83a8e6-9453-4904-9d73-1e0bb589d719.png">

Auth0との連携には、ここに表示されている [**Domain**]、[**Client ID**]、[**Client Secret**] の情報が必要です。各テキストボックスの右端のアイコンをクリックするとクリップボードにコピーできます。本文に記載があるように、これらをコピーして `.env` に追加してください。

### (2023/06/11追記) パスワードレス認証のエラー回避<a id="passwordless-workaround"></a>

※こちらの内容は、読者のgakumura様より情報提供頂きました以下の記事を元にしています。この場を借りて御礼申し上げます。
https://gakumura.hatenablog.com/entry/2023/06/08/210436

正確な時期は不明ですが、2023年5〜6月頃以降に作成したテナントでは、パスワードレス認証メールに記載のURLを開くと以下のようなエラーが出るようになってしまいました。

<img width="640" src="https://github.com/svelte-book/sample-app/assets/703759/089ec052-b368-4175-a635-8a8ba2b51d85">

このエラーを回避するため、以下の手順を実施してください。

まず、Auth0の管理画面の左メニューから [**Applications**] > [**APIs**] をクリックし、API設定ページに遷移します。

<img width="640" src="https://github.com/svelte-book/sample-app/assets/703759/b9987801-627a-4d7a-9f36-bc4a61ea597d">

初期状態で [**Auth0 Management API**] が作成されているはずですので、それをクリックします。開いたページの [**API Explorer**] タブをクリックして、以下のような画面を開きます。

<img width="640" src="https://github.com/svelte-book/sample-app/assets/703759/1200536f-ee76-4e8c-8f22-62a8cd2696c4">

中央に表示される [**Create & Authorize Test Application**] ボタンをクリックします。するとテスト用アプリケーションとそのAPIトークンが生成されます。

<img width="640" src="https://github.com/svelte-book/sample-app/assets/703759/ec7ad004-bb20-4b51-a617-20f6a3c362db">

次に、以下のNode.jsのスクリプトファイルをダウンロードしてください。このスクリプトは、Management APIを呼び出して、パスワードレス認証の挙動を以前と同様のものに設定するコードが記載されています。

<a href="https://github.com/svelte-book/sample-app/blob/main/scripts/patch-auth0-pl.js?raw=true" download="patch-auth0-pl.js">patch-auth0-pl.js</a><br>
（ブラウザでファイルが開いてしまう場合は、リンクを右クリック→ファイルを別名で保存 を選択し、ファイル名を `patch-auth0-pl.js` として保存してください。）

ダウンロードしたスクリプトをテキストエディタで開き、コードの冒頭にある `AUTH0_DOMAIN` と `AUTH0_TOKEN` をAuth0の画面から取得して記載してください。

取得する場所:

<img width="640" src="https://github.com/svelte-book/sample-app/assets/703759/eaead9e4-bff4-4f9f-b645-25f1b23ebd62">

記載例:

```js
const AUTH0_DOMAIN = 'svelte-book-test20230611.jp.auth0.com';
const AUTH0_TOKEN = 'eyJh...';
```

なお、APIトークンは機密情報ですので、外部に公開しないよう取り扱いには注意してください。

記載が完了したらファイルを上書き保存し、以下のように実行してください。

```bash
$ node patch-auth0-pl.js
```

`Request succeeded!` と表示されれば、設定変更は完了です。以降は問題なくパスワードレス認証が使えるようになります。
