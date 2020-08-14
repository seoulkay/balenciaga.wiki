https://stackoverflow.com/questions/913869/how-to-change-the-default-encoding-to-utf-8-for-apache

우분투 경우에는 아래를 바꿔줘야 된다.

sudo vi /etc/apache2/conf-available/charset.conf 

sudo service apache2 stop

sudo service apache2 start


