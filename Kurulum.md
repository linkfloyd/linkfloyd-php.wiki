**1. Sistemi Güncelleyin ve Dil Ayarlarını Yapın**

```
export LC_CTYPE=en_US.UTF-8
export LC_ALL=en_US.UTF-8
sudo apt-get update --fix-missing
sudo apt-get autoremove
```

**2. Gerekli Sistem Paketlerini Yükleyin**

MySql pakedi kurulumu sırasında şifre sorduğunda sadece enter tuşuna basarak geçin.

```
sudo apt-get install python-software-properties -y
sudo add-apt-repository ppa:ondrej/php -y
sudo apt-get update
sudo apt-get install -y mysql-server php7.0 php7.0-mbstring php7.0-mcrypt php7.0-pdo php-xml git-core php7.0-curl php7.0-mysql 
```

**3. NodeJS ve NPM Kurulumu Yapın**

```
curl -sL https://deb.nodesource.com/setup_6.x|sudo sh
sudo apt install nodejs
```

**4. Composer kurulumunu yapın **

```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === 'aa96f26c2b67226a324c27919f1eb05f21c248b987e6195cad9690d5c1ff713d53020a02ac8c217dbf90a7eacc9d141d') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
php -r "unlink('composer-setup.php');"
```

**5. Veritabanını oluşturun**

```
$ mysql -uroot
# create database symfony;
```

**6. Composer bağımlılıklarının kurulumunu yapın**

```
sudo chown -R vagrant: /home/vagrant/.composer  # Sadece Vagrant kullanıyorsanız
cd [projedizini]
composer config --global process-timeout 2000 
composer install
php bin/symfony_requirements
```
   
**7. Veritabanı göçlerini çalıştırın**

```
php bin/console doctrine:migrations:migrate
``` 

**8. Örnek veriyi yükleyin**

```
php bin/console doctrine:fixtures:load
```
        
**9. Önyüz bağımlılıklarını derleyin**

Şu anda stil dosyaları ve scriptlerin derlenmesi için [Elixir](https://laravel.com/docs/5.3/elixir) kullanılmakta.

```
sudo npm install -g bower gulp && npm install && bower install
gulp
gulp watch
```
