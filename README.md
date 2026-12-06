# Slack AIエージェント

Notion・Google Calendar・KaggleをSlackから操作するアシスタントです。

## セットアップ

```sh
task sync
task init
```

1. [Slackマニフェスト](config/slack-manifest.json)でAppを作成・インストールし、
   Socket Modeを有効にして`connections:write`付きのAppトークンを発行します。
2. [.env.example](.env.example)を参考に、`.env`へトークンと許可するユーザー・チャンネル（DMを含む）・Notion・カレンダーを設定します。
   Notionの対象ページにはインテグレーションを接続します。
3. Googleのデスクトップ用OAuthクライアントJSONを`GOOGLE_CLIENT_FILE`のパスへ配置します。

```sh
task auth:google
task doctor:ai
task doctor
```

手動で起動する場合は `task run` を実行します。

## Linuxで常駐させる

systemdのユーザーサービスがSlack接続と定期通知を維持します。
[`kaggle-agent.service`](deploy/systemd/kaggle-agent.service) は、
`~/kaggle-agent` の `.venv` と `.env` を使います。
この場所で上のセットアップを済ませ、サービスを動かすユーザーでCodex CLIにログインしてください。
`codex` は `~/.local/bin` など、サービス定義の `PATH` から実行できる場所に置きます。
ファイルでKaggleを認証する場合は、そのユーザーの
`~/.local/share/kaggle-agent/credentials/kaggle/` に認証ファイルを置きます。
手動起動でも同じ認証先を使う場合は、
`.env` の `KAGGLE_CONFIG_DIR` にこのディレクトリの絶対パスを設定します。

別のマシンから切り替える場合は、先に移行元のBotを停止します。
SQLiteのバックアップ機能で停止後の `var/agent.sqlite3` をコピーし、移行先の同じ相対パスに配置してください。
これでジョブや送信済み通知の履歴を引き継げます。

```sh
cd ~/kaggle-agent
install -Dm600 deploy/systemd/kaggle-agent.service ~/.config/systemd/user/kaggle-agent.service
loginctl enable-linger "$(id -un)"
systemctl --user daemon-reload
systemctl --user enable --now kaggle-agent.service
systemctl --user status kaggle-agent.service
```

`enable-linger` により、ログイン前から起動し、ログアウト後も動作します。
接続状況は `journalctl --user -u kaggle-agent.service -n 30` で確認できます。
コードを更新したら `task sync` と `systemctl --user restart kaggle-agent.service` を実行します。
サービス定義も更新した場合は、再起動前に上記の `install` と `daemon-reload` を再実行してください。
