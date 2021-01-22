## Aug 2019
1. Fixing the market place offering : https://github.com/ja-guzzle/guzzle_common/issues/208 
1. Series of issues with Delta Support, Integration with Atlas
1. Test automation - Round 1 ongoing (Inern)
1. Scheduler (Inern)
1. Enhnacments to file upload and write

## Sept 2019
1. Market  Place and Databricks - Enhancements: https://github.com/ja-guzzle/guzzle_common/issues/208 and https://github.com/ja-guzzle/guzzle_common/issues/209 
1. UI prototype and finalizing the stack details
1. UI workflow finalized
1. Test automation - Round 1 (ingestion , processing, automation thru jenkins, databricks)
1. Scheduler Module


## Oct
1. UI  - First release
1. SSH Tunneling  and On-premise connectivity
1. Test automation - Round 2 (other Guzzle core module, Job groups)

## Nov
1. UI  - Second release
1. Security Enhancements
1. Test automation - Round 3 (Atlas sync, guzzle cli , metadata export etc)


## Dec
1. UI  - Third release
1. Metering
1. Market Place launch
1. Tutorial Videos and Documentation 
1. Test automation - Round 4 (UI)




## Cleaning the house:
1. UI
1. Security: This includes password and access keys (stored in key vaults)
1. Dev-ops: how to package and migrate Guzzle config from one env to other. We expect customer to Devt and Prod setup. 
1. Regression suite: complete and keep the core regression suite complete
1. Exception handling: We have to get better handling different exceptions. 
1. Market place and metering
1. Schema drift
1. HDP integration for on-premise sources , JSON 




## Future
1.  Making it more Azure native - key vaults , logs , Azure SQL WH / SQL as target and source (apart from ADLS) - via JDBC they are working but have to check on performance and tuning params
1. Wizard based import of the sources - to quickly rampup somee of the sources 
1. Connectors  - we have to get some critical apps in - we can't go with zero for Dec, which means cdata integration
1. CDC support for database using logs

