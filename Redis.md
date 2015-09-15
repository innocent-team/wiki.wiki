# 基本
読む: http://redis.shibu.jp/  
 - インストール
Debian系: `sudo apt-get installl redis-server`  
CentOS系:

```
wget http://dl.fedoraproject.org/pub/epel/6/x86_64/redis-2.4.10-1.el6.x86_64.rpm
rpm -ivh redis-2.4.10-1.el6.x86_64.rpm
chkconfig redis on
```
## Rubyでの利用
[redis-rb](https://github.com/redis/redis-rb)というのと[hiredis-rb](https://github.com/redis/hiredis-rb)というのがある。後者のほうが早いのと別に依存関係ないっぽいので後者を使えば良さそう。同時に利用もできるらしい（hiredisのREADME参照)
と思ったけどhiredis、あんまりインターフェースが良くない。。。速度は6倍くらい違うらしいけど。

## 使えるデータ構造

- 文字列
- リスト
- セット
- ソート済みセット
- ハッシュ

# リスト処理

一度に大量にpushとかする場合はMULTIを使う(他のプロセスに割り込まれない、失敗したら全部の処理が行われない)

# ロック

rubyならredis-lockを使うと良い
[redis-lock](https://github.com/PatrickTulskie/redis-lock)