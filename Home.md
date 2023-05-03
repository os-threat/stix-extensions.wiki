# Introduction

We are working on an extension schema to define enrichments from incidents.
The incident, events, tasks and impact objects are defined as extensions [here](https://github.com/dod-cyber-crime-center/cti-stix-common-objects/tree/incident_rework/extension-definition-specifications) which is a work in progress.
Each task can be assigned to a phase of one of those 2 frameworks.

# Incident Response Standards


## NIST Framework
This is a well known standard from NIST, the main steps are described below:

![](https://clearinfosec.com/wp-content/uploads/2021/07/Picture2-1-1024x683.png)

## SANS standard
This is a similar framework from SANS.

![SANS](https://wirexsystems.com/wp-content/uploads/2023/01/unnamed-20.png)

## Mapping standards
The two standards are compatible with each other.

![mapping](https://cdn-cybersecurity.att.com/blog-content/incident-response-steps-comparison-guide-framework-side-by-side-differences.jpg)
### Preparation
We don't real this for now.

### Detection
A user reports a suspicious email that he has received to his SOC team.
This is the triggering event, an observation.
We will describe here 4 types of evidence:
1. sighting of an IOC from a public feed
2. additional context data build from an enrichment from OSINT
3. additional data discovered internally through a hunt (Kestrel, Sigma etc)
4. looking at a pattern of events TTP to see if that is a known reported (Indicator of behaviour, Attackflow type of stuff)

### Analysis
Determination of true positive, false positive, not enough evidence.

### Containment, Eradication and Recovery
Mitigations and recovery

### Post Incident Activity
Clean up the evidence, report the findings (dissemination).

## Incident examples

[Blue Teams](https://github.com/os-threat/stix-extensions/wiki/Incident-use-cases)

