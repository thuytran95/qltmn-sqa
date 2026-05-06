FROM php:8.2-fpm-alpine3.20

# Cài đặt system dependencies
RUN apk add --no-cache \
    git \
    bash \
    curl \
    libpng-dev \
    oniguruma-dev \
    libxml2-dev \
    zip \
    unzip \
    libzip-dev \
    gnupg

# Cài đặt PHP extensions
RUN docker-php-ext-install \
    pdo_mysql \
    mbstring \
    exif \
    pcntl \
    bcmath \
    gd \
    xml

# Cài đặt Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www

# Copy ONLY composer files FIRST
COPY composer.json composer.lock ./

# Install WITHOUT running post-scripts
RUN composer install --no-dev --optimize-autoloader --no-scripts

# Copy ALL application files (including artisan, bootstrap/, etc.)
COPY . .

# NOW run post-autoload-dump scripts after everything is in place
RUN composer dump-autoload --optimize
RUN php artisan package:discover --ansi

ARG user=www-data
USER ${user}