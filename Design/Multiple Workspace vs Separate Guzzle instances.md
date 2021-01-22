## Multiple Workspace
1. Leverage same node and API instance reducing overheads ,but on flip side there is scalibility issue with this option
1. Ability to allow aggregated view of jobs runs 
1. Introduces two level of configs - the instance level and workspace level 
1. May reach scalability issue as Guzzle offers more services like Scheduling and Rest API specially when more workspaces running on same instances


## Separate instance
1. Clear isolation of each workspaces which run in separate instances - keep security deign simple, keeps the admin and code path simple
1. We can scale each instance independently
1. Simplifies manageability including provision of new instance 
1. Metering is very clean for the Guzzle VM 
1. In future the instances can run on docker- reducing overheads of OS as customer try to host more instances
1. Simplifies some of the global guzzle concepts like: guzzle.yml where we store context columns 
1. Does not introduce two levels of config - its just one now
1. Aligns to how Guzzle was design from day1.


## Decision
1. To go with separate instances for incases where customer want to use Guzzle for different application
1. Also separate env will be separate instances
1. Most of the cloud services are designed to run independent instances this applies to: Data Factories, DB Workspace etc. 
