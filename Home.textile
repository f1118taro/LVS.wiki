■現状
# ipvsadm -Ln
IP Virtual Server version 1.2.1 (size=4096)
Prot LocalAddress:Port Scheduler Flags
  -> RemoteAddress:Port           Forward Weight ActiveConn InActConn
TCP  192.168.0.111:3306 wrr
  -> 192.168.0.102:3306           Route   10     24         8098
  -> 192.168.0.103:3306           Route   10     16         8109
  -> 192.168.0.104:3306           Route   10     28         8101
  -> 192.168.0.105:3306           Route   10     24         8103
TCP  192.168.0.112:3306 wrr
  -> 192.168.0.106:3306           Route   10     0          0


■重みの変更
# ipvsadm -e -t [VIPアドレス]:[ポート] -r [リアルアドレス]:[ポート] -g -w [重み]
 
例
# ipvsadm -e -t 192.168.0.111:3306 -r 192.168.0.105:3306 -g -w 1

■ノードの切り離し
# ipvsadm -e -t [VIPアドレス]:[ポート] -r [リアルアドレス]:[ポート] -g -w 0
 
例
# ipvsadm -e -t 192.168.0.111:3306 -r 192.168.0.105:3306 -g -w 0

■設定の保存 ※ちゃんと動いたり動かなかったり
# ipvsadm --save > /tmp/ipvsadm_save.txt

■設定の復元 ※ちゃんと動いたり動かなかったり
# ipvsadm --restore < tmp/ipvsadm_save.txt