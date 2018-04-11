# npm (yarn) タスクの説明

フロントエンド開発には node.js を使います。タスクランナーは yarn を利用します。

## yarn 環境のセットアップ

[リポジトリールートの `tools/yarn-install`](../tools/yarn-install) を利用することで、node.js と yarn のインストールも含めた yarn パッケージがインストールできます。

```console
$ tools/yarn-install
```

この処理では `~/.bashrc` にコマンドのパス追加処理が加えられますが、初めてインストールした直後ではパスが通っていません。いちど `source ~/.bashrc` を実行するか、シェルに再ログインしてください。

### node.js

node.js のバージョンは [nvm](https://github.com/creationix/nvm) を利用しています。`.nvmrc` ファイルに記述されたバージョンでインストールされます。`.nvmrc` が更新された後は nvm から利用する node.js バージョンを指定してください。

```console
$ nvm install && nvm use
```

## フロントエンド開発用タスク

### `yarn start`

開発用サーバーの実行を始めます。開発用サーバーは開発サイトをプロクシ表示します。ポートは `3000` が割り当てられ、 [http://dev13.hituji.jp:3000/](http://dev13.hituji.jp:3000/) などの URL でアクセスできます。

ソースコードの変更を検知してブラウザーの再読み込みを行います。クライアント向けスクリプトはプロクシサーバー上から提供されます。

HTTPS アクセスで検証を行いたいときはオプションを追加します。

```console
$ yarn start -- --https
```

証明書の例外を認証することで [https://dev13.hituji.jp:3000/](https://dev13.hituji.jp:3000/) からアクセスすることができます。


### `yarn test`

すべてのテストを実行します。特定のファイルパターンのみ実行したいときは `--` のあとに正規表現パターンを記述します。


### `yarn watch:test`

変更を検知してテストを実行します。開発時に便利です。


### `yarn build`

クライアント向けスクリプトを生成します。`hituji-public/dist` に生成されます。


### `yarn eslint`

ソースコードの検査を行います。このコマンドで一切のエラーや警告が出ないようにソースコードを書くようにしてください。


### `yarn deploy`

Firebase 関連のデータをデプロイします。トークンを環境変数 `FIREBASE_TOKEN` に指定する必要があります。取得方法は[Firebase の導入方法の GitHub Wiki](https://github.com/hituji-inc/hituji/wiki/Firebase-の導入方法#デプロイトークン)を参考にしてください。

デプロイ先プロジェクトを `--project <PROJECT_ID>` 引数に指定する必要があります。または `yarn firebase use <PROJECT_ID>` で規定値を設定できます。開発用のプロジェクト ID をあらかじめ指定しておくとよいでしょう。

本番サイト用のプロジェクト ID は `production` 、ステージングサイト用のプロジェクト ID は `staging` というエイリアスが利用できます。これらは [`.firebaserc`](../.firebaserc) で定義されています。

例としてステージング環境へのデプロイは次のようになります。

```console
$ FIREBASE_TOKEN=1/XXXXXXXXXXXXXXXXXXX yarn deploy -- --project staging
```

## エンドツーエンドテスト用タスク

あらかじめ[エンドツーエンドテストの実行マシンの設定](https://github.com/hituji-inc/hituji/wiki/エンドツーエンドテスト#実行マシンの設定)を行っておいてください。

### `yarn test:e2e`

**デスクトップ向け**画面のテストを開発環境のサイトに対して実行します。

### `yarn test:mobile:e2e`

**モバイル端末向け**画面のテストを開発環境のサイトに対して実行します。

### `yarn staging:test:e2e`

デスクトップ向け画面のテストを**ステージングサーバーのサイト**に対して実行します。

### `yarn staging:test:mobile:e2e`

モバイル端末向け画面のテストを**ステージングサーバーのサイト**に対して実行します。

#### `yarn selenium:install`

**Selenium サーバー**アプリケーションと各種ブラウザの WebDriver をインストールします。すでにインストール済みのものは削除され、再度インストールが行われます。

次のような `Could not write` エラーが出たときは、このコマンドで再インストールを試みてください。

```console
A service failed in the 'onPrepare' hook
Error: Could not write to /Volumes/dev/app/hituji/e2e-test/selenium/chromedriver/2.36-x64-chromedriver.zip
```

#### `yarn selenium:start`

インストールされた Selenium サーバーを起動します。

いくつかログが出ますが、`Selenium started` と表示されたら成功です。停止は `Ctrl-C` です。

### `yarn selenium:repl`

[WebdriverIO の REPL](http://webdriver.io/guide/usage/repl.html)を開始します。

実行前には Selenium サーバーを起動しておいてください。
