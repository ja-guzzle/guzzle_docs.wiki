## Table of Contents
* **[Overview](#overview)**
* **[Azure resources setup](#azure-resources-setup)**
* **[Guzzle Setup](#guzzle-setup)**
* **[Azure resources setup](#azure-resources-setup)**
* **[1. Create  **Azure Blob storage to host the**](#1.-create-**azure-blob-storage-to-host-the**)**
* **[2. Create  **Azure ADLSv2 to store the target tables**](#2.-create-**azure-adlsv2-to-store-the-target-tables**)**
* **[3. Crate **Databricks Workspace**](#3.-crate-**databricks-workspace**)**
* **[4. Azure SQL Server DB and SQL Server Instance](#4.-azure-sql-server-db-and-sql-server-instance)**
* **[5. VM To run Guzzle API and UI application](#5.-vm-to-run-guzzle-api-and-ui-application)**
* **[Guzzle Setup](#guzzle-setup)**
* **[1. Fuse for mounting blob to Oracle](#1.-fuse-for-mounting-blob-to-oracle)**
* **[2. Download Guzzle release bundle](#2.-download-guzzle-release-bundle)**
* **[3. Guzzle configuration changes](#3.-guzzle-configuration-changes)**
* **[4. Test sample guzzle job](#4.-test-sample-guzzle-job)**


## Overview
### Azure resources setup
1. Azure Blob storage to host the Guzzle home
2. Azure ADLSv2 to store the target tables
3. Databricks Workspace and mount Guzzle home
4. Azure SQL Server DB and SQL Server Instance
5. VM To run Guzzle API and UI application

### Guzzle Setup
1. Download Guzzle release bundle
2. Download JDBC Driver for SQL Server
3. Fuse for mounting blob to Oracle
4. Guzzle configuration changes
5. Test sample guzzle job


## Azure resources setup
### 1. Create  **Azure Blob storage to host the**
Storage Account Name: testguzzleblob
![image](https://guzzledevops.blob.core.windows.net/github/c9e470146affff8c037b8dedfff59a31.png)

Create the container to store the Guzzle home in this storage account:
a. Go to stroage account and click on Blobs
![image](https://guzzledevops.blob.core.windows.net/github/9d367072ba6ae7ed05a0fae5ce7afa8c.png)

b. Enter the container name **guzzlehome** and press ok
![image](https://guzzledevops.blob.core.windows.net/github/b5d223c45120c837032496ffbde3308e.png)

c. Retrieve the access key for storage account testguzzleblob
![image](https://guzzledevops.blob.core.windows.net/github/001326fb10ba2ac92d5f166da23527c8.png)


### 2. Create  **Azure ADLSv2 to store the target tables**
Storage Account Name: testguzzleadlsv2

![image](https://guzzledevops.blob.core.windows.net/github/dc9d7ae3e191674f4ba498568756118f.png)

Click on Next to got Advanced Settings and Enable "Hierarchical namespace"
![image](https://guzzledevops.blob.core.windows.net/github/3b6f0a30208f81c6e3aeefa98a01df02.png)

The click Review and Crate


Create the container to store the *data* in this storage account:
a. Go to storage account testguzzleadlsv2 and click on "Data Lake Gen2 file systems")

![image](https://guzzledevops.blob.core.windows.net/github/6faf42a752454b9bd29cf7aaa9497f90.png)

b. Enter the file system name **data** and press ok
![image](https://guzzledevops.blob.core.windows.net/github/6c14f85dacec9ad7ec900415e9140abe.png)

c. Retrieve the access key for storage account testguzzleadlsv2. This is required for DB Workspace cluster creation:
![image](https://guzzledevops.blob.core.windows.net/github/13526ffb2d492a18b82a298fe0de578d.png)


### 3. Crate **Databricks Workspace**
a. Create DB Workspace
![image](https://guzzledevops.blob.core.windows.net/github/67f4a15e6ede0b898399f5c9c53e4030.png)
Enter all the details as highlighted below:
![image](https://guzzledevops.blob.core.windows.net/github/643ce1bb0d2cce808692acdcfd513a08.png)

b. Go to "testguzzle" workspace, "Launch Workspace" and Create the "test" cluster with below settings:
![image](https://guzzledevops.blob.core.windows.net/github/9c4c809983237198f7b35d3128d3ced2.png)

Go to Advance settings and place following:

For Spark tab, put the Env Variabel and the Access key for testguzzleadlsv2  (look at step 2.c. to get the info)
![image](https://guzzledevops.blob.core.windows.net/github/4608d039dde27d0606ec80cb9491947e.png)
```xml
fs.azure.account.key.testguzzleadlsv2.dfs.core.windows.net qdYM4RrzuhPTx9AQ+vuRQO9+o3xOmmka/9cWuVUOwC+SBCA16hSF8H/xwemEIEvEGbshajm7Nt4Q1dfahzRoTQ==

PYSPARK_PYTHON=/databricks/python3/bin/python3
GUZZLE_HOME=/dbfs/mnt/guzzle
```
c. Click on Create Cluster. It will take upto 1 min  to create cluster

d. Launch Notebook and create following cells:
![image](https://guzzledevops.blob.core.windows.net/github/7f1473ac5d9555dea1526483da067502.png)

![image](https://guzzledevops.blob.core.windows.net/github/50a23efbefec3e7eabc20b54061580e2.png)

```scala
dbutils.fs.mount(
  source = "wasbs://guzzlehome@testguzzleblob.blob.core.windows.net/",
  mountPoint = "/mnt/guzzle",
  extraConfigs = Map("fs.azure.account.key.testguzzleblob.blob.core.windows.net" -> "z7nxS6O2WVGeHfjMRvjVYeQ3P5t+qBSiA1r2gI0cOP3JiLQl03mX27ZPvuZBBJZOabNwUwfDSlE03uQeukgq9Q=="))
```

Test the mounted directory is working:
```shell
%sh
ls -ltrh /dbfs/mnt/guzzle
```

Create the database to store the target tables. The storage of this shall be ADLSv2 (the keys are added on spark config in the step 3.b above)
```sql
%sql
create database demo location 'abfss://data@testguzzleadlsv2.dfs.core.windows.net/hive/demo';
create table t1(i int);
insert into t1 values(1);
```

Create init script file which is required for Databricks to correctly capture guzzle logs for the driver program:

```shell
%sh
echo "log4j.appender.RollingAppender=org.apache.log4j.DailyRollingFileAppender
log4j.appender.RollingAppender.layout=org.apache.log4j.PatternLayout
log4j.appender.RollingAppender.DatePattern='.'yyyy-MM-dd
log4j.appender.RollingAppender.layout.ConversionPattern=[%p] %d %c %M - %m%n
log4j.logger.com.justanalytics=INFO, RollingAppender
" > /dbfs/guzzle-log4j.properties

mkdir -p /dbfs/databricks/initscript
echo "#!/bin/bash
cat /dbfs/guzzle-log4j.properties >> /databricks/spark/dbconf/log4j/driver/log4j.properties
cat /dbfs/guzzle-log4j.properties >> /databricks/spark/dbconf/log4j/executor/log4j.properties
" > /dbfs/databricks/initscript/init.sh

```
![image](https://guzzledevops.blob.core.windows.net/github/ab25e0b8de689a84bb1a15896ca9cfad.png)

Update the cluster Init Scripts to to incude the init script generated using the notebook above:
The script has to be set to: dbfs:/databricks/initscript/init.sh 
The cluster has to be restarted post taht

![image](https://guzzledevops.blob.core.windows.net/github/af3ac3199ec1b318b03d8deb0aec541a.png)

![image](https://guzzledevops.blob.core.windows.net/github/a1f365147fd234bab5ff74e96bcf0d76.png)

### 4. Azure SQL Server DB and SQL Server Instance
Db name: testguzzledb
Server: testguzzledbserver (the full host name shall be: testguzzledbserver .database.windows.net)
User: demo
Password: Admin@123


![image](https://guzzledevops.blob.core.windows.net/github/1941661675044dd0ed1f92cbe2cc4f15.png)

### 5. VM To run Guzzle API and UI application
a. Create VM
VM Name: testguzzlevm
Hostname: testguzzlevm(the full host name shall be: testguzzlevm.eastasia.cloudapp.azure.com)
User: demo
Password: Admin@123456

![image](https://guzzledevops.blob.core.windows.net/github/4982397a1f0ea66ead1000d430885092.png)

b. Configure the domain name for the VM:

![image](https://guzzledevops.blob.core.windows.net/github/b3798a7461939d5f2028ab5dbedc2b4a.png)

![image](https://guzzledevops.blob.core.windows.net/github/820e41c934ef1827f86b8fc9a63c1fcb.png)

c. Enable Network access (opening all the ports to be accessible from JA VM aka JA public ip)
![image](https://guzzledevops.blob.core.windows.net/github/f8934f97225459367f2789efcb468ba6.png)

## Guzzle Setup
### 1. Fuse for mounting blob to Oracle
a. Login to guzzle vm with demo user account
Host: testguzzlevm.eastasia.cloudapp.azure.com
User: demo
Password: Admin@123456

When prompted for password, enter the demo account password above

b. Install the fuse package
```shell
sudo rpm -Uvh https://packages.microsoft.com/config/rhel/7/packages-microsoft-prod.rpm
sudo sudo yum install blobfuse fuse -y        
echo "user_allow_other" | sudo tee -a /etc/fuse.conf
sudo mkdir /mnt/blobfusetmp
sudo chown <username> /mnt/blobfusetmp
```

c. Mount the guzzle home
```shell
echo "accountName testguzzleblob
accountKey z7nxS6O2WVGeHfjMRvjVYeQ3P5t+qBSiA1r2gI0cOP3JiLQl03mX27ZPvuZBBJZOabNwUwfDSlE03uQeukgq9Q==
containerName guzzlehome" > /home/demo/fuse_connection.cfg


chmod 777 /home/demo/fuse_connection.cfg
sudo mkdir /guzzle
sudo chmod 777 /guzzle
sudo -H -u demo bash -c "blobfuse /guzzle --tmp-path=/mnt/blobfusetmp -o allow_other --config-file=/home/demo/fuse_connection.cfg -o attr_timeout=240 -o entry_timeout=240 -o negative_timeout=120 --file-cache-timeout-in-seconds=10"
cd /guzzle
echo "test" >a.log
ls -ltrh
```


### 2. Download Guzzle release bundle
a. Login to VM
b. Download the package using the commands below:
```shell
cd guzzle
wget -q https://guzzlesa.blob.core.windows.net/guzzle-release/guzzle-0.7.34.tar.gz
tar xzf guzzle-0.6.7.tar.gz  --strip-components 1 
cd libs
wget -O mssql-jdbc-6.1.0.jre8.jar https://guzzlesa.blob.core.windows.net/guzzle-release/mssql-jdbc-6.1.0.jre8.jar?sv=2018-03-28&ss=bqtf&srt=sco&sp=rwdlacup&se=2019-05-22T12:48:38Z&sig=gUNYA948mxn5rXzZG2yyv6yLdXppXmZpkPpy7jO9%2Bb8%3D&_=1558500986434
mkdir ../api/libs
cp mssql-jdbc-6.1.0.jre8.jar ../api/libs
```
### 3. Guzzle configuration changes
1. Login to vm
```
Export guzzle_home
export GUZZLE_HOME=/guzzle



### 4. Test sample guzzle job
