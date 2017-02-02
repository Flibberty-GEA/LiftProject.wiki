Обновити індекс пакетів на ПК
> sudo apt-get update

Скористаємось apt для завантаження та встановлення програмного забеспечення.
> sudo apt-get install mysql-server

Ви побачите список пакетів, які буде завантажено, та скільки місця на диску вони займуть. Натисніть Y для продовження установки.

В процесі установки ваш сервер попросить вас задати та підтвердити пароль для користувача "root" в MySQL. Це аккаунт адміністратора в MySQL. Ви можете залишити без пароля або обрати будь-який пароль. У разі потреби змінити пароль перегляньте [як](http://ashep.org/2010/smena-parolya-polzovatelya-mysql/#.WJMv7vGLTIo). 
Скоріш за все цього буде достатньо:
> mysqladmin -u root -p'ПОТОЧНИЙ_ПАРОЛЬ' password 'НОВИЙ_ПАРОЛЬ'

Після завершення установки нам потрібно виконати деякі додаткові команди, для налаштування оточення  MySQL. Введіть наступну команду:
> sudo mysql_secure_installation

Ваша система керування БД встановлена і після встановлення автоматично почала працювати.

***

Наступна команда перевірить стан MySQL:
> systemctl status mysql.service

Якщо все ок, ви побачите щось подібне до 
> ● mysql.service - MySQL Community Server
>    Loaded: loaded (/lib/systemd/system/mysql.service; enabled; vendor preset: en
>    Active: active (running) since Wed 2016-11-23 21:21:25 UTC; 30min ago
>  Main PID: 3754 (mysqld)
>     Tasks: 28
>    Memory: 142.3M
>       CPU: 1.994s
>    CGroup: /system.slice/mysql.service
>            └─3754 /usr/sbin/mysqld

Якщо MySQL не працює, ви можете запустити його:
> sudo systemctl mysql start

Для додаткової перевірки, ви можете спробувати підключитися до бази даних за допомогою інструменту mysqladmin - це клієнт, який дозволяє запускати адміністративні команди. Наприклад, наступна команда говорить підключитися до MySQL в якості root (-u root), с запитом пароля (-p), і повернути версію:
> mysqladmin -p -u root version

Ви отримаєте відповідь подібну до:
> mysqladmin  Ver 8.42 Distrib 5.7.16, for Linux on x86_64
> Copyright (c) 2000, 2016, Oracle and/or its affiliates. All rights reserved.
> 
> Oracle is a registered trademark of Oracle Corporation and/or its
> affiliates. Other names may be trademarks of their respective
> owners.
> 
> Server version		5.7.16-0ubuntu0.16.04.1
> Protocol version	10
> Connection		Localhost via UNIX socket
> UNIX socket		/var/run/mysqld/mysqld.sock
> Uptime:			3 hours 44 min 14 sec
> 
> Threads: 7  Questions: 2236  Slow queries: 0  Opens: 3877  Flush tables: 1  Open tables: 351  Queries per second avg: 0.166

***

Тепер встановимо MySQL Workbench
Для цього достатньо двох команд:
> shell> sudo apt-get update
> shell> sudo apt-get install mysql-workbench-community

Запустіть MySQL Workbench командою
> mysql-workbench & exit

Як ним користуватись, перегляньте [тут](http://mithrandir.ru/professional/soft-and-hardware/mysql-workbench-basics.html) і [тут](http://codeinlife.ru/web/mysql-workbench-prakticheskoe-rukovodstvo-po-proektirovaniyu-bd.html)

***

Джерело:
* [Установка MySQL](https://www.digitalocean.com/community/tutorials/linux-apache-mysql-php-lamp-ubuntu-16-04-ru#шаг-2-установка-mysql)
* [How To Install MySQL on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-16-04)
* [MySQL Workbench Manual  /  ...  /  Installing](https://dev.mysql.com/doc/workbench/en/wb-installing-linux.html)