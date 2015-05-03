 * [GET /objects/account/{account-id}](#get-objectsaccountaccount-id)

##GET /objects/account/{account-id}
Retrieve **`Account`** entity including all nested **`Certificates`** by **account-id** specified.

Request info
```
HTTP Request method    GET
Request URL            https://pki.virgilsecurity.com/objects/account/{account-id}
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
        "account_id": "e33898de-6302-4756-8f0c-5f6c5218e02e"
    },
    "certificates": [
        {
            "id": {
                "account_id": "e33898de-6302-4756-8f0c-5f6c5218e02e",
                "certificate_id": "3a768eea-cbda-4926-a82d-831cb89092aa"
            },
            "public_key": "BASE64-ENCODED-STRING"
        },
        {
            "id": {
                "account_id": "e33898de-6302-4756-8f0c-5f6c5218e02e",
                "certificate_id": "deb17e15-d47c-449f-b1b0-4d55247d153f"
            },
            "public_key": "BASE64-ENCODED-STRING"
        }
    ]
}
```

Request sample
```
curl -v -X GET https://pki.virgilsecurity.com/objects/account/6480ba7a-1b68-141e-b547-ef8d9adc3145
```