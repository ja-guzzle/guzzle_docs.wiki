Video: https://www.youtube.com/watch?v=PS5jBIYW1JE 

## Pre-Req 
1. For deploying guzzle , apart from the guzzle binary, you need following: components:
- JDK 1.8.x 
- A database to store guzzle repository (this can be Mysql, Oracle, SQL Server and posgres. Other DB will also work). Guzzle also supports Phoenix (if one wants to keep entire Guzzle install depended on native hadoop components)
- Spark : standalone distribution of spark or you one that comes bundled with Hadoop distribution 

**Windows support**
We have tested Guzzle on Linux, but Guzzle uses Node (you need to get windows install for it- what guzzle bundles is the Linux 6.14.2-linux-x64). Rest of the components are all Java: Elastic search, Guzzle API services (runs on JVM)  and Spark 

Below are steps to setup a Docker image / VM with all the pre-req

**Not must if you have Linux server or VM of your own**

1. You can setup guzzle on the Docker container and her are steps to create one. You can spin Docker container on 192.168.1.146 or 156 machine if you wish you.


```shell
# Few commands here to create docker container:
# Login we 159 or 146 machine using your JA ID with Docker installed
sudo bash

# Create Centos:7 container. The container may be present with same name so please change. Do take note that three ports being 
#forwarded. If others have crated then you have to create with new name ports. docker ps -a to  see all the existing containers
docker run -it -d --name testguzzle --hostname testguzzle.ja.com  -p 38082:8082 -p 3322:22 -p 39090:9090 --privileged centos:7 /sbin/init

# Login inside the container
docker exec -it testguzzle /bin/bash

# install required packages
yum -y install sudo wget initscripts net-tools openssh-server openssh-clients

# start SSH service so that you can directly ssh into docker container from your laptop
systemctl start sshd

# Change root password. And also create a new user guzzle to run guzzle env (better don't use root)
passwd
adduser guzzle
passwd  guzzle
mkdir /guzzle
chown guzzle:guzzle /guzzle


su # enter root password that you set

yum -y localinstall https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm
yum -y install mysql-community-server

# Mysql has to make a setting change to allow null timestamp

vi /etc/my.cnf
# Enable explicit timestamp default
explicit_defaults_for_timestamp = 1
skip-grant-tables


#Login to mysql using password less
mysql

update mysql.user set authentication_string=password('password') where user ='root' and host='localhost';

# post this remove  from my.cnf
skip-grant-tables

#restart mysql
systemctl restart mysqld

# login to mysql using password
mysql -u root -p

SET GLOBAL validate_password_policy=LOW;
set password=password('password');

exit







# Additional steps to setup Spark and JDK:

yum -y install java-sdk
cd /opt
mkdir spark_rel
cd spark_rel
wget https://archive.apache.org/dist/spark/spark-2.3.1/spark-2.3.1-bin-hadoop2.7.tgz
tar xzf spark-2.3.1-bin-hadoop2.7.tgz
ln -s /opt/spark_rel/spark-2.3.1-bin-hadoop2.7 /opt/spark


```



## Installing Guzzle 

```shell
# Login to docker container - either direct ssh into container or via host 192.168.1.146:3322 (or via host 192.168.1.146:22 and doing docker exec)

# Create guzzle repository and sample test database to store table
mysql -u root -p 
create database guzzlerepodb;       
GRANT ALL PRIVILEGES ON guzzlerepodb.* TO 'guzzlerepo'@'%' IDENTIFIED BY 'guzzlerepo';
create database guzzle_test;
CREATE TABLE guzzle_test.users (
  id int(11) DEFAULT NULL,
  first_name varchar(50) DEFAULT NULL,
  last_name varchar(50) DEFAULT NULL,
  gender varchar(50) DEFAULT NULL,
  age int(11) DEFAULT NULL,
  email varchar(50) DEFAULT NULL,
  ip_address varchar(20) DEFAULT NULL,
  created_time date DEFAULT NULL
);
create table guzzle_test.users_tgt like guzzle_test.users;     

su - guzzle
cd /guzzle
# Bring guzzle binary form Devt serve (can manually do sftp to your machine and push it to docker or your desired machine). Password is maria_dev

scp -P 2222  maria_dev@192.168.1.207:/guzzle_release/guzzle-0.6.0.tar.gz .
tar xzf guzzle-0.6.0.tar.gz

# this can be added into the ~/.bash_profile
vi ~/.bash_profile
export SPARK_HOME=/opt/spark 
export PATH=$SPARK_HOME/bin:$PATH 
export GUZZLE_HOME=/guzzle/guzzle-0.6.0


#Then source the env variables
. ~/.bash_profile


# Bring the seed guzzle config 
mv $GUZZLE_HOME/sample_conf $GUZZLE_HOME/conf 



# Copy jdbc driver for mysql mysql-connector-java-5.1.46.jar
cd $GUZZLE_HOME/api
jar xf api-0.0.1-SNAPSHOT.jar BOOT-INF/lib/mysql-connector-java-5.1.6.jar
cp BOOT-INF/lib/mysql-connector-java-5.1.6.jar $GUZZLE_HOME/libs
rm -rf  BOOT-INF

# create empty passphrase file. This can contain any complex passphrase added
touch $GUZZLE_HOME/conf/passphrase

# Setup guzzle repo:
java -cp $GUZZLE_HOME/libs/*:$GUZZLE_HOME/bin/* com.justanalytics.guzzle.common.DatabaseInitializer 



 #change the port and IP . the IP should be exposed port for API which is 39090 in our case
vi $GUZZLE_HOME/web/index.html

cd $GUZZLE_HOME/scripts
./startup.sh


```

## Other items (this are optional):

```
# Generate encrypted password for  repository account:
java -cp $GUZZLE_HOME/libs/*:$GUZZLE_HOME/bin/* com.justanalytics.guzzle.common.EncryptionUtil
# When prompted type guzzlerepoand get the encrypted password

vi $GUZZLE_HOME/conf/gyzzle.yml
# update JDBC URL , users and password (put encrypted password in "
# Log directory and other settings
# type should be jdbc (for oracle, sql server etc) ,mysql and phoenix 

vi $GUZZLE_HOME/api/application.yml
# update JDBC URL , users and password (put encrypted password in "
# Updates ports for elastic search and the applicationui


#If encounter any issue then generate the script  and manually run it on DB. For Oracle the things to replace are varchar to varchar2; double to NUMBER(38,10), BIGINT to number(38), LONGTEXT to CLOB.

java -cp $GUZZLE_HOME/libs/*:$GUZZLE_HOME/bin/* com.justanalytics.guzzle.common.DatabaseInitializer generate > guzzle_ddl.sql
```

## Other references:
1. how to create new guzzle build from current source code and deploy it:
https://github.com/ja-guzzle/docs/wikis/design/Guzzle-archive-deployment-runbook
2. Run book - this is older version : https://github.com/ja-guzzle/docs/wikis/design/ingestion-deployment-runbook
3. UI run book: https://github.com/ja-guzzle/docs/wikis/design-/Guzzle-UI-deployment-runbook (this again is  not relevant)
