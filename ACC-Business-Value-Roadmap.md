# Business Value Order

In order to implement a inter-institution instance of the Knight Data Portal, an ordered itemization of features in order of `value to ACC`

Ref [Knight Data Portal Business Value](https://github.com/ohsu-comp-bio/euler/wiki/Business-Value-Roadmap)

##### Note:  this does not dictate implementation order or level of effort.  Rather, it should represent a `shared understanding of what's important`


|Order   |Description   |Comment   |
|---|---|---|
|  1 | Communicate SLA   |  Set maintenance windows, mean-time-to-repair and other service level agreements [Jira Epic //todo](XXX)|
|  2 | Adopt keystone  |  Agreement to use keystone as project authorization system of record.  target `ohsu ldap` for authorization and authentication) [Jira Epic //todo](XXX) |
|  3 | External Access | A user outside of OHSU can be given access to the system [Jira Epic](https://ohsucompbio.atlassian.net/browse/EUL-58)|
|  4 | release ohsu.dcc   |  demo: 1)branded ohsu.dcc portal, 2) ohsu.ldap & user roles 3) refreshed data[baml, icgc] pancreatic data is _not_ in scope - identify users [Jira Epic](https://ohsucompbio.atlassian.net/browse/EUL-11)|
|  5 | Separate Swift instance  |  Agreement to use separate swift instance for 'add-a-file' use cases [Jira Epic //todo](XXX)|


### Next steps:  
  * Joint sprint planning between ACC & CompBio

### Reference:  
  * [Project overview](https://github.com/ohsu-comp-bio/euler/wiki/Knight-Cancer-Institute-Data-Portal-BD2K-V1)

### Blockers:  
  * None 