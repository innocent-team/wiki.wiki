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