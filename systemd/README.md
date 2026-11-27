# systemd
systemdは、Linuxの **起動処理とサービス（デーモン）を一手に管理する仕組み** です。
「OS起動時にプログラムを自動で立ち上げる」「落ちたら自動で再起動する」「ログをまとめて見る」といった運用の土台を提供します。

## トピック一覧
| # | ノート | 内容 |
--- | --- | ---
1 | [01_systemdとは](01_systemdとは.md) | systemdの基本
2 | [02_Unitファイル](02_Unitファイル.md)　| service / timer / target / socket などUnitの概念
3 | [03_systemctlコマンド](03_systemctlコマンド.md) | start / enable / status など必須操作
4 | [04_journalctl](04_journalctl.md) | ログの確認・絞り込み・永続化
5 | [05_ROS2をsystemdで起動](05_ROS2をsystemdで起動.md) | ロボット起動をsystemd化する実践例