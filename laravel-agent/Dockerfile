#Dockerfile

# grab the ssh-agent for Jenkins
FROM jenkins/ssh-agent:jdk21

# change to root for root-permitted commands
USER root

# install dependencies for laravel
RUN apt update && \
    apt install -y \
    php \
    php-xml \
    php-mbstring \
    php-curl \
    php-fileinfo \
    php-zip \
    npm \
    curl && \
    rm -rf /var/lib/apt/lists/*

# grab composer from the official image
COPY --from=composer:2.9 usr/bin/composer /usr/local/bin/composer

# change back to user Jenkins
USER jenkins

# verify
RUN composer --version
