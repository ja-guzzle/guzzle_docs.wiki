## Create HTTP Linked Service to call Guzzle REST APIs:  
Click on Connections:  
![Screenshot_2020-04-02_at_2.47.03_PM](https://guzzledevops.blob.core.windows.net/github/92579df050b978c75411d62b97aeadc3.png)  


Click on New:  
![Screenshot_2020-04-02_at_2.47.32_PM](https://guzzledevops.blob.core.windows.net/github/9b59ccf3fa5b9ed44bc3a12a98a3cdd7.png)  


Choose HTTP Linked Service:
![Screenshot_2020-04-02_at_2.47.53_PM](https://guzzledevops.blob.core.windows.net/github/fa8929fc50d58e5d40e6e55c1af9be7d.png)


Choose integration runtime. Enter Base URL as Guzzle API URL. If you are using valid SSL certificates (issued by certificate authority) for running Guzzle API then enable Server Certificate Validation. Choose Basic Authentication Type. Enter username and password for native Guzzle user (credentials of Azure AD will not work). Click on Create once it is done.
![Screenshot_2020-04-02_at_2.49.11_PM](https://guzzledevops.blob.core.windows.net/github/10c7ab4c3715bc829413f7b3d9b1080e.png)  

## Call Guzzle REST API which triggers Guzzle job:  

Create new dataset:  
Create dataset with relative URL as: **/api/execute/job**  
![Screenshot_2020-04-02_at_2.50.18_PM](https://guzzledevops.blob.core.windows.net/github/70e7f9c99232e57208191479164aeee2.png)  


Choose HTTP type of dataset:
![Screenshot_2020-04-02_at_2.50.42_PM](https://guzzledevops.blob.core.windows.net/github/a26d6f0fc482d94909d9e161cea25a81.png)


Choose format as JSON:
![Screenshot_2020-04-02_at_2.50.57_PM](https://guzzledevops.blob.core.windows.net/github/44eb392f9628e888d562b19d1ad3a49d.png)


Choose Guzzle HTTP Linked Service which was created earlier. Also Specify relative url of Guzzle API
![Screenshot_2020-04-02_at_2.53.20_PM](https://guzzledevops.blob.core.windows.net/github/ace7b9b1678e21083c438921a31c14ca.png)


Add Lookup Activity in ADF Pipeline and configure Settings tab like following:
![Screenshot_2020-04-02_at_2.55.16_PM](https://guzzledevops.blob.core.windows.net/github/64f5b784734103d3757da9828bed62f9.png)
Request body json is like following:
```json
{
  "name": "dq1",
  "jobParameters": {
    "system": "test",
    "business_date": "2020-01-08 18:31:10",
    "guzzle.spark.name": "local1",
    "environment": "test"
  }
}
```

When we debug pipeline, we will get job instance id of triggered job in response of API call:
![Screenshot_2020-04-02_at_3.17.51_PM](https://guzzledevops.blob.core.windows.net/github/92c46a31202cfe3771fb09de7ebfdb7f.png)


## Call Guzzle REST API which triggers job group:  
Create dataset with relative URL as: **/api/batches/run_job_group**  

Use lookup activity to call API (using HTTP linked service) which triggers job group with following settings:  
**Request Method**: POST  
**Additional Headers**: Content-Type: application/json  
**Request Body**:
```json
{
  "system": "test",
  "location": "SG",
  "business_date": "2020-04-02 16:01:27",
  "guzzle.spark.name": "local1",
  "job_group": "USERS_INGESTION",
  "environment": "test2"
}
```
When we debug pipeline, we will get job instance id of triggered job group in response of API call (similar to job trigger API)  


## Call Guzzle REST API which initializes a batch record:  
Create dataset with relative URL as: **/api/batches/initialize**  

Use lookup activity to call API (using HTTP linked service) which initializes batch record with following settings:  
**Request Method**: POST  
**Additional Headers**: Content-Type: application/json  
**Request Body**:
```json
{
  "contextParams": {
    "system": "sp"
  },
  "businessDate": "2020-04-02 16:11:38",
  "environment": "test2"
}
```
When we debug pipeline, we will not get anything in response of the API call

## Call Guzzle REST API which initializes batch records for multiple days:  
Create dataset with relative URL as: **/api/batches/initialize**  

Use lookup activity to call API (using HTTP linked service) which initializes batch record with following settings:  
**Request Method**: POST  
**Additional Headers**: Content-Type: application/json  
**Request Body**:
```json
{
  "contextParams": {
    "system": "sp",
    "location": "all"
  },
  "businessDateRange": {
    "startDate": "2020-04-02 16:00:00",
    "endDate": "2020-04-06 16:00:00"
  },
  "period": "1",
  "environment": "test2"
}
```
When we debug pipeline, we will not get anything in response of the API call

## Call Guzzle REST API which triggers a stage of the batch:  
Create dataset with relative URL as: **/api/batches/run_stage**  

Use lookup activity to call API (using HTTP linked service) which triggers stage with following settings:  
**Request Method**: POST  
**Additional Headers**: Content-Type: application/json  
**Request Body**:
```json
{
  "param1": "value1",
  "system": "sp",
  "guzzle.spark.name": "local1",
  "stage": "STG",
  "environment": "test2"
}
```
When we debug pipeline, we will not get anything in response of the API call

## Call Guzzle REST API which triggers multiple stages of the batch:  
Create dataset with relative URL as: **/api/batches/run_stage**  

Use lookup activity to call API (using HTTP linked service) which triggers stage with following settings:  
**Request Method**: POST  
**Additional Headers**: Content-Type: application/json  
**Request Body**:
```json
{
  "param1": "value1",
  "system": "sp",
  "guzzle.spark.name": "local1",
  "stage": "STG,FND,PLP",
  "environment": "test2"
}
```
When we debug pipeline, we will not get anything in response of the API call
