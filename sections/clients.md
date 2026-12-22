# Clients

## Get clients

* `GET /clients` - Returns all clients.

|Query parameters | Description/format|
|------------ | -------------|
|status * | `ACTIVE` or `INACTIVE`. Returns only clients with that status. Leave it out to get all clients. Any other value returns a 400 error|
|includeCustomFields * | `true` to include `custom_fields` on each client|

Fields and parameters marked with * need the client and contact custom fields feature on your account. Without it the fields are not returned and the parameters are ignored.

|Response fields | Description/format|
|------------ | -------------|
|id | Integer|
|name | String|
|street | String|
|zip | String|
|city | String|
|country | String (ISO 3166-1 Alpha 2)|
|vat_number | String|
|notes | String|
|created_by | Integer, ID of person|
|updated_by | Integer, ID of person|
|created_at | Date|
|updated_at | Date|
|website * | String or null|
|region * | String or null|
|location * | String or null. City, region and country, separated by commas|
|primary_contact_id * | Integer or null, ID of [client contact](client_contacts.md#client-contacts). Always null if your account does not use contacts|
|account_manager_id * | Integer or null, ID of person. See [Missing fields](#missing-fields)|
|status * | String, `ACTIVE` or `INACTIVE`. A client without a status is `ACTIVE`|
|custom_fields * | Object with [custom field](custom_fields.md#custom-fields-beta) keys and values. Only returned with `?includeCustomFields=true`|

### Sample JSON response
GET https://api.forecast.it/api/v1/clients?status=ACTIVE&includeCustomFields=true

```javascript
[
   {
      "id":1,
      "name":"John Dow Inc.",
      "street":"Broadway 1",
      "zip":"90210",
      "city":"Los Angeles",
      "country":"US",
      "vat_number":null,
      "notes":"Very important client",
      "created_by":1,
      "updated_by":1,
      "created_at":"2017-01-14T18:46:56Z",
      "updated_at":"2017-01-14T18:47:58Z",
      "website":"https://www.johndow.com",
      "region":"California",
      "location":"Los Angeles, California, US",
      "primary_contact_id":11,
      "account_manager_id":42,
      "status":"ACTIVE",
      "custom_fields":{
         "tier":"Gold"
      }
   }, ...
]
```

## Get client

* `GET /clients/{clientId}` - Returns a specific client.

|Query parameters | Description/format|
|------------ | -------------|
|includeCustomFields * | `true` to include `custom_fields`|

Fields and parameters marked with * need the client and contact custom fields feature on your account. Without it the fields are not returned and the parameters are ignored.

|Response fields | Description/format|
|------------ | -------------|
|id | Integer|
|name | String|
|street | String|
|zip | String|
|city | String|
|country | String (ISO 3166-1 Alpha 2)|
|vat_number | String|
|notes | String|
|created_by | Integer, ID of person|
|updated_by | Integer, ID of person|
|created_at | Date|
|updated_at | Date|
|website * | String or null|
|region * | String or null|
|location * | String or null. City, region and country, separated by commas|
|primary_contact_id * | Integer or null, ID of [client contact](client_contacts.md#client-contacts). Always null if your account does not use contacts|
|account_manager_id * | Integer or null, ID of person. See [Missing fields](#missing-fields)|
|status * | String, `ACTIVE` or `INACTIVE`. A client without a status is `ACTIVE`|
|custom_fields * | Object with [custom field](custom_fields.md#custom-fields-beta) keys and values. Only returned with `?includeCustomFields=true`|

### Sample JSON response
GET https://api.forecast.it/api/v1/clients/1?includeCustomFields=true

```javascript
{
   "id":1,
   "name":"John Dow Inc.",
   "street":"Broadway 1",
   "zip":"90210",
   "city":"Los Angeles",
   "country":"US",
   "vat_number":null,
   "notes":"Very important client",
   "created_by":1,
   "updated_by":1,
   "created_at":"2017-01-14T18:46:56Z",
   "updated_at":"2017-01-14T18:47:58Z",
   "website":"https://www.johndow.com",
   "region":"California",
   "location":"Los Angeles, California, US",
   "primary_contact_id":11,
   "account_manager_id":42,
   "status":"ACTIVE",
   "custom_fields":{
      "tier":"Gold"
   }
}
```

### Missing fields

`null` means the client has no value. If we could not read a value at that moment, the field is left out of the response instead. This can happen to `account_manager_id`, `primary_contact_id` and `status`. Treat a missing field as unknown, and keep the value you already have.

## Create client

* `POST /clients` - Creates a new client. Returns the same object as getting a single client, without `custom_fields`.

|Request fields | Description/format|
|------------ | -------------|
|name | (Required) String|
|street | String|
|zip | String|
|city | String|
|country | String (ISO 3166-1 Alpha 2)|
|vat_number | String|
|notes | String|

### Sample JSON request
POST https://api.forecast.it/api/v1/clients

```javascript
{
   "name":"John Dow Inc.",
   "street":"Broadway 1",
   "zip":"90210",
   "city":"Los Angeles",
   "country":"US",
   "vat_number":null,
   "notes":"Very important client"
}
```

## Update client

* `PUT /clients/{clientId}` - Updates a client. Returns the same object as getting a single client, without `custom_fields`. To set custom fields, see [Custom fields](custom_fields.md#set-custom-fields-update-apis).

|Request fields | Description/format|
|------------ | -------------|
|name | String|
|street | String|
|zip | String|
|city | String|
|country | String (ISO 3166-1 Alpha 2)|
|vat_number | String|
|notes | String|

### Sample JSON request
PUT https://api.forecast.it/api/v1/clients/1

```javascript
{
   "name":"Jane Doen Inc.",
   "street":"Sesame Street 42",
   "country":"US"
}
```

## Delete client

* `DELETE /clients/{clientId}` - Deletes a client.

### Sample JSON request
DELETE https://api.forecast.it/api/v1/clients/1