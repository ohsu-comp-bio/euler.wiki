
## Introduction

Previous DMS activities have struggled with a simple question.   'What projects does a user have access to?'  
Keystone is a standalone service, typically deployed as part of open stack that addresses this question.
Keystone provides many key functions, such as authenticating users and determining what resources users are authorized to access.

This document introduces the keystone service and it's intended use within euler. 


## Overview


Keystone is an OpenStack service that provides API client authentication, service discovery, and distributed multi-tenant authorization by implementing [OpenStack’s Identity API](http://developer.openstack.org/api-ref/identity/v3) and providing a [command line interface](http://docs.openstack.org/admin-guide/cli-manage-projects-users-and-roles.html).

>Identity service (keystone) provides identity, token, catalog, and policy services for use specifically by services in the OpenStack family. Identity service is organized as a group of internal services exposed on one or many endpoints. Many of these services are used in a combined fashion by the frontend, for example an authenticate call will validate user/project credentials with the identity service and, upon success, create and return a token with the token service.

[more](http://docs.openstack.org/security-guide/identity.html)

## Keystone model

![image](https://cloud.githubusercontent.com/assets/47808/21735135/588fafd0-d41c-11e6-9801-0b528079259f.png)


### domain
Domain is a higher level concept that equates to a tenant (customer). Provides the ability to isolate the visibility of a set of Projects and Users (and User Groups) to a specific organization. A Domain is formally defined as a collection of users, groups, and projects. Domains enable you to divide the resources in your cloud into silos that are for use by specific organizations. A domain can serve as a logical division between different portions of an enterprise, or each domain can represent completely separate enterprises.  Contains an 'Identity Provider' [LDAP,SQL].


### project
Project is an abstraction used by other OpenStack services to group and isolate resources (e.g., servers, images, etc.).  Projects define a boundary of cloud resources —a resource container in which users can get access to the services the cloud provides, such as virtual machines, storages, networks, and so on.
 
### user 
Users authenticate themselves to Keystone and obtain a token which they then use to access different services.  The token contains various information for a user to get permission to a project or domain.  Projects themselves don’t own Users, but Users or User Groups are given access to a Project using the concept of Role Assignments.

### groups
Represents a collection of users that are owned by a domain. A group role granted to a domain or project
applies to all users in the group. Adding users to, or removing users from, a group respectively grants, or revokes, their role and authentication to the associated domain or project.

### role, role assignment
Roles are used in Keystone to convey a sense of Authorization. An actor may have numerous roles on a target.
Roles are global, which are used to specify access levels of users to services in specific projects in a given domain. 

A role assignment is a ternary (or triple): the combination of an actor, a target, and a role. Role assignments are granted and revoked, and may be inherited between groups and users and domains and projects.

### token

Tokens are like sessions/subjects acting on behalf of users. Basically, a token provide a stricter scope for a user. In order for a user to call any OpenStack API they need to (a) prove who they are, and (b) that they should be allowed to call the API in question. The way they achieve that is by passing an OpenStack token into the API call—and Keystone is the OpenStack service responsible for generating these tokens.   For example, if a user is assigned to two different projects ‘project1’ and ‘project2’, in a token a user can choose which project to work on. Similarly, token also provide scope for domains. Usually, a token can either be scoped for a project or a domain but not both.  


## Keystone implementation

![image](https://cloud.githubusercontent.com/assets/47808/21735200/b69fdd20-d41c-11e6-8509-e197707d7d62.png)


## Usage pattern

![image](https://cloud.githubusercontent.com/assets/47808/22712558/0abfa8dc-ed3a-11e6-97ce-57eb157b33df.png)


## Euler data flows

![image](https://cloud.githubusercontent.com/assets/47808/21244620/5984d082-c2d3-11e6-8576-397a419409ec.png)


* (0) - the projects' meta data and files are loaded into dcc (aka '[release](https://github.com/icgc-dcc/dcc-release)')
* (1,2) - An authenticated user adds a file to the object store, and the[ euler plugin](https://github.com/ohsu-computational-biology/euler/blob/swift/services/swift/files/euler.py) picks up meta data about the container, object(file) and user account and posts it to [euler's api service](https://github.com/ohsu-computational-biology/euler/tree/swift/services/api) for processing. 
* (3) - The euler api server consumes the event and composes a[ Resource message](https://github.com/ohsu-computational-biology/bioschemas/blob/icgc/bioschemas/snapshot/proto/bmeg/core.proto) and publishes it to a kafka topic.   A kafka component picks up the message and uses existing calls to the dcc-server(which depends on es,mongo) to retrieve context data and creates a [file centric document ](https://github.com/ohsu-computational-biology/bioschemas/blob/icgc/bioschemas/snapshot/jsonschema/icgc-dcc/schema.json). `//todo`
* (4) - An authenticated user, using the either the portal or a command line tool, queries for resources or metadata.   The euler api component filters and redacts those calls.  `//todo`
* (5) - The euler api component relies on keystone for identity and authorization decisions.

## Keystone setup in Euler

### files

Keystone is a service in Euler and lives under the `services` directory of the Euler project. A Dockerfile there sets up a keystone container, and provisions the controller node inside the container by running the `bootstrap.sh` script. 

The `bootstrap.sh` script is also responsible for directing keystone's attention to the configuration files for each domain (see above) we intend to set up. The repository contains three such configuration files: 
* `keystone.conf` (validate against keystone's internal SQL db)
* `keystone.ohsu.conf` (validate against pre-existing OHSU LDAP system)
* `keystone.forumsys.conf` (validate against public LDAP system for proof of concept)

These conf files contain the requisite information for keystone to validate users against their pre-existing memberships in LDAP systems, or create new users in keystone's internal SQL database (as shown in "Keystone implementation" above). 

### Euler's keystone walk-through

To spin up Euler's keystone implementation, first `git clone https://github.com/ohsu-computational-biology/euler.git` and then launch it with `docker-compose -f docker-compose-openstack.yml`.

Once the container builds, exec into it with `docker exec -it keystone bash`. Then we will need to `source ~/openrc` to give keystone our admin token, so that we can make changes to the implementation. 

To start, keystone has no domains, even though we have told it with our conf files where it can communicate with outside LDAPs. Keystone does not automate domain setup; it requires an admin to do it. So we need to tell it to make domains for each LDAP system, and other domain we wish to create in Keystone's SQL db.
```
os  domain  create forumsys
os  domain  create ohsu
os  domain  create testing
```

Now exit the container, stop it, and restart it so keystone can reboot and complete those LDAP connections. 

Once that is done, we can *almost* authenticate against the LDAPs in our confs. We also need to tell keystone about any projects we want to be able to give access to. Exec back into the container and try creating some projects.

```
os  project  create ccc
os  project  create baml --parent ccc
os  project  create brca --parent ccc
```

So we have keystone authentication and projects we can access, but we need a way to connect those pieces. This is where roles and role assignments come in. 

```
os role create member
os role add --project ccc --user <any ohsu user> --user-domain ohsu  member
```

These commands tell keystone to create a new type of role (to start with there is only admin) called member, access OHSU LDAP for information about `<any ohsu user>` and give `<any ohsu user>` member access to the ccc project. `member` is important here because it matches `group_member_attribute=member` in the OHSU LDAP configuration. This tells keystone what the role `member` means, and now gives <any ohsu user> `member` access. 

LDAP project/role assignment is different from internal keystone project/role assignment. User `<any ohsu user>` already existed in the OHSU LDAP system and does not need to be created in keystone. A similar role assignment that does not use LDAP is:

```
os user create --password password  --domain testing test_user
os role add --project brca --user test_user --user-domain testing  member
```

The `member role` already exists and does not need to be created again, but the user must be created in keystone's SQL db before it can be given access to a project.

To see all assignments, `os role assignment list  --name`.

Further demo information [here](https://github.com/ohsu-computational-biology/euler/blob/master/services/keystone/README.md).


## Additional Reading

Overview of OpenStack set-up/design
* http://profsandhu.com/confrnc/misconf/p131-zhang.pdf

Installing OpenStack
* https://github.com/openstack/kolla
* http://docs.openstack.org/developer/openstack-ansible/developer-docs/quickstart-aio.html

Installing swift
* https://github.com/ccollicutt/docker-swift-onlyone
* https://gist.github.com/briancline/8119051

Installing the controller node
* http://docs.openstack.org/mitaka/install-guide-ubuntu/swift-controller-install.html

Potential debugging help
* https://ask.openstack.org/en/question/97991/newton-not-a-valid-cloud-archive-name/
