## Background
1. Often there are really slowly changing master data
2. Do we simple snapshot them like rest of the tables like balances and other cycle fact or do effective dated
3. The implications are wide spread of this - like daily date means the table will grow fast and if we keep so many snapshot it blows up memory reqquirement for in-memory techs likePBI
4. There wide number of options to deal wiht: Daily date dim, put such columns in fact (have to put in so many facts) and make it effective dated - which best 


## Options:
1. Use Snapshot  instad of SCD2 - can use Delta without any issues
1. Use SCD2 feature of Guzzle wiht SK using Hive tables
1. We make the 2 work with Delta table  - should be small fix
1. We use UUID and template based processing approach of Guzzle for Delta - may give good performance
1. We look for some monotonically_increasing_id or some concept similar to Oracle sequence number 
1. Wait for Delta to support a data type called as "auto-increment" 


## Cons of Snapshot
snapshotting to fullfil SCD2 dim requirement expensive in terms of storage as well as compute?
For example,
1. If it's very slowly changing dimension, we still end up creating snapshots by duplicating 99.99% records and occupy space (agreed storage is cheap, but point 2 is compute).
1. If any report wants to take a look at last 1-2 year transactions by joining with SCD2 snapshotted dim then, this query has to read 365-730 dim shapshots to answer that query which is compute expensive as well.

Memory requirement on PBI:
![image](https://guzzledevops.blob.core.windows.net/github/acd248c1ae80b137912883789401bd20.png)

## Current implementation of sequence number in Guzzle
1. It uses row_number and max value
2. It will have issues if the job runs in parallel. the  sequence number may get messed up
3. Forces suffel (which is required in the world of ETL sometime - now for the sequence number)
5. Suffle always evil - we need it for various operations like counting distinct values, grouping by and merging data (though this can happen quite fast as it can do localy grouping and then agg)

