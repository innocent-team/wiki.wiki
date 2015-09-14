LinuxサーバーHACKSより

不要サービスの静止
=
 - portmap, rpc.mountd, rpc.nfsd
  - NFS関連らしい。
 - smbd, nmbd
  - samba関連
 - automaount
  - 外部ストレージの自動マウントだけど鯖には不要そう
 - named
  - DNSサービスを提供してない限り不要
 - lpd
  - 印刷
 - inetd
  - デーモン管理デーモン？
  - grep -v ^# /etc/inetd.conf　とかで関連するサービスがわかるらしい。適当にコメントアウトして問題なさそうなら消して良い
 - telnet,rlogin, rexec, ftp
 - finger, comsat, chargen, echco, identd

`/etc/rc.d/init.d/service stop`とか/etc/inetd.confファイルから削除するかする。再起動時に立ち上がらないように/etc/rc.d/から関連ファイルを削除する。

systemdとかになってるとこのあたりのことも変わってくるのかしら（要検証）。
あと適当にベンチマーカーにniceとかするといい気もする（適当）

カーネルパラメータ系
=
以下の2エントリから参照  
http://qiita.com/cubicdaiya/items/235777dc401ec419b14e  
http://kazeburo.hatenablog.com/entry/2014/10/14/170129  
結構怪しいので適当にググったりしたほうがいいかも。
```
net.core.somaxconn=32768　#TCP接続要求キューイング数（だと解釈した）
net.core.netdev_max_backlog=32768 # ：パケット受信時にキューにつなぐことのできるパケットの最大数
net.ipv4.tcp_max_syn_backlog=32768 #SYNに対するSYN/ACKの応答待ちに使うソケットの最大数
net.ipv4.tcp_tw_recycle=1 #TIMEWAIT状態のコネクションを使いまわすフラグ
#↑注意が必要なパラメータの模様。　参照: http://d.hatena.ne.jp/pullphone/20120511/1336722675
net.ipv4.tcp_tw_reuse=1 #recycleとの違いがわからん……
net.ipv4.tcp_fin_timeout=10　#TIMEWAITの猶予時間
net.core.rmem_max  = 16777216
net.core.wmem_max  = 16777216
net.ipv4.tcp_rmem  = 4096 349520 16777216 #受信用ウィンドウ・サイズの最大値　min. default, max
net.ipv4.tcp_wmem  = 4096 65536 16777216 #送信用ウィンドウ・サイズの最大値　min, default, max
net.ipv4.ip_local_port_range= 10000 65535 #localportの幅　使用するアプリケーションの使用ポートと重複しないように注意
net.ipv4.tcp_timestamps = 0 #tcpのtimestamps機能を使用するかのフラグ。上のrecycleの問題と関連があるらしい？

net.ipv4.tcp_max_tw_buckets = 2000000 #システムが同時に保持する time-wait ソケットの最大数
```

参考になりそうなエントリたち(TODO:厳選と簡単な内容くらいは踏まないでもわかるように書いとく)

http://alpha-netzilla.blogspot.jp/2012/12/parameter-kernel.html  
http://ebookfan.mobi/web/dev/linux/linux-kernel-tuning.html  
http://ora.geo.jp/?p=465  
http://dev.ariel-networks.com/Members/inoue/network-tuning/  
http://netbuffalo.doorblog.jp/archives/4048147.html
http://qiita.com/kuni-nakaji/items/c07004c7d9e5bb683bc2
http://qiita.com/timwata/items/e4a0b0324c8a103a8d8e

このあたりの異常検知、`/var/log/message`を見るとよいらしい。そういえばnginxとかアプリのログばっかりでシステムのログ全然見てなかったなあと。