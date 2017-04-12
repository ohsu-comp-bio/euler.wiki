## Introduction

In order to ensure safe distribution and use of the BeatAML data via the OHSU CompBio Data Portal, we require a set of working agreements that define how and where the BeatAML data used in the Portal. 

This encompasses how the BeatAML data will be stored and managed for use in the Portal and a set of requirements as to how authorization to access BeatAML data in the OHSU CompBio Data Portal will be managed. 

## Storage of BeatAML data

We propose:

Metadata for data currently housed on Exacloud in the BeatAML directory of the lustre file system will be imported into the OHSU CompBio Data Portal for access and use by authorized personnel.   

The exacloud raw and processed data will remain in exacloud and accessed via existing IRB and existing mechanisms (scp). The portal will be used by OHSU and BD2K personnel via the IRB to query and visualize BAML data in context with 70 other ICGC cancer projects. The metadata about the BeatAML files from the lls-scor database, which will be housed in the portal’s elasticsearch database for search purposes in the data portal. All metadata from lls-scor will be stripped of any identifying features. 

All data copied to the portal from exacloud will be checked (and updated as needed) once a month, to ensure synchronization of the files. 

Possible alternatives:

* Copy exacloud data to Swift object storage on exastack.
* Only processed data will be housed in exastack. 
* Only VCF and MAF files will be held in exastack. 
* Files on exastack will be synchronized with exacloud less often/more often. 

House data in Exacloud Swift: Adam says yes, eventually, prioritize the portal analysis.

### Storage Phase I

For intra-organization data sharing and for data sharing with exacloud-enabled BD2K users, all BeatAML data on exacloud will remain on exacloud. If a user wishes to download BeatAML data using the portal, they will download a manifest from the portal. The manifest will contain a bash script to use to `scp` the desired data down from exacloud.

### Storage Phase II

For future inter-organization data sharing, it may be necessary to make data directly downloadable from the portal, rather than by downloading and executing a manifest script. This use case will occur if and when we share BeatAML data in the portal with users who do not have access to exacloud. Relevant BeatAML data will be copied from exacloud to the OpenStack object storage (Swift). 

## BeatAML data access authorization 

All login/logout authorization will be managed by [Keystone](https://github.com/ohsu-computational-biology/euler/wiki/Keystone), the built-in exastack identity service. Authorization of personnel *will* be controlled via the OpenStack identity system administered by ACC (keystone).

CompBio is unaware of the current processes for granting access to BeatAML data in exacloud. CompBio would like leverage the current system as much as possible; in order to do that, CompBio needs assistance from the BeatAML group. Without knowledge of the current access processes, we propose:

### Intra-organization access to BeatAML data in the portal

CompBio requires BeatAML approval to grant access to BeatAML data in the portal. That authorization to access BeatAML data in exacloud is equivalent to authorization to access BeatAML through the Data Portal.

Therefore, if a potential user contacts CompBio personnel, asking for access to BeatAML data (through exacloud, the portal, or otherwise), CompBio must refer the potential user to BeatAML personnel. BeatAML may then grant access. That user now has authorization to access BeatAML data both in exacloud and in Swift through the OHSU CompBio data portal. Alternatively, if a potential user contacts BeatAML asking for access to BeatAML data (through exacloud, the portal, or otherwise) and are granted access, that access automatically applies to both exacloud and the data portal. 

As such, when a new user is given authorization to BeatAML data by the BeatAML group, a list of authorized users is updated with their information. An update of this list automatically sends a notification to ACC/CompBio personnel who then manually grant the new user access to the BeatAML project in the data portal. 

Specifically, BeatAML shall have one point of contact, person A, and CompBio shall have one point of contact, person B. Person A will have the ability to grant authorization to BeatAML data. When person A grants access to a new user in exacloud, they also update the list of authorized users, which notifies the person of contact in ACC/CompBio, person B. Person B then grants the new user access to the portal. The new user may then access BeatAML through exacloud or through the portal using their regular OHSU login. If for whatever reason persons A or B are unavailable, there will be secondary persons A and B who will be available for contact. 

### Inter-organization access BeatAML data in the portal [OUT OF SCOPE March 2017]

Assuming the answer to 'Open Question 3' is 'yes,' we require a way to additionally safely share BeatAML data outside of the organization. 

We propose: 

In order for a potential user to ask for access to BeatAML data in the data portal, the potential user must be affiliated with a recognized research institution with which OHSU CompBio has developed a working agreement to share their data portal. 

The potential user emails Person B in CompBio, and CompBio creates a username handle for the external user. The external user may now log in to the OHSU CompBio Data Portal, but cannot view any information associated with BeatAML data. The external user must make a second request to Person B to access the BeatAML project. Person B then forwards the information of the external user to Person A, who grants access by adding the external user to the list of authorized BeatAML users. This alerts Person B to add the external user to the BeatAML project, as in the intra-organization case. Person B manually grants the external user access to the BeatAML project in the data portal. 

## ANSWERED QUESTIONS MARCH 2017

* Will BAML consent to sharing data with authorized users who are not affiliated with OHSU? (Use case: BD2K users)  - NO DEFERING TO GDC 
* How is access to BeatAML data in exacloud currently managed? Can we utilize the same process? Perhaps edit it slightly, rather then create an entirely new process?  -  LEVERAGE EXISTING EMAIL BASED PROCESS
* Who will serve person A and person B? If person A or person B leaves or goes on vacation, who will serve as secondary persons A or B? Per the open question directly above, does person A already - OUT OF SCOPE (INTRA OHSU ONLY)

## Open Questions
* Is it an effective use of storage space to make *all* BeatAML files available through the Data Portal? Would it be sufficient to only share the processed files? Which files are the ones used most often?
* Will BeatAML consent to allowing files in Swift to be downloaded to a local machine through the portal, assuming the downloading user has authorization to access the BAML project? (This feature does not currently exist in the portal, but we wish to implement it in the future.)
exist?


