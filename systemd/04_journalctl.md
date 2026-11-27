# journalctl
## journalctlとは
systemdの一部である`systemd-journald`が、各サービスの標準出力・標準エラー・カーネルログをまとめてバイナリ形式で蓄積する。それを読むのが`journalctl`。
```
my_app.service  ┐
sshd.service    ┿➜ systemd-journald -> journalctl で閲覧・検索
カーネルログ     ┘
```
## 確認コマンド
```shell
journalctl -u my_app.service                    # サービスログ
journalctl -u my_app -e                         # 末尾から表示
journalctl -u my_app -f                         # リアルタイム追跡
journalctl -u my_app -n 100                     # 最新100行
journalctl -p err                               # エラー以上のみ
journalctl -p warning -u my_app                 # 警告以上＋サービス指定
journalctl -k                                   # カーネルログのみ(dmesg相当)
```
### 優先度
値 | レベル	| 意味
--- | --- | ---
0 | emerg | システム使用不可
1 | alert | 即対応が必要
2 | crit | 致命的
3 | err | エラー
4 | warning	| 警告
5 | notice | 通常だが重要
6 | info | 情報
7 | debug | デバッグ

