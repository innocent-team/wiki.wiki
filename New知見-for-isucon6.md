今年用

Mysqlslowdumpはもう使えない
まずオプションだけど、デフォルトの.cnfのslow_logのオプションは間違ってるので、

```
[mysqld]
slow_query_log = 1
slow_query_log_file = mysql-slow.log
long_query_time = 0.5 #slow query time
log-queries-not-using-indexes
```
をはりつける。
そんでｍｙｓｑｌdumpは使えないので[pt-digestなんちゃら](https://thinkit.co.jp/article/9617)を使う

### インストール

```
$ wget https://www.percona.com/downloads/percona-toolkit/2.2.17/deb/percona-toolkit_2.2.17-1_all.deb
$ sudo apt-get install perl libdbi-perl libdbd-mysql-perl libterm-readkey-perl libio-socket-ssl-perl libmysqlclient18 mysql-common libgdbm3 libnet-ssleay-perl perl-modules
$ sudo dpkg -i percona-toolkit_2.2.17-1_all.deb
```

不要と言われたパッケージは除けば良い
その後、

`pt-query-digest /path/to/slow.log`出くわしたやつをリダイレクトすれば良い。
