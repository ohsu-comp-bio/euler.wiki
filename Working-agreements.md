# Working agreements

## Values


Our values are built on fundamental ideas:

* RESPECT FOR PEOPLE
* VALUE CREATION, i.e. 'something I can sell'
* CONTINUOUS IMPROVEMENT, i.e. 'experiment & learn rapidly'

These are further refined in [the agile manifesto](http://www.ambysoft.com/essays/agileManifesto.html) and [Adam's 11](https://ohsu.app.box.com/files/0/f/11128796646/1/f_104761592973).

## Principles

* We subscribe to the principles outlined in the [agile manifesto](http://www.ambysoft.com/essays/agileManifesto.html)
  * Of these, we focus on 'Working software is the primary measure of progress' as a primary driver
  * The sprint and demo plans accompanying each sprint are the primary reference of planning documentation and face to face meetings.
  * Simplicity – the maximization of use of pre-existing work – is essential. Focus on high value activities, maximize leverage of 'prior art' such as open source software and existing services


* We believe in in the value of planning collectively as a team
   * We as a team agree to follow the working agreements below and plan using the sprint planning meetings, demos, retrospectives and Jira tracking.  


* The team is organized simply, per scrum guidelines with a product owner (Adam M), scrum master (Merri L), and developers (Georgia M, Brian K, Brian W).   We recognize that the product owner and scrum master are part time members, but will be available for meetings and to resolve blockers.

## Working agreements


### Definition: Ready to work

* Stories
  * Story defined and written
  * Data is available and scrubbed
  * Person who will accept the user story is identified
  * Acceptance criteria defined (where appropriate)
  * Team has a good idea about how to demo the user story
* Organization
  * Story traceable to source document (where appropriate)
  * Dependencies identified
  * Size estimated by team
* Other
  * User experience included (where appropriate)
  * Performance criteria identified (where appropriate)



### Definition: Definition of Done

* `Design:`
A much more formal and organized way of doing building functional prototypes early on.  An executable architecture is a partial implementation of the system, built to `demonstrate that the architectural design will support the key functionality`. Even more important, it demonstrates that the design will meet requirements for performance, throughput, capacity, reliability, scalability, and other "-ilities." Establishing an executable architecture allows you to build all the system's functional capability on a solid foundation during later phases, without fear of breakage. The executable architecture is an evolutionary prototype, intended to retain proven features and those with a high probability of satisfying system requirements when the architecture is mature. In other words, these features will be part of the deliverable system. In contrast to the functional prototype, the evolutionary prototype covers the full breadth of architectural issues.
Producing an evolutionary prototype means that you design, implement, and test a skeleton structure, or architecture, of the system. The functionality at the application level will not be complete, but as most interfaces between the building blocks are implemented, you can (and should) compile and test the architecture to some extent. Conduct initial load and performance tests. This prototype also reflects your critical design decisions, including choices about technologies, main components, and their interfaces; it is built after you have assessed buy versus build options and after you have designed and implemented architectural mechanisms and patterns.
[IBM](http://www.ibm.com/developerworks/rational/library/4243.html#N10093)

* `Build:`
  * Code produced (all ‘to do’ items in code completed)
  * Code commented, checked in and run against current version in source control
  * Peer reviewed (or produced with pair programming) and meeting development standards
  * Builds without errors
  * Unit tests written and passing
  * Deployed to system test environment and passed system tests
  * Any build/deployment/configuration changes implemented/documented/communicated
  * Relevant documentation/diagrams produced and/or updated
  * Functionality demo'd and accepted by product owner
  * Jira updated


### Show respect

* Meetings
  * be on time
  * have an agenda and materials (paper/code/doc)
  * make commitments as a team
  * don’t interrupt
  * no personal attacks
  * support one another
  * provide one another with a safe place
  * everyone comes prepared... having read papers/code/doc

* In the event of a disagreement between teammates, we agree to address them in a calm discussion with full participation from all teammates. 

* Respond to requests 
  * Sprint planning: product owner + scrum master sign off within 2 subsequent business days
  * Pull Requests: developer within 2 subsequent business days
  * Retrospective: product owner + scrum master sign off within 5 subsequent business days
  * Blockers: scrum master report (not necessarily resolution) within 2 subsequent business days

### Promote Collaboration

* During design stage, have mini tech talks between team members to promote group understanding/explain pull requests/address questions
* Edit previous designs rather than drawing new ones and submit to a central location for simple access by all team members
  * label each design iteration as 'deprecated', 'current', or 'proposed'
  * there should only be one 'current' design at a time
  * a 'proposed' design can not become the new 'current' without agreement from team
* Team will have bi-weekly DMS stand-ups (Not the Intel ones)

### Stay positive

* Celebrate successes...demo day party
* Have fun
* Team members will address inefficiencies and intra team blockers directly, not waiting until retrospective to address



### Planning

* Product Owner respects teams estimates coming out of release planning / sprint planning
* Product Owner keeps the backlog up to date.
* Team contributes to product backlog in advance of planning sessions.
* During planning developers [sign up for tasks](https://www.agilealliance.org/glossary/sign-up-for-tasks/) emphasizing sprint completion and successful demo


* We use the retrospective to continually inspect, adapt, and therefore improve our work together.

### Daily
* Product Owner is responsive to team requests for information
* Team will close higher priority stories first.  To do so, we limit the number of stories in progress at any one time.  NOTE: Rule of thumb is to put as many people on the highest priority story that is still efficient.
* Team members use information radiators (sprint burndown?) to help determine whether we're on track with commitment.
* All agile ceremonies are time boxed. This means that they start on time and end on time.
* Team members commit to checking Jira at least once a day

#### Documentation: _added after sprint1_
  * [business value roadmap](https://github.com/ohsu-computational-biology/euler/wiki/Business-Value-Roadmap)
  * [project wide, permanent documentation](https://github.com/ohsu-computational-biology/euler/tree/master/docs)
  * [discussion documents](https://github.com/ohsu-computational-biology/euler/wiki)
  * [sprint ceremony notes](https://ohsu.app.box.com/files/0/f/14900409642/Sprint_Tracking)
  * [agile scrum board](https://ohsucompbio.atlassian.net/secure/RapidBoard.jspa?rapidView=46&view=planning&epics=visible)

#### Fundamental Best Practices: _added after sprint1_
  * Sprint planning & estimation drives team commitment. "Can we commit?" means all issues have been discussed.
  * Blockers raised within 24 hours 
  * Stories/Tasks are labeled as in-progress when they commence and are actively worked
  * euler team will have separate standup twice weekly


### Interactions with other teams
  * Other teams & individuals will be invited to planning and demos

