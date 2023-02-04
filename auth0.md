# Auth0

## アカウント登録

_TODO_

* [https://auth0.com/jp/signup](https://auth0.com/jp/signup) から登録する

## アプリケーション作成と設定

_TODO_

* ダッシュボード [https://manage.auth0.com/dashboard/](https://manage.auth0.com/dashboard/) にアクセス
* メニュー [Authentication] → [Passwordless] を開いて、[Email] をクリック
* 詳細設定のモーダルが開くので、項目は変更せずに [Save] をクリック
* [Applications] タブをクリックして、[Default App] をクリックした上で [Save] をクリック
* 右上の [×] でモーダルを閉じる
* メニュー [Applications] → [Applications] を開いて、[Default App] をクリック
* [Allowed Callback URLs] に `http://localhost:5173/api/auth/callback` と入力
* [Save Changes] をクリック