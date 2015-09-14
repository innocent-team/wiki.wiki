# 基本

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