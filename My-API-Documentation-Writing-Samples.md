Welcome to the api_documentation wiki!
This is the technical writing portfolio of Santosh Kumar

# Sample Stripe API Documentation
## Introduction
## what is Stripe? What is the API all about.
Use this API for .... finance management of online stores...

## How to connect to the Stripe API?
 To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access.

## How to Authenticate to the Stripe API?
Go to Stripe > do the following > obtain the API key. (Write the actual steps)
Stripe API support types of authentication:

- brearer token...
give an example of how it may look like:

-Authorization: Bearer sk_test_51OKGs6SGC12x9cSuNHPvzZTEnmmYQqLOg1VpSPhDhV9GQoRnJ8zBx73MMUA3uWxmzK4HoCSJS87s30CSN622orQl00l1XSlE6m

##Request and Responses of the Stripe API
What are the requests you can use...
What can you expect as a response

## API Functionality
What can one do using the Stripe API?
With the API, you can do the following:
- Check the balance on the credit card
- 

###Balance
You can use the balance request to find out what amount is available on the credit card.

# Method
GET Operation is the possible only for this request.
End-point for this operation: {{baseUrl}}/v1/balance

Response  
Responses will return standard code.

Response Code: 200 OK

Response:
{ "object": "balance", "available": [ { "amount": 0, "currency": "inr", "source_types": { "card": 0 } } ], "livemode": false, "pending": [ { "amount": 0, "currency": "inr", "source_types": { "card": 0 } } ] }


###Parameter:
parameter1 - this is when you should use it; parameter type optional/madatory


