# MySQL Database Backup Project

Энэхүү төслийн хүрээнд MySQL өгөгдлийн санг нөөцлөх (Backup) болон GitHub-д байршуулах даалгаврыг гүйцэтгэв.

## Ашигласан технологиуд
* Database: MySQL 8.0
* Terminal: Git Bash
* Editor: Visual Studio
* Version Control: Git and GitHub

## Гүйцэтгэсэн алхмууд

### 1. MySQL Backup авах
Git Bash ашиглан дараах тушаалаар өгөгдлийн санг .sql файл болгон экспортолсон:

mysqldump -u root -p [database_name] > backup.sql

### 2. GitHub-д илгээх
Локал хавтас дээр Git тохируулж, файлыг онлайн репозитор руу push хийсэн.

---
Гүйцэтгэсэн: [Таны нэр]
Огноо: 2026-03-18