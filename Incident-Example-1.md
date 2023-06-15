# Incident phases

# 3. Example of incident triggered by human

### Detection
Triggering event: A user reports a suspicious email -the observation - that he has received to his SOC team.

We will describe here 4 types of evidence:
1. sighting of an IOC from a public feed
2. additional context data build from an enrichment from OSINT
3. additional data discovered internally through a hunt (Kestrel, Sigma etc)
4. looking at a pattern of events TTP to see if that is a known reported (Indicator of behaviour, Attackflow type of stuff)

### Analysis
Determination of true positive, false positive, not enough evidence.

### Containment, Eradication and Recovery
This actions are implemented in STIX via: CACAO playbooks, COA objects or OpenC2 actions.

### Post Incident Activity
We are particularly focusing on choosing the data to retain and report the findings (dissemination).

***
The full JSON files are included in the data folder.

## Step 1

The responder analyse the suspicious email and extract the URL.
The webpage seems to be spoofing a well known portal.
The bundle so far:

```
{
    "type": "bundle",
    "id": "bundle--56be2a3b-1534-4bef-8fe9-602926274089",
    "objects": [
        {
            "type": "indicator",
            "spec_version": "2.1",
            "id": "indicator--d81f86b9-975b-4c0b-875e-810c5ad45a4f",
            "created": "2014-06-29T13:49:37.079Z",
            "modified": "2014-06-29T13:49:37.079Z",
            "name": "Malicious phishing page",
            "description": "This webpage was delivered via email",
            "indicator_types": [
                "suspicious-activity"
            ],
            "pattern": "[url:value = 'http://officez365.microsoftz.com/login?user=paolo&tkn=1234&z=aaaaaaa']",
            "pattern_type": "stix",
            "valid_from": "2014-06-29T13:49:37.079Z"
        }
}
```

The analyst doesn't have time so he just wants to block the url for all the users, it triggers an OpenC2 to block it via their web and ips firewalls. He prays that nobody was compromised but he needs to go to sleep it was a tired day!

## Step 2
The analyst has more time and he logs into his SIEM to investigate his web proxy logs and the email filter logs.
The SIEM query is a simple search wildcard that for now can be expressed as a Sigma rule and/or a STIX pattern - I don't need any fancy Kestrel queries for now.

It discovers an horrendous fact, there are multiple users in his company that have visited that URL on the same domain from 2 weeks ago!
It therefore expand his bundle with observed-data with the urls he could find. 

The observed data temporal span is what he found from his SIEM. I also update my indicator to either catch the specific domain or the specific URL parameters because I believe there is a pattern there.

```
        {
            "type": "url",
            "id": "url--364fe3e5-b1f4-5ba3-b951-ee5983b3538d",
            "spec_version": "2.1",
            "value": "http://officez365.microsoftz.com/login?user=paolo&tkn=1234&z=aaaaaaa"
        },
        {
            "type": "url",
            "id": "url--364fe3e5-b1f4-5ba3-b951-ee5983b3538e",
            "spec_version": "2.1",
            "value": "http://officez365.microsoftz.com/login?user=gianni&tkn=1234&z=aaaaaaa"
        },
.... more ....
        {
            "type": "observed-data",
            "spec_version": "2.1",
            "id": "observed-data--cf8eaa41-6f4c-482e-89b9-9cd2d6a83cb1",
            "created_by_ref": "identity--987eeee1-413a-44ac-96cc-0a8acdcc2f2c",
            "created": "2017-02-28T19:37:11.213Z",
            "modified": "2017-02-28T19:37:11.213Z",
            "first_observed": "2023-03-10T21:37:11.213Z",
            "last_observed": "2023-03-20T21:37:11.213Z",
            "number_observed": 10,
            "object_refs": [
                "url--364fe3e5-b1f4-5ba3-b951-ee5983b3538d",
                "url--364fe3e5-b1f4-5ba3-b951-ee5983b3538e",
.... more ....
            ]
        },
        {
            "type": "indicator",
            "spec_version": "2.1",
            "id": "indicator--d81f86b9-975b-4c0b-875e-810c5ad45a4f",
            "created": "2014-06-29T13:49:37.079Z",
            "modified": "2014-06-29T13:49:37.079Z",
            "name": "Malicious url with phishing",
            "description": "A suspicious phishing webpage",
            "indicator_types": [
                "suspicious-activity"
            ],
            "pattern": "[url:value LIKE 'http://%/login?user=%&tkn=%&z=%'] OR [domain:value = 'officez365.microsoftz.com']",
            "pattern_type": "stix",
            "valid_from": "2014-06-29T13:49:37.079Z"
        }
```

Okay I am still uncomfortable because my users have visited those websites, but I am very tired I will continue tomorrow...

## Step 3
Alright, I am now in panic mode, I want to know more about this phishing attempt.

In particular:
* can I find some confirmation from OSINT sources, yay I can use OsThreat TI DB ?
* can I extract more behaviour/artifcats from sandboxes like Joe/Cuckoo?
* can I find more artifacts internally from my users?

First of all I want to see if the URL has been observed by other parties, oh no doesn't look like so.
But the domain (which is quite new) it was reported as malicious by somebody else.
This is good I can keep track of this fact by adding a sighting:

```
        {
            "type": "observed-data",
            "spec_version": "2.1",
            "id": "observed-data--cf8eaa41-6f4c-482e-89b9-9cd2d6a83cb1",
            "created_by_ref": "identity--987eeee1-413a-44ac-96cc-0a8acdcc2f2c",
            "created": "2017-02-28T19:37:11.213Z",
            "modified": "2017-02-28T19:37:11.213Z",
            "first_observed": "2023-03-10T21:37:11.213Z",
            "last_observed": "2023-03-20T21:37:11.213Z",
            "number_observed": 10,
            "object_refs": [
                "url--364fe3e5-b1f4-5ba3-b951-ee5983b3538d",
                "url--364fe3e5-b1f4-5ba3-b951-ee5983b3538e",
                "domain--ae560258-a5cb-4be8-8f05-013d67122fff"
.... more ....
            ]
        }
        {
            "type": "sighting",
            "spec_version": "2.1",
            "id": "sighting--779c4ae8-e134-4180-baa4-03141095d971",
            "created_by_ref": "identity--987eeee1-413a-44ac-96cc-0a8acdcc2f2c",
            "created": "2017-02-28T19:37:11.213Z",
            "modified": "2017-02-28T19:37:11.213Z",
            "first_seen": "2017-02-28T19:07:24.856Z",
            "last_seen": "2017-02-28T19:07:24.857Z",
            "count": 10,
            "sighting_of_ref": "domain--ae560258-a5cb-4be8-8f05-013d6712295f",
            "observed_data_refs": [
                "observed-data--cf8eaa41-6f4c-482e-89b9-9cd2d6a83cb1",
            ],
            "where_sighted_refs": [
                "identity--987eeee1-413a-44ac-96cc-0a8acdcc2f2c"
            ]
        },
```
Therefore I add the domain itself into my local observed data first, then
notice that the **domain--ae560258-a5cb-4be8-8f05-013d6712295f** is the SDO from the Feed XYZ of Public Threat Database (not my local one domain--ae560258-a5cb-4be8-8f05-013d67122fff).
We have shown what we call the **Enrichment of Type 1.**

I think is also time to:
* report the original email to extract more potential info
* enrich the domain with external data feeds

Note that sighting of ref:

An ID reference to the SDO that was sighted (e.g., Indicator or Malware).
For example, if this is a Sighting of an Indicator, that Indicator’s ID would be the value of this property.
This property MUST reference only an SDO or a Custom Object.

## Step 4

I then decide what to include in the email making sure I don't leak my own private data (should add some TLP markings here!):

```
[
    {      
      "type": "email-addr",      
      "spec_version": "2.1",      
      "id": "email-addr--98f25ea8-d6ef-51e9-8fce-6a29236436ed",      
      "value": "automated@officez365.microsoftz.com",      
      "display_name": "Microsoft Support"      
    },
    {      
      "type": "email-addr",      
      "spec_version": "2.1",      
      "id": "email-addr--e4ee5301-b52d-59cd-a8fa-7630838c7194",      
      "value": "mary@contoso.com",      
      "display_name": "Mary Smith"      
    },  
    {
      "type": "email-message",      
      "spec_version": "2.1",      
      "id": "email-message--72b7698f-10c2-565a-a2a6-b4996a2f2265",      
      "from_ref": "email-addr--98f25ea8-d6ef-51e9-8fce-6a29236436ed",      
      "to_refs": ["email-addr--e4ee5301-b52d-59cd-a8fa-7630838c7194"],      
      "is_multipart": false,      
      "date": "1997-11-21T15:55:06.000Z",      
      "subject": "Password Expiration Warning",
      "body": "Please change your password for Office 365",
      "additional_header_fields": {
        "Reply-To": [
          "admin@microsft.support.com",
          "help@microsft.support.com"
        ],
        "Content-Disposition": "inline",
        "X-Mailer": "Mutt/1.5.23",
        "X-Originating-IP": "198.51.100.3"
      }
    }
  ]
```

I then run the originating IP with my domain tools to reverse lookup the domain, to find this new evidence _(question should this be considered at par of a Kestra Hunt or Sigma??)_:
```
[
    {
        "type": "domain-name",
        "spec_version": "2.1",
        "id": "domain-name--3c10e93f-798e-5a26-a0c1-08156efab7f5",
        "value": "commerce.plaza.com"
      }
      ,
      {
        "type": "ipv4-addr",
        "spec_version": "2.1",
        "id": "ipv4-addr--ff26c055-6336-5bc5-b98d-13d6226742dd",
        "value": "198.51.100.3"
      }
      ,
      {
       "type": "relationship",
       "spec_version": "2.1",
       "id": "relationship--ecca811f-f6ce-4c46-86c6-1ea1b1d58a0a",
       "created": "2018-11-23T08:17:27.000Z",
       "modified": "2018-11-23T08:17:27.000Z",
       "relationship_type": "resolves-to",
       "source_ref": "domain-name--3c10e93f-798e-5a26-a0c1-08156efab7f5",
       "target_ref": "ipv4-addr--ff26c055-6336-5bc5-b98d-13d6226742dd"
      }

]
```

I then run the domain with OTX threat feeds to discover that is associated to a compromised host and runs various phishing campaigns.
```
[
    {
        "type": "campaign",
        "spec_version": "2.1",
        "id": "campaign--1d8897a7-fdc2-4e59-afc9-becbe04df727",
        "created": "2022-08-08T15:50:10.983Z",
        "modified": "2022-08-08T15:50:10.983Z",
        "name": "Operation Stingray",
        "description": "A phishing campaign to harvest Office365 creds",
        "aliases": [
            "AAB"
        ],
        "first_seen": "2022-02-07T19:45:32.126Z",
        "objective": "Spearphish Hospital IT"
    },
    {
        "type":"infrastructure",
        "spec_version": "2.1",
        "id":"infrastructure--38c47d93-d984-4fd9-b87b-d69d0841628d",
        "created":"2016-05-07T11:22:30.000Z",
        "modified":"2016-05-07T11:22:30.000Z",
        "name":"Spoofed Emailer",
        "infrastructure_types": ["mail"]
        },
    {
        "type": "relationship",
        "spec_version": "2.1",
        "id": "relationship--7aebe2f0-28d6-48a2-9c3e-b0aaa60266ed",
        "created": "2016-05-09T08:17:27.000Z",
        "modified": "2016-05-09T08:17:27.000Z",
        "relationship_type": "uses",
        "source_ref": "campaign--1d8897a7-fdc2-4e59-afc9-becbe04df727",
        "target_ref": "infrastructure--38c47d93-d984-4fd9-b87b-d69d0841628d"

    }
]
```

Therefore the new objects including the campaign and the infrastructure are a good example of **evidence type 2**.

## Step 5

Okay now we want to discover what the threat actor was doing with those stolen Office credentials.
We run our playbooks based on Kestrel and Sigma signatures specifically on the user accounts that have fallen for it.
The threat hung is exciting and we leverage multiple source from our EDR telemetry, UEBA products and DLP signals.
We are not surprised at all to discover that:
* the attackers would deploy a set of trojans and RATS via Microsoft Teams chat
* the attacker will infect other users by infecting legitimate corporate files
* the attacker would exfiltrate more credentials
* the attacker would then exfiltrate sensitive data 
Maybe we were lucky this time no ransomware was released but a good quantity of corporate data was leaked.

We then add the following findings from our threat hunt:

```
[
{
    "type": "threat-actor",
    "spec_version": "2.1",
    "id": "threat-actor--9a8a0d25-7636-429b-a99e-b2a73cd0f11f",
    "created": "2015-05-07T14:22:14.760Z",
    "modified": "2015-05-07T14:22:14.760Z",
    "name": "Adversary Bravo",
    "description": "Adversary Bravo is known to use phishing attacks to deliver remote access malware to the targets.",
    "threat_actor_types": [
        "spy",
        "criminal"
    ]
},
{
    "type": "identity",
    "spec_version": "2.1",
    "id": "identity--1621d4d4-b67d-41e3-9670-f01faf20d111",
    "created": "2015-05-10T16:27:17.760Z",
    "modified": "2015-05-10T16:27:17.760Z",
    "name": "Adversary Bravo",
    "description": "Adversary Bravo is a threat actor that utilizes phishing attacks.",
    "identity_class": "unknown"
},
{
"type": "malware",
"spec_version": "2.1",
"id": "malware--d1c612bc-146f-4b65-b7b0-9a54a14150a4",
"created": "2015-04-23T11:12:34.760Z",
"modified": "2015-04-23T11:12:34.760Z",
"name": "Urnsnif malware",
"malware_types": [
    "remote-access-trojan"
],
"is_family": true
},
{
    "type": "malware",
    "spec_version": "2.1",
    "id": "malware--d1c612bc-146f-4b65-b7b0-9a54a14150a1",
    "created": "2015-04-23T11:12:34.760Z",
    "modified": "2015-04-23T11:12:34.760Z",
    "name": "Valak malware",
    "malware_types": [
        "remote-access-trojan"
    ],
    "is_family": true
},
{
    "type": "attack-pattern",
    "spec_version": "2.1",
    "id": "attack-pattern--8ac90ff3-ecf8-4835-95b8-6aea6a623df5",
    "created": "2015-05-07T14:22:14.760Z",
    "modified": "2015-05-07T14:22:14.760Z",
    "name": "Phishing",
    "description": "Spear phishing used as a means to deliver malware",
    "kill_chain_phases": [
        {
            "kill_chain_name": "mandiant-attack-lifecycle-model",
            "phase_name": "initial-compromise"
        }
    ],
    "external_references": [
        {
            "source_name": "capec",
            "description": "phishing",
            "url": "https://capec.mitre.org/data/definitions/98.html",
            "external_id": "CAPEC-98"
        }
    ]
},
{
    "type": "relationship",
    "spec_version": "2.1",
    "id": "relationship--d44019b6-b8f7-4cb3-837e-7fd3c5724b87",
    "created": "2020-02-29T18:18:08.661Z",
    "modified": "2020-02-29T18:18:08.661Z",
    "relationship_type": "uses",
    "source_ref": "threat-actor--9a8a0d25-7636-429b-a99e-b2a73cd0f11f",
    "target_ref": "malware--d1c612bc-146f-4b65-b7b0-9a54a14150a4"
},
{
    "type": "relationship",
    "spec_version": "2.1",
    "id": "relationship--d44019b6-b8f7-4cb3-837e-7fd3c5724b87",
    "created": "2020-02-29T18:18:08.661Z",
    "modified": "2020-02-29T18:18:08.661Z",
    "relationship_type": "uses",
    "source_ref": "threat-actor--9a8a0d25-7636-429b-a99e-b2a73cd0f11f",
    "target_ref": "malware--d1c612bc-146f-4b65-b7b0-9a54a14150a1"
},
{
    "type": "relationship",
    "spec_version": "2.1",
    "id": "relationship--3cd2d6f9-0ded-486b-8dca-606283a8997f",
    "created": "2020-02-29T18:18:08.661Z",
    "modified": "2020-02-29T18:18:08.661Z",
    "relationship_type": "uses",
    "source_ref": "threat-actor--9a8a0d25-7636-429b-a99e-b2a73cd0f11f",
    "target_ref": "attack-pattern--8ac90ff3-ecf8-4835-95b8-6aea6a623df5"
},
{
    "type": "relationship",
    "spec_version": "2.1",
    "id": "relationship--56e5f1c8-08f3-4e24-9e8e-f87d844672ec",
    "created": "2020-02-29T18:18:08.661Z",
    "modified": "2020-02-29T18:18:08.661Z",
    "relationship_type": "attributed-to",
    "source_ref": "threat-actor--9a8a0d25-7636-429b-a99e-b2a73cd0f11f",
    "target_ref": "identity--1621d4d4-b67d-41e3-9670-f01faf20d111"
}
]
```

We don't know exactly who is the threat actor but we start to build a profile.
The malware we discovered is a good example of **evidence type 3**.

## Step 6

We know want to try to identify who is the attacker based on the techniques used. We isolated the TTP of this specific attack.

An example of some of them is below:

```
...
{
    "created_by_ref": "identity--c78cb6e5-0c4b-4611-8297-d1b8b55e40b5",
    "description": "Adversaries may search local system sources, such as file systems or local databases, to find files of interest and sensitive data prior to Exfiltration.\n\nAdversaries may do this using a [Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059), such as [cmd](https://attack.mitre.org/software/S0106), which has functionality to interact with the file system to gather information. Some adversaries may also use [Automated Collection](https://attack.mitre.org/techniques/T1119) on the local system.\n",
    "external_references": [
        {
            "external_id": "T1005",
            "source_name": "mitre-attack",
            "url": "https://attack.mitre.org/techniques/T1005"
        }
    ],
    "id": "attack-pattern--3c4a2599-71ee-4405-ba1e-0e28414b4bc5",
    "kill_chain_phases": [
        {
            "kill_chain_name": "mitre-attack",
            "phase_name": "collection"
        }
    ],
    "name": "T1005: Data from Local System",
    "object_marking_refs": [
        "marking-definition--fa42a846-8d90-4e51-bc29-71d5b4802168"
    ],
    "type": "attack-pattern",
    "x_mitre_data_sources": [
        "Command: Command Execution",
        "File: File Access"
    ],
    "x_mitre_detection": "Monitor processes and command-line arguments for actions that could be taken to collect files from a system. Remote access tools with built-in features may interact directly with the Windows API to gather data. Data may also be acquired through Windows system management tools such as [Windows Management Instrumentation](https://attack.mitre.org/techniques/T1047) and [PowerShell](https://attack.mitre.org/techniques/T1059/001).",
    "x_mitre_is_subtechnique": false,
    "x_mitre_platforms": [
        "Linux",
        "Windows",
        "macOS"
    ],
    "x_mitre_system_requirements": [
        "Privileges to access certain files and directories"
    ],
    "x_mitre_version": "1.2"
},
{
    "created_by_ref": "identity--c78cb6e5-0c4b-4611-8297-d1b8b55e40b5",
    "description": "Adversaries may maliciously modify components of a victim environment in order to hinder or disable defensive mechanisms. This not only involves impairing preventative defenses, such as firewalls and anti-virus, but also detection capabilities that defenders can use to audit activity and identify malicious behavior. This may also span both native defenses as well as supplemental capabilities installed by users and administrators.\n\nAdversaries could also target event aggregation and analysis mechanisms, or otherwise disrupt these procedures by altering other system components.",
    "external_references": [
        {
            "external_id": "T1562",
            "source_name": "mitre-attack",
            "url": "https://attack.mitre.org/techniques/T1562"
        }
    ],
    "id": "attack-pattern--3d333250-30e4-4a82-9edc-756c68afc529",
    "kill_chain_phases": [
        {
            "kill_chain_name": "lockheed",
            "phase_name": "installation"
        },
        {
            "kill_chain_name": "mitre-attack",
            "phase_name": "defense-evasion"
        }
    ],
    "modified": "2022-07-18T20:10:42.738Z",
    "name": "T1562: Impair Defenses",
    "object_marking_refs": [
        "marking-definition--fa42a846-8d90-4e51-bc29-71d5b4802168"
    ],
    "type": "attack-pattern",
    "x_mitre_detection": "Monitor processes and command-line arguments to see if security tools or logging services are killed or stop running. Monitor Registry edits for modifications to services and startup programs that correspond to security tools.  Lack of log events may be suspicious.\n\nMonitor environment variables and APIs that can be leveraged to disable security measures.",
    "x_mitre_is_subtechnique": false,
    "x_mitre_permissions_required": [
        "Administrator",
        "User"
    ],
    "x_mitre_platforms": [
        "Containers",
        "IaaS",
        "Linux",
        "Office 365",
        "Windows",
        "macOS"
    ],
    "x_mitre_version": "1.1"
},
...
```

I might then tidy up things all nicely with an intrusion-set object, like this

```
        {
            "type": "intrusion-set",
            "spec_version": "2.1",
            "id": "intrusion-set--ed69450a-f067-4b51-9ba2-c4616b9a6713",
            "name": "APT XXX",
            "description": "An actor that targets specifically Office365 via phishing",
            "aliases": [
                "Bran-teaser"
            ],
            "first_seen": "2016-01-08T12:50:40.123Z",
            "goals": [
                "Steal credentials",
                "Steal intellectual property"
            ],
            "resource_level": "government",
            "secondary_motivations": [
                "dominance"
            ]
        },
...
        {
            "type": "relationship",
            "spec_version": "2.1",
            "id": "relationship--554e3341-d7b1-4b3c-a522-28ef52fbb49b",
            "created": "2020-02-29T17:41:44.939Z",
            "modified": "2020-02-29T17:41:44.939Z",
            "relationship_type": "targets",
            "source_ref": "intrusion-set--ed69450a-f067-4b51-9ba2-c4616b9a6713",
            "target_ref": "attack-pattern--3d333250-30e4-4a82-9edc-756c68afc529"
        },
...
```

I am finally determined to publish this polished threat report into a sharing platform... but now how to proceed?

## Final Step Generating the Report

We now want to generate a Report object where we can explain the 4 types of evidences that we used.

_**BRETT PROPOSAL HERE**_





