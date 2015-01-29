 If a lab is running on a database. Create a folder naming "database" under lab/src/ so that all the sql files related to the lab would be placed under lab/src/database directory.

 Later, in scripts folder create a shell script file naming "db_config.sh" and add the commands mentioned below and save the file:

`````
export DEBIAN_FRONTEND=noninteractive
apt-get -q -y install mysql-server
mysql -u root -Bse "create database DATABASE_NAME;"
cd ../src/database
mysql -u root DATABASE_NAME<SQL_FILE.sql
`````
Replace "DATABASE_NAME" with your labs database name and also "SQL_FILE.sql" file with your database file.

Note: If you have more than one .sql file repeat the below command w.r.t to DATABASE_NAME and sql file.

`````
mysql -u root DATABASE_NAME<SQL_FILE.sql
`````
Later, make changes to the database credentials of the lab by modifing config.php file within the sources. Ensure that these four things are mentioned on to the config.php file

 1. $db = "DATABASE_NAME" #The database name should match with the name given at db_config.sh file
 2. $db_host = "localhost"; #Database host should be localhost
 3. $db_user = "root"; #Database user should always be root
 4. $db_password = ""; #password should be left blank