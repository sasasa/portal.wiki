## 環境構築
git cloneの後
```
composer install
```
.env準備
```
APP_NAME=整体院ナビ
APP_ENV=local
APP_KEY=base64:OUPYua5LKMf6u+CoqOJjwW/XgeZss+Tp0itRWwPMpjM=
APP_DEBUG=true
APP_URL=http://localhost
LOG_CHANNEL=stack
#GOOGLE_MAP_KEY=ご自身のAPIキーを入れてください
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=portal
DB_USERNAME=root
DB_PASSWORD=
BROADCAST_DRIVER=log
CACHE_DRIVER=file
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=ご自身のNAMEを入れてください
MAIL_PASSWORD=ご自身のPASSWORDを入れてください
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=info@grow-up-jp.com
MAIL_FROM_NAME="${APP_NAME}"
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1
MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```

DB作成
```
$mysql -u root -p
CREATE DATABASE portal CHARACTER SET utf8;
GRANT ALL PRIVILEGES ON portal.* TO root@localhost IDENTIFIED BY '';
```

DB作成後のコマンド
```
php artisan migrate
php artisan csv:load
php artisan shop:load
php artisan db:seed --class=UsersTableSeeder
php artisan storage:link
```

管理者ログインページ
アプリ上でリンクを削除しているのでアドレスを直接指定する必要がある。
 * [管理者ログインページ](http://localhost/login_admin)