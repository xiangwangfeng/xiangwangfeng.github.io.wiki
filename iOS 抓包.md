# iOS 抓包

## 前置条件

* `iOS` 设备一台 (iPhone/iPad)
* `mac` 电脑一台
* `mac` 电脑预装 [Wireshark](https://www.wireshark.org/download.html)

## 抓包流程

* 将 `iOS` 设备与电脑通过数据线连接
* 通过 `iTunes` 获取 `iOS` 设备的 `UUID`
* 启动 `Terminal`
* 输入 `rvictl -s UUID` (`UUID` 是第二步中获取的设备 `UUID` 值)
* 成功后将看到 `Starting device UUID [SUCCEEDED] with interface rvi0`
* 在 `Terminal` 中输入 `ifconfig -l`，将可以看到 `rvi0` 这么一个虚拟网卡 (如果失败，尝试其他虚拟网卡名)
* 在 `Terminal` 中输入 `sudo tcpdump -i rvi0 -w packet.pcap`
* 正常运行后将启动 `tcpdump` 抓取 `iOS` 设备上的网络请求，此时使用 `iOS` 设备正常操作即可
* 在操作结束后，回到 `Terminal`，输  `command + C` 以停止抓包
* 结束后，使用 `Wireshark` 查看 `packet.pcap`


## 备注

在创建完毕虚拟网卡后，也可以通过 `Wireshark` 直接选择对应虚拟网卡抓包即可


