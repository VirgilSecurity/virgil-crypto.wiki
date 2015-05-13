 * [POST /objects/public-key (ADD use-case)](#post-objectspublic-key-add-use-case)
 * [POST /objects/public-key (CREATE use-case)](#post-objectspublic-key-create-use-case)
 * [GET /objects/public-key/{public-key-id}](#get-objectspublic-key-public-key-id)

Create **`Public Key`** endpoint has two different use-cases:
* **`ADD`**. Creates **`Public Key`** for **`Account`** specified by **account_id** parameter. The authorization is **NEEDED** and **account_id** parameter required.
* **`CREATE`**. Creates new **`Public key`**. The authorization is **NOT NEEDED** and **account_id** parameter is omitted.

**identities** parameter is optional when **`Public Key`** get created.

##POST /objects/public-key (ADD use-case)
Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/public-key
Authorization          Needed
Parameters             public_key - base64 encoded public key string
```

Request body
```json
{
    "account_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a",
    "public_key": "BASE64-ENCODED-STRING",
    "identities": [                                             
        {
            "class": "user_id",
            "type": "email",
            "value": "user@virgilsecurity.com"
        },
        {
            "class": "user_id",
            "type" : "domain",
            "value": "helpdsk.virgilsecurity.com"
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
        "public_key_id": "17084b40-08f5-4bcd-a739-c0d08c176bad"
    },
    "public_key": "BASE64-ENCODED-STRING",
    "identities": [...]
}
```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/objects/identity --data '{"account_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a", "public_key" : "BASE64-ENCODED-STRING", "guid": "a53e98e4-0197-4513-be6d-49836e406aaa"}'
```

##POST /objects/public-key (CREATE use-case)
Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/public-key
Authorization          Not Needed
```

Request body
```json
{
    "public_key": "BASE64-ENCODED-STRING",
    "identities": [                                              
        {
            "class": "user_id",
            "type": "email",
            "value": "user@virgilsecurity.com"
        },
        {
            "class": "user_id",
            "type": "application",
            "value": "helpdesk.virgilsecurity.com"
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
        "public_key_id": "17084b40-08f5-4bcd-a739-c0d08c176bad"
    },
    "public_key": "BASE64-ENCODED-STRING",
    "identities": [...]
}
```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/objects/public-key --data '{"public_key" : "BASE64-ENCODED-STRING", "guid": "a53e98e4-0197-4513-be6d-49836e406aaa"}'
```

##GET /objects/public-key/{public-key-id}
Retrieve the information on **`Public Key`** including all nested **`Identities`**.

Request info
```
HTTP Request method    GET
Request URL            https://pki.virgilsecurity.com/objects/public-key/{public-key-id}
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
        "public-key_id": "deb17e15-d47c-449f-b1b0-4d55247d153f"
    },
    "public_key": "BASE64-ENCODED-STRING",
    "identities": [
        {
            "class": "user_id",
            "type": "phone",
            "value": "+1 123 777 7777",
            "is_confirmed": false
        },
        {
            "class": "user_id",
            "type": "email",
            "value": "domenik.reve@virgilsecurity.com",
            "is_confirmed": true
        }
    ]
}
```

Request sample
```
curl -v -X GET https://pki.virgilsecurity.com/objects/public-key/6480ba7a-1b68-141e-b547-ef8d9adc3145
```