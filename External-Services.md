## BC Geocoder
### Why
BC Geocoder provides address and location data on properties in BC. By supplying a portion of an address, the geocoder will offer ranked, matching address information. In PIMS, this is used to help users find correct addresses for their properties and centre the location of those properties in the correct location.

### How
GET requests must be sent to the geocoder service at `https://geocoder.api.gov.bc.ca`.

For addresses, add `/addresses.json`, and include the required query parameters. 

This service requires an API key that can be obtained directly from them. Include it in the header under `apiKey`.

See their [Developer Guide](https://github.com/bcgov/ols-geocoder/blob/gh-pages/geocoder-developer-guide.md) for more information.

Here is an example response:
```json
{
    "siteId": "c4aed806-f5a4-4ce4-bf67-c55776958f90",
    "fullAddress": "4000 Seymour Pl, Saanich, BC",
    "address1": "4000 Seymour Pl",
    "administrativeArea": "Saanich",
    "provinceCode": "BC",
    "longitude": -123.3696898,
    "latitude": 48.4531151,
    "score": 83
}
```

## BC Assessment

## Common Hosted Email Service (CHES)


## Land Title and Survey Authority (LTSA)

### Why
By supplying the LTSA API with a PID, we can receive detailed information about selected parcels, such as ownership, sale price, and historical charges on the land.

### How
LTSA uses an OAuth2 authentication system, with different server for Test and Production. 

### 1) [Authorization](https://app.swaggerhub.com/apis/LandSure/Integrator_Authentication/2.2.0#/Authorization/post_login_integrator)

First we must authenticate ourselves with LTSA by making a `POST` request to `/login/integrator`

```
Test Server: https://appsuat.ltsa.ca/iam/api/auth
Production Server: https://apps.ltsa.ca/iam/api/auth
```

**Body:**
``` JSON
{
  "integratorUsername": " ",
  "integratorPassword": "*****",
  "myLtsaUserName": " ",
  "myLtsaUserPassword": "*****"
} 
```

<br />

### 2) [Title Summaries](https://app.swaggerhub.com/apis/LandSure/Title_Direct_Search/4.0.1#/titles/getTitleSummaries)

Second we must make a `GET` request to `/titleSummaries`

```
Test Server: https://tduat-x42b.ltsa.ca/titledirect/search/api
Production Server: https://td-x42b.ltsa.ca/titledirect/search/api
```

**Headers:**
```
Accept=application/vnd.ltsa.astra.titleSummaries+json
X-Authorization=Bearer ${access_token} 
```

**Query Parameters:**  
```
filter=parcelIdentifier:${pid}
```

<br />

### 3) [Order](https://app.swaggerhub.com/apis/LandSure/Title_Direct_Search/4.0.1#/orders/placeOrder)

Third we must make a `POST` request to `/orders`

```
Test Server: https://tduat-x42b.ltsa.ca/titledirect/search/api
Production Server: https://td-x42b.ltsa.ca/titledirect/search/api
```

**Headers:**
```
Accept=application/vnd.ltsa.astra.orders+json
X-Authorization=Bearer ${access_token} 
```

**Body:**
``` JSON
{
  "order": {
    "productType": "title",
    "fileReference": "Test",
    "productOrderParameters": {
      "titleNumber": " ",
      "landTitleDistrictCode": " ",
      "includeCancelledInfo": false
    }
  }
} 
```