# 2. Description of the Incident Model

## 2.1 Overview
With the derivation of the incident information categories in Section 1, we can now focus on exapanding the description of the icnident model. The aim of this section is to provide a detailed description of the incident model, including the incident information categories, the incident information elements, and the relationships between them. Once this is complete, the formal tabular description of objects, employed by the STIX Core Incident Extension, can be more sensibly applied in Section 3. In short, this is the intermediate description.

To recap, there are 7 incident information categories:  
1. Detection
2. Event
3. Impact
4. Labels
5. Evidence
6. Tasks
7. Notes

These catagories are each described in more detail below, before the incident model is described.


## 2.2 Incident Detection Category

### 2.2.1 Definition of Detection from Derivation
*Event are alerts detected by systems with rules in them, and so the Detection category must include the rules that are used to detect the events, and the systems that are used to detect the events. The results of the detection are recorded in the Event category.*

### 2.2.2 STIX Core Incident Extension Model - Detection
Detection methods are described as a single property on the Incident model:
- **detection_methods** - (list of detection-methods-ov) - the list of strings containing what was used to detect the incident


### 2.2.3 Issues with STIX Core Incident Extension Model - Detection
There is insufficient detail contained on the detection methods, since the vocabulary is very high-level (e.g. automated-tool, human-review etc.). For an alert management triage tool, one is more likely to get automated alerts, and in which case one also needs to know:
- the name of the system it was detected in
- the name of the rule that detected it

Finally, it does not make sense to have the detection methods as a property of the Incident, since it is a property of the Event. The Event is the thing that is detected, and the Incident is the thing that is created as a result of the Event. So the detection methods should be a property of the Event, not the Incident. Particularly as one can have multiple Events in an Incident, and each Event may have a different detection method.

### 2.2.4 OS-Threat Model - Detection
For the OS-Threat Model we add the detection methods as a property of the Event, and add the following properties:
- **detection_methods** - (list of detection-methods-ov) - the list of strings containing what was used to detect the incident
- **detection_system** - (string) - the name of the system that detected the event
- **detection_rule** - (string) - the name of the rule that detected the event


## 2.3 Incident Event Catagory
### 2.3.1 Definition of Event from Derivation
*Events are caused by putative threat actors, and are the result of their actions. They are the raw steps that are taken by the threat actors, and are (hopefully) detected by rules in order to produce an alert. The Event category must capture a single step in the attack chain, and the data that is recorded includes the time, any IoC's recorded by the system and any connection ot other events.*


### 2.3.2 Event from STIX Core Incident Extension Model
An Event is an SDO with the following additional properties:
- **status** - (event-status-enum) - the current status
- **type** - (string) - must be set to event
- **changed_objects** - (list of type state-change) - the list of changes this event has caused
- **description** - (string) - a description of the event
- **end_time** - (timestamp) - the time the event ended
- **end_time_fidelity** - (timestamp-fidelity-enum) - the fidelity of the end time
- **event_types** - (list of event-type-ov) - the types of event
- **goal** - (string) - the goal of the event
- **name** - (string) - the name of the event
- **pattern_refs** - (list of pattern-ov) - list of attack-patterns
- **sighting_refs** - (list of identifier) - list of sightings based on indicator or malware SDO's
- **start_time** - (timestamp) - the time the event started
- **start_time_fidelity** - (timestamp-fidelity-enum) - the fidelity of the start time
- **subevents** - (list of type activity-entry) - list of events tied to this event

### 2.3.3 Issues with Events from STIX Core Incident Extension Model
The model is fine, the only issues are that it:
1. Shares the same connection to the Incident as the tasks, which is not ideal
2. Can use a simplified sequence model (appropraite for events) based on lists, but does not contain a sequence number, which is needed as TypeDB  maintains lits through polymophism and does not retain the order of the list.

### 2.3.4 OS-Threat Model - Event
The OS-Threat Model will adopt the STIX Core Incident Extension model with only three changes. The **subevents** property will be converted into a list of event identifiers. We will also add a property **event_seq** (integer) to capture the sequene of events, and not record the event sequence using the STIX Core Incident Extension approach. Finally, each Event is detected in a different way, and so the Detection Method labels will also attach to the Event.

So the additional fields are:
- **event_seq** - (integer) - the sequence of the event
- **subevents** - (list of identitfier) - list of events tied to this event
- **detection_methods** - (list of detection-methods-ov) - the list of strings containing what was used to detect the incident
- **detection_system** - (string) - the name of the system that detected the event
- **detection_rule** - (string) - the name of the rule that detected the event

We will also change the way it attaches to the Incident model, but this is described in Section 2.8.

## 2.4 Incident Impact Category
### 2.4.1 Definition of Impact from Derivation
*Events cause impacts on systems and organisations. The STIX Core Incident Extension has an extensive model for Impacts with seven different sub-objects: Availability Impact, Confidentiality Impact, External Impact, Integrity Impact, Monetary Impact, Physical Impact and Traceability Impact.*


### 2.4.2 STIX Core Incident Extension Model - Impact
Impacts are described as a common SDO object, with a series of extensions:
- **impact_category** - (string) - the category of impact must match an extension
- **type** - (string) - must be set to impact
- **criticality** - (integer) - The criticality of this impact between 0 to 100.
- **description** - (string) - a description of the event
- **end_time** - (timestamp) - the time the event ended
- **end_time_fidelity** - (timestamp-fidelity-enum) - the fidelity of the end time
- **impacted_entity_counts** - (entity-count) - an object that lists the types and numebrs of entities affected
- **impacted_refs** - (list of type identifier) - A list of all impacted entities or Infrastructure, SCOs, and other SDOs.
- **recoverability** - (recoverability-enum) - recoverability of this particular integrity impact with respect to feasibility and required time and resources
- **start_time** - (timestamp) - the time the event started
- **start_time_fidelity** - (timestamp-fidelity-enum) - the fidelity of the start time
- **superseded_by_ref** - (identifier) - The referenced impact supersedes this one at the end_time for the current impact. This allows capturing how the severity of this impact changes over time.

The properties of each of the extensions is not elaborated further in this specification, as there seems little need for improvement in the Impacts Model, as the STIX Core Incident Extension approach is extremely well documented.


### 2.4.3 Issues with STIX Core Incident Extension Model - Impact
nil.

### 2.4.4 OS-Threat Model - Impact
The OS-Threat Model will adopt the STIX Core Incident Extension model with no changes.

## 2.5 Incident Labels Category
### 2.5.1 Definition of Labels from Derivation
*A range of labels must be captured during an Incident, and they must be orthogonal so that the Incident can be correctly annotated. this is harder than it seems. The STIX Core Incident Extension model includes a number of labels, including determination, investigation_status, criticality, impacted_entity_counts, incident_types, recoverability and scores. OS-Threat will also add the label Malice (boolean) to indicate whether the incident is malicious or not.*


### 2.5.2 STIX Core Incident Extension Model - Labels
The Incident SDO has the following identifiable labels:
- **determination** - (incident-determination-enum) - A high level determination on the outcome of this incident. 
- **investigation_status** - (incident-investigation-ov) - The current status of the incident investigation.
- **criticality** - (integer) - The criticality of this impact between 0 to 100.
- **impacted_entity_counts** - (entity-count) - An optional listing of the entity types that were impacted by the incident, and how many of each type were affected.
- **incident_types** - (list of event-type-ov) - specifies the type of incident that occurred, if applicable.
- **recoverability** - (recoverability-enum) - recoverability of this particular Incident with respect to feasibility and required time and resources.
- **scores** - (list of type incident-score) - list of scores from various automated or manual mechanisms along with optional descriptions.


### 2.5.3 Issues with Labels in STIX Core Incident Extension Model
The STIX Core Incident Extension model is fairly comprehensive, but there are a few additional labels that would  be useful, including:
- Malicious (boolean) - whether the incident is malicious or not (regardless of whether it was blocked or not)
- Blocked (boolean) - whether the incident was blocked or not


### 2.5.4 OS-Threat Model - Labels
The OS-Threat Model will adopt the STIX Core Incident Extension model with the following changes:
- **malicious** - (boolean) - whether the incident is malicious or not (regardless of whether it was blocked or not)
- **blocked** - (boolean) - whether the incident was blocked or not

## 2.6 Incident Evidence Category
### 2.6.1 Definition of Evidence from Derivation
*The STIX Core Incident Extension only collects data related to the event, but does not formally collect other types of evidence. In order to properly support a formal decision process, evidence must be collected and stored. There are five types:*
1. *Context - The data collected automatically from internal systems to enrich the incident*
2. *Enrichment - The data collected from external sources to enrich the incident*
3. *Blacklist - The data collected from external sources that blacklist any IoC's involved in the incident*
4. *Hunt - The data collected from internal systems during a hunt for additional context*
5. *Pattern - Matching to known patterns (Tactics, Techniques and Procedures) of behaviour*


### 2.6.2 STIX Core Incident Extension Model - Evidence
The Stix Core Incident Extension Model does not store any eveidence, apart from the original observations collected in the Event description.

### 2.6.3 Issues with STIX Core Incident Extension Model - Evidence
No evidence is collected, and yet this is core to Incident management.

### 2.6.4 OS-Threat Model - Evidence
We distinguish between observations collected by the original event alerting system, and evidence collected during the incident management process. These evidence elements are not observations, nor are they sightings. Hence we will develop a new SDO called Evidence, which will be a sub-object of the Incident SDO. The Evidence SDO will be based on the Observed-Data SDO, but without the observation-specific properties. The Evidence SDO will contain the following properties:
- **type** - (string) - must be set to evidence
- **evidence_type** - (evidence-type-enum) - the type of evidence (Context, Enrichment, Blacklist, Hunt, Pattern)
- **description** - (string) - a description of the evidence
- **name** - (string) - a name for the evidence
- **source** - (string) - the source of the evidence
- **object_refs** (list of type identifier) - The SCO's or SRO's that are the subject of the evidence




## 2.7 Incident Tasks Category
### 2.7.1 Definition of Tasks from Derivation
*The STIX Core Incident Extension model focuses on tasks conducted by humans, and the sequencing of those tasks. It ignores task sequences executed by CACAO, or during a Kestrel Hunt flow. The STIX Core Incident Extension adopts a sequence model of its own design, completely different to the workflow sequence model in CACAO. The Kestrel Hunt Flow also has its own sequence model, based on the cell id's in a Jupyter Notebook. In short, the three types of tasks; human, automated and hunt flows, all have different sequence models.*

OS-Threat is keen on capturing all three ose different types of task sequences in the Incident Model:
1. Human tasks - These are the tasks that are conducted by humans, and are the focus of the STIX Core Incident Extension model
2. Automated tasks - These are the tasks that are conducted by automated systems, and are the focus of the CACAO model
3. Hunt tasks - These are the tasks that are conducted by humans during a Kestrel hunt, and are known as the Hunt flow


### 2.7.2 STIX Core Incident Extension Model - Tasks
A Task is an SDO with the following additional properties:
- **outcome** - (task-status-enum) - the current status
- **type** - (string) - must be set to task
- **changed_objects** - (list of type state-change) - the list of changes this task has caused
- **task_type** - (task-type-ov.) - high level type for the task in order to enable aggregation and summaries
- **description** - (string) - a description of the task
- **end_time** - (timestamp) - the time the task ended
- **end_time_fidelity** - (timestamp-fidelity-enum) - the fidelity of the end time
- **error** - (string) - any failures or deviations that occurred in the task
- **impacted_entity_counts** - (entity-count) - An optional listing of the entity types that were impacted by the incident, and how many of each type were affected.
- **name** - (string) - the name of the task
- **priority** - (integer) - The priority or importance of the task. This value MUST be between 0 to 100
- **start_time** - (timestamp) - the time the task started
- **start_time_fidelity** - (timestamp-fidelity-enum) - the fidelity of the start time
- **subtasks** - (list of type activity-entry) - list of tasks tied to this task

Tasks are not stored natively on the Incident object, instead they are referenced in by Activities, which are held in a list. There are two types of Activity Objects. An Activity Entry Object and an Activity Sequence Object.


The Activitiy Entry is a sub-object with the following additional properties:
- **activity_ref** - (identifier) - the identity of the event or task that is described by this entry.
- **next_steps** - (list of type activity-sequence-entry) - list of activity sequences that describes how the activities that compose the parent object flow into each other


The Activitiy Sequence is a sub-object with the following additional properties:
- **step_ref** - (identifier) - the identity of the event or task that is described by this entry
- **condition_type** - (activity-condition-enum) - If the referenced step required the current one to be successful. If it is optional, or if it is unknown.
- **transition_type** - (activity-transition-enum) - What state the referenced step depends on. If it is performed upon success, failure, simple completion, or if it is unknown.

### 2.7.3 Issues with Tasks in STIX Core Incident Extension Model
Firstly, there is no value in having a different sequence approach to the CACAO automated workflow approach in their playbooks, since we may want to convert manual task sequences into automated one's in the future. Secondly, there are some useful variables for the task object that are on the CACAO object, including:
- **owner** - (identifier) - the owner of the task, or the responsible party for this step
- **external_references** - (list of type external-reference) - a list of external references for this task
- **on_completion** - (identifier) - the next task to be performed after this one is completed 
- **on_failure** - (identifier) - the next task to be performed after this one fails
- **on_success** - (identifier) - the next task to be performed after this one succeeds
- **commands** - (string) - the commands that were executed during this task
- **target** - (string) - the target of the task

The Stix Core Incident Extension Model's sub-object approach to tasks is also non-ideal, and the plan will be to adopt the CACAO approach. In general though, it is not expected that the input variables, or input/output arguments need to be included, although the commands are needed (for capturing mitigation steps), and the target will be a string, rather than an id.

### 2.7.4 OS-Threat Model - Tasks
There are some big differences between CACAO's workflow steps and the Stic Core Incident Extension Model's tasks. The CACAO's workflow steps are not designed for an existence independently from the playbook, and so they are not SDO's. They do not have an id field, and instead the id operates as a key on the dict they are contained within. Secondly their type field operates differently, and operates more like the task_type field in the Stix Core Incident Extension Model, rather than the traditional Stix type field.

In addition, the CACAO workflow tasks have variables, input/output arguments, and branching (if. while, switch) based on the value of these parameters. Manual tasks do not need parameters or branching, since the decisions are all manual. Howeever, manual tasks may still have commands to be executed (e.g. mitigation), and a target to be executed againast, although both are strings, rather than objects. Further, tasks may occur in parallel, as well as in sequence, and so the task model needs to be able to capture this.

In short, a hybrid model will be adopted, a mixture of the Stix Core Incident Extension model, and the CACAO model. However, the tasks will be stored in list to ensure that no new machinery needs to be designed to process it (e.g. a dict with id's as keys).

There are four types of task steps:
- *start_step* - standard properties
- *end_step* - standrad properties
- *single_step* - standard properties add *command* and *target*
- *parallel_step* - standard properties add *next_steps* (list of identifiers) ) 

#### 2.7.4.1 OS-Threat Model - Start Step
The OS-Threat Start Step Task is an SDO with the following additional properties:
- **type** - (string) - must be set to task
- **step_type** - (enum) - must be "start_step"
- **on_completion** - (identifier) - the next task to be performed after this one is completed 


#### 2.7.4.2 OS-Threat Model - End Step
The OS-Threat End Step Task is an SDO with the following additional properties:
- **type** - (string) - must be set to task
- **step_type** - (enum) - must be "end_step"


#### 2.7.4.3 OS-Threat Model - Single Step
The OS-Threat Single Step Task is an SDO with the following additional properties:
- **outcome** - (task-status-enum) - the current status
- **type** - (string) - must be set to task
- **changed_objects** - (list of type state-change) - the list of changes this task has caused
- **task_type** - (task-type-ov.) - high level type for the task in order to enable aggregation and summaries
- **step_type** - (enum) - must be "single_step"
- **description** - (string) - a description of the task
- **end_time** - (timestamp) - the time the task ended
- **end_time_fidelity** - (timestamp-fidelity-enum) - the fidelity of the end time
- **error** - (string) - any failures or deviations that occurred in the task
- **impacted_entity_counts** - (entity-count) - An optional listing of the entity types that were impacted by the incident, and how many of each type were affected.
- **name** - (string) - the name of the task
- **priority** - (integer) - The priority or importance of the task. This value MUST be between 0 to 100
- **start_time** - (timestamp) - the time the task started
- **start_time_fidelity** - (timestamp-fidelity-enum) - the fidelity of the start time
- **owner** - (identifier) - the owner of the task, or the responsible party for this step
- **external_references** - (list of type external-reference) - a list of external references for this task
- **on_completion** - (identifier) - the next task to be performed after this one is completed 
- **on_failure** - (identifier) - the next task to be performed after this one fails
- **on_success** - (identifier) - the next task to be performed after this one succeeds


#### 2.7.4.4 OS-Threat Model - Parllel Step
The OS-Threat End Step Task is an SDO with the following additional properties:
- **type** - (string) - must be set to task
- **step_type** - (enum) - must be "parallel_step"
- **next_steps** - (identifier) - the next task to be performed after this one is completed 


## 2.8 Incident Notes Category
### 2.8.1 Definition of Notes from Derivation
*In Stix, Notes are free-form in their relationships, as they just refer to whatever object they are collecting notes for. Thus to collect the Notes for an Incident,one must first collect the Incident, all sub-objects, and all sub-sub-objects, and then find any Notes that are related to any of those objects. This is a very inefficient way to collect Notes, and so OS-Threat will add a Notes object to the Incident model, so that Notes can be collected directly.*

### 2.8.2 STIX Core Incident Extension Model - Notes
Does not specify Notes or how to collect them

### 2.8.3 Issues with Notes in STIX Core Incident Extension Model
Does not specify Notes or how to collect them on the Incident model. So one cannot pull all of the Notes at the same time as puling the Incident.

### 2.8.4 OS-Threat Model - Notes
OS-Threat will collect all of the Notes in an Incident on a proeprty in the Incident. This will be demonstrated in Section 2.9

## 2.9 Incident Model - Assembling the Categories

### 2.9.1 Definition of Incidents from Derivation
Incidents are an SDO with 7 incident information categories:  
1. Detection
2. Event
3. Impact
4. Labels
5. Evidence
6. Tasks
7. Notes


### 2.9.2 STIX Core Incident Extension Model
An Incident is an SDO with the following additional properties.

First, of all the label proeprties::
- **determination** - (incident-determination-enum) - high level determination on the outcome of this incident.
- **extension_type** - (string) - value of this property MUST be property-extension
- **investigation_status** - (incident-investigation-ov) - the list of changes this task has caused
- **activities** - (list of type activity-entry) - A list of activities tied to this incident. Each activity-entry MUST reference either a Task or Event
- **criticality** - (integer) - The criticality of the incident. This value MUST be between 0 to 100
- **detection_methods** - (list of type detection-methods-ov) - A list of strings containing what was used to detect the activity, e.g., commercial tool names, techniques associated with proprietary solutions, human review, external sources, or other methods.
- **impact_refs** - (list of type identifier) - A list of impacts of this incident. It MUST contain references to one or more Impact objects
- **impacted_entity_counts** - (entity-count) - An optional listing of the entity types that were impacted by the incident, and how many of each type were affected.
- **incident_types** - (list of type event-type-ov) - that specifies the type of incident that occurred, if applicable.
- **recoverability** - (recoverability-enum) - The recoverability of this particular Incident with respect to feasibility and required time and resources.
- **scores** - (list of type incident-score) - A list of scores from various automated or manual mechanisms along with optional descriptions


### 2.9.3 Issues with STIX Core Incident Extension Model
As shown in the previous discussion, the Stix Core Incident Extension Model has some strong elements, but some weaknesses including:
- No capturing of evidence, apart from that connected to the original events
- Insufficient detail on the detection methods, and connecting them to the incident, as opposed to the event
- Insufficient detail on the labels
- No collection of the notes
- Events and Tasks are collected together
- Sequencing of tasks uses a custom mechanism, hard to consolidate with other task models


### 2.9.4 OS-Threat Model - Incidents
The OS-Threat Incident is an SDO with the following additional properties:
- **determination** - (incident-determination-enum) - high level determination on the outcome of this incident.
- **extension_type** - (string) - value of this property MUST be property-extension
- **investigation_status** - (incident-investigation-ov) - the list of changes this task has caused
- **malicious** - (boolean) - whether the incident is malicious or not (regardless of whether it was blocked or not)
- **blocked** - (boolean) - whether the incident was blocked or not
- **criticality** - (integer) - The criticality of the incident. This value MUST be between 0 to 100
- **impacted_entity_counts** - (entity-count) - An optional listing of the entity types that were impacted by the incident, and how many of each type were affected.
- **recoverability** - (recoverability-enum) - The recoverability of this particular Incident with respect to feasibility and required time and resources.
- **scores** - (list of type incident-score) - A list of scores from various automated or manual mechanisms along with optional descriptions


The sub-objects will be connected to the Incident as follows:
- **task_refs** - (list of type identifier) - A list of tasks tied to this incident. 
- **event_refs** - (list of type identifier) - A list of events tied to this incident.
- **impact_refs** - (list of type identifier) - A list of impacts of this incident. It MUST contain references to one or more Impact objects
- **evidece_refs** - (list of type identifier) - A list of evidence tied to this incident.
- **notes_refs** - (list of type identifier) - A list of notes tied to this incident.