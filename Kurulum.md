## Kurulum

**PHP >= 7.0 yükle**

    apt-get install php7.0 php7.0-mbstring php7.0-mcrypt php7.0-pdo # and other things that i dont know yet
    
**Bağımlılıkların sağlandığından emin ol**

    php bin/symfony_requirements     
    
**Composer kurulumu yap**

    https://getcomposer.org/download/
    
**Symfony bağımlılıklarını kur**

    composer install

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

