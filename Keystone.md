
## overview

## data model


## data flows

![image](https://cloud.githubusercontent.com/assets/47808/21244620/5984d082-c2d3-11e6-8576-397a419409ec.png)


* (0) - the projects' meta data and files are loaded into dcc (aka '[release](https://github.com/icgc-dcc/dcc-release)')
* (1,2) - An authenticated user adds a file to the object store, and the[ euler plugin](https://github.com/ohsu-computational-biology/euler/blob/swift/services/swift/files/euler.py) picks up meta data about the container, object(file) and user account and posts it to [euler's api service](https://github.com/ohsu-computational-biology/euler/tree/swift/services/api) for processing. 
* (3) - The euler api server consumes the event and composes a[ Resource message](https://github.com/ohsu-computational-biology/bioschemas/blob/icgc/bioschemas/snapshot/proto/bmeg/core.proto) and publishes it to a kafka topic.   A kafka component picks up the message and uses existing calls to the dcc-server(which depends on es,mongo) to retrieve context data and creates a [file centric document ](https://github.com/ohsu-computational-biology/bioschemas/blob/icgc/bioschemas/snapshot/jsonschema/icgc-dcc/schema.json). `//todo`
* (4) - An authenticated user, using the either the portal or a command line tool, queries for resources or metadata.   The euler api component filters and redacts those calls.  `//todo`
* (5) - The euler api component relies on keystone for identity and authorization decisions.


## more


https://github.com/openstack/kolla
https://github.com/ccollicutt/docker-swift-onlyone
http://docs.openstack.org/mitaka/install-guide-ubuntu/swift-controller-install.html
https://gist.github.com/briancline/8119051
http://docs.openstack.org/developer/openstack-ansible/developer-docs/quickstart-aio.html
https://ask.openstack.org/en/question/97991/newton-not-a-valid-cloud-archive-name/
