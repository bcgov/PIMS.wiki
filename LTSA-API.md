## Land Title and Survey Authority

Using this API we can get land title information based on a parcel's PID.

```JSON
"Last Editied By": "Brady Mitchell"
"Date": "June 13th, 2023"
```

<br />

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
**Body Values in TEST:**  
`integratorUsername` = `PIMSTEST`  
`myLtsaUserName` = `PIMSUAT`  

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
**Body Values:**  
`titleNumber` = Found in the response of the titleSummaries request.  
`landTitleDistrictCode` = Found in the response of the titleSummaries request.    