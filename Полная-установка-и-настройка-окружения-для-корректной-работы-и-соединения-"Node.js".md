###  1. Настройка Remix IDE для Solidity
        1. устанавливаем Ubuntu Store 18.04 LTS из Microsoft Store
        2. Сделать обновление sudo apt-get update
        3. Установить Node curl -sL https://deb.nodesource.com/setup_10.x -o nodesource_setup.sh
                                 sudo apt-get install -y nodejs
        4. Понизьте версию до npm 4. Установка Remix не работает с последней версией npm. sudo npm install -g npm@4
        5. Установите необходимые вещи. sudo apt-get install build-essential curl git m4 ruby texinfo libbz2-dev libcurl4- openssl-dev libexpat-dev libncurses-dev zlib1g-dev sudo apt-get install build-essential checkinstall
        5. Установка Apache sudo apt-get install apache2
        6. Установите модули Apache, которые позволят мне позже настроить Proxy Pass. Мы будем перенаправлять трафик с внешнего IP на локальный хост, поэтому нам это нужно.
             sudo a2enmod proxy
             sudo a2enmod proxy_http
             sudo a2enmod proxy_balancer
             sudo a2enmod lbmethod_byrequests
        7. Установите утилиты Apache. Позже мы разместим нашу IDE Remix за именем пользователя и паролем, поэтому нам это нужно. sudo apt-get install apache2-utils
### 2. Установка Remix и его зависимостей
        1. Далее я устанавливаю Git. Remix нуждается в Git в качестве зависимости.
             sudo apt install git-all
        2. Затем следует экран. Я использую экран для запуска Remix IDE в фоновом режиме, чтобы я мог работать в многозадачном режиме, например, запустить узел Geth или что-то еще.
          sudo apt-get update && sudo apt-get install screen -y
        3. Наконец я устанавливаю Remix. При установке Remix требуется доступ с правами root, поскольку он читает и записывает в различные корневые папки.
          sudo npm install remix-ide -g --unsafe-perm=true --allow-root
        4. Вы можете проверить, работает ли Remix, запустив Remix
          sudo remix-ide
        5. Вы можете закрыть его, введя CTRL-C.
### 3.1 Альтернатива 1 и 2 пункту
          1. Установили Node.js
          2. Открыли консоль и установили модуль http-server (npm install http-server - g)
          3. Открываем ПАПКУ С САЙТОМ, ГДЕ ХРАНИТСЯ HTML, JS, CSS ФАЙЛЫ, САЙТ ВАШ, ИНТЕРФЕЙС К КОНТРАКТУ, в проводнике 
          (ХРАНИТСЯ МОЖЕТ ГДЕ УГОДНО), нажимаете Shift + ПКМ и нажимает открыть командную строку в этой папке
          4. Set-ExecutionPolicy RemoteSigned -Scope Process
          5. Вводим команду http-server -> 
          6. К полученному адресу добавляем название HTML файла ПРИМЕР: http://192.168.31.110:8080/index
<a href="https://ibb.co/rms4nK7"><img src="https://i.ibb.co/80c6FnK/Screenshot-490.png" alt="Screenshot-490" border="0"></a>                                                    
          https://yadi.sk/d/tjIR4ZDQKYiRGg
### 3. Настройка Node.js и Geth 
      1. Скачиваем Node.js 12.13.0 LTS на оба ПК [https://nodejs.org/ru/]
      2. Скачиваем Geth & Tools 1.9.7 x64 на оба ПК [https://geth.ethereum.org/downloads/]
      3. Создание общедоступной папки "keystore" на одном из ПК. Другой ПК будет использовать сетевой адрес папки "keystore"
      4. Добавить Geth в переменные среды 
      5. Создаем новые аккаунты с помощью Geth
         geth account new --keystore "C://keystore"
         Для другого ПК обращаемся по сетевому адресу 
         geth account new --keystore "//201-1/keysore"
      6. Генерируем "genesis" блок с помощью puppeth.exe
           1. Указываем название сети на ваш вкус
           2. Жмем "2" - Configure new genesis
           3. Жмем "1" - Create new genesis from scratch
           4. Жмем "1" - Ethash - proof-of-work
           5. Вводим адреса аккаунтов 
               0x..............
               0x..............
           6. Вписываем "yes"
           7. Указываем ID сети
           8. Папка создается там откуда был запущен puppeth.exe 
           9. В папке генерируется genesis блок с названием, которое мы указали в первом шаге
           10. Открываем genesis блок через любой редактор кода
           11. Удаляем строки:
                "genesis": {
                 .
                 .
                 .
                  }
      7. Инициализируем первый блок в blockchain
              geth init "Полный путь к genesis блоку с указанием самого файла" --datadir "C://chaindata"
              Для второго ПК указываем сетевой путь
              geth init "Полный путь к genesis блоку с указанием самого файла" --datadir "//201-1/chaindata"
### 4. Запуск ноды.
      * Для удобства запуска Ноды мы создаем .bat файл 
      * .bat файл мы заполняем так:
       geth --networkid 1488 --datadir C:\qwert2 --keystore C:\keystore --port 9999 --rpc -rpcport 7777 --rpcaddr 
       "0.0.0.0" --rpccorsdomain * --rpcapi "eth, web3,net, admin, miner, debug, personal" --allow-insecure-unlock console
       @pause

       1. получение доступа к Ноде 
        geth attach "http:\\ip-адрес rpc сервера : порт rpc сервера"
              * Осуществляем проверку с помощью 
                  admin.node.info
                  eth.accounts
                  miner.start() -> miner.stop()
        2.Настройка автоматического соединения нод.
              1. Создать в корне "datadir" файл "static-nodes.json"
              2. Заполнить файл:
                     [
                      "enode://..."
                      "enode://..."
                     ]