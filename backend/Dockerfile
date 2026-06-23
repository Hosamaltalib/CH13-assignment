FROM php:8.2-apache

# Install required system packages for Composer (unzip, libzip-dev)
RUN apt-get update && apt-get install -y \
    unzip \
    libzip-dev \
    && rm -rf /var/lib/apt/lists/*

# Install PHP extensions (PDO MySQL and Zip)
RUN docker-php-ext-install pdo_mysql zip

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Copy the application
COPY . /var/www/html

# Install dependencies
RUN composer install --no-dev --optimize-autoloader

# Change Document Root to public folder
RUN sed -i 's!/var/www/html!/var/www/html/public!g' /etc/apache2/sites-available/000-default.conf

# Enable Apache mod_rewrite (required for Slim framework routing)
RUN a2enmod rewrite

RUN echo "<Directory /var/www/html/public>\nAllowOverride All\n</Directory>" >> /etc/apache2/apache2.conf