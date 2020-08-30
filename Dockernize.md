## docker-compose

なにか困ったら `docker-compose rm -f`!

### Volume

- COPY が使えないので volume で指定する
- WSL2 では Permission denied で怒られるので他の OS と共通に使うことを考えると使わないほうが良い
- mac だと volume が遅いので `:delegated` つける

### isucon9 予選での例

```yaml
version: '3'
services:
  mysql:
    image: "mysql:5.7"
    environment:
      MYSQL_DATABASE: isucari
      MYSQL_RANDOM_ROOT_PASSWORD: "true"
      LANG: "C.UTF-8"
    ports:
      - "3306:3306"
    volumes:
      - "./sql/00_create_database.sql:/docker-entrypoint-initdb.d/00_create_database.sql"
      - "./sql/01_schema.sql:/docker-entrypoint-initdb.d/01_schema.sql"
      - "./sql/02_categories.sql:/docker-entrypoint-initdb.d/02_categories.sql"
      - "./sql/03_docker.sql:/docker-entrypoint-initdb.d/03_docker.sql"
      - "./sql/initial.sql:/docker-entrypoint-initdb.d/initial.sql"
  app:
    build:
      context: .
      dockerfile: ./Dockerfile.app
    ports:
      - "8000:8000"
    depends_on:
      - mysql
    environment:
      MYSQL_USER: isucari
      MYSQL_PASS: isucari
      MYSQL_DBNAME: isucari
      MYSQL_HOST: mysql
```