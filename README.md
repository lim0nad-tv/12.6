# Домашнее задание к занятию «Репликация и масштабирование. Часть 1»

---

### Задание 1

На лекции рассматривались режимы репликации master-slave, master-master, опишите их различия.

*Ответить в свободной форме.*

При режиме master-slave все манипуляции с данными производятся на "мастере", а "слэйв" реплицирует внесённые изменения с "мастера".

Режим master-master по сути тот же master-slave, где "мастеру" добавляется роль "слэйва", и он будет реплицировать данные с того сервера, что был "слэйвом".  Работа в данном режиме - нежелательна, т.к. может привести к потерям данных.

---

### Задание 2

Выполните конфигурацию master-slave репликации, примером можно пользоваться из лекции.

*Приложите скриншоты конфигурации, выполнения работы: состояния и режимы работы серверов.*

#### На всех:
```
wget https://dev.mysql.com/get/mysql80-community-release-el7-6.noarch.rpm
```
```
rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022
```
```
rpm -Uvh mysql80-community-release-el7-6.noarch.rpm
```
```
yum -y install mysql-server mysql-client
```
```
mysqld --initialize
```
```
chown -R mysql: /var/lib/mysql
```
```
mkdir -p /var/log/mysql
```
```
chown -R mysql: /var/log/mysql
```
#### Добавить в /etc/my.cnf :
```
bind-address=0.0.0.0
server-id=(1..n)
log_bin=/var/log/mysql/mybin.log
```
#### Посмотреть пароль присвоенный при инициализации бд:
```
cat /var/log/mysqld.log
```
#### Сменить пароль:
```
mysql -p
```
```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '12345';
```
```sql
FLUSH PRIVILEGES;
```
#### На мастере:
```sql
CREATE USER 'replication'@'%' IDENTIFIED WITH mysql_native_password BY 'Repl11Pass!';
GRANT REPLICATION SLAVE ON *.* TO 'replication'@'%';
```
```sql
SHOW MASTER STATUS;
```
<img width="1176" height="513" alt="image" src="https://github.com/user-attachments/assets/5bdb3f9e-ede4-4396-ad50-753ff563d1a2" />

#### На слэйве:
```sql
CHANGE MASTER TO MASTER_HOST='192.168.*.*', MASTER_USER='replication', MASTER_PASSWORD='Repl11Pass!', MASTER_LOG_FILE = 'mybin.000001', MASTER_LOG_POS = (число из колонки position из статуса мастера);
```
```sql
START SLAVE;
```
```sql
SHOW SLAVE STATUS\G;
```
<img width="1114" height="1098" alt="image" src="https://github.com/user-attachments/assets/6583bdec-274b-49a8-b76c-23b67020b7cd" />

#### На мастере: 
```sql
create database hw_12_6_Golikov;
```
#### На слэйве:
```sql
show databases;
```
<img width="1112" height="305" alt="image" src="https://github.com/user-attachments/assets/5d0238a8-7d0a-42bb-8b72-9cd85c00b48f" />

---

