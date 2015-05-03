 * [POST /objects/certificate (ATTACH use-case)](#post-objectscertificate-attach-use-case)
 * [POST /objects/certificate (CREATE use-case)](#post-objectscertificate-create-use-case)
 * [GET /objects/certificate/{certificate-id}](#get-objectscertificatecertificate-id)
 * [REMOVE /objects/certificate/{certificate-id}](#remove-objectscertificatecertificate-id)

Create **`Certificate`** endpoint has two different use-cases:
* **`ATTACH`**. Creates **`Certificate`** for **`Account`** specified by **account_id** parameter. The authorization is **NEEDED** and **account_id** parameter required.
* **`CREATE`**. Creates new **`Account`** / **`Certificate`** pair. The authorization is **NOT NEEDED** and **account_id** parameter is omitted.

**tickets** parameter is optional when **`Certificate`** get created.

##POST /objects/certificate (ATTACH use-case)
Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/certificate
Authorization          Needed
Parameters             public_key - base64 encoded public key string
```

Request body
```json
{
    "account_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a",
    "public_key": "BASE64-ENCODED-STRING",
    "tickets": [                                             
        {
            "class": "user_id",
            "type": "email",
            "value": "user@domain.com"
        },
        {
            "class": "user_id",
            "type" : "application",
            "value": "warcraft.blizzard.com"
        },
    ],
    "guid": "a53e98e4-0197-4513-be6d-49836e406aaa"
}
```

Response body
```json
{
    "id" : {
        "account_id": "3a768eea-cbda-4926-a82d-831cb89092aa",
        "certificate_id": "17084b40-08f5-4bcd-a739-c0d08c176bad"
    },
    "public_key": "BASE64-ENCODED-STRING",
    "tickets": []
}
```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/objects/certificate --data '{"account_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a", "public_key" : "BASE64-ENCODED-STRING", "guid": "a53e98e4-0197-4513-be6d-49836e406aaa"}'
```

##POST /objects/certificate (CREATE use-case)
Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/certificate
Authorization          Not Needed
```

Request body
```json
{
    "public_key": "BASE64-ENCODED-STRING",
    "tickets": [                                              
        {
            "class": "user_id",
            "type": "email",
            "value": "user@domain.com"
        },
        {
            "class": "user_id",
            "type": "application",
            "value": "warcraft.blizzard.com"
        },
    ],
    "guid": "a53e98e4-0197-4513-be6d-49836e406aaa"
}
```

Response body
```json
{
    "id": {
        "account_id": "3a768eea-cbda-4926-a82d-831cb89092aa",
        "certificate_id": "17084b40-08f5-4bcd-a739-c0d08c176bad"
    },
    "public_key": "BASE64-ENCODED-STRING",
    "tickets": []
}
```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/objects/certificate --data '{"public_key" : "BASE64-ENCODED-STRING", "guid": "a53e98e4-0197-4513-be6d-49836e406aaa"}'
```

##GET /objects/certificate/{certificate-id}
Retrieve the information on **`Certificate`** including all nested **`Tickets`**.

Request info
```
HTTP Request method    GET
Request URL            https://pki.virgilsecurity.com/objects/certificate/{certificate-id}
Authorization          Not needed
```

Request body
```
-
```

Response body
```json
{
    "id": {
        "account_id": "d63a8ffd-bdac-498c-b861-a53e11989cef",
        "certificate_id": "deb17e15-d47c-449f-b1b0-4d55247d153f"
    },
    "public_key": "BASE64-ENCODED-STRING",
    "tickets": [
        {
            "class": "user_id",
            "type": "phone",
            "value": "+1 123 777 7777",
            "is_confirmed": false
        },
        {
            "class": "user_id",
            "type": "email",
            "value": "domenik.reve@gmail.com",
            "is_confirmed": true
        }
    ]
}
```

Request sample
```
curl -v -X GET https://pki.virgilsecurity.com/objects/certificate/6480ba7a-1b68-141e-b547-ef8d9adc3145
```

##REMOVE /objects/certificate/{certificate-id}
Remove the **`Certificate`** by it's id.

Request info
```
HTTP Request method    DELETE
Request URL            https://pki.virgilsecurity.com/objects/certificate/{certificate-id}
Authorization          Needed
```

Request body
```json
{
    "guid": "a53e98e4-0197-4513-be6d-49836e406aaa"
}
```

Response body
```
-
```

Request sample
```
curl -v -X DELETE https://pki.virgilsecurity.com/objects/certificate/6480ba7a-1b68-141e-b547-ef8d9adc3145 --data '{"guid": "a53e98e4-0197-4513-be6d-49836e406aaa"}'
```