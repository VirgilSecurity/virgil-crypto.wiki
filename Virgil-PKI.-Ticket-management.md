 * [POST /objects/user-data](#post-objectsuserdata)
 * [POST /objects/user-data/{user-data-id}/actions/confirm](#post-objectsuser-datauser-data-idactionsconfirm)
 * [POST /objects/user-data/{user-data-id}/actions/resend-confirmation](#post-objectsuser-datauser-data-idactionsresend-confirmation)

Available UserData class/type combinations are:
* user_id 
```json
    "class": "user_id",
    "type": "email",
    "value": "user@virgilsecurity.com"
```
```json
    "class": "user_id",
    "type": "domain",
    "value": "virgilsecurity.com"
```
* user_info
```json
    "class": "user_info",
    "type": "first_name"
    "value": "Bob"
```
```json
    "class": "user_info",
    "type": "last_name"
    "value": "Bobson"
```

##POST /objects/user-data
Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/user-data
Authorization          Needed
```

Request body
```json
{
   "public_key_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a",
   "class": "user_info",
   "type" : "last_name",
   "value": "Maley",
   "guid": "3a768eea-cbda-4926-a82d-831cb89092aa"
}
```
```json
{
   "public_key_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a",
   "class" : "user_id",
   "type" : "email",
   "value" : "daniel.rehl@virgilsecurity.com",
   "guid": "3a768eea-cbda-4926-a82d-831cb89092aa"
}
```

Response body
```json
{
    "id": {
        "account_id": "3a768eea-cbda-4926-a82d-831cb89092aa",
        "public_key_id": "17084b40-08f5-4bcd-a739-c0d08c176bad",
        "user_data_id": "e33898de-6302-4756-8f0c-5f6c5218e02e"
    },
    "class": "user_id",
    "type": "email",
    "value": "daniel.rehl@vitgilsecurity.com"
}

```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/objects/user-data --data '{"public_key_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a", "class": "user_id", "type": "email", "value": "daniel.rehl@virgilsecurity.com", "guid": "a53e98e4-0197-4513-be6d-49836e406aaa"}'
```

##GET /objects/user-data/{user-data-id}
Retrieve the information on **`UserData`**.

Request info
```
HTTP Request method    GET
Request URL            https://pki.virgilsecurity.com/objects/user-data/{user-data-id}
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
        "account_id": "e33898de-6302-4756-8f0c-5f6c5218e02e",
        "public_key_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a",
        "user_data_id": "cd171f7c-560d-4a62-8d65-16b87419a58c"
    },
    "class": "user_id",
    "type": "email",
    "value": "user@virgilsecurity.com"
}
```

Request sample
```
curl -v -X GET https://pki.virgilsecurity.com/objects/user-data/6480ba7a-1b68-141e-b547-ef8d9adc3145
```

##POST /objects/user-data/{user-data-id}/actions/confirm
Confirm **`UserData`** ownership by specifying the code received on registration

Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/user-data/{user-data-id}/actions/confirm
Authorization          Needed
```

Request body
```json
{
    "code": "F9U0W9",
    "guid": "a53e98e4-0197-4513-be6d-49836e406aaa"
}
```

Response body
```
-
```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/objects/user-data/6480ba7a-1b68-141e-b547-ef8d9adc3145/actions/confirm --data '{"guid": "a53e98e4-0197-4513-be6d-49836e406aaa", "code":"F9U0W9"}'
```

##POST /objects/user-data/{user-data-id}/actions/resend-confirmation
Resend the **`UserData`**'s confirmation code

Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/user-data/{user-data-id}/actions/resend-confirmation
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
curl -v -X POST https://pki.virgilsecurity.com/objects/user-data/6480ba7a-1b68-141e-b547-ef8d9adc3145/actions/resend-confirmation --data '{"guid": "a53e98e4-0197-4513-be6d-49836e406aaa"}'
```