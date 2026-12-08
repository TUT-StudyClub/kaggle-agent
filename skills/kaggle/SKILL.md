---
name: kaggle
description: Kaggle CLIによるコンペ・Dataset・Notebook・Model・Discussion・Benchmarkの検索、閲覧、取得と管理者限定の変更。
---

# Kaggle CLI

## コマンドの選択

- 操作名が分からなければ、`kaggle.help`に`command=""`を渡して一覧を取得する。
  `command`には`datasets list`のように、グループ名からサブコマンドまで含む一覧上の操作名を指定する。
- 引数が分からなければ、操作名を指定して`kaggle.help`で確認する。
  `arguments`には、その操作で使えるフラグと値を`["--search", "titanic", "--format", "json"]`
  のように配列で渡す。
- 入力エラー時は`observations`に返る`kaggle_help`を使ってコマンドや引数を修正する。

## 調査と取得

- `kaggle.read`で必要な情報を取得する。一覧に含まれない情報が必要なら、対象を絞って詳細を取得する。
- コンペのデータ概要は、対象コンペの`competitions files`を取得して説明する。
  `competitions pages list`の`--content`で説明も取得し、何を入力・予測するデータか、
  配布ファイルの役割・サイズなどを質問に合わせて短くまとめる。
  `competitions pages list`のコンペ指定は`--competition`を使う。
  取得したファイル一覧だけで行数・列名・サンプル内容を推測しない。
- 上位チームの手法を聞かれたら、対象が会話にない場合はCompetition DBを読み、`Status = Active`の行の
  Kaggle URLからコンペのslugを確認する。対象が特定できない場合はKaggleを呼ぶ前に確認する。
  - 順位とチーム名は`competitions leaderboard`の`["コンペのslug", "--show", "--format", "json"]`で確認する。
  - 解法の候補は`competitions topics list`の`["コンペのslug", "--sort-by", "top", "--format", "json"]`
    で取得する。`top`は投稿の評価順なので、チーム順位はリーダーボードや投稿本文で確認する。
    次のページは`--page`で取得する。
  - 解法は公開されたDiscussion・Notebookの本文で確認する。本文で確認できた手法を、チームや順位と
    結び付けられる範囲で説明する。公開Web検索が使える場合は、コンペの公開名やslugで追加の解法を調べられる。
- Discussionの投稿本文は、一覧の数値IDを`competitions topics show`に渡し、既定のテキスト形式で取得する。
  例は`["123456", "--page-size", "1"]`。`--page-size`はコメント数を指し、JSON形式では投稿本文が省略される。
- 残り提出回数は`competitions submission-limits`を`["コンペのslug", "--json"]`で取得し、
  `numAllowedNow`（SDK名`num_allowed_now`）をそのまま答える。
  この値は認証アカウントが所属するチームの現在の残数であり、提出履歴からの見積もりや
  「通常は1日5回」といった仮定で代用しない。対象が会話で分かっていれば聞き直さない。
- Kaggleの提出枠の「今日」はUTC基準（日本時間では毎日9:00に切り替わる）。
  日本の午前0時で提出履歴を数え直さない。残り回数だけを聞かれたときは、その回数だけを返す。
  日次枠のリセット時刻を聞かれたときは日本時間の9:00として答える。
- 提出履歴や締切の日時は、KaggleのUTC時刻を日本時間へ変換して伝える。
  明示されたUTCオフセットがある場合はその値を使う。SDKがUTCの`Z`を省略して表示した
  日時を日本時間として読まない。履歴が必要なときは`--format json`を使う。
- `kernels logs`は1回の取得に使う。実行が終わっていなければ、その状態を説明する。
- 取得先はPythonがジョブごとに分離する。`--path`・`--wp`・`--output`を指定しない。
  返された`files`はKAGGLE_WORKSPACEからの相対パス。ファイルの取得とSlack添付は別であり、
  ローカルに保存しただけで「Slackに送信した」と報告しない。
- `datasets metadata`は通常は閲覧だが、`--update`を付けると変更なので`kaggle.write`が必要。

## 作成・実行・更新・提出・公開・削除

- `resources.kaggle_may_write=true`の依頼者だけが`kaggle.write`を利用できる。
- 非公開のNotebook実行・Dataset更新・Model作成、ローカルのメタデータ初期化、
  アップロード、コンペのホスト管理も変更操作に含む。
- Notebook実行は`kernels push`、コンペへの提出は`competitions submit`を使う。
  公開状態はアップロード元のメタデータにも依存する。推測で公開状態を決めない。
- 変更は既存のSlack承認を受けてからPythonが実行する。本人の依頼でも承認は省略しない。
- 作業ファイルは運用者がKAGGLE_WORKSPACE内に配置する。パスはそのディレクトリ基準。
  例: `competitions submit`の`arguments`は
  `["titanic", "--file", "owner/submission.csv", "--message", "baseline"]`。
- 同期の`--wait`・ログの`--follow`・アーカイブの自動展開は使わない。
  起動・受付と実行完了を区別し、必要なら別の状態確認操作を使う。
- 成否が不明な変更は再実行しない。実行結果を確認してから別の依頼として扱う。

認証・設定変更・トークン表示はSlack経由では扱わない。
公式CLI: <https://github.com/Kaggle/kaggle-cli/tree/main/docs>
