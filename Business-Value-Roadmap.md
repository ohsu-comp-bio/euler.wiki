# Business Value Order

An ordered itemization of features in order of `value to cancer researchers`

##### Note:  this does not dictate implementation order or level of effort.  Rather, it should represent a `shared understanding of what's important`


|Order   |Description   |Comment   |
|---|---|---|
|  1 | Implement project security  |  Missing feature necessary for workflows and cohort discovery (currently mocked within the UI.  target `ohsu ldap` for authorization and authentication) [Jira Epic](https://ohsucompbio.atlassian.net/browse/EUL-8) |
|  2 | Load all of OICR  |  Currently we've loaded only AML projects [Jira Epic](https://ohsucompbio.atlassian.net/browse/EUL-9)|
|  3 | release ohsu.dcc   |  demo: 1)branded ohsu.dcc portal, 2) ohsu.ldap & user roles 3) refreshed data[baml, icgc] pancreatic data is _not_ in scope - identify users [Jira Epic](https://ohsucompbio.atlassian.net/browse/EUL-11)|
|  3.5 | External Access | A user outside of OHSU can be given access to the system [Jira Epic](https://ohsucompbio.atlassian.net/browse/EUL-58)|
|  4 | Implement lightweight `add a file`  |  Missing feature necessary for workflows (includes ccc_client. limited to `repository` functionality.  `release` is out of scope) [Jira Epic](https://ohsucompbio.atlassian.net/browse/EUL-1) |
|  5 | Implement OHSU `data store`  |  While we have demonstrated loading and searching OHSU data, we have not demonstrated `access` to the BAML or other OHSU data (eg. downloading, workflow, BAM Stats,etc.) (aka `object store`) [Part of add-a-file](https://ohsucompbio.atlassian.net/browse/EUL-1) |
|  6 | Common ETL with BMEG |  Integrate event handling. Leverage same infrastructure (OHSU Kafka) [Missing Epic]()  |
|  7 | Load additional OHSU `projects`  |  Other projects (from CGD?) should be loaded to complement BAML [Missing Epic]() |
|  8 | Federate dcc api  |  Implement federation layer above dcc-server [Jira Epic] (https://ohsucompbio.atlassian.net/browse/EUL-13)|



### Next steps:  dependency mapping (architecture diagram, cgd, ldap,etc) and estimation

### Assumption:  
* This is an ohsu only effort

### Blockers:  

* This dms effort is targeted at `exastack`.   How does this benefit ccc workflow users how will they integrate?
* We need to move base cromwell onto exastack as a minimum - perhaps kubernetes?