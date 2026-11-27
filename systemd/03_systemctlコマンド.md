# systemctlコマンド
## コマンドの全体像
```shell
制御系：start / stop / restart / reload
設定系：enable / disable / mask / unmask
確認系：status / is-active / is-enable / list-units / cat
反映系：daemon-reload
```
※反映系は原則`sudo`コマンドが必須
Unit名の`.service`は省略可能

## 起動・停止(今この瞬間の操作)
```shell
sudo systemctl start XXX.service                # 起動
sudo systemctl stop XXX.service                 # 停止
sudo systemctl restart XXX.service              # 再起動(stop -> start)
sudo systemctl reload XXX.service               # 設定の再読み込み(対応アプリのみ・無停止)
sudo systemctl reload-or-restart XXX.service    # reload化ならreload,不可ならrestart
sudo systemctl kill XXX.service                 # シグナル送信(SIGTERM)
sudo systemctl kill -s SIGKILL XXX.service      # 強制終了
```

## 自動起動の設定(次回OS起動時以降)
```shell
sudo systemctl enable  my_app.service           # 自動起動を有効化
sudo systemctl disable my_app.service           # 自動起動を無効化
sudo systemctl enable --now my_app.service      # 有効化＋今すぐ起動（よく使う）
sudo systemctl disable --now my_app.service     # 無効化＋今すぐ停止
sudo systemctl mask    my_app.service           # 完全封印（startもできなくする）
sudo systemctl unmask  my_app.service           # 封印解除
```

コマンド | 今 | 次回起動後
--- | --- | ---
`start` | 起動する | 起動しない
`enable` | 起動しない | 起動する
`enable --now` | 起動する | 起動する

## 状態の確認
```shell
systemctl status my_app.service                 # 状態＋直近ログ（最重要）
systemctl status my_app --no-pager -l           # 省略せず全文表示
systemctl is-active  my_app.service             # active / inactive を返す（スクリプト向き）
systemctl is-enabled my_app.service             # enabled / disabled を返す
systemctl is-failed  my_app.service             # 失敗しているか
```
status の読み方：
```log
● my_app.service - My Application
     Loaded: loaded (/etc/systemd/system/my_app.service; enabled; ...)
             ↑ Unitファイルの場所と enabled/disabled
     Active: active (running) since Mon 2026-11-24 09:00:00 JST; 5min ago
             ↑ 今の状態と稼働時間
   Main PID: 12345 (python3)
             ↑ メインプロセスのPID
     CGroup: /system.slice/my_app.service
             └─12345 /usr/bin/python3 /opt/my_app/main.py
             ↑ 配下のプロセス一覧（子プロセスも見える）

Nov 24 09:00:00 host python3[12345]: started.
             ↑ 直近のログ（続きは journalctl -u で）
```


## Unitファイルを変更したときの反映
```shell
sudo systemctl daemon-reload                    # Unitファイルの変更を読みだす(必須)
sudo systemctl restart my_app.service           # その後サービスを再起動
```
```shell
sudo systemctl edit my_app.service              # ドロップイン(部分上書き設定)を作成
sudo systemctl edit --full my_app.service       # Unit全体をコピーして編集
systemctl cat my_app.service                    # 実際に適用されている内容を確認
systemctl show my_app.service                   # 全パラメータを展開表示
```