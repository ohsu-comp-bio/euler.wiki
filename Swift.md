## Introduction

In order to make data files accessible through the Knight Cancer Institute Data Portal, the DMS need to have a common storage space for those files.

Swift, also known more formally as OpenStack Object Storage, is a highly available, distributed, eventually consistent object/blob store. It provides a way for organizations to store lots of data efficiently, safely, and cheaply. It provides a RESTful API and swift client for access to data stored in Swift. It provides a single location for files while also giving the ability to divide them into buckets for project management. It is horizontally scalable and has internally-managed replication for data protection.

## Overview

> OpenStack Object Storage (swift) is used for redundant, scalable data storage using clusters of standardized servers to store petabytes of accessible data. It is a long-term storage system for large amounts of static data which can be retrieved and updated. Object Storage uses a distributed architecture with no central point of control, providing greater scalability, redundancy, and permanence. Objects are written to multiple hardware devices, with the OpenStack software responsible for ensuring data replication and integrity across the cluster. Storage clusters scale horizontally by adding new nodes. Should a node fail, OpenStack works to replicate its content from other active nodes. Because OpenStack uses software logic to ensure data replication and distribution across different devices, inexpensive commodity hard drives and servers can be used in lieu of more expensive equipment.

> Object Storage is ideal for cost effective, scale-out storage. It provides a fully distributed, API-accessible storage platform that can be integrated directly into applications or used for backup, archiving, and data retention.

Swift is implementable with Keystone for data access authentication. When the user is authenticated using Keystone, they are authenticated for specific accounts. Keystone supports the use of per-container [Access Control Lists](http://docs.openstack.org/developer/swift/overview_acl.html) to grant object authorization to users who are not admins (owners) of the account. (ACLs) In the OpenStack world, account is synonymous with project. Accounts (projects) hold containers which hold objects (files, images, etc.). Resource paths in Swift are of the form 

```
/v1/{account}/{container}/{object}
```


**Note:** An object name may be of the form `flowers/roses.png`. Swift can be configured to accept this as a valid name, but this does not indicate that Object Storage has a sub-hierarchy called flowers because containers do not store objects in actual sub-directories. However, the inclusion of `/` or a similar naming convention enables the creation of pseudo-hierarchical folders or directories.



The key characteristics of Object Storage are that:

* All objects stored in Object Storage have a URL.
* All objects stored are replicated 3✕ in as-unique-as-possible zones, which can be defined as a group of drives, a node, a rack, and so on.
* All objects have their own metadata.
* Developers interact with the object storage system through a RESTful HTTP API.
* Object data can be located anywhere in the cluster.
* The cluster scales by adding additional nodes without sacrificing performance, which allows a more cost-effective linear storage expansion than fork-lift upgrades.
* Data does not have to be migrated to an entirely new storage system.
* New nodes can be added to the cluster without downtime.
* Failed nodes and disks can be swapped out without downtime.
* It runs on industry-standard hardware, such as Dell, HP, and Supermicro.



Developers can either write directly to the Swift API or use one of the many client libraries that exist for all of the popular programming languages, such as Java, Python, Ruby, and C#. Amazon S3 and RackSpace Cloud Files users should be very familiar with Object Storage. Users new to object storage systems will have to adjust to a different approach and mindset than those required for a traditional filesystem.

## Swift Architecture

![image](http://docs.openstack.org/admin-guide/_images/objectstorage-buildingblocks.png)

### proxy servers

Proxy servers are the public face of Object Storage and handle all of the incoming API requests. Once a proxy server receives a request, it determines the storage node based on the object’s URL. Proxy servers also coordinate responses, handle failures, and coordinate timestamps.

### ring

A ring represents a mapping between the names of entities stored on disks and their physical locations. There are separate rings for accounts, containers, and objects. When other components need to perform any operation on an object, container, or account, they need to interact with the appropriate ring to determine their location in the cluster.

### zones

Object Storage allows configuring zones in order to isolate failure boundaries. If possible, each data replica resides in a separate zone. At the smallest level, a zone could be a single drive or a grouping of a few drives. If there were five object storage servers, then each server would represent its own zone. Larger deployments would have an entire rack (or multiple racks) of object servers, each representing a zone. The goal of zones is to allow the cluster to tolerate significant outages of storage servers without losing all replicas of the data.

### accounts and containers

Each account and container is an individual SQLite database that is distributed across the cluster. An account database contains the list of containers in that account. A container database contains the list of objects in that container. To keep track of object data locations, each account in the system has a database that references all of its containers, and each container database references each object.

![image](http://docs.openstack.org/admin-guide/_images/objectstorage-accountscontainers.png)

### partitions

A partition is a collection of stored data. This includes account databases, container databases, and objects. Partitions are core to the replication system.

Think of a partition as a bin moving throughout a fulfillment center warehouse. Individual orders get thrown into the bin. The system treats that bin as a cohesive entity as it moves throughout the system. A bin is easier to deal with than many little things. It makes for fewer moving parts throughout the system.

System replicators and object uploads/downloads operate on partitions. As the system scales up, its behavior continues to be predictable because the number of partitions is a fixed number.

Implementing a partition is conceptually simple, a partition is just a directory sitting on a disk with a corresponding hash table of what it contains.

Individual replications of partitions (of which there are three by default) sit in different zones. 

[More information on architecture.](http://docs.openstack.org/admin-guide/objectstorage-components.html)

## Overall Swift Implementation

![image](http://docs.openstack.org/admin-guide/_images/objectstorage-nodes.png)

Each proxy node is a (distributed) piece of the Swift brain: the proxy server. Each API request to swift gets routed via a proxy node to one of the partitions containing the thrice-replicated data in one of the zones. 

## Interacting with Swift

OpenStack provides command line clients written in python for interacting with their software. The general client is `python-openstack client` and the swift specific client is `python-swift client`.

The python swift client also includes a `swiftclient` module for interacting with the swift API via scripts and in addition to the command line mentioned: `swift`.

**Install:** 
```
pip install python-swiftclient
```

You will need to locate your OpenStack RC file for the instance of OpenStack you wish to interact with.
Example:
```
In ~/openrc:

export OS_USERNAME=<your user>
export OS_PASSWORD=<your pass>
export OS_PROJECT_NAME=<your project>
export OS_AUTH_URL=<your authentication instance (keystone)>
export OS_PROJECT_DOMAIN_NAME=<your domain name>
export OS_USER_DOMAIN_ID=<your domain id>
export OS_IDENTITY_API_VERSION=3

source ~/openrc
```

`swift stat` will give basic information about the state of the domain you've logged into, e.g. the number of containers present. 

`swift stat container-name` will display status information about a specific container. 

**Create a container:**
```
swift post container-name
```

**Upload a file(s):**
```swift upload container-name file-a files-* dir-name```
As shown, this can be used to upload a single file, set of files, or a directory of files. 
_Note:_ Any relative path entered to the swift client in this command will become part of the filename in swift, since swift has no true directory structure. 

**Download a file(s):**
```
swift download container-name
swift download container-name object-name
```
The first command will download an entire container of files; the second will download only a specific object (file).

**Update metadata about a container or file:**
```
swift post [options] [container] [object]
```





## Proposed Euler Deployment of Swift

For our purposes, "projects" will be synonymous with containers rather than accounts. We use the term 'account' to refer to that which OpenStack considers a 'project.' We use the term 'project' to refer to a study registered in the data portal with a set of data files associated with it. This is due to the fact that ACLs cannot be configured at the account level, but only on the container level. 

Thus, is order to implement project-level security in the Knight Cancer Data Portal, we need container-level security inside of Swift. Any user of the data portal with access to any project in the portal may log into the same account in Swift. However inside of swift they may only access the containers associated with the projects they have access to sue to configuration of ACLs.

**Single-project Containers:** A user may only view the files in the container if the user has access to the project whose files are stored within the container. Use case: private projects which share no files.

Proposed naming scheme:
```
/v1/ohsu-dcc/BAML-US/container1/RNA160513JT_20-00068_S38_L006_R1_001.fastq.gz
or
/v1/ohsu-dcc/BAML-US/container1/datawave-2/rnaseq/fastq/160730_D00735_0134_AC9JR0ANXX/Sample_RNA160513JT_20-00068/RNA160513JT_20-00068_S38_L006_R1_001.fastq.gz
```
where _ohsu-dcc_ would be the OpenStack keystone project for portal storage, and _BAML-US/container1_ would be a Swift container.

**Two-project Containers:** All files in the container are associated with both projects. A user may only access the files in the container if the user has access to at least one of the projects. Use case: projects which share some or all files.

**Many-project Containers:** All files in the container are associated with all projects the container is associated with. Use case: heavily shared files, like reference genomes.

Proposed naming scheme for two-project and many-project containers:
```
/v1/ohsu-dcc/BAML-US&BRCA-UK/container1/RNA160513JT_20-00068_S38_L006_R1_001.fastq.gz
or
/v1/ohsu-dcc/BAML-US&BRCA-UK/container1/datawave-2/rnaseq/fastq/160730_D00735_0134_AC9JR0ANXX/Sample_RNA160513JT_20-00068/RNA160513JT_20-00068_S38_L006_R1_001.fastq.gz 
```
where projects are arranged alphabetically in the _project1&project2_ format.

**Common Containers:** Files which are associated with all projects. 

Proposed naming scheme:
```
/v1/ohsu-dcc/common/container1/RNA160513JT_20-00068_S38_L006_R1_001.fastq.gz 
```

Note: Duplicate files should not happen. Rather, there will be one instance of the file in a container associated with more than one project. 

### Additional Reading
* http://docs.openstack.org/developer/swift/

API
* http://docs.openstack.org/developer/swift/api/object_api_v1_overview.html

Keystone with Swift
* http://docs.openstack.org/developer/swift/overview_auth.html#configuring-swift-to-use-keystone

Swift Client
* https://github.com/openstack/python-swiftclient