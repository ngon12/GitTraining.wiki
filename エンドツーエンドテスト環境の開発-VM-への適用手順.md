WebdriverIO を使った新しいエンドツーエンドテスト環境を開発 VM に適用する手順の説明です。あらかじめ[Ansible のインストール](https://github.com/ngon12/GitTraining/wiki/Ansible-%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)を行っておいてください。

## 手順

すべてホストマシン上で行います。VM は起動しておいてください。

### 環境変数を設定

`HITUJI_DEVELOPMENT_MACHINE_IP` に開発 VM への IP を設定します。次のように、bash 上で `export` してください。`<ip_for_dev_vm>` は 開発 VM への IP に置き換えてください。

```console
$ export HITUJI_DEVELOPMENT_MACHINE_IP=<ip_for_dev_vm>
```

`~./bashrc` に記述しておいてもよいでしょう。

### `ansible-playbook` を実行

`ansible-playbook` コマンドで E2E サイトの構成を VM と実行（ローカル）マシンに適用します。

```console
$ ansible-playbook --inventory-file ansible/inventories/vmware/hosts.yml ansible/e2e.yml --ask-become-pass
```

実行マシンの `/etc/hosts` ファイルに E2E サイトへの IP を設定する処理があります。その際に `sudo` 権限が必要になるため `--ask-become-pass` オプションの追加によって、実行のはじめに訪ねるようにしてあります。`sudo` に必要なパスワードを求められますので入力してください。

```console
SUDO password:
```

`--ask-become-pass` オプションをなしに実行マシンでの `sudo` にパスワードが必要な状態で実行すると、次のようなエラーで止まってしまいます。

```console
TASK [e2e-host : エンドツーエンドテスト用サイトのホストのマーク] ***************************************************************
fatal: [127.0.0.1]: FAILED! => {"changed": false, "module_stderr": "sudo: a password is required\n", "module_stdout": "", "msg": "MODULE FAILURE", "rc": 1}
```

#### 接続確認

https://e2e-www.hituji.jp/ にアクセスして、物件や記事が何もないページが表示されたら構築成功です。

### （ステージングサーバーでテストを実行する人のみ）ステージングサーバーの E2E サイト hosts の適用

ホスト設定のみを適用します。

```console
$ ansible-playbook --inventory-file ansible/inventories/staging/hosts.yml ansible/e2e.yml --ask-become-pass --tags hosts
```

#### 接続確認

https://e2e-staging-www.hituji.jp/ にアクセスして表示されたら適用が成功しています。ベーシック認証はほかのステージングサイトのものと同一です。