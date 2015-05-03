 * [POST /search/account](#post-searchaccount)
 * [POST /search/ticket](#post-searchticket)

##POST /search/account
Request info
```
HTTP Request method    POST
Request URL            https://pki.virgilsecurity.com/search/account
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
        "certificates":[
            {
                "id":{
                    "account_id": "dfb37d22-5995-bf14-46d8-0202a20f32de",
                    "certificate_id": "75a152b8-022d-6137-3f1a-dc0353639fe8"
                },
                "public_key":"tkjvnerovgboiej9u5gj4b0best"
            }
        ]
    }
]
```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/search/account --data '{"email": "test@test.com"}'
```

##POST /search/ticket
Request info
```
HTTP Request method           POST
Request URL                   https://pki.virgilsecurity.com/search/ticket
Authorization                 Not Needed
Optional GET paramenters      ?expand=certificate
```

Request body
```json
{
    "email": "test@test.com"
}
```

Response body without ?expand=certificate
```json
[
    {
        "id":{
            "account_id":"dfb37d22-5995-bf14-46d8-0202a20f32de",
            "certificate_id":"75a152b8-022d-6137-3f1a-dc0353639fe8",
            "ticket_id":"a4fc6c26-42fd-97bf-a054-0bc3341100c3"
        },
        "class":"user_id",
        "type":"email",
        "value":"sanram@ya.ru",
        "signs":[]
    }
]
```

Response body with ?expand=certificate
```json
[
    {
        "id":{
            "account_id":"dfb37d22-5995-bf14-46d8-0202a20f32de",
            "certificate_id":"75a152b8-022d-6137-3f1a-dc0353639fe8",
            "ticket_id":"a4fc6c26-42fd-97bf-a054-0bc3341100c3"
        },
        "class":"user_id",
        "type":"email",
        "value":"sanram@ya.ru",
        "signs":[],
        "expanded": {
            "certificate":{
                "id":{
                    "account_id":"dfb37d22-5995-bf14-46d8-0202a20f32de",
                    "certificate_id":"75a152b8-022d-6137-3f1a-dc0353639fe8"
                },
                "public_key":"tkjvnerovgboiej9u5gj4b0best"
            }
        }
    }
]
```

Request sample
```
curl -v -X POST https://pki.virgilsecurity.com/search/ticket\?expand\=certificate --data '{"email": "test@test.com"}'
```