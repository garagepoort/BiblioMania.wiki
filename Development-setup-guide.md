## Clone repository

Clone the git repo to any folder on your computer.

## Install apache php mysql
### Mac installation
 explanation: <http://jason.pureconcepts.net/2014/11/install-apache-php-mysql-mac-os-x-yosemite/>

##### Mysql
 - install mysql using brew install
 - disable strict mode by creating the **/etc/my.cnf** containing

   		[mysqld] 
		sql_mode="NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION"
   		
 - run with mysql.server start
 - create schema bibliomania
 - create the migrations

   		php artisan migrate

 - run the migrations with seeding

   		php artisan migrate:refresh --seed  

### Linux installation