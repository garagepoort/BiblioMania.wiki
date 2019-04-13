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

 - change default /usr/local/Cellar/mysql/5.6.15/my.cnf file. Remove STRICT_TRANS_TABLES.

   		sql_mode=NO_ENGINE_SUBSTITUTION,**STRICT_TRANS_TABLES**
   		
 - run with mysql.server start
 - create schema bibliomania
 - create the migrations

   		php artisan migrate

 - run the migrations with seeding

   		php artisan migrate:refresh --seed  

## Import test data

	http://localhost/BiblioMania/search/populate
	http://localhost/BiblioMania/createSpriteForBooks
	http://localhost/BiblioMania/createSpriteForAuthors

## Developing multiple composer packages. 
It is possible to just create symbolic links to the development folder of the package that you are updating. This avoids committing your changes and updating composer everytime.