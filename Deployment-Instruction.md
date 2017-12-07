# Install PHP 5.6 and PHP ODBC Driver

```sh
rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
yum -y install php56w php56w-opcache php56w-odbc
```

# Open CentOs firewall to http
```sh
firewall-cmd --add-service=http --permanent
firewall-cmd --add-service=https --permanent
systemctl restart firewalld
```

# Set SELINUX Boolean
```sh
setsebool -P httpd_can_network_connect_db on
```

# Download Microsoft ODBC Driver
```sh
wget https://download.microsoft.com/download/B/C/D/BCDD264C-7517-4B7D-8159-C99FC5535680/RedHat6/msodbcsql-11.0.2270.0.tar.gz
tar xvf msodbcsql-11.0.2270.0.tar.gz
```
## Install ODBC Driver manager
```sh
cd msodbcsql-11.0.2270.0
./build_dm.sh --accept-warning
cd /tmp/unixODBC.32354.31211.26175/unixODBC-2.3.0; make install;cd ~
```
## Install ODBC Diver 11 for SQL Server
```sh
cd msodbcsql-11.0.2270.0
./install.sh install --lib-dir=/usr/local/lib64 --accept-license
```
## Configure /etc/odbc.ini
```sh
echo "[SQLSRV]" > /etc/odbc.ini
echo "Driver=ODBC Driver 11 for SQL Server" >> /etc/odbc.ini
echo "Description=My SQL Server" >> /etc/odbc.ini
echo "Trace=Yes" >> /etc/odbc.ini
echo "Server=192.168.0.XXX" >> /etc/odbc.ini
echo "Database=sqlsrv">> /etc/odbc.ini
```
# Install freetds (Maybe not)
```sh
yum -y install freedts
echo "">>/etc/freetds.conf
echo "[SQLSRV]" >> /etc/freetds.conf
echo "	host = 192.168.0.XXX" >> /etc/freetds.conf
echo "	port = 80" >> /etc/freetds.conf
```

# Install composer
```sh
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
```
# Install git
```sh
yum -y install git
```

# Use sample configuration
```sh
mv -f /var/www/html/httpd.conf /etc/httpd/conf/
```
# Write Credential
```sh
mkdir /var/www/html/src/config
echo "<?php return array( 'db' =>['host' => 'HOSTNAME', 'user' => 'USERNAME','pass'=> 'PASSWORD','dbname'=>'DBNAME']) ?>" > /var/www/html/src/config/cred.php
```
# Restart Apache
```sh
apachectl restart
```
