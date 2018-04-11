`hituji-provision` は Ansible による仮想マシンの構成を管理するリポジトリーです。

ホストマシンに Ansible をインストールしてから利用してください。

## Ansible のインストール

[公式ドキュメント](http://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html) に従ってインストールしてください。macOS では Homebrew からインストールするのと簡単です。

## デバッグ

### 接続性チェック

設定したいホストにつながるかどうかは `ping` でチェックする

```console
$ ansible -i vmware-hosts.yml all -m ping
staging | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}
dev | SUCCESS => {
    "changed": false, 
    "ping": "pong"
}
```