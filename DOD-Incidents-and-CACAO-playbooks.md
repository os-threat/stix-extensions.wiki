We are referring to the current proposal from the DOD schema [here](https://github.com/dod-cyber-crime-center/cti-stix-common-objects/tree/incident_rework/extension-definition-specifications/incident-core).
An incident sample activity [here](https://github.com/dod-cyber-crime-center/cti-stix-common-objects/blob/incident_rework/extension-definition-specifications/incident-core/examples/incident_sample_activity.json).


# Triggering a CACAO playbook

This is an example of a task triggering a CACAO playbook.
A few comments:
* this is the playbook ID: playbook--a361b0e4-d81b-43f7-ba45-a131aa3b8080 which is stored in our data model, this makes sense
* this playbook step is confusing: action--e984e66e-e92b-4ba1-b7a7-a319aa5c58cd, it should be pointing to a start step like so:  "start--fa16a4e9-e6b9-4658-b464-ca1632ff57f4"
* changed object: this is very fuzzy how can the playbook affect the state of the grouping object in this case a user account? Depending on the playbook type there may be many ways the playbook interact with an SDO. I am not sure we want to go to this level of granularity right in this version. I suggest we remove this feature for now. 

```
        {
            "type": "task",
            "id": "task--9ceb67a5-5c5e-4d2c-8fa1-044c91445e49",
            "created": "2020-10-19T01:01:01.000Z",
            "modified":"2020-10-19T01:01:01.000Z",
            "spec_version": "2.1",
            "task_type": "playbook-step-execution",
            "name": "get new accounts",
            "outcome": "successful",
            "external_references": [
                {
                    "source_name": "internal-playbooks",
                    "external_id": "playbook--a361b0e4-d81b-43f7-ba45-a131aa3b8080"
                },
                {
                    "source_name": "playbook-step",
                    "external_id": "action--e984e66e-e92b-4ba1-b7a7-a319aa5c58cd"
                }
            ],
            "changed_objects": [
                {
                    "state_change_type": "output",
                    "result_ref": "grouping--5ae578cf-5884-45f4-a1bf-1998af828ccc"
                }
            ],
            "extensions": {
                "extension-definition--2074a052-8be4-4932-849e-f5e7798e0030": {
                    "extension_type": "new-sdo"
                }
            }
        },

        {
            "type": "grouping",
            "spec_version": "2.1",
            "id": "grouping--5ae578cf-5884-45f4-a1bf-1998af828ccc",
            "created": "2023-04-28T23:35:32.099185Z",
            "modified": "2023-04-28T23:35:32.099185Z",
            "context": "suspicious-activity",
            "object_refs": [
                "user-account--a5549db1-1a61-5905-ad16-3cc14b35cd22"
            ]
        },

```


