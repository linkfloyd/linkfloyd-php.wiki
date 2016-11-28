**Sistemi Güncelle**

    sudo apt-get update --fix-missing

**PHP >= 7.0 yükle**

    sudo apt-get install python-software-properties -y
    sudo add-apt-repository ppa:ondrej/php -y
    sudo apt-get update
    sudo apt-get install mysql-server php7.0 php7.0-mbstring php7.0-mcrypt php7.0-pdo php-xml git-core php7.0-curl php7.0-mysql

**NodeJS ve NPM Yükle**

    curl https://gist.githubusercontent.com/nicoayala/5425809/raw/085e2d3551210274895bf9997d677df7963ec265/node-and-npm-in-30s.sh|sh

**Composer kurulumu yap**

    php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
    php -r "if (hash_file('SHA384', 'composer-setup.php') === 'aa96f26c2b67226a324c27919f1eb05f21c248b987e6195cad9690d5c1ff713d53020a02ac8c217dbf90a7eacc9d141d') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
    sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
    php -r "unlink('composer-setup.php');"
    
**Bağımlılıkların sağlandığından emin ol**

    cd [projedizini]
    sudo chown -R vagrant: /home/vagrant/.composer  # Sadece Vagrant kullanıyorsanız
    composer config --global process-timeout 2000 
    composer install
    php bin/symfony_requirements
    
**Veritabanı göçlerini çalıştır**

    php bin/console doctrine:migrations:migrate
    
**Örnek veriyi yükle**

    php bin/console doctrine:fixtures:load
        
**Önyüz bağımlılıklarını derle**

Şu anda stil dosyaları ve scriptlerin derlenmesi için [Elixir](https://laravel.com/docs/5.3/elixir) kullanılmakta.

    npm install -g bower gulp
    npm install
    bower install
    gulp
    gulp watch

## Code-Style

We are following smyfony code style guide. You can use php-cs-fixer --level=symfony by default

## DB Pattern

    http://www.dbpatterns.com/documents/581c95781514b404853d8c6c/

