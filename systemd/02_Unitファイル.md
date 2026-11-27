# Unitファイル
## Unitファイルとは
systemdに「何を・いつ・どうやって動かすか」を伝えるための設定ファイル
## ファイルの配置場所
パス | 用途 | 優先度
--- | --- | ---
/etc/systemd/system/ | 管理者が自作するUnit(基本はここ) | 高
/run/systemd/system/ | 実行時に動的生成されるUnit | 中
/lib/systemd/system/  (usr/lib/systemd/system/) | パッケージが提供する公式Unit | 低
~/.config/systemd/user/ | ユーザ単位のUnit | -

## Unitファイルの種類
Unit種類 | 説明 | 具体例
--- | --- | ---
`.service` | サービスデーモンの起動・停止定義 | `nginx.service` / `ssh.service`
`.socket` | ソケットを監視して必要時にサービスを起動(socket activation) | `cups.socket`
`.timer` | cronの代替機能、定期実行 | `backup.timer`
`.target` | 複数サービスの集合 | `multi-user.target`
`.mount` | マウントポイント定義 | `data.mount`
`.device` | ハードウェアデバイス管理 | `sys-devices-XXX`(デバイス階層に応じて自動実行されるUnit)
`.path` | ファイル変更を監視して実行する | `XXX.path`
`.slice` | cgroupによるリソース配分グループ | `machine.slice`
`.scope` | 外部で起動したプロセス群の管理 | `session.scope`

## Unitファイル例
例：`/etc/systemd/system/my_app.service`
```ini
[Unit]
Description=My Application
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<USER_NAME>
WorkingDirectory=/opt/my_app
ExecStart=/usr/bin/python3 /opt/my_app/main.py
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

## [Unit]セクション - Unitの説明と依存関係
項目 | 意味
--- | ---
`Description=` | 人間向けの説明(statusに表示される)
`Documentation=` | ドキュメントのURL/manページ
`After=` | 順序：指定Unitの後に起動する
`Before=` | 順序：指定Unitの前に起動する
`Requires=` | 依存：指定Unitが必須(失敗するとこのUnitも停止)
`Wants=` | 依存(弱)：あると良い(失敗してもこのUnitは起動)
`BindsTo=` | Requiresより強い結合(相手が失敗したら必ず停止)
`Conflicts=` | 同時に起動できないUnit
`ConditionPathExists=` | 指定パスが無ければ起動しない(条件付き起動)

## [Service]セクション - 何をどう動かすか
### 実行コマンド
項目 | 意味
--- | ---
`ExecStart=` | 起動コマンド(必須)。絶対パスで書く
`ExecStartPre=` | 起動前に実行する処理(準備・待機など)
`ExecStartPort=` | 起動後に実行する処理
`ExecStop=` | 停止時のコマンド(省略時はSIGTERM送信)
`ExecReload=` | `systemctl reload`時コマンド

### 実行環境
項目 | 意味
--- | ---
`Type=` | 起動完了の判定方法(`simple`/`forking`/`oneshot`/`notify`/`dbus`/`idle`)
`User=` / `Group=` | 実行ユーザ・グループ(省略時はroot)
`WorkingDirectory=` | 作業ディレクトリ
`Environment=` | 環境変数を直接指定(`Environment=KEY=value`)
`EnvironmentFile=` | 環境変数をファイルから読み込む(~前置で存在しなくても無視)
`UMask=` | ファイル作成時のパーミッションマスク

### 再起動・監視
項目 | 意味
--- | ---
`Restart=` | `no` / `always` / `on-failure` / `on-abnormal` / `unless-stopped`
`RestartSec=` | 再起動までの待ち秒数（既定100ms）
`StartLimitIntervalSec=` / `StartLimitBurst=` | 短時間の連続再起動を打ち切る閾値
`TimeoutStartSec=` / `TimeoutStopSec=` | 起動/停止のタイムアウト
`KillSignal=` | 停止時に送るシグナル（既定 SIGTERM
`KillMode=` | `control-group`（既定/配下全部） / `process` / `mixed`

`Restart=always`常駐サービスはこれを指定

### ログ
項目 | 意味
--- | ---
`StandardOutout=` | `journal`(既定) / `null` / `file:/path/to.log` / `append:/path`
`StandardError=` | 同上
`SyslogIdemtifier=` | journalでの識別名(`journal -t 名前`で絞れる)

### リソース制限(任意)
項目 | 意味
--- | ---
`MemoryMax=` | メモリ上限
`CPUQuota=` | CPU使用量の上限
`LimitNOFILE=` | ファイルディスクリプタ上限
`Nice=` | 優先度(小さいほど優先)

## [Install]セクション - 自動起動の登録先
項目 | 意味
--- | ---
`WantedBy=` | `enable`時にこのtargetの依存に追加される(通常 `multi-user.target`)
`RequiredBy=` | WantedByの強い版
`Alias=` | 別名を付ける
[Install]が無いUnitは`enable`できない(`start`は可能)。自動起動したい場合は必須