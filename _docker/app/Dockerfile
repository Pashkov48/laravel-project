FROM php:8.1-fpm

# Устанавливаем расширения PHP для MySQL (совместимые с 5.6)
RUN docker-php-ext-install mysqli pdo pdo_mysql

# Устанавливаем утилиты
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    mysql-client

# Настраиваем рабочую директорию
WORKDIR /var/www/html

# Настраиваем права
RUN chown -R www-data:www-data /var/www/html

# Устанавливаем таймзоны
RUN echo "date.timezone = Europe/Moscow" > /usr/local/etc/php/conf.d/timezone.ini
