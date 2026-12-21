R1C 802.11 capture appliance (OpenWrt 24.10.8, ramips/mt7620)

管理地址 : http://192.168.77.1  (DHCP 池 .100-.199, 无 LuCI/无 AP)
SSH      : ssh root@192.168.77.1   (首次无密码，建议先执行 passwd)
射频     : phy0 = MT7620 内置 2.4G (rt2800soc, mon0)
           phy1 = MT7612E 5G (mt76x2e, mon1)

常用命令
--------
capctl status                 查看接口/信道/驱动
capctl diag                   打印 phy 支持能力（确认 monitor）
capctl chan 2g 6              2.4G 定信道 6 (HT20)
capctl chan 5g 149 80         5G 定信道 149, 80MHz
capctl hop 2g all 200         2.4G 全信道跳频, 每信道 200ms
capctl file 2g /tmp/a.pcap 30 抓 30 秒存 /tmp（内存，注意大小）
capctl stream 2g 'type mgt'   输出 pcap 到 stdout，给 PC 端 SSH 管道

PC 端（Windows cmd，不是 PowerShell；PowerShell 的管道会破坏二进制）
--------------------------------------------------------------------
ssh root@192.168.77.1 "capctl stream 2g" | "C:\Program Files\Wireshark\Wireshark.exe" -k -i -

或用 Wireshark 自带 SSH remote capture：主机 192.168.77.1 用户 root
抓包命令 tcpdump -i mon0 -s 0 -U -w -

解密（PC 上 tshark）
--------------------
WPA2-PSK:
  tshark -r cap.pcap -o wlan.enable_decryption:TRUE ^
         -o "uat:80211_keys:\"wpa-pwd\",\"密码:SSID\""
WPA3-SAE: 同样填密码，但 pcap 必须包含 SAE 握手帧（抓包前让设备重连一次）

注意
----
- mon0/mon1 创建后射频不再发 beacon，也不能同时当 AP 用（单射频单信道）
- 5G 若频道受限：iw reg set CN 后再 capctl chan 5g <ch>
- /tmp 是内存盘（约 50MB 可用），长抓包请插 U 盘挂 /mnt/sda1
