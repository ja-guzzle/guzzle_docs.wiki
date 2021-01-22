## Table of Contents
* **[Background](#background)**
* **[Infor](#infor)**
* **[SQL Mapping](#sql-mapping)**



## Background
1. At times we are suppose of as-is migration of existing jobs from current databases to Spark 
1. This typically entails creating staging layer as Hive/Delta tables either as managed or externabl tables with storage layer sitting HDFS or cloud storage
1. Wherever the subsequent layer in the existing legacy system is SQL or stored procedure, they can easily be converted to Processing or Ingestion job. Decision on choosing ingestion processing job is captured at https://github.com/ja-guzzle/docs/wikis/design/Ingestion-vs-Data-Processing 
1. This page covers different sytax porting that we have doing for the projects.It captures experiences, mapping of SQL syntaxes from other databses to Spark (there will be lot of resources on internet for this) - all that is beign done here is to capture this research and the real project experiences , short-cuts, cheat sheets do the faster


## Infor
1. Infor.. is ..very sp
### SQL Mapping

Sr. No|Infor SQL | Spark SQL | Example | Comments
---|---|---|---|---
*|CASE when col1 = xx then yyy when | adsf|asf|asdf


```sql
select * from table;
cp abc xyz

```



