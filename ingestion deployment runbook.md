*  Do the following on all nodes of hadoop cluster (One-time setup on Hadoop Cluster / VM)

Create file at /usr/hdp/current/spark-client/conf/hive-site.xml with following contents -

	<configuration>
	    <property>
	      <name>hive.metastore.uris</name>
	      <value>thrift://sandbox.hortonworks.com:9083</value>
	    </property>
	</configuration>

*  Create two folders on a shared network drive which is mounted on all nodes of the cluster. The paths of these two folders could be anything. The same paths should be referred to in the spark-submit command. (One-time setup on Hadoop Cluster / VM)


/guzzle/guzzle_config           - for guzzle config directory which is accessible from all nodes. under this folder, all environments, logical & physical endpoints and job configuration files are placed
/guzzle/shared					- for shared library dependencies which are accessible from all nodes

*  Copy the guzzle config folder to the shared network folder created for guzzle config

scp -r -P 2222 sample-config/csv-to-hive/* maria_dev@localhost:/guzzle/guzzle_config


*  Copy the external dependency jar files required to the shared folder created for shared library

./gradlew copyDependencies

scp -r -P 2222 dependencies/jackson-dataformat-yaml-*.jar maria_dev@localhost:/guzzle/shared


*  Build the ingestion jar file and copy it to the hortonworks cluster edge node from where spark job will be submitted.

./gradlew build

scp -P 2222 build/libs/ingestion.jar maria_dev@localhost:~/


*  Create the target hive table for the ingestion job. If the target hive table is in a separate hive schema, create the schema first.

create database test;
drop table test.users;
create table test.users ( id int, name string, age decimal(2,0), created_time timestamp) partitioned by (instance_id bigint, location string, system string);


*  Create the "lookup table" for custom sql validation using subquery (if there are any), in the hive database.

create table test.test (name string);
insert into test.test values("jane");
insert into test.test values('user3');


*  Upload the delimited file and control file to hdfs

upload users.csv & users.ctl to /ingest-test folder on HDFS (this is the path configured in )


*  Login to the hortonworks VM as maria_dev user (because the ingestion.jar file was uploaded to maria_dev's home folder). And run the following command

spark-submit --num-executors 2 --driver-memory 512m --executor-memory 512m --files /usr/hdp/current/spark-client/conf/hive-site.xml --conf spark.yarn.appMasterEnv.GUZZLE_CONFIG=/guzzle/guzzle_config --conf spark.batchpipeline.threads=4 --master yarn --deploy-mode cluster --driver-class-path /usr/hdp/current/phoenix-client/phoenix-client.jar:/guzzle/shared/jackson-dataformat-yaml-2.6.5.jar --class com.justanalytics.guzzle.ingestion.Main /home/maria_dev/ingestion.jar job_config_name=users-ingest-job environment=test location=IN system=default job_instance_id=123


