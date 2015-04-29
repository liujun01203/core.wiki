# File Upload

Uploading files via WebDAV is up to 4+ times faster comparing ownCloud 8.1 and 8.0

![putFile Diagramm](https://cloud.githubusercontent.com/assets/1005065/7389743/5d6cc958-ee71-11e4-9756-f334468b5ec4.png)

file size | 8.1 | 8.0 | Factor 
----------|-----|-----|-------
1k	| 188	|	698	| 3,7061007958
500k	|182	|720	|	3,9523026316
5M	|182	|849	|4,6577070762


# System Setup

- Mysql
- php modules: pdo_pgsql
mcrypt
imagick
mysqlnd
pgsql
json
oci8.ini
readline
intl
oci8
pdo
mysqli
opcache
curl
libsmbclient
sqlite3
ldap
pdo_mysql
pdo_sqlite
mysql
gd

- enabled apps: trashbin, versions, provisioning api, files_sharing

