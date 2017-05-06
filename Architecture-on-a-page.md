## Overview

The intent of this document is to provide a high level scope, define a requirements-stack,  and illustrate an architectural vision for the effort.  The core practices we followed were:
* Active Stakeholder Participation
* Collective Ownership
* Display Models Publicly
* Model In Small Increments
* Prove It With Code
* Use The Simplest Tools
* Create Simple Content
* [more ...](http://www.agilemodeling.com/essays/agileArchitecture.htm)


## Sprint 1  'portal-proxy'

### Functionality

|Order   |Description   |Comment   |
|---|---|---|
|  1 | Implement project security  |  Missing feature necessary for workflows and cohort discovery (currently mocked within the UI.  target `ohsu ldap` for authorization and authentication) |
|  2 | Load all of OICR  |  Currently we've loaded only AML projects |
|  3 | release ohsu.dcc   |  demo: 1)branded ohsu.dcc portal, 2) ohsu.ldap & user roles 3) refreshed data[baml, icgc] pancreatic data is _not_ in scope|

[ from roadmap](https://github.com/ohsu-computational-biology/dcc-portal/wiki/DCC-Features-Roadmap)

### Deployment


![euler](https://cloud.githubusercontent.com/assets/16827611/21917674/6625e5f6-d8fe-11e6-9997-a9d2de1c4ec3.png)


* The dcc-portal-ui, euler.api and openstack.keystone components are self contained in a docker container, [quick start](https://github.com/ohsu-computational-biology/euler/tree/proxy-plus-dcc#quick-start)

### Dataflows

![image](https://cloud.githubusercontent.com/assets/47808/21906643/e2ba334e-d8c0-11e6-9089-65cdf1b5309b.png)

* (0) - the projects' meta data and files are loaded into dcc (aka '[release](https://github.com/icgc-dcc/dcc-release)')
* (1) - an admin user [adds project structure](https://github.com/ohsu-computational-biology/euler/blob/proxy-plus-dcc/services/keystone/README.md#how-to-use-this-image) using openstack command line 
* (2) - a research user logs in and provides their ldap username and password.
* (3) - the euler.api calls keystone to get a token and returns it as a JWT (json web token)
* (4) - the user makes any /api call, the euler.api validates token and applies filters

#### Keystone data flows

_Conceptual_ sequence diagram.  All services [swift, compute, image, *and euler*] work the same way.  Keystone is to openstack as the mitre service is to CCC.   
![image](https://cloud.githubusercontent.com/assets/47808/21937304/ba460e8c-d96b-11e6-8942-ca58218c0beb.png)



### Dependencies
* openstack versions
  * Keystone:  VERSION=10.0.0 https://github.com/openstack/keystone/archive/${VERSION}.tar.gz
  * Openstack  CLIENT_VERSION=3.2.0 pip install  python-openstackclient==${CLIENT_VERSION}
* keystone system account
  * Ability to create domain & projects
* exastack 
  * euler nodes needing certs and dns entries in  CCC domain
    * [dms_development](https://exastack-00.ohsu.edu/dashboard/project/instances/792801bc-014c-4ed5-aa65-991e1a7f81cb/)
    * [dms-staging](https://exastack-00.ohsu.edu/dashboard/project/instances/1a65f298-f2dc-453e-be11-17e31db0df35/)
    * [dms-prod](https://exastack-00.ohsu.edu/dashboard/project/instances/961368cb-7a57-4999-98c9-63efc8d443cd/)
   * all communications via standard http, https ports
   * all hosts need access ingress OHSU-SECURE net and  egress to ohsu.ldap
   * all hosts need dns (already done- check.)



## Sprint 2 'add-a-file'

### Functionality

|Order   |Description   |Comment   |
|---|---|---|
|  4 | Implement lightweight `add a file`  |  Missing feature necessary for workflows (includes ccc_client. limited to `repository` functionality.  `release` is out of scope) |
|  5 | Implement OHSU `data store`  |  While we have demonstrated loading and searching OHSU data, we have not demonstrated `access` to the BAML or other OHSU data (eg. downloading, workflow, BAM Stats,etc.) (aka `object store`) |

### Deployment
 
![euler-sprint2](https://cloud.githubusercontent.com/assets/16827611/21917691/7e11d5da-d8fe-11e6-9164-349a17d004c1.png)


* The dcc-portal-ui, euler.api and openstack.keystone components are self contained in a docker container, [quick start](https://github.com/ohsu-computational-biology/euler/tree/proxy-plus-dcc#quick-start)


### Dataflows

![image](https://cloud.githubusercontent.com/assets/47808/21906561/a29b12b0-d8c0-11e6-9443-02cad3384b93.png)

* (0) - the projects' meta data and files are loaded into dcc (aka '[release](https://github.com/icgc-dcc/dcc-release)')
* (1,2) - An authenticated user adds a file to the object store, and the[ euler plugin](https://github.com/ohsu-computational-biology/euler/blob/swift/services/swift/files/euler.py) picks up meta data about the container, object(file) and user account and posts a [GA4GH::Dataobject](https://github.com/ga4gh/ga4gh-schemas/blob/data-objects/src/main/proto/ga4gh/data_objects.proto#L28) to [euler's api service](https://github.com/ohsu-computational-biology/euler/tree/swift/services/api) for processing. 
* (3) - The euler api server consumes the event and composes a [Resource message](https://github.com/ohsu-computational-biology/bioschemas/blob/icgc/bioschemas/snapshot/proto/bmeg/core.proto) and publishes it to a kafka topic.   A kafka component picks up the message and uses existing calls to the dcc-server(which depends on es,mongo) to retrieve context data and creates a [file centric document ](https://github.com/ohsu-computational-biology/bioschemas/blob/icgc/bioschemas/snapshot/jsonschema/icgc-dcc/schema.json). 
* (4) - An authenticated user, using the either the portal or a command line tool, queries for resources or metadata.   The euler api component filters and redacts those calls.  
* (5) - The euler api component relies on keystone for identity and authorization decisions.



### Dependencies
* openstack versions
  * Swift:  SWIFT_VERSION=2.10.0 
  * Openstack  CLIENT_VERSION=3.2.0 
* swift system account
  * Ability to install euler swift listener 
* clients have access to swift 
* swift has access to euler.api


## Future Sprints

### Deployment

![euler-sprint3](https://cloud.githubusercontent.com/assets/16827611/21917707/9e98ff9a-d8fe-11e6-9c41-081778f7e6a5.png)

* We move from the 'proof-of-concept' instances of keystone and swift to the ones already installed in exastack.
* The openstack.keystone components are removed from the docker container and injected into container via docker-compose-deploy.yml, and .env [quick start](https://github.com/ohsu-computational-biology/euler/tree/proxy-plus-dcc#quick-start)
* The euler.listener is configured and deployed into exastack-00.ohsu.edu swift instance


### Functionality

|Order   |Description   |Comment   |
|---|---|---|
|  6 | Common ETL with BMEG |  Integrate event handling. Leverage same infrastructure (OHSU Kafka)   |
|  7 | Load additional OHSU `projects`  |  Other projects (from CGD?) should be loaded to complement BAML  |


### Dependencies
* openstack versions of swift and keystone and system accounts above available in exastack-00.ohsu.edu
* deprecate local instances of swift and keystone  for environments other than development


## Backlog

![euler-backlog](https://cloud.githubusercontent.com/assets/16827611/21917712/a688bf74-d8fe-11e6-892e-5bfac4e55d82.png)

### Functionality

The stakeholders and sponsors have identified inter-institutional collaboration as a goal.
These features have not been prioritized and approved, but are captured here to provide roadmap.

|Order   |Description   |Comment   |
|---|---|---|
|  8 | Federate dcc api  |  Implement federation layer above dcc-server |
|  9 | Non OHSU sites |  Support for separately administered keystone instances  |
|  10 | Cloud datasets   |  Capture meta data about cloud datasets and workflows  |

### un-groomed features
* keystone [shibboleth integration](http://docs.openstack.org/developer/keystone/federation/shibboleth.html)
* [keystone federation](http://docs.openstack.org/security-guide/identity/federated-keystone.html)
* euler api federation
* s3, google bucket webhooks