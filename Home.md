# Introduction

Liminal now offers a new integrated address screening API through our security partner Cube3. This feature allows exchanges to automatically screen destination addresses for cyber threats, fraud and compliance risks before processing transactions.

# Request Body Parameters:

screeningFlag: boolean (optional, default: false)

>  When true, all destination addresses will be screened through Cube3's Inspector API.
> When false or omitted, no address screening will be performed.

# Response

* 200 : OK

## Response body

data:
  > screeningResult: string ("passed" when all addresses pass screening),
 >  screeningID: integer (unique identifier for the screening event)

* 400 : Bad Request
## Response body
`{
  "success": false,
  "data": {
    "error": [{
      "value": "",
      "destinationAddress": "string",
      "screeningResult": "blocked",
      "screeningID": integer,
      "riskScore": "string",
      "msg": "string",
      "param": "string",
      "location": "body"
    }]
  }
}`

# Address Screening Behavior:

When screeningFlag is set to true:
1. All destination addresses are screened through Cube3's Inspector API
1. If any address has a combined Risk Score > 80:
* The entire transaction is blocked
* Returns 400 error with details of the first blocked address
1. If all addresses have Risk Score ≤ 80:
* Transaction proceeds normally.
* screeningResult and screeningID are included in the response".

# Example request with screeningFlag:
`{
  "recipients": [...],
  "screeningFlag": true
}`

================================================================================================================
2.Please follow the instructions below to enhance the Solana Staking Guide:

1. Add clear prerequisites section (what users need before starting)

for example: 
* Staking enabled for your organization (contact: sales@lmnl.app)
* Two-factor authentication (2FA) configured
* Make sure that the Liminal Vaults mobile app installed and accessible for signing
* A funded Solana (SOL) wallet in Liminal Vaults.

1. Illustration Enhancements:

* Add annotated screenshots of the Liminal dashboard at each key step.
* Include diagrams of the staking flow.
* Use callout boxes for warnings and important notes.

1. Procedure Improvements:

* improve the procedure little more clear. 
* You can use Simplified Technical English (STE) to understand it better, there are writing rules for it.


for example: 
* Log into the Liminal Vaults web dashboard.
* Go to the Staking section from the left menu.
* Locate SOL in the asset list and click Start Staking.

# User Experience Improvements:

* Include keyboard shortcuts for power users.
* Add links to relevant API documentation for automated staking.
* Include Document steps for mobile vs desktop differences.
=====================================================================================
3.# API Redesign for REST standards:

1. Get Transfers API

Current: GET /gettransfers

RESTful: GET /v1/transfers
# Improvements:

* Use plural nouns for collections.

* Support filtering via query parameters: GET /transfers?walletId=123&status=completed.

* Add pagination: GET /v1/transfers?limit=50&offset=100

* Consistent response structure with HATEOAS links.

# Response body example:
`{
  "data": [
    {
      "id": "trf_001",
      "wallet_id": "abc123",
      "direction": "outbound",
      "asset": "SOL",
      "amount": "50",
      "status": "completed",
      "created_at": "2025-03-21T10:15:30Z"
    },
    ...
  ],
  "pagination": {
    "total": 120,
    "page": 2,
    "limit": 25
  }
}
`

2. Send Many Transaction API

Current: POST /sendmanytransaction
RESTful: POST /v1/wallets/{wallet_id}/transactions​

# Request Body Parameters

Structure the request body to accommodate both single and multiple transactions, ensuring clarity and flexibility.

* Example:
`{
  "transactions": [
    {
      "destination_address": "string",
      "amount": "string",
      "asset": "string",
      "memo": "string" // Optional, applicable for certain chains
    }
    // Additional transactions can be added here
  ]
}
`
# Response :

* Provide a structured response that includes the status and details of each transaction.
* Including transaction_id and status for each transaction aids in tracking and managing transactions post-submission.

* Example:
`{
  "wallet_id": "string",
  "transactions": [
    {
      "transaction_id": "string",
      "status": "string",
      "destination_address": "string",
      "amount": "string",
      "asset": "string",
      "created_at": "string"
    }
    // Additional transaction responses
  ]
}
`
# Error Handling
Implement comprehensive error responses to handle various failure scenarios.

* Example:
`{
  "error": {
    "code": "string",
    "message": "string",
    "details": [
      {
        "field": "string",
        "issue": "string"
      }
      // Additional error details
    ]
  }
}
`
3. Get Wallet Balance API

Current: GET /getwalletbalance
RESTful: GET /v1/wallets/{walletId}/balance

# Response example:

`{
  "wallet_id": "wlt_abc123",
  "balances": [
    {
      "asset": "SOL",
      "available": "120.5",
      "locked": "30.0",
      "total": "150.5"
    },
    {
      "asset": "USDC",
      "available": "950.00",
      "locked": "0",
      "total": "950.00"
    }
  ]
}
`
# Error Example
* 404 : Not found 

Body:

`{
  "error": {
    "code": "WALLET_NOT_FOUND",
    "message": "The requested wallet does not exist."
  }
}
`
=========================================================================
Q4: Writing Samples

Due to NATO confidentiality, I can't share documentation from previous roles. However, these are the types of technical documentation I've created:

* API Documentation
1. Write clear, structured, and accurate descriptions for API endpoints, including:

1. HTTP methods (GET, POST, PUT, DELETE)
1. Request/response schemas
1. Query/path/body parameters
1. Authentication requirements
1. Define standard error responses (4xx, 5xx) with explanations.
1. Work with tools like Swagger, Postman, Markdown, XML editor depends on project requirements.

Apart from that, I have also written and revised the manuals listed below:
* User Guides:
* Operation manual
* Installation Manual



























