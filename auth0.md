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

これでAuth0の設定は完了です。