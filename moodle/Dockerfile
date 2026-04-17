FROM debian:12-slim

RUN apt-get update \
 && apt-get install -yy php apache2 wget php-ctype php-curl php-dom php-gd php-iconv php-intl php-json php-mbstring php-simplexml php-xml php-zip php-pgsql

RUN wget -O - https://download.moodle.org/download.php/direct/stable501/moodle-latest-501.tgz | tar xz -C /var/www

COPY 000-default.conf /etc/apache2/sites-available/000-default.conf
COPY php.ini /etc/php/8.2/apache2/php.ini

EXPOSE 80

ENV APACHE_RUN_USER=www-data \
    APACHE_RUN_GROUP=www-data \
    APACHE_PID_FILE=/var/run/apache2/apache2.pid \
    APACHE_RUN_DIR=/var/run/apache2 \
    APACHE_LOCK_DIR=/var/lock/apache2 \
    APACHE_LOG_DIR=/var/log/apache2 \
    LANG=C

CMD ["apache2", "-DFOREGROUND"]
