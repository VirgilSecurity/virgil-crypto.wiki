 * [POST /objects/ticket](#post-objectsticket)
 * [GET /objects/ticket/{ticket-id}](#get-objectsticketticket-id)
 * [REMOVE /objects/ticket/{ticket-id}](#remove-objectsticketticket-id)
 * [POST /objects/ticket/{ticket-id}/actions/confirm](#post-objectsticketticket-idactionsconfirm)
 * [POST /objects/ticket/{ticket-id}/actions/resend-confirmation](#post-objectsticketticket-idactionsresend-confirmation)

Available ticket class/type combinations are:
* user_id 
```json
    "class": "user_id",
    "type": "phone",
    "value": "+1 123 777 7777"
```
```json
    "class": "user_id",
    "type": "email",
    "value": "super.trouper@gmail.com"
```
```json
    "class": "user_id",
    "type": "fax",
    "value": "+1 123 777 7777"
```
```json
    "class": "user_id",
    "type": "domain",
    "value": "example.com"
```
```json
    "class": "user_id",
    "type": "mac_address",
    "value": "e6:89:35:df:f4:ed"
```
```json
    "class": "user_id",
    "type": "application",
    "value": "com.example.application.name" 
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

##POST /objects/ticket
Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/ticket
Authorization          Needed
```

Request body
```json
{
    "certificate_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a",
    "class" : "user_id",
    "type" : "phone",
    "value" : "+1 123 777 7777",
    "guid": "3a768eea-cbda-4926-a82d-831cb89092aa"
}
```
```json
{
   "certificate_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a",
   "class": "user_info",
   "type" : "last_name",
   "value": "Maley",
   "guid": "3a768eea-cbda-4926-a82d-831cb89092aa"
}
```
```json
{
   "certificate_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a",
   "class" : "user_id",
   "type" : "email",
   "value" : "daniel.rehl@yahoo.com",
   "guid": "3a768eea-cbda-4926-a82d-831cb89092aa"
}
```

Response body
```json
{
    "id": {
        "account_id": "3a768eea-cbda-4926-a82d-831cb89092aa",
        "certificate_id": "17084b40-08f5-4bcd-a739-c0d08c176bad",
        "ticket_id": "e33898de-6302-4756-8f0c-5f6c5218e02e"
    },
    "class": "user_id",
    "type": "email",
    "value": "daniel.rehl@yahoo.com"
}

```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/objects/ticket --data '{"certificate_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a", "class": "user_id", "type": "email", "value": "daniel.rehl@yahoo.com", "guid": "a53e98e4-0197-4513-be6d-49836e406aaa"}'
```

##GET /objects/ticket/{ticket-id}
Retrieve the information on **`Ticket`** including all nested **`Signs`**.

Request info
```
HTTP Request method    GET
Request URL            https://pki.virgilsecurity.com/objects/ticket/{ticket-id}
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
        "certificate_id": "30a7e1b3-e763-4789-a54d-fcc53dcf973a",
        "ticket_id": "cd171f7c-560d-4a62-8d65-16b87419a58c"
    },
    "class": "user_id",
    "type": "email",
    "value": "user@domain.com"
}
```

Request sample
```
curl -v -X GET https://pki.virgilsecurity.com/objects/ticket/6480ba7a-1b68-141e-b547-ef8d9adc3145
```

##REMOVE /objects/ticket/{ticket-id}
Remove the **`Ticket`** by it's id.

Request info
```
HTTP Request method    DELETE
Request URL            https://pki.virgilsecurity.com/objects/ticket/{ticket-id}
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
curl -v -X DELETE https://pki.virgilsecurity.com/objects/ticket/6480ba7a-1b68-141e-b547-ef8d9adc3145 --data '{"guid": "a53e98e4-0197-4513-be6d-49836e406aaa"}'
```

##POST /objects/ticket/{ticket-id}/actions/confirm
Confirm **`Ticket`** indentity ownership by specifying the code received on registration

Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/ticket/{ticket-id}/actions/confirm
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
curl -v -X POST https://pki.virgilsecurity.com/objects/ticket/6480ba7a-1b68-141e-b547-ef8d9adc3145/actions/confirm --data '{"guid": "a53e98e4-0197-4513-be6d-49836e406aaa", "code":"F9U0W9"}'
```

##POST /objects/ticket/{ticket-id}/actions/resend-confirmation
Resend the **`Ticket`**'s confirmation code

Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/ticket/{ticket-id}/actions/resend-confirmation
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
curl -v -X POST https://pki.virgilsecurity.com/objects/ticket/6480ba7a-1b68-141e-b547-ef8d9adc3145/actions/resend-confirmation --data '{"guid": "a53e98e4-0197-4513-be6d-49836e406aaa"}'
```