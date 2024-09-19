# Overview
This section describes the process a developer follows to authenticate, initiate an airtime recharge request, and receive a notification (IPN) on the provided callback URL. The sequence of events ensures a seamless interaction between the developer and the service, handling both success and failure outcomes.

# Steps
## Developer Authentication:
The developer first authenticates using the /authenticate/login endpoint. Successful authentication grants them access to further actions.

## Airtime Recharge Request:
Once authenticated, the developer sends an airtime recharge request to the /airtime/recharge endpoint. This request contains necessary parameters such as the amount and recipient information.

## Response and IPN Notification:
Upon processing the request, the system either successfully processes the recharge or fails. In both cases, the developer receives a callback to the IPN (Instant Payment Notification) URL provided during the request. This notification contains details about the transaction status (success or failure).

```mermaid
sequenceDiagram
    participant Developer
    participant API
    participant IPN_Endpoint as Developer's IPN Endpoint

    Developer->>API: POST /authenticate/login
    API-->>Developer: Authentication Success

    Developer->>API: POST /airtime/recharge
    API-->>Developer: Airtime Recharge Request Received

    API-->>IPN_Endpoint: Send IPN (Success/Failure)
    IPN_Endpoint-->>API: IPN Acknowledgment
```

## Step 1: Authentication

The developer first authenticates using the `/auth/login` endpoint. A successful login returns an access token, which is then used for subsequent API requests.

### cURL Request

```bash
curl -X 'POST' \
  'http://localhost:8080/api/auth/login' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "username": "string",
  "password": "string"
}'
```
### Response
```json
{
  "code": 0,
  "message": "string",
  "accessToken": "string",
  "expiresIn": 0,
  "refreshExpiresIn": 0,
  "refreshToken": "string",
  "tokenType": "string",
  "notBeforePolicy": 0,
  "sessionState": "string",
  "scope": "string"
}
```
The developer will use the accessToken received in the response to authenticate future requests.

## Step 2: Airtime Recharge Request
After successful authentication, the developer sends an airtime recharge request to the /airtime/recharge endpoint, passing the required parameters such as the telco, externalTransactionId, senderMSIDN, and airtime to recharge.

```bash 
curl -X 'POST' \
  'http://localhost:8080/api/airtime/recharge' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "telco": "SAFARICOM",
  "externalTransactionId": "string",
  "senderMSIDN": "string",
  "amount": "string"
}
```

### Response

```json
{
  "code": 0,
  "message": "string",
  "transactionId": "string",
  "externalTransactionId": "string"
}

```