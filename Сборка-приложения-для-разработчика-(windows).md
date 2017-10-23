# Зависимости
1. Скачайте и установите JDK 1.8
2. Установите переменную окружения JAVA_HOME
3. Скачайте и установите сервер приложений Apache Tomcat 9 (http://apache-mirror.rbc.ru/pub/apache/tomcat/tomcat-9/v9.0.1/bin/apache-tomcat-9.0.1.exe )
* Устанавливая, проверьте, что 8080 порт не занят (или установите на любой свободный порт)
* Запустите Tomcat и проверьте, что по адресу localhost:port отображается домашняя страница.
4. Скачайте Eclipse Neon 3 for Java EE Developers (Установщик для Windows: http://ftp-stud.fht-esslingen.de/pub/Mirrors/eclipse/technology/epp/downloads/release/neon/3/eclipse-jee-neon-3-win32-x86_64.zip)
5. Скачайте Maven (http://mirror.linux-ia64.org/apache/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.zip ) и настройте по инструкции http://maven.apache.org/install.html 
6. Скачайте MySQL Community Server (https://dev.mysql.com/get/Downloads/MySQLInstaller/mysql-installer-web-community-5.7.20.0.msi) 
* установите сервер БД и MySQL Workbench
* создайте пользователя с именем dev, паролем abwx и ролью DB Manager 
* в Workbench создайте БД "runcity" (create database runcity)
7. Импортируйте проект в Eclipse
8. Запустите проект
* в окне Run As выберите Run on Server
* выберите "Manually define a new server" - Tomcat v9.0 Server. Укажите "Always use this server when running this project"
* 

