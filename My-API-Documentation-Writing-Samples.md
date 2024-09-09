This is the technical writing portfolio of Veena Acharya.

# Sample Stripe API Documentation

## Introduction
The Stripe API is organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). The API has predictable resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes, authentication, and verbs.

## Sample Audience
This API can be used for the finance management of online stores.

## How to Connect to the Stripe API
To connect to the Stripe API, you need to use the https://api.stripe.com base URL. You also need to register for an account on stripe.com, to be able to get full access.

## How to Authenticate the Stripe API
Stripe API follows different kinds of authentication
Example -
"Authorization: Bearer sk_test_51PvmmO007Plh7D5eFODgzGeTxhOorNUybAip3wuivpq7LZEBxiSiZJym53HrLNl2KMSU04eIsEbX2583KUhjDPMp00y8wzEYI6"

## Requests and Responses for the Stripe API
The requests you can use
The responses that are expected

## Functionality
What can one do using the Stripe API

As a developer, using the Stripe API you can -
Check balance on the credit card

## Balance
You can use the balance request to find out what is the amount available on a credit card.

`GET`operation is possible for this request.
Endpoint for this operation is -
`{{baseUrl}}/v1/balance`

#### Responses:
This request returns a response code of 200 OK 

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

#### Parameters:
`parameter 1` - name, type, mandatory/optional;