This is the technical writing portfolio of Barb Stork. 

# Sample Strip API Documentation
## Introduction
  -> What is Stripe? What is this API all about? What can you use this API for? -- finance management of online stores. 
## How to Connect to the Stripe API
... To connect to the Stripe API, you need to use the https://api.stripe.com base URL. 
You also need to register for an account on stripe.com to be able to get full access. 
etc. 

## How to Authenticate to the Strip API
go there...do that.. obtain the API Key. 
the Stripe API supports the following types of authentication: bearer token.  
- Give an example

## Requests and Responses of the Strip API
What are the requests you can use
What can you expect as a response

## Functionality
Explain what you can do with the Stripe API

As a developer using the Stripe API, you can do the following: 
 - Check the balance on a credit card
 - Perform refunds
 - <add more>

### Balance
You can use the balance request to find out the amount available on a credit card. 

`GET` operation is possible for this request.
 
End-point for this operation: 

`{{baseUrl}}/v1/balance`

RESPONSE: 
Responses will return standard codes. 

Response Code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}`
