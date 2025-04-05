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

==================================================
2.


