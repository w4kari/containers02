# IWNO2: Виртуальный сервер `Бурцева Дарья, IA2403`



## 1. Цель работы

1) Освоить установку серверной ОС Debian (без графического интерфейса) в виртуальной машине QEMU.  
2) Настроить виртуальный HTTP-сервер по стеку LAMP (Linux + Apache + MariaDB + PHP).  
3) Развернуть два веб-приложения: phpMyAdmin и WordPress.  
4) Настроить виртуальные хосты Apache и проверить доступность сайтов с хостовой машины через проброс портов.

---

## 2. Исходные данные и ПО

- **Хостовая ОС:** Windows  
- **Гостевая ОС:** Debian Server x64 (без GUI)  
- **Гипервизор:** QEMU  
- **Виртуальный диск:** qcow2, 8 GB  

---

## 3. Ход выполнения работы

### 3.1. Создание репозитория и структуры проекта

1) Создан репозиторий `containers02` (GitHub) и склонирован на ПК:
```
git clone https://github.com/w4kari/containers02.git
cd containers02
````

2. Созданы папка dvd и файл отчёта readme.md:

```
mkdir dvd
type nul > readme.md
```

3. В папку dvd помещён ISO-образ Debian, переименованный в `debian.iso`:


4. Создан файл .gitignore:

```gitignore
# Игнорируемые файлы
*.qcow2
*.iso
*.zip
```

---

### 3.2. Создание виртуального диска qcow2

В каталоге проекта создан диск `debian.qcow2` размером 8 GB:

![](images/создание%20образа%20диска.png)

---

### 3.3. Установка Debian в QEMU

Запуск установки ОС с ISO:
![](images/установка%20дебиан.png)

Параметры установки:

* Имя компьютера: debian
![](images/имя%20компьютера.png)

* Хостовое имя: .localhost
![](images/хост.png)

* Имя пользователя: user
![](images/имя%20пользователя.png)

* Пароль: password
![](images/пароль.png)

После установки выполнена перезагрузка виртуальной машины.

---

### 3.4. Запуск VM после установки с пробросом портов

Повторный запуск виртуальной машины:

```
qemu-system-x86_64 -hda debian.qcow2 -m 2G -smp 2 -device e1000,netdev=net0 -netdev user,id=net0,hostfwd=tcp::1080-:80,hostfwd=tcp::1022-:22
```

Назначение параметров:

* `-m 2G` — 2 GB RAM
* `-smp 2` — 2 vCPU
* `-device e1000...` — сетевой адаптер Intel E1000
* `-netdev user...` — user-mode NAT и проброс портов

---

### 3.5. Установка LAMP и утилит

Переход в суперпользователя и установка пакетов:

```
su
apt update -y
apt install -y apache2 php libapache2-mod-php php-mysql mariadb-server mariadb-client unzip
```

---

### 3.6. Скачивание phpMyAdmin и WordPress

Скачивание:

```
wget https://files.phpmyadmin.net/phpMyAdmin/5.2.2/phpMyAdmin-5.2.2-all-languages.zip
```

![](images/установка%20phpmyadmin.png)

```
wget https://wordpress.org/latest.zip
```

![](images/установка%20wordpress.png)

Проверка наличия файлов:

```
ls -l
```
![](images/ls%20-l.png)

---

### 3.7. Распаковка в /var/www

Распаковка и перемещение:

```
mkdir /var/www
unzip phpMyAdmin-5.2.2-all-languages.zip
mv phpMyAdmin-5.2.2-all-languages /var/www/phpmyadmin
```

![](images/unzip%20php.png)
![](images/mv%20php.png)

```
unzip latest.zip
mv wordpress /var/www/wordpress
```
![](images/mv%20wordpress.png)


### 3.8. Создание БД и пользователя MariaDB для WordPress


```
mysql -u root

CREATE DATABASE wordpress_db;
CREATE USER 'user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

![](images/mariadb.png)
![](images/grant.png)
![](images/flush.png)

---

### 3.9. Настройка VirtualHost Apache

Создан файл /etc/apache2/sites-available/01-phpmyadmin.conf:

![](images/01-phpmyadmin.png)

Создан файл /etc/apache2/sites-available/02-wordpress.conf:

![](images/02-wordpress.png)

Активация сайтов:

![](images/01conf.png)
![](images/02conf.png)

---
 
### 3.10. Добавление имён сайтов в /etc/hosts

В файл /etc/hosts добавлены строки:

```
127.0.0.1 phpmyadmin.localhost
127.0.0.1 wordpress.localhost
```

![](images/etc%20hosts+.png)

---

## 4. Запуск и тестирование

### 4.1. uname -a

В консоли VM выполнено:

![](images/uname.png)

*Результат команды:* выводит информацию о ядре Linux и системе (имя ядра, имя хоста, версия ядра, дата сборки, архитектура).

---

### 4.2. Перезагрузка Apache

Перезагрузка Apache Web Server:

![](images/перезагрузка.png)

---

### 4.3. Проверка сайтов в браузере хостовой машины

Проверка доступа:

* [http://wordpress.localhost:1080](http://wordpress.localhost:1080)

![](images/wordpress.png)

* [http://phpmyadmin.localhost:1080](http://phpmyadmin.localhost:1080)

![](images/phpmyadmin.png)

---

## 5. Ответы на вопросы

### 5.1. Какое назначение установленных пакетов?

* `apache2` — веб-сервер, обслуживает HTTP-запросы.
* `php` — интерпретатор PHP, нужен для WordPress и phpMyAdmin.
* `libapache2-mod-php` — модуль Apache для выполнения PHP-скриптов.
* `php-mysql` — модуль PHP для подключения к MySQL/MariaDB.
* `mariadb-server` — сервер СУБД (аналог MySQL).
* `mariadb-client` — клиентские утилиты для подключения к MariaDB.
* `unzip` — распаковка ZIP-архивов (phpMyAdmin и WordPress).

---

### 5.2. Каким образом можно скачать файл в консоли при помощи wget?

Пример:

```
wget https://wordpress.org/latest.zip
```

---

### 5.3. Зачем необходимо создавать для каждого сайта свою базу и своего пользователя?

Чтобы изолировать сайты друг от друга и не давать одному приложению доступ ко всем данным на сервере: у каждого сайта свой пользователь и своя база, значит при взломе или ошибке в настройках злоумышленник не сможет читать и менять чужие таблицы. 

Так проще выдавать минимально необходимые права и удобнее администрировать.

---

### 5.4. Как поменять доступ к системе управления БД на порт 1234?

Если требуется изменить порт MariaDB:

1. Открыть конфиг:

```
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

2. Найти строку port = 3306 и заменить на:

```
port = 1234
```

3. Перезапустить MariaDB:

```
systemctl restart mariadb
```

---

### 5.5. Какие преимущества даёт виртуализация?

* Быстрое развёртывание и удаление серверов.
* Изоляция окружений.
* Резервное копирование целой машины.
* Удобная миграция и переносимость.
* Экономия ресурсов по сравнению с отдельным “железом” под каждую задачу.

---

### 5.6. Для чего необходимо устанавливать время / временную зону на сервере?

Время и временная зона на сервере нужны, чтобы все системные события фиксировались корректно и одинаково:   
логи Apache, базы данных и SSH должны содержать правильные отметки времени, иначе становится почти невозможно нормально искать ошибки и разбирать инциденты

---

### 5.7. Сколько места занимает установленная ОС на хостовой машине?

![](images/размер.png)

### 5.8. Рекомендации по разбиению диска для серверов и почему так делают

* `/` (root) отдельным разделом.
* `/var` отдельным разделом (логи, базы данных, веб-контент часто тут).
* `/home` отдельным разделом (данные пользователей).
* `swap` отдельно (или файлом).

Почему:

* Логи и БД могут быстро заполнить диск. Если `/var` отделён, то система не “умирает” целиком.
* Улучшает безопасность (можно применять разные параметры монтирования: `noexec`, `nodev`, `nosuid`).
* Упрощает восстановление системы при сбоях.

---

## 6. Выводы

В ходе лабораторной работы была установлена серверная ОС Debian в QEMU, создан виртуальный диск qcow2, настроен стек LAMP и развернуты два веб-приложения (WordPress и phpMyAdmin). Для доступа из браузера хостовой машины был использован QEMU и конфигурация виртуальных хостов Apache. Получены практические навыки установки и настройки серверного окружения в виртуальной машине.

---
## 7. Библиография


1. Курс Moodle "Контейнеризация и Виртуализация"
   [https://elearning.usm.md/course/view.php?id=6806](https://elearning.usm.md/course/view.php?id=6806)

2. Как запустить, остановить или перезапустить Apache
   [https://sysmasters.net/faqs/kak-zapustit-ostanovit-ili-perezapustit-apache](https://sysmasters.net/faqs/kak-zapustit-ostanovit-ili-perezapustit-apache)

3. Как установить LAMP-стек (Apache, MySQL, PHP) на Ubuntu
   [https://www-digitalocean-com.translate.goog/community/tutorials/how-to-install-lamp-stack-on-ubuntu?_x_tr_sl=en&_x_tr_tl=ru&_x_tr_hl=ru&_x_tr_pto=sge&_x_tr_hist=true](https://www-digitalocean-com.translate.goog/community/tutorials/how-to-install-lamp-stack-on-ubuntu?_x_tr_sl=en&_x_tr_tl=ru&_x_tr_hl=ru&_x_tr_pto=sge&_x_tr_hist=true)

