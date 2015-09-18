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
ほんで`redis-server`で起動する。  
`/etc/redis/redis.conf`に色々設定する。  
[和訳](https://github.com/tokuhy/conf-jp/blob/master/redis.2.8.x.conf)があるのでコレを読んだら良い？  
## Rubyでの利用
[redis-rb](https://github.com/redis/redis-rb)というのと[hiredis-rb](https://github.com/redis/hiredis-rb)というのがある。
後者は単体でも使えるけどインターフェースが悪い。両方reuiqreすると、インターフェースはredis-rbでバックエンドでhiredis使ってくれるらしいのでそうするのが一番賢いっぽい。  
その場合には`require 'redis/connection/hiredis'`が必要。  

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

中ではSETNXとかを使って実装されている