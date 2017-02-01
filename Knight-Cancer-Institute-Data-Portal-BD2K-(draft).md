
# Knight Cancer Institute Data Portal BD2K 

## 1.	Vision: 
```
outline/notes:
The vision defines the “Why” of the project. This is the higher purpose, or the reason for the project’s existence.
Establish the business context and importance of a specific problem or issue
Problem description, Initial Perception (PLAN)
```

For a  Researcher who needs to  analyze, discover or manage omics data, pipeline results, clinical variables & drug response data the Knight Cancer Institute Data Portal project will;
* provide a data architecture,  federated query engine and CCC feature that presents a single point of access to queries in different data stores and workflow results with a minimum integration investment,
* provide a normalized query model, ETL tools, user interface and GA4GH endpoint enabling inter and intra lab collaboration
* avoid current practices that have multiple foreign keys in different systems, multiple dependencies, or force disruptive standardization.
 


## 2.	Mission: 

```
outline/notes:
This is the “What” of the project and it states what will be done in the project to achieve its higher purpose.
Describe the current conditions of the problem
Breakdown of the Problem, Problem Clarification (PLAN)
Mapping out for this step can be driven by a set of questions. For example, the "5 W's (what, where, when, why, who) and 2H's" (how, how many).

* Identify the desired outcome
* Analyze the situation to establish causality
* Propose countermeasures
* Prescribe an action plan for getting it done

Point of Cause, Setting Target (PLAN)
Containment (PLAN)
Cause and Effect, Ishikawa (PLAN)
Follow Up Action, Corrective Actions (DO)

```
Desired outcome:
* Infrastructure for hosting and sharing well-curated data in standard formats allowing integration with public data.
* Build an “analysis ready” shared resource of high-value publicly available datasets.
* Provide a target model to facilitate import of biospecimen, donor and mutation data.  Provide assistance to labs wishing to publish via the portal, including curated data (TRH)
* Provide a mechanisms to support active experimental work flows
* Achieve broad usage by OHSU researchers. 
* As a BD2K-Researcher , I need to find data across my institution and my partners.
* As a BD2K-Researcher, I need to analyze those query results in a time efficient manner.
* As an OICR stakeholder, I need to add feature enhancements to oicr portal roadmap -- e.g. support for RNA-seq, drug response data, etc.

Action plan:
* Refresh on-campus exastack instance with all 70 OICR projects + latest BAML [status](https://ohsucompbio.atlassian.net/browse/EUL-9)
* Consensus on how to proceed with a closely held group of BD2K users [status](https://ohsucompbio.atlassian.net/browse/EUL-65)
  1. Identification of small group of authorized BD2K users external to OHSU
  2. Consensus for what data to share external to exacloud (via portal download)
  3. Development of introductory materials & presentations (repurpose OICR materials?)
  4. Implementation of a secure portal, available to users identified in (i). 
* Consensus on how to proceed with an externally facing portal
  1. Handoff to ACC
  2. Deployment pipeline for different environment contexts (Development, Test, Staging, Production)


### Discussion documents

`Project Flow`
![image](https://cloud.githubusercontent.com/assets/47808/22167998/aa5d89c4-df1e-11e6-9105-22e844ae6858.png)

`Public exastack`
![image](https://cloud.githubusercontent.com/assets/47808/22524923/0ae4bf2e-e87a-11e6-9d03-562709ae6c25.png)



## 3.	Success Criteria: 

```
outline:
The success criteria are management tests that describe effects outside of the solution itself.
Effect Confirmation (CHECK)
Share the successfully implemented actions (ACT)
* Map out the follow-up process
```

#### Effect Confirmation:
* Google Analytics: capture site metrics
* Pre-order page: Present the dcc portal to potential projects with the aim of informing them of capabilities and inviting them enough to enquire, before we've loaded their data. The team would follow up with enquiries to determine feasibility and roadmap.
* Explainer Video: A video demonstrating the portal user experience. 
* Survey ohsu and bd2k users
  * Unscripted interview with customers designed to elicit information about their problems and the solutions the portal tries to solve. These interviews are meant to be exploratory rather than as a sales pitch. This process can be continued by listing down the problems the portal should solve and then asking what the customer thinks about them as well as how they would rank each problem. KISS:
    * What are you trying to get done? (Gather context)
    * How do you currently do this? (Analyze workflow)
    * What could be better about how you do this? (Find opportunities)

    For each of these questions follow through with [Toyoda's 5 Whys](https://en.wikipedia.org/wiki/5_Whys)

#### Collaboration:
  * feedback to oicr
  * future roadmap
  * integrations TESS, CCC, BMEG
  * oicr roadmap
 
