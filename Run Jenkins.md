For hdp26 and hdp31 environment: 
*  Jenkins link : http://192.168.1.207:15500/ 
*  User : guzzle
*  Pass : guzzle
*  Pipeline name: 
   * hdp26 : guzzle_test
   * hdp31 : guzzle_test_suite_hpd31
 
For databricks environment: 
* Jenkins link : http://guzzledev.southeastasia.cloudapp.azure.com:8083/
* User : admin	
* Pass : admin
* Pipeline name: guzzle_test_suite

![image](https://guzzledevops.blob.core.windows.net/github/fa4b9bcfd465f3d029c9d850055e9742.png)

Choose a suitable pipeline for running

In pipeline guzzle_test:
![image](https://guzzledevops.blob.core.windows.net/github/11649b41cedcf79aa58731a83d37241e.png)

To run pipeline , click ![image](https://guzzledevops.blob.core.windows.net/github/8c95e46512448a4eb90f7d9aa3254241.png)

To config pipeline , click ![image](https://guzzledevops.blob.core.windows.net/github/600b74fd40f4b03bdd7dea31ea9098f2.png)

After click Configure, choose tab Pipeline 
![image](https://guzzledevops.blob.core.windows.net/github/1ec2246f8e06946f81e1f2bb14f61950.png)

In this box , find '-Dcucumber.options= --tag @'. look for the tag of testcase you want to test in the below testcase file then add behind @
Ex: '-Dcucumber.options= --tag @ing-fnc-0001'
Click button Apply to save config then return Pipeline Page to run test

[guzzle_regression_test_suite_v0.3.xlsx](https://guzzledevops.blob.core.windows.net/github/101c10d1ef5a522819d867f9afb392fe.xlsx)
[processing_testcases.xlsx](https://guzzledevops.blob.core.windows.net/github/51820be8ad95537976861078490bd10b.xlsx)