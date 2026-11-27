# systemd
## systemdとは
Linuxが起動した直後に再遺書のプロセス(PID1)として立ち上がり、その後すべてのサービス起動・停止・監視・ログ収集を担当するシステム管理の中核。
Ubuntu / Debian / Arch Linuxなど、現在の主要なLinuxディストリビューションはほぼ全てsystemdを採用している。

--- 

## systemdは以下のことが可能
- **自動起動**：OS起動時に指定したプログラムを立ち上げる
- **プロセス監視と自動再起動**：異常終了したら再起動(Restart=always)
- **依存関係の管理**：「ネットワークが繋がったら起動」などの順序制御
- **ログの一元管理**：標準出力/標準エラーを journald が回収
- **リソース制限**：CPU・メモリの上限設定（cgroups連携）
- **定期実行**：timer unit で cron 相当のジョブ
- **実行権限の分離**：どのユーザー・グループで動かすかを指定

## 用語
systemdの用語 | 意味
--- | ---
Unit(ユニット) | systemdが管理する対象の1つ(サービス・タイマー等)
daemon | バックグラウンドで常時動き続けて、必要なときに動くプログラム
service | 常駐プログラム(デーモン)を表すUnit
tareget | 複数Unitをまとめた"状態"
daemon-reload | Unitファイルの変更をsystemdに読み直させる操作
enable / disable | 自動起動の登録 / 解除
active / inactive / failed | 実行中 / 停止中 / 失敗で停止