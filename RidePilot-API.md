# RidePilot Booking API (v1)

## 1 General API Notes

### URLs

REST API base URLs are prefixed with /api

The API version will be prefixed the URL /v1/

Thus actual api calls will follow the pattern:  /api/v1/<call>

### Authentication

In order to make trip requests, RidePilot will expect an API token to be passed along with each request. Tokens will be unique to each instance of 1-Click, or whichever app is authorized to make calls against the RidePilot API. (e.g., “X-RIDEPILOT-TOKEN=<A BIG LONG STRING>”)

## 2 API Calls

### 1 Authenticate Customer

Validate a Customer ID against a token. Used to associate a 1-Click Traveler with a RidePilot Customer.

**GET** `authenticate_customer`

**Data**
* `customer_id `[string]
* `customer_token` [string]
* `provider_id` [string]

**Response**
* `error` [string]
