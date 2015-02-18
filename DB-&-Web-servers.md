### MariaDB

Pick a repository from [MariaDB repo chooser](https://downloads.mariadb.org/mariadb/repositories/) and add that repo to apt

    sudo apt-get install python-software-properties
    sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xcbcb082a1bb943db
    sudo add-apt-repository 'deb http://mirror6.layerjet.com/mariadb/repo/10.0/debian wheezy main'

Install MariaDB

`apt-get update && apt-get install mariadb-server`

Choose root password for db server and secure MariaDB

`mysql_secure_installation`

### Nginx

### PhpMyAdmin