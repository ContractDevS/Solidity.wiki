###  1. Настройка Remix IDE для Solidity
         * устанавливаем Ubuntu Store 18.04 LTS из Microsoft Store
         * Сделать обновление sudo apt-get update
         * Установить Node curl -sL https://deb.nodesource.com/setup_10.x -o nodesource_setup.sh
                                 sudo apt-get install -y nodejs
         * Понизьте версию до npm 4. Установка Remix не работает с последней версией npm. sudo npm install -g npm@4
         * Установите необходимые вещи. sudo apt-get install build-essential curl git m4 ruby texinfo libbz2-dev libcurl4- openssl-dev libexpat-dev libncurses-dev zlib1g-dev sudo apt-get install build-essential checkinstall
         * Установка Apache sudo apt-get install apache2
         * Установите модули Apache, которые позволят мне позже настроить Proxy Pass. Мы будем перенаправлять трафик с внешнего IP на локальный хост, поэтому нам это нужно.
         sudo a2enmod proxy
         sudo a2enmod proxy_http
         sudo a2enmod proxy_balancer
         sudo a2enmod lbmethod_byrequests
         * Установите утилиты Apache. Позже мы разместим нашу IDE Remix за именем пользователя и паролем, поэтому нам это нужно. sudo apt-get install apache2-utils
### 2. Установка Remix и его зависимостей
         * Далее я устанавливаю Git. Remix нуждается в Git в качестве зависимости.
         sudo apt install git-all
         * Затем следует экран. Я использую экран для запуска Remix IDE в фоновом режиме, чтобы я мог работать в многозадачном режиме, например, запустить узел Geth или что-то еще. Мы настроим экран позже.
         sudo apt-get update && sudo apt-get install screen -y
         * Наконец я устанавливаю Remix. При установке Remix требуется доступ с правами root, поскольку он читает и записывает в различные корневые папки.
         sudo npm install remix-ide -g --unsafe-perm=true --allow-root
         * Вы можете проверить, работает ли Remix, запустив Remix
         sudo remix-ide
         * Вы можете закрыть его, введя CTRL-C.
### 3. Настройка Node.js и Geth 
      1. Скачиваем Node.js 12.13.0 LTS на оба ПК [https://nodejs.org/ru/]
      2. Скачиваем Geth & Tools 1.9.7 x64 [https://geth.ethereum.org/downloads/]