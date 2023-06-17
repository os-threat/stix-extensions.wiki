# 1. Introduction to Incident Management

The OS-Threat team are working to define a standard for Incident Management in STIX 2.1. The aim is to define a model that can fully record all of the information required to manage an incident, and to provide a framework for the exchange of incident information between organisations.

The STIX Core Incident Extension have designed an [Incident Management Model](https://github.com/dod-cyber-crime-center/cti-stix-common-objects/tree/incident_rework/extension-definition-specifications/incident-core), however it is non-symmetrical, so some aspects are very well developed (e.g. impacts) and other aspects less so. So it cannot capture all aspects of an Incident equally, and is  limited on  labels, recording the results of huntflows and CACAO playbooks etc..

The desire is to have a model that can record all aspects of an Incident equally well, and also be able to form the basis for future automation of those incidents. Incident Management is paralell to Incident Automation. The proposal is to develop a Mutually Exclusive, Collectively Exhaustive (MECE) model for Incidents based on first principles. The approach is to examine existing standrads, and then define the requirements necessary to record all aspects of an Incident.

A series of Extensions will be authored to reflect the requirements and they will be sbmitted to the STIX Core Incident Extension repo as a PR. Since they will be a superset of the STIX Core Incident Extension model, if they are not accepted, they will be maintained within the OS-Threat open source software, and an import/export conversion utility can convert between the two models.

## 1.1 Existing Incident Response Standards
The two best acknowledged standards for Incident Response are the [NIST](https://www.nist.gov/) and [SANS](https://www.sans.org/) frameworks. These will form the basis of the OS-Threat Incident Management Model.

### 1.1.1 NIST Framework
This is a well known standard from NIST, the main steps are described below:

![](https://clearinfosec.com/wp-content/uploads/2021/07/Picture2-1-1024x683.png)

### 1.1.2 SANS standard
This is a similar framework from SANS.

![SANS](https://wirexsystems.com/wp-content/uploads/2023/01/unnamed-20.png)

### 1.1.3 Integration of NIST and SANS
The two standards are compatible with each other.

![mapping](https://cdn-cybersecurity.att.com/blog-content/incident-response-steps-comparison-guide-framework-side-by-side-differences.jpg)

But the standards are focused on the process of Incident Response, or the lifecycle stages an incident goes through. Comparing an Incident lifecycle to the CACAO lifecycle, one can see that an Incident covers the majority of the CACAO standard, from receiving an Alert, through to Identification and Remediation to final response and clean-up, but it does not cover the the Detection, Testing  and Configuration aspects. 

But these models do not define the information that is required to manage an incident. The OS-Threat Incident Management Model will define the information that is required to manage an incident.

## 1.2 Derivation of Information Capture Requirements for Incidents from First Principles
The key question is what information is required to manage an incident? This is really about identifying orthogonal categories of information that are required to manage an incident. There are seven categories of information for any incident:
### 1.2 1 Events: 
Events are caused by putative threat actors, and are the result of their actions. They are the raw steps that are taken by the threat actors, and are (hopefully) detected by rules in order to produce an alert. The Event category must capture a single step in the attack chain, and the data that is recorded includes the time, any IoC's recorded by the system and any connection ot other events.
### 1.2.2. Detection: 
Event are alerts detected by systems with rules in them, and so the Detection category must include the rules that are used to detect the events, and the systems that are used to detect the events. The results of the detection are recorded in the Event category.
### 1.2.3. Impacts: 
Events cause impacts on systems and organisations. The STIX Core Incident Extension has an extensive model for Impacts with seven different sub-objects: Availability Impact, Confidentiality Impact, External Impact, Integrity Impact, Monetary Impact, Physical Impact and Traceability Impact.
### 1.2.4. Labels: 
A range of labels must be captured during an Incident, and they must be orthogonal so that the Incident can be correctly annotated. this is harder than it seems. The STIX Core Incident Extension model includes a number of labels, including determination, investigation_status, criticality, impacted_entity_counts, incident_types, recoverability and scores. OS-Threat will also add the label Malice (boolean) to indicate whether the incident is malicious or not.
### 1.2.5. Evidence: 
The STIX Core Incident Extension only collects data related to the event, but does not formally collect other types of evidence. In order to properly support a formal decision process, evidence must be collected and stored. There are five types:
1. Context - The data collected automatically from internal systems to enrich the incident
2. Enrichment - The data collected from external sources to enrich the incident
3. Blacklist - The data collected from external sources that blacklist any IoC's involved in the incident
4. Hunt - The data collected from internal systems during a hunt for additional context
5. Pattern - Matching to known patterns (Tactics, Techniques and Procedures) of behaviour

OS-Threat will add object types to collect and distinguish each of these evidence types.
### 1.2.6. Tasks: 
The STIX Core Incident Extension model focuses on tasks conducted by humans, and the sequencing of those tasks. It ignores task sequences executed by CACAO, or during a Kestrel Hunt flow. The STIX Core Incident Extension adopts a sequence model of its own design, completely different to the workflow sequence model in CACAO. The Kestrel Hunt Flow also has its own sequence model, based on the cell id's in a Jupyter Notebook. In short, the three types of tasks; human, automated and hunt flows, all have different sequence models.

OS-Threat is keen on capturing all three ose different types of task sequences in the Incident Model:
1. Human tasks - These are the tasks that are conducted by humans, and are the focus of the STIX Core Incident Extension model
2. Automated tasks - These are the tasks that are conducted by automated systems, and are the focus of the CACAO model
3. Hunt tasks - These are the tasks that are conducted by humans during a Kestrel hunt, and are known as the Hunt flow

The CACAO sequence model is a superset of the other two sequence models, and hence OS-Threat will encode all task types using the CACAO sequence model inside the Incident Model. This has four advantages:
a. It is considerably simpler to have a single sequence model
b. One can then use a BPMN workflow-type model to show all three types of tasks
c. It is easier to automate the manual tasks, at some later date, if they are encoded in the same sequence model as the automated tasks
d. It will be straightforward to convert this format into the Kestrel Jupyter Notebook sequence model, or into the STIX Core Incident Extension sequence model, if required.

### 1.2.7 Notes:
In Stix, Notes are free-form in their relationships, as they just refer to whatever object they are collecting notes for. Thus to collect the Notes for an Incident,one must first collect the Incident, all sub-objects, and all sub-sub-objects, and then find any Notes that are related to any of those objects. This is a very inefficient way to collect Notes, and so OS-Threat will add a Notes object to the Incident model, so that Notes can be collected directly.

## 1.3 Summary
A review from first principles demonstrates that the STIX Core Incident Extension model is missing some categories of information needed for a MECE record of an Incident. Hence the decision is to document the OS-Threat model as a superset of the STIX Core Incident Extension Incident Model, albeit with a different approach to task and event sequences

### Incident examples

[Blue Teams](https://github.com/os-threat/stix-extensions/wiki/Incident-use-cases)

