* [POST /objects/account/actions/search ](#post-objectsaccountactionssearch)
* [POST /objects/user-data/actions/search ](#post-objectsuser-dataactionssearch)

##POST /objects/account/actions/search
Retrieve **`Account`** entity by user data specified

Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/objects/account/actions/search
Authorization          Not Needed
```

Request body
```json
{
    "email": "test@test.com"
}
```

Response body
```json
[
    {
        "id": {
            "account_id": "981d9537-3cc1-1236-6d63-8a7a608f572f",
        },
        "public_keys":[
            {
                "id":{
                    "account_id": "dfb37d22-5995-bf14-46d8-0202a20f32de",
                    "public_key_id": "75a152b8-022d-6137-3f1a-dc0353639fe8"
                },
                "public_key":"tkjvnerovgboiej9u5gj4b0best"
            }
        ]
    }
]
```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/objects/account/actions/search --data '{"email": "test@test.com"}'
```

##POST /objects/user-data/actions/search
Retrieve **`UserData`** entity by value specified

Request info
```
HTTP Request method           POST
Request URL                   https://pki.virgilsecurity.com/objects/user-data/actions/search
Authorization                 Not Needed
Optional GET paramenters      ?expand=public_key
```

Request body
```json
{
    "email": "user@virgilsecurity.com"
}
```

Response body without ?expand=public_key
```json
[
    {
        "id":{
            "account_id":"dfb37d22-5995-bf14-46d8-0202a20f32de",
            "public_key_id":"75a152b8-022d-6137-3f1a-dc0353639fe8",
            "user_data_id":"a4fc6c26-42fd-97bf-a054-0bc3341100c3"
        },
        "class":"user_id",
        "type":"email",
        "value":"user@virgilsecurity.com"
    }
]
```

Response body with ?expand=public_key
```json
[
    {
        "id":{
            "account_id":"dfb37d22-5995-bf14-46d8-0202a20f32de",
            "public_key_id":"75a152b8-022d-6137-3f1a-dc0353639fe8",
            "user_data_id":"a4fc6c26-42fd-97bf-a054-0bc3341100c3"
        },
        "class":"user_id",
        "type":"email",
        "value":"user@virgilsecurity.com",
        "expanded": {
            "public_key":{
                "id":{
                    "account_id":"dfb37d22-5995-bf14-46d8-0202a20f32de",
                    "public_key_id":"75a152b8-022d-6137-3f1a-dc0353639fe8"
                },
                "public_key":"tkjvnerovgboiej9u5gj4b0best"
            }
        }
    }
]
```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/objects/user-data/actions/search\?expand\=public_key --data '{"email": "user@virgilsecurity.com"}'
```