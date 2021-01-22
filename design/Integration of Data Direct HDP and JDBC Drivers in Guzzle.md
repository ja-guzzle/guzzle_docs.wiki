## Overview
Guzzle to leverage Data Direct JDBC drivers to connect to a wide range of sources ranging from databases, applications (mostly on-premise like SAP, etc) and SSAS applications (Salesforce, Eloqua, etc).

On top this Guzzle to leverage Hybrid Data Pipeline from DD to connecting the on-premise database from cloud circumventing all the firewalls.

Hybrid Data Pipeline Server will run separately, where various data sources can be registered.

Guzzle will connect to the Hybrid Data Pipeline Server through JDBC/ODBC driver managers provided by Data Direct to connect to a wide range of data sources configured in the Hybrid Data Pipeline Server.

On-Premise Connector is only available for Windows OS, hence it can only be used for data sources which reside on Windows OS