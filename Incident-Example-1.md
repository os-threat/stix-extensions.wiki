# Start of the incident

A user reports a suspicious email that he has received to his SOC team.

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
            "name": "Malicious site hosting downloader",
            "description": "This organized threat actor group operates to create profit from all types of crime.",
            "indicator_types": [
                "malicious-activity"
            ],
            "pattern": "[url:value = 'http://officez365.microsoftz.com/login?user=paolo&tkn=1234&z=aaaaaaa']",
            "pattern_type": "stix",
            "valid_from": "2014-06-29T13:49:37.079Z"
        }
}
```

The analyst doesn't have time so he just wants to block the url for all the users, it triggers an OpenC2 to block it via their firewall.