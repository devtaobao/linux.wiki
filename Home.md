``````````````````#!/bin/sh
mkdir /data/
mkdir /data/www
cat > /data/www/phpinfo.php <<EOF
<?php
echo phpinfo();
?>
EOF

yum -y install gcc gcc-c++

yum -y install pcre pcre-devel
yum -y install zlib zlib-devel
yum -y install openssl openssl-devel

cd soft
tar xvfz nginx-1.10.0.tar.gz
cd nginx-1.10.0
./configure --prefix=/usr/local/nginx --with-http_ssl_module --user=nobody --group=nobody
make
make install

cd ../../
cp script/nginx.conf /usr/local/nginx/conf/nginx.conf
cp script/nginx /etc/init.d/nginx
chmod a+x /etc/init.d/nginx
service nginx start
chkconfig --add nginx
chkconfig nginx on



yum -y install libxml2 libxml2-devel bzip2 bzip2-devel curl curl-devel libjpeg libjpeg-devel libpng libpng-devel freetype freetype-devel libXpm-devel


cd soft
tar xvfz libmcrypt-2.5.8.tar.gz
cd libmcrypt-2.5.8
./configure --prefix=/usr/local/libmcrypt
make
make install
cd ../../

cat > /etc/ld.so.conf.d/libmcrypt.conf <<EOF
/usr/local/libmcrypt/lib
EOF
ldconfig -v

cd soft
tar xvfz php-5.5.34.tar.gz
cd php-5.5.34
./configure --prefix=/usr/local/php --enable-fpm --with-mcrypt=/usr/local/libmcrypt --enable-mbstring --with-curl --disable-rpath --with-bz2 --with-zlib --enable-sockets --enable-sysvsem --enable-sysvshm --enable-pcntl --enable-mbregex --with-mhash --enable-zip --with-pcre-regex --with-mysql --with-mysqli --with-pdo-mysql --with-gd --enable-gd-native-ttf --with-jpeg-dir --with-freetype-dir --with-png-dir --with-xpm-dir  --with-xmlrpc --enable-soap --enable-simplexml --enable-mbregex --enable-mbstring --with-mcrypt --enable-ftp
make 
make install

cd ../../
cp soft/php-5.5.34/php.ini-development /usr/local/php/lib/php.ini
cp /usr/local/php/etc/php-fpm.conf.default /usr/local/php/etc/php-fpm.conf
cp soft/php-5.5.34/sapi/fpm/init.d.php-fpm /etc/init.d/php-fpm 

chmod a+x /etc/init.d/php-fpm 
service php-fpm start
chkconfig --add php-fpm
chkconfig php-fpm on




groupadd mysql
useradd -g mysql mysql -s /sbin/nologin
mkdir /data/mysql
mkdir /data/mysql/data
chown -R mysql:mysql /data/mysql

yum -y instal cmake ncurses-devel bison

cd soft
tar xvfz mysql-5.5.49.tar.gz
cd mysql-5.5.49
cmake -DCMAKE_INSTALL_PREFIX=/usr/local/mysql -DMYSQL_DATADIR=/data/mysql/data -DMYSQL_TCP_PORT=3306 -DMYSQL_UNIX_ADDR=/tmp/mysql.sock -DDEFAULT_CHARSET=utf8 -DDEFAULT_COLLATION=utf8_general_ci -DWITH_EXTRA_CHARSETS=all -DENABLED_LOCAL_INFILE=1 -DWITH_PARTITION_STORAGE_ENGINE=1 -DWITH_MYISAM_STORAGE_ENGINE=1 -DWITH_INNOBASE_STORAGE_ENGINE=1
make
make install

cp /usr/local/mysql/support-files/my-medium.cnf /etc/my.cnf
cp /usr/local/mysql/support-files/mysql.server  /etc/init.d/mysqld
chmod a+x /etc/init.d/mysqld
chkconfig –-add mysqld
chkconfig mysqld on

chown -R mysql:mysql /usr/local/mysql
/usr/local/mysql/scripts/mysql_install_db --basedir=/usr/local/mysql --datadir=/data/mysql/data --user=mysql


service mysqld start && /usr/local/mysql/bin/mysqladmin -uroot password '123456' && /usr/local/mysql/bin/mysql -uroot -p123456 -e "CREATE USER 'www'@'localhost' IDENTIFIED BY '123456';GRANT ALL  ON *.* TO 'www'@'localhost';flush privileges;"
