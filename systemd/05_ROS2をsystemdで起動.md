# ROS2をsystemdで起動
## やりたいこと
ロボットの電源を入れたら、SSHで手打ちしなくてもROS2のノードが自動で立ち上がる状態にしたい。

## systemd化にするときの注意点
| 項目 | 内容 | 対策 |
| --- | --- | --- |
| 環境変数 | `source setup.bash`が効かない(.bashrcは読み込まれない) | ラッパースクリプトでsource |
| デバイス権限 | `/dev/ttyUSB*`にアクセスできない | `SupplementaryGroups=dialout` |
| 起動順序 | ネットワーク・USBデバイスが未準備 | `After=network-online.target` + デバイス待ち(タイムアウト付き) |
| 停止処理 | `ros2 launch`の子ノードが残る | `KillMode=control-group` + `TimeoutStopSec` |

## ラッパースクリプト
`/usr/local/bin/ros2_launch_wrapper.sh`

```bash
#!/bin/bash
set -e

# ROS2本体とワークスペースを読み込む
source /opt/ros/<ROS_VERSION>/setup.bash
source /home/<USER_NAME>/ros2_ws/install/setup.bash

# ROS2の通信設定
export ROS_DOMAIN_ID=7
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
# Jazzyでは ROS_LOCALHOST_ONLY は非推奨。LOCALHOST=ローカルのみ / SUBNET=同一サブネット(既定)
export ROS_AUTOMATIC_DISCOVERY_RANGE=SUBNET

# 引数で渡されたコマンドをそのまま実行（execでPIDを引き継ぐ）
exec "$@"
```

実行権限を付けて手動で確認する

```bash
sudo chmod +x /usr/local/bin/ros2_launch_wrapper.sh
/usr/local/bin/ros2_launch_wrapper.sh ros2 launch noid_lifter_mover bringup_robot.launch.py display_rviz2:=false
```

## デバイス名の固定(udevルール)
`ttyUSB0`は抜き差しで番号が変わるため、固定名を付ける。
`/etc/udev/rules.d/99-robot.rules`

```
# idVendor / idProduct / serial は `udevadm info -a -n /dev/ttyUSB0` で確認
SUBSYSTEM=="tty", ATTRS{idVendor}=="xxxx", ATTRS{idProduct}=="xxxx", ATTRS{serial}=="xxxx", SYMLINK+="robot_base", GROUP="dialout", MODE="0660"
```

```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

以降、`/dev/robot_base`で参照できる。

## serviceファイル: ロボット本体のbringup
`/etc/systemd/system/ros2-bringup.service`

```ini
[Unit]
Description=ROS2 Robot Bringup (noid_lifter_mover)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<USER_NAME>
Group=<USER_NAME>
SupplementaryGroups=dialout video
WorkingDirectory=/home/<USER_NAME>/ros2_ws
Environment=HOME=/home/<USER_NAME>
Environment=PYTHONUNBUFFERED=1

# デバイスが現れるまで待つ(最大60秒。無限ループ防止)
TimeoutStartSec=60
ExecStartPre=/bin/bash -c 'until [ -e /dev/robot_base ]; do sleep 1; done'

# RVizやGazeboはサービス化しない（GUIが必要なため）。display_rviz2:=falseを付ける。
ExecStart=/usr/local/bin/ros2_launch_wrapper.sh \
    ros2 launch noid_lifter_mover bringup_robot.launch.py display_rviz2:=false

Restart=on-failure
RestartSec=10
TimeoutStopSec=30
KillMode=control-group

[Install]
WantedBy=robot.target
```

`After=network-online.target`が機能するには、待機サービスが有効である必要がある。

```bash
# NetworkManager の場合
sudo systemctl enable NetworkManager-wait-online.service
# systemd-networkd の場合
sudo systemctl enable systemd-networkd-wait-online.service
```

## ノードのサービス化
`/etc/systemd/system/ros2-map-management.service`

```ini
[Unit]
Description=ROS2 map_management node
After=ros2-bringup.service
Requires=ros2-bringup.service
# bringupのrestartに追従
PartOf=ros2-bringup.service

[Service]
Type=simple
User=<USER_NAME>
Environment=HOME=/home/<USER_NAME>
ExecStart=/usr/local/bin/ros2_launch_wrapper.sh ros2 run map_management map_management_node
Restart=on-failure
RestartSec=5

[Install]
WantedBy=robot.target
```

> 注意: systemdの設定ファイルでは行末コメントは使えない(値の一部になる)。コメントは必ず別行に書く。

## 複数ノードをまとめて管理(target Unit)
ノードが多い場合、`.target` でグループ化すると一括操作できます。
各サービスは`WantedBy=robot.target`に統一し、`robot.target`だけを`multi-user.target`にぶら下げる。

`/etc/systemd/system/robot.target`
```ini
[Unit]
Description=Robot System (all ROS2 nodes)
Requires=ros2-bringup.service
Wants=ros2-map-management.service ros2-navigation.service ros2-rosbridge.service
After=ros2-bringup.service

[Install]
WantedBy=multi-user.target
```

## 有効化と起動

```bash
sudo systemctl daemon-reload
sudo systemctl enable robot.target
sudo systemctl start robot.target
```

`enable`すると、各サービスの`WantedBy=robot.target`に従ってシンボリックリンクが作られる。

## 操作・ログ確認

```bash
# 状態確認
systemctl status ros2-bringup
systemctl list-dependencies robot.target

# ログをリアルタイム表示
journalctl -u ros2-bringup -f

# 一括停止 / 再起動
sudo systemctl stop robot.target
sudo systemctl restart ros2-bringup
```

## 補足
- bringupが`Restart=on-failure`で復旧する際、`Requires`先の停止に伴ってmap-managementも止まる。復帰後に自動で再起動させたい場合は、map-managementを`Restart=always`にするか、`BindsTo`の利用を検討する。
- ラッパーに`set -u`を足すと、`setup.bash`内の未定義変数参照でエラーになるので付けない。
