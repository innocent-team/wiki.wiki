# キャッシュ例
 ```
location ~ ^(favicon.ico|/fonts|/js|/css) {
  expires max;
  add_header Pragma public;
  add_header Cache-Control "public, max-age=86400";
  etag off;
  gzip_static always;
  gunzip on; # optional
}
```

過去の例

https://github.com/innocent-team/isucon13/blob/d2ee626ac2d36db2a98a1f8781a2ed88dfe763c3/conf/etc/nginx/sites-enabled/isupipe.conf#L48-L52

https://github.com/innocent-team/isucon12q/blob/069156bd2fb0627464c779afce4974e1ee8b6fee/conf/nginx/sites-available/isuports.conf#L13-L19