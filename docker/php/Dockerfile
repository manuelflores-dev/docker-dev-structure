# Imagen base PHP-FPM
FROM php:7.3-fpm

# ==============================
# 1️⃣ Instalar dependencias del sistema y extensiones PHP
# ==============================
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    curl \
    libzip-dev \
    libicu-dev \
    libonig-dev \
    libxml2-dev \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    && docker-php-ext-configure gd --with-freetype-dir=/usr/include/ --with-jpeg-dir=/usr/include/ \
    && docker-php-ext-install \
        pdo \
        pdo_mysql \
        mysqli \
        zip \
        intl \
        mbstring \
        bcmath \
        soap \
        gd \
    && docker-php-ext-enable \
        pdo_mysql \
        mysqli \
        zip \
        intl \
        mbstring \
        bcmath \
        soap \
        gd \
    && rm -rf /var/lib/apt/lists/*


# ==============================
# 2️⃣ Instalar Composer (desde imagen oficial)
# ==============================
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# ==============================
# 3️⃣ Instalar Xdebug compatible con PHP 7.3
# ==============================
RUN pecl install xdebug-2.9.8 \
    && docker-php-ext-enable xdebug

# ==============================
# 4️⃣ Instalar Node.js + utilidades frontend
# ==============================
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y nodejs \
    && npm install -g sass terser \
    && npm cache clean --force

# ==============================
# 5️⃣ Copiar configuración personalizada de PHP
# ==============================
COPY ./php.ini /usr/local/etc/php/conf.d/custom.ini

# ==============================
# 6️⃣ Directorio de trabajo dentro del contenedor
# ==============================
WORKDIR /var/www/html

# ==============================
# 7️⃣ Exponer el puerto de PHP-FPM
# ==============================
EXPOSE 9000

# ==============================
# 8️⃣ Comando por defecto
# ==============================
CMD ["php-fpm"]
