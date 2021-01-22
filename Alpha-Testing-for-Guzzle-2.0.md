## Table of Contents
* **[Video](#video)**
* **[Setting up 2.0 Env](#setting-up-2.0-env)**
* **[Example upgrade script. ](#example-upgrade-script.-)**
* **[Things to note before you externalize guzzle_home, guzzle repo database and spark](#things-to-note-before-you-externalize-guzzle_home,-guzzle-repo-database-and-spark)**
* **[Optional : Configuring Shared storage , Azure SQL Repository and Databricks](#optional-:-configuring-shared-storage-,-azure-sql-repository-and-databricks)**
* **[To mount the guzzle home in the same path as DBFS ](#to-mount-the-guzzle-home-in-the-same-path-as-dbfs-)**
* **[Migrating existing config from 1.0 to this env - WIP](#migrating-existing-config-from-1.0-to-this-env---wip)**
* **[Upgrade from 1.0 to 2.0](#upgrade-from-1.0-to-2.0)**
* **[Atlas Sync](#atlas-sync)**
* **[to start the Atlas (as it does not start using startup.sh script today)](#to-start-the-atlas-(as-it-does-not-start-using-startup.sh-script-today))**
* **[to stop the Atlas (as it does not start using stop.sh script today)](#to-stop-the-atlas-(as-it-does-not-start-using-stop.sh-script-today))**
* **[Password](#password)**



## Video
https://web.microsoftstream.com/video/3337beb3-b5a9-475a-aacd-43ccf7aaf957

## Setting up 2.0 Env
1. Create VM using image: 
https://portal.azure.com/#@justanalytics.com/resource/subscriptions/c442b3e2-5c99-4758-a65e-0ae1381f3f32/resourceGroups/Guzzle_Dev/providers/Microsoft.Compute/galleries/guzzle/images/guzzle_2.0/versions/2020.09.05/overview
1. Fill in the standard VM details and click on Review and Create . You can create VM in any subscriptions: 
![image](https://guzzledevops.blob.core.windows.net/github/f91a72764e02d5394ea84bd436f67c8a.png)
1. Once the VM comes up in (estimated 4-5 min)  then setup DNS. 
![image](https://guzzledevops.blob.core.windows.net/github/fcc620037cf4c92baed01959145dfe27.png)
1. Also modify the existing firewall rule of ssh port 22 to add 8082 and 9090 port to be opened up (best will be open to all the ports from JA's public IP as source IP - that way you force everything allowed form JA's VPN) 202.73.34.14/22,8082,9090
![image](https://guzzledevops.blob.core.windows.net/github/cdb31c937ff8173d92158a28c43d80bd.png)
1. Login to VM using the account guzzle , password below at the end). Guzzle account owns Guzzle env or using the account provided in step 1 which has sudo access you can run command : sudo su - guzzle. it will prompt for the password for demonadmin or wahtever account you used in the sudo). You will notice that Guzzle 2.0 has two env variables namely: GUZZLE_PRODUCT_HOME (which owns API ad Web application) and GUZZLE_HOME (which owns configs and logs). Its important to note that all the activities in Guzzle VM **must be done using guzzle account**

![image](https://guzzledevops.blob.core.windows.net/github/6693a09028794d27098d21e40545490c.png)
1. Once in VM you can start and stop the guzzle services from /opt/guzzlescript
![image](https://guzzledevops.blob.core.windows.net/github/0be0f14c0d1642c173716092b1c31711.png)
````shell
cd /opt/guzzlescript/
./stop.sh
./startup.sh
````
1. Update the index.html (its required first time) to put the correct hostname as per your VM
![image](https://guzzledevops.blob.core.windows.net/github/e6f343910c3124bf77e257f5fbbc2278.png)
1. Yo should be able to login to Guzzle 2.0 in this new env: https://guzzlemp237vm.southeastasia.cloudapp.azure.com:8082
![image](https://guzzledevops.blob.core.windows.net/github/57884b71570893d913278db976ab6bc3.png)
1. To do the upgrade, follow the approach similar to 1.0 (we will be providing release numbers as and when we publish new version for testing) . Login using guzzle account in the VM
To get the latest available build just run this upgrade. We will make sure the latest guzzle ui build is available as ui_latest:
````
# Example upgrade script. 
cd /opt/guzzlescript/
./upgrade.sh ui_latest
````

The above VM already upgraded to below version. We will keep you posted on recent builds as and when its release (should be every)
````
cd /opt/guzzlescript/
./upgrade.sh ui_20200905
````


1. Login the system after upgrade (do Ctl+F5) and you should see latest build of 2.0 - do 
**Note: ** Change password for guzzle account to strong password 

## Things to note before you externalize guzzle_home, guzzle repo database and spark
1. Can I use exiting 1.0 home and re-point it to new home: No you can't as the guzzle_home contains binaries also which will conflict with 1.0. You can' have same guzzle home pointing to 2.0 and 1.0. Best is to put use new container or a separate sub-directory in existing container for 2.0. 2.0 supports putting guzzle home in a sub director in existing container (you need dedicated container in 1.0 ). You can then migrate the configs to the conf folder in the guzzle_home of 2.0 once its are initialized as part of switching shared storage enablement 
1. Similar to Guzzle Home, you can't use guzzle repo database accross 1.0 and 2.0
1. **Info:** If there is need to point to Guzzle repo DB to a new database, the existing content has to be migrated. If not done, the API tables will be created /initialized on new database (if they are not present) and will not contain any existing users and their authorities, git access tokens and file upload information. Ideal is to point to external storage and repository at the beginning itself. When clickiing on "Re-initialize" guzzle repo, do take that this will force re-creation of guzzle runtime audit tables namely (job_info, job_info_param etc) to reflect any changes in context columns and stages in for batch. Again this re-init should be done with caution knowing that all the existing data is deleted
1. When pointing to shared storage, Guzzle does a merge of existing guzzle_home files into guzzle_home overriding common files, adding new files and keep the other files intact. When Force=Y is choosen then directory existing files are first cleaned up and then new content is updated.

## Optional : Configuring Shared storage , Azure SQL Repository and Databricks
If you want to test Guzzle 2.0 against Azure data components then follow below:
1. Go to Admin and update Shared Storage. Some pre-step. 
![image](https://guzzledevops.blob.core.windows.net/github/717dbf92bcf9f4a9482f6a33793abb05.png)
After is enabled you will see below:
![image](https://guzzledevops.blob.core.windows.net/github/c97f71c2f7d37bfedd112042eaeb0f07.png)
1. Its important to setup the databricks secret scope and ensure secretes are created for shared storage account access keys. DB workspace setup will fail if this setting is not set. 
1. Update Guzzle repository to point to Azure SQL. Do take that both run audits and API tables (like users table etc) will point to this one. Make sure you validate the Connection and latter update. After you update then you go to "Initializatin" tab to initialize.
![image](https://guzzledevops.blob.core.windows.net/github/86fece8d1191362e48f59e54fd646f78.png)
````
jdbc:sqlserver://sqlguzzlemp4.database.windows.net;database=guzzlemp232vmdb;encrypt=true;trustServerCertificate=true;create=false;loginTimeout=30;socketKeepAlive=true
````
Click on Re-initialize (actually this setups the guzzle repo tables in the new schema) 
![image](https://guzzledevops.blob.core.windows.net/github/5a976779d0207803337095c150ab03d5.png)
The table should show up in new database
 ![image](https://guzzledevops.blob.core.windows.net/github/9b206056d07b8e570b023d6649db186c.png)
1. Also ensure you point guzzle_home to /mount/guzzle in the .bash_profile after doing this so that the upgrade will work correctly (as upgrade uses the env ariable)
1. Do take note (and as shown in Video - there are two sets of tables in Guzzle repo - one which is API related are created as soon as we point the guzzle UI to new schema. And the guzzle runtime , audit and other tables gets created on reinalize button as it needs the input on context columns and stages. 
1. Go to compute and enter Databricks env details and Do "Setup Workspace". This may take upto 10 min. It will mount guzzle_home on the databricks workspace. You should then be able to run the jobs against databricks. To make the setup run faster you can enable cluster pool when setting up the env. Do take note that you don't have put prefix dbfs:/ for the Guzzle home
![image](https://guzzledevops.blob.core.windows.net/github/1da98d03f7369e8ae1eaecfbf72f8603.png)
While this is going on in the workspace you shall see the new cluster being created and updating the guzzle_home
![image](https://guzzledevops.blob.core.windows.net/github/12e1e84d91873d6d4b639cce8c812e4b.png)



## To mount the guzzle home in the same path as DBFS 
1. so that you can use refer to it in local spark with same path when using LFS
````
sudo bash
mkdir -p /dbfs/mnt
chown -R guzzle:guzzle /dbfs
 ln -s /mount/guzzle guzzlemp241vm ## or whateever is your guzzle mount in databricks
````
## Migrating existing config from 1.0 to this env - WIP
1. For now you can copy the configs from existing $GUZZLE_HOME/conf/default and instance to this env. Most of the configs have remained same except changes in batch-configs and job-groups which are top level folder (this is further changing as part of: https://github.com/ja-guzzle/guzzle_common/-/issues/407 
1. **Also ensure you retain the $GUZZLE_HOME/conf/instance/schema as per the VM** 
1. There is impact on ingestion "Schema and Validation" section as well as "common.yml". The Util to do this conversion is still in progress
### Upgrade from 1.0 to 2.0
1. jobs=> activities
1. job-groups=> pipelines (and move to parent directory that is conf/default)
1. logical-endpoints => datastores
1. batch-configs =>batches
1. Templates=>uploads (we will rename this in UI soon)
1. physical-endpoints=>connections
1. spark=>computes

## Atlas Sync
Atlas sync is manual and needs following steps:
1. Update /opt/guzzlescript/atlas_sync.sh file to reflect the correct hostname of atlas service
![image](https://guzzledevops.blob.core.windows.net/github/be4469b956de6bbdc71e02089b611308.png)
1. To start/stop run below command
```shell
# to start the Atlas (as it does not start using startup.sh script today)
/opt/guzzlescript/start_atlas.sh

# to stop the Atlas (as it does not start using stop.sh script today)
/opt/guzzlescript/stop_atlas.sh
````
1. To run atlas sync (till the UI is ready)
```shell
/opt/guzzlescript/atlas_sync.sh
````

## Password
f5t3yy8U#kRyZMg
