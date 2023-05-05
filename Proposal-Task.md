# Task data model

We propose a tree data structure for the [task](https://github.com/dod-cyber-crime-center/cti-stix-common-objects/tree/incident_rework/extension-definition-specifications/task) that allows:
* infinite levels
* navigation bottom up
* navigation within siblings

A root task:

```
{
    "type": "task",
    "id": "task--fd4d3e71-c3e9-4a87-bbab-401a956fd877",
    "created": "2023-04-07T20:00:00.0002Z",
    "modified": "2023-04-07T20:00:00.0002Z",
    "outcome": "pending",
    "name": "Begin investigation",
    "description": "Start collecting evidence",
    "task_type": "routine-updates",
    "priority": 30,
    "spec_version": "2.1",
    "parent_ref": "",
    "sibling_prev":"",
    "sibling_next" :"",
    "extensions": {
        "extension-definition--2074a052-8be4-4932-849e-f5e7798e0030": {
            "extension_type": "new-sdo"
        }
    }
}
```

We omit now the fields that are not of direct interest.
Now I add a child task
```
{
    "id": "task--fd4d3e71-c3e9-4a87-bbab-401a956fd878",
    "name": "Task Level 2",
    "description": "Start collecting evidence",
    "parent_ref": "task--fd4d3e71-c3e9-4a87-bbab-401a956fd877",
    "sibling_prev":"",
    "sibling_next" :"",

},
```
And now on the same level a subsequent task
```
{
    "name": "Task Level 2 - A",
    "description": "Start collecting evidence",
    "parent_ref": "task--fd4d3e71-c3e9-4a87-bbab-401a956fd877",
    "sibling_prev":"task--fd4d3e71-c3e9-4a87-bbab-401a956fd878",
    "sibling_next" :"",

}

```

And now I add another in the same level

```
{
    "id": "task--fd4d3e71-c3e9-4a87-bbab-401a956fd879",
    "name": "Task Level 2 - A",
    "description": "Start collecting evidence",
    "parent_ref": "task--fd4d3e71-c3e9-4a87-bbab-401a956fd877",
    "sibling_prev":"task--fd4d3e71-c3e9-4a87-bbab-401a956fd878",
    "sibling_next" :"task--fd4d3e71-c3e9-4a87-bbab-401a956fd880",

},
{
    "id": "task--fd4d3e71-c3e9-4a87-bbab-401a956fd880",
    "name": "Task Level 2 - B",
    "description": "Start collecting evidence",
    "parent_ref": "task--fd4d3e71-c3e9-4a87-bbab-401a956fd877",
    "sibling_prev":"task--fd4d3e71-c3e9-4a87-bbab-401a956fd879",
    "sibling_next" :"",

}
```

This can go for ever.

## Visiting the tasks
The visiting approach is bottom-up: start with the leaf and go up until the root.
Visiting siblings is iterating left-right until the first or last tasks are reached.

## Adding task
Inserting the head, the tail or in between....
Adding a leaf or a root.
## Removing task
Removing the head,tail or between.
Removing a leaf or a root.

