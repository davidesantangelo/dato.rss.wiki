dato.rss API uses OAuth 2.0 token for user authorization and API authentication. Applications must be authorized and authenticated before they can fetch data.

#### GET TOKEN ( expires in 2 hours )

    # POST /tokens
    
``` ruby
RestClient.post "https://api.datorss.com/tokens", {}
```

#### REFRESH TOKEN
    
    # POST /tokens/refresh
    
``` ruby
RestClient.post "https://api.datorss.com/tokens/refresh", {}, { Authorization: "Token #{TOKEN}" }
```

#### CURRENT TOKEN
    
    # GET /tokens/current
    
``` ruby
RestClient.get "https://api.datorss.com/tokens/current", { Authorization: "Token #{TOKEN}" }
```

#### RESPONSE ( get, refresh and current )
``` json
{
  "data": {
    "id": "f1af9186-36a7-4320-b533-570d8944b2dd",
    "type": "token",
    "attributes": {
      "key": "UQ4sLxr1tXBX4c2e3GiG6Q2LzG7yMRuhi-LGDJqB0kJjXVtYKVyrTMyP2HtTyZpEuD71rvJy9Tn4SmHBtiimHg",
      "expires_at": 1554804514,
      "active": true
    }
  }
}
```