# 2. Description of the Incident Model

## 2.1 Overview
With the derivation of the incident information categories in Section 1, we can now focus on exapanding the description of the icnident model. The aim of this section is to provide a detailed description of the incident model, including the incident information categories, the incident information elements, and the relationships between them. Once this is complete, the formal tabular description of objects, employed by the US DoD, can be more sensibly applied in Section 3. In short, this is the intermediate description.

To recap, there are 6 incident information categories:  
1. Event
2. Detection
3. Impact
4. Labels
5. Evidence
6. Tasks

These catagories are each described in more detail below, before the incident model is described.

## 2.2 Incident Event Catagory
### 2.2.1 Definition from Derivation
*Events are caused by putative threat actors, and are the result of their actions. They are the raw steps that are taken by the threat actors, and are (hopefully) detected by rules in order to produce an alert. The Event category must capture a single step in the attack chain, and the data that is recorded includes the time, any IoC's recorded by the system and any connection ot other events.*


### 2.2.2 US DoD Model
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

### 2.2.3 Issues with US DoD Model
The model is fine, the only issues are that it:
1. Shares the same connection to the Incident as the tasks, which is not ideal
2. Can use a simplified sequence model (appropraite for events) based on lists, but does not contain a sequence number, which is needed as TypeDB  maintains lits through polymophism and does not retain the order of the list.

### 2.2.4 OS-Threat Model
The OS-Threat Model will adopt the US DoD model with only three changes. The **subevents** property will be converted into a list of event identifiers. We will also add a property **event_seq** (integer) to capture the sequene of events, and not record the event sequence using the US DoD approach. So:
- **event_seq** - (integer) - the sequence of the event
- **subevents** - (list of identitfier) - list of events tied to this event

We will also change the way it attaches to the Incident model, but this is described in Section 2.8.

## 2.3 Incident Detection Category

### 2.3.1 Definition from Derivation
*Event are alerts detected by systems with rules in them, and so the Detection category must include the rules that are used to detect the events, and the systems that are used to detect the events. The results of the detection are recorded in the Event category.*

### 2.3.2 US DoD Model
Detection methods are described as a single property on the Incident model:
- **detection_methods** - (list of detection-methods-ov) - the list of strings containing what was used to detect the incident


### 2.3.3 Issues with US DoD Model
There is insufficient detail contained on the detection methods, since the vocabulary is very high-level (e.g. automated-tool, human-review etc.). For an alert management triage tool, one is more likely to get automated alerts, and in which case one also needs to know:
- the name of the system it was detected in
- the name of the rule that detected it

Finally, it does not make sense to have the detection methods as a property of the Incident, since it is a property of the Event. The Event is the thing that is detected, and the Incident is the thing that is created as a result of the Event. So the detection methods should be a property of the Event, not the Incident. Particularly as one can have multiple Events in an Incident, and each Event may have a different detection method.

### 2.3.4 OS-Threat Model
For the OS-Threat Model we add the detection methods as a property of the Event, and add the following properties:
- **detection_methods** - (list of detection-methods-ov) - the list of strings containing what was used to detect the incident
- **detection_system** - (string) - the name of the system that detected the event
- **detection_rule** - (string) - the name of the rule that detected the event

## 2.4 Incident Impact Category
### 2.4.1 Definition from Derivation
*Events cause impacts on systems and organisations. The US DoD has an extensive model for Impacts with seven different sub-objects: Availability Impact, Confidentiality Impact, External Impact, Integrity Impact, Monetary Impact, Physical Impact and Traceability Impact.*


### 2.4.2 US DoD Model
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

The properties of each of the extensions is not elaborated further in this specification, as there seems little need for improvement in the Impacts Model, as the US DoD approach is extremely well documented.


### 2.4.3 Issues with US DoD Model
nil.

### 2.4.4 OS-Threat Model
The OS-Threat Model will adopt the US DoD model with no changes.

## 2.5 Incident Labels Category
### 2.5.1 Definition from Derivation
*A range of labels must be captured during an Incident, and they must be orthogonal so that the Incident can be correctly annotated. this is harder than it seems. The US DoD model includes a number of labels, including determination, investigation_status, criticality, impacted_entity_counts, incident_types, recoverability and scores. OS-Threat will also add the label Malice (boolean) to indicate whether the incident is malicious or not.*


### US DoD Model
The Incident SDO has the following identifiable labels:
- **determination** - (incident-determination-enum) - A high level determination on the outcome of this incident. 
- **investigation_status** - (incident-investigation-ov) - The current status of the incident investigation.
- **criticality** - (integer) - The criticality of this impact between 0 to 100.
- **impacted_entity_counts** - (entity-count) - An optional listing of the entity types that were impacted by the incident, and how many of each type were affected.
- **incident_types** - (list of event-type-ov) - specifies the type of incident that occurred, if applicable.
- **recoverability** - (recoverability-enum) - recoverability of this particular Incident with respect to feasibility and required time and resources.
- **scores** - (list of type incident-score) - list of scores from various automated or manual mechanisms along with optional descriptions.
- 
### 2.3.3 Issues with US DoD Model
The US DoD model is fairly comprehensive, but there are a few additional labels that would  be useful, including:
- Malicious (boolean) - whether the incident is malicious or not (regardless of whether it was blocked or not)
- Blocked (boolean) - whether the incident was blocked or not


### OS-Threat Model
The OS-Threat Model will adopt the US DoD model with the following changes:
- **malicious** - (boolean) - whether the incident is malicious or not (regardless of whether it was blocked or not)
- **blocked** - (boolean) - whether the incident was blocked or not

## 2.6 Incident Evidence Category
### 2.6.1 Definition from Derivation
*The US DoD only collects data related to the event, but does not formally collect other types of evidence. In order to properly support a formal decision process, evidence must be collected and stored. There are five types:*
1. *Context - The data collected automatically from internal systems to enrich the incident*
2. *Enrichment - The data collected from external sources to enrich the incident*
3. *Blacklist - The data collected from external sources that blacklist any IoC's involved in the incident*
4. *Hunt - The data collected from internal systems during a hunt for additional context*
5. *Pattern - Matching to known patterns (Tactics, Techniques and Procedures) of behaviour*




### US DoD Model
An Event is an SDO with the following additional properties:
- 
### 2.3.3 Issues with US DoD Model


### OS-Threat Model

## 2.7 Incident Tasks Category
### 2.7.1 Definition from Derivation
*The US DoD model focuses on tasks conducted by humans, and the sequencing of those tasks. It ignores task sequences executed by CACAO, or during a Kestrel Hunt flow. The US DoD adopts a sequence model of its own design, completely different to the workflow sequence model in CACAO. The Kestrel Hunt Flow also has its own sequence model, based on the cell id's in a Jupyter Notebook. In short, the three types of tasks; human, automated and hunt flows, all have different sequence models.*

OS-Threat is keen on capturing all three ose different types of task sequences in the Incident Model:
1. Human tasks - These are the tasks that are conducted by humans, and are the focus of the US DoD model
2. Automated tasks - These are the tasks that are conducted by automated systems, and are the focus of the CACAO model
3. Hunt tasks - These are the tasks that are conducted by humans during a Kestrel hunt, and are known as the Hunt flow


### US DoD Model
An Event is an SDO with the following additional properties:
- 
### 2.3.3 Issues with US DoD Model


### OS-Threat Model

## 2.8 Incident Model - Assembling the Categories




### US DoD Model
An Event is an SDO with the following additional properties:
- 
### 2.3.3 Issues with US DoD Model


### OS-Threat Model