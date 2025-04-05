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
  > screeningResult: string ("passed" when all addresses pass screening)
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

