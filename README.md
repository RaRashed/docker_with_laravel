# Laravel environment local
APP_ENV=local
APP_PORT=8000

# Database config
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=docker_test
DB_USERNAME=root
DB_PASSWORD=root

# Docker environment overrides
LARAVEL_PORT=8000
MYSQL_PORT=3306


#Live server

APP_ENV=live
APP_PORT=9000

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=live_db
DB_USERNAME=live_user
DB_PASSWORD=securepassword

LARAVEL_PORT=9000
MYSQL_PORT=3307

#Local 
docker-compose up --build

#Production
docker-compose up -d --build
