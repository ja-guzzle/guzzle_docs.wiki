## Overview
To ensure we have consistent design principle to deliver the frameworks that meet [RACE OIL](/guzzle/docs/wikis/Guzzle-Goals-RACE-OIL) goals, we need to ensure the system is design to keep it sustainable.


## Principles 
Key design principle underpinning Guzzle are: 
### Simple
To ensure we keep simplicity in mind when designing every bit of . The simplicity is at all the fronts including:
* Configurations
* User interface
* Run-time audit / logs
* Source code, class design etc : This is crucial. Once the code starts bloating up - we gotta think how to break it down to be more manageable and scalable

#### Configuration
Simplify the configuration for the most typical cases, choose [Convention Over Configuration](https://en.wikipedia.org/wiki/Convention_over_configuration) while designing the frameworks within Guzzle. This will ensure that framework needs minimal configuration to make it simpler to use for the typical use-cases, without losing it's flexibility to achieve more complex goals. 

#### User interface
* Responsive - Should use Bootstrap, CSS, HTML5 for UI components
* Intuitive  - Use widely adopted opensource components provided by bootstrap, and ReactJS wrappers of the bootstrap components

### Debugging
Ease of debugging should be at the heart all what we build. This debugging comes into play when we are building Guzzle as well as deploying and running in production sites. We should build in standard trace levels.

* Use TRACE, DEBUG, INFO, WARN, ERROR, FATAL appropriately. Especially use TRACE and DEBUG generously to debug issues when they arise.
* Use idiomatic scala libraries like [Typesafe Logging](https://github.com/typesafehub/scalalogging) to make the code less verbose, by avoiding conditional logging like `if(logger.isDebugEnabled) { logger.debug("...") }`.

### Modules
Guzzle is broken down into following modules. We need to ensure the functionalities are rightly mapped to each module



### Leveraging and learning open source
We are going to leverage open source code (first class). However there are case where we just want to draw inspiration in terms of design standards, modules, etc.


## Coverage
### Tooling
To define the set of tools that we will be using across the board. This may get mixed up with sources and targets that we are going to support in our frameworks. But primarily tooling refers to what we will be using for building the frameworks. We can document both of this in same wiki if they are tightly coupled. 

##### Programming Languages & Frameworks

* Spark with Scala for framework code for most frameworks internally (ingestion & data processing)
* Airflow with Python for orchestration

##### DevOps / Test Automation

* Cucumber
* Jenkins
* Docker 
* SonarQube / codacy for code quality (In progress)

##### Opensource Frameworks

* Spring Boot for microservice style APIs
* Apache Spark
* Apache Airflow
* ReactJS (for UI)
* Apache Atlas

##### IDEs

* IntelliJ IDEA
* PyCharm for Python if necessary (very limited python)



Common services may create well-encapsulated services which can be used by specific frameworks (ingestion, etc..). These common services may be implemented in one of the following ways.
	* REST APIs - Exposed as micro services which have well-defined REST APIs. Advantages of this approach are -
		* REST APIs, being language independent, can be used from Scala code as well as python code. 
		* REST API endpoint for capturing runtime data audit log. The same REST API can be invoked from any framework (ingestion, housekeeping, data processing) to send the audit log, runtime information without having to write similar logic in different programming languages.
	* Libraries - Some of the common services may be embedded as libraries (compiled into jar files and added as a dependency in the target framework which wants to use it).
		* Example - Logging utility which wraps slf4j.

* Code should be unit testable. Design the classes/interfaces so that unit tests can be written. For spark code, use unit testing framework - https://github.com/holdenk/spark-testing-base



### Runtime / deployment Model
This is very crucial. We are going to be building set of native modules which may have their own runtime (like ingestion may heavily use Spark). The "Data Processing" should support running source SQL at source (which is quite natural) or at target (might be quite tricky)

* For all the spark code, the runtime will be Spark on YARN

### Naming convention and Coding Standards
To ensure we agree on the naming convention and coding standards for every bit of code that we write : SQL, Scala, shell script. We don't have to invent one. Lets just follow what we get out there - and bridge any minor gaps we see. 

Naming standards should stretch to file naming conventions etc.

Follow standard naming conventions documented at -

* Scala - [Scala Naming Convention](https://docs.scala-lang.org/style/naming-conventions.html)
* Python - https://www.python.org/dev/peps/pep-0008/


### OOD 
Lets be clear on how we pin down the class design at a broader level so that people can refer to it when building new piece of code. Using interface paradigm where in the specific implementation are implementing the specific set of the calls. This can be brief (sufficient for average programmer programmer to understand) and we don't document the basics of oop or how functional programming works in Scala.


### Logging services
Log4J and agreeing trace levels

### Capturing Metadata
Guzzle heavily relies on configuration and metadata. To agree on how we plan to capture the metadata across the board. I prefer we follow one approach: either relational tables or JSON

Metadata should be captured in form of YAML files.

### Capturing Runtime Audits
There is going to be tons of run time audit that will be generated  - This is usually structured content like job id, start/end time etc. most of this is technical runtime audit- but lot of this is relevant for users (even business users) to E2E health of the systems.

For framework likes recon we generates counts, hash-total etc. This are real business numbers.
Gotta decide if this is going to go where.

## Code review
If we can have some auto code review done to find. www.codacy.com or something which can find standard holes in the code

## Documentation
The work product of GDS epic is to  come up with set of wiki pages that captures Guzzle Design Standards. 

If we are simply following the standards which are set somewhere on internet, lets put the link of it 
example: 
[Scala Naming Convention](https://docs.scala-lang.org/style/naming-conventions.html)


# Other principles
## Overhead/ Perofrmance
## Traceble
## Entry barrier - Needs too much resources to start
## Do things smartly