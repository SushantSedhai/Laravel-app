# Laravel Docker Setup Guide

Complete guide to setup a Laravel application with Nginx, MySQL using Docker Compose.

## Directory Structure

```
    Laravel-app/
    ├── Readme.md
    ├── app
    │   ├── Http
    │   ├── Models
    │   └── Providers
    ├── artisan
    ├── bootstrap
    │   ├── app.php
    │   ├── cache
    │   └── providers.php
    ├── composer.json
    ├── composer.lock
    ├── config
    │   ├── app.php
    │   ├── auth.php
    │   ├── cache.php
    │   ├── database.php
    │   ├── filesystems.php
    │   ├── logging.php
    │   ├── mail.php
    │   ├── queue.php
    │   ├── services.php
    │   └── session.php
    ├── database
    │   ├── database.sqlite
    │   ├── factories
    │   ├── migrations
    │   └── seeders
    ├── docker
    │   ├── nginx
    │   └── php
    ├── docker-compose.yml
    ├── laravel-README.md
    ├── package.json
    ├── phpunit.xml
    ├── public
    │   ├── favicon.ico
    │   ├── index.php
    │   └── robots.txt
    ├── resources
    │   ├── css
    │   ├── js
    │   └── views
    ├── routes
    │   ├── console.php
    │   └── web.php
    ├── storage
    │   ├── app
    │   ├── framework
    │   └── logs
    ├── tests
    │   ├── Feature
    │   ├── TestCase.php
    │   └── Unit
    ├── vendor
    │   ├── autoload.php
    │   ├── bin
    │   ├── brick
    │   ├── carbonphp
    │   ├── composer
    │   ├── dflydev
    │   ├── doctrine
    │   ├── dragonmantank
    │   ├── egulias
    │   ├── fakerphp
    │   ├── filp
    │   ├── fruitcake
    │   ├── graham-campbell
    │   ├── guzzlehttp
    │   ├── hamcrest
    │   ├── laravel
    │   ├── league
    │   ├── mockery
    │   ├── monolog
    │   ├── myclabs
    │   ├── nesbot
    │   ├── nette
    │   ├── nikic
    │   ├── nunomaduro
    │   ├── phar-io
    │   ├── phpoption
    │   ├── phpunit
    │   ├── psr
    │   ├── psy
    │   ├── ralouphie
    │   ├── ramsey
    │   ├── sebastian
    │   ├── staabm
    │   ├── symfony
    │   ├── theseer
    │   ├── tijsverkoyen
    │   ├── vlucas
    │   └── voku
    └── vite.config.js
```

## Prerequisites

- Docker installed on your system
- Docker Compose installed
- Basic understanding of Laravel

## Step-by-Step Setup Guide

### Step 1: Create Project Directory

```bash
mkdir laravel-project
cd laravel-project
```

### Step 2: Create Docker Directory Structure

```bash
mkdir -p docker/nginx
mkdir -p docker/php
```

### Step 3: Create Nginx Configuration

Create `docker/nginx/default.conf`:

```nginx
server {
    listen 80;
    index index.php index.html;
    server_name localhost;
    root /var/www/html/public;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

### Step 4: Create PHP Dockerfile

Create `docker/php/Dockerfile`:

```dockerfile
FROM php:8.2-fpm

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    curl \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    zip \
    unzip \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install PHP extensions
RUN docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath gd

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Set working directory
WORKDIR /var/www/html

# Set permissions
RUN chown -R www-data:www-data /var/www/html
```

### Step 5: Create Docker Compose File

Create `docker-compose.yml` in the project root:

```yaml
version: '3.8'

services:
  # Nginx Service
  nginx:
    image: nginx:alpine
    container_name: laravel_nginx
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./:/var/www/html
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - php
    networks:
      - laravel

  # PHP Service
  php:
    build:
      context: .
      dockerfile: docker/php/Dockerfile
    container_name: laravel_php
    restart: unless-stopped
    working_dir: /var/www/html
    volumes:
      - ./:/var/www/html
    environment:
      - DB_HOST=mysql
      - DB_PORT=3306
      - DB_DATABASE=laravel
      - DB_USERNAME=laravel_user
      - DB_PASSWORD=secret
    networks:
      - laravel

  # MySQL Service
  mysql:
    image: mysql:8.0
    container_name: laravel_mysql
    restart: unless-stopped
    ports:
      - "3306:3306"
    environment:
      MYSQL_DATABASE: laravel
      MYSQL_USER: laravel_user
      MYSQL_PASSWORD: secret
      MYSQL_ROOT_PASSWORD: root_secret
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - laravel

networks:
  laravel:
    driver: bridge

volumes:
  mysql_data:
    driver: local
```

### Step 6: Install Laravel (New Project)

If you're starting a new Laravel project:

```bash
# Build and start containers
docker-compose up -d

# Install Laravel in a temp directory
docker-compose exec php composer create-project laravel/laravel temp-laravel

# Move Laravel files to root (this will merge with existing files)
docker-compose exec php sh -c "mv temp-laravel/* temp-laravel/.* . 2>/dev/null || true"

# Remove temp directory
docker-compose exec php rm -rf temp-laravel

# Set permissions
docker-compose exec php chown -R www-data:www-data storage bootstrap/cache
docker-compose exec php chmod -R 775 storage bootstrap/cache
```

### Step 7: Configure Laravel Environment

Update your `.env` file with these database settings:

```env
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel_user
DB_PASSWORD=secret
```

### Step 8: Generate Application Key

```bash
docker-compose exec php php artisan key:generate
```

### Step 9: Run Database Migrations

```bash
docker-compose exec php php artisan migrate
```

### Step 10: Clear Cache (Optional)

```bash
docker-compose exec php php artisan config:clear
docker-compose exec php php artisan cache:clear
docker-compose exec php php artisan route:clear
```

## Accessing Your Application

- **Laravel App**: http://localhost:8080
- **MySQL Database**: localhost:3306


## License

This setup is open-source and free to use.