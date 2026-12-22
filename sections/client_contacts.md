# Client contacts

The contacts of a [client](clients.md#clients). Contacts can be read through the API, and their [custom fields](custom_fields.md#set-custom-fields-update-apis) can be set.

These endpoints need the client and contact custom fields feature, and contacts, on your account. Without them they return a 404 error.

## Get contacts of a client

* `GET /clients/{clientId}/contacts` - Returns all contacts of a client, active and inactive, ordered by ID. Returns an empty list if the client has no contacts, and a 404 error if the client does not exist.

|Query parameters | Description/format|
|------------ | -------------|
|includeCustomFields | `true` to include `custom_fields` on each contact|

|Response fields | Description/format|
|------------ | -------------|
|id | Integer|
|client_id | Integer, ID of client|
|first_name | String|
|last_name | String or null|
|email | String|
|phone | String or null|
|position | String or null|
|status | String, `ACTIVE` or `INACTIVE`|
|is_primary | Boolean, true for the primary contact of the client|
|guest_user | Boolean, true if the contact is a guest user in Forecast|
|custom_fields | Object with [custom field](custom_fields.md#custom-fields-beta) keys and values. Only returned with `?includeCustomFields=true`|

### Sample JSON response
GET https://api.forecast.it/api/v1/clients/1/contacts?includeCustomFields=true

```javascript
[
   {
      "id":11,
      "client_id":1,
      "first_name":"Jane",
      "last_name":"Dow",
      "email":"jane@example.com",
      "phone":"+1 555 0100",
      "position":"CFO",
      "status":"ACTIVE",
      "is_primary":true,
      "guest_user":false,
      "custom_fields":{
         "newsletter":"Yes"
      }
   }, ...
]
```

## Get contact

* `GET /clients/{clientId}/contacts/{contactId}` - Returns a specific contact, with the same fields and query parameter as the list. Returns a 404 error if the client or contact does not exist, or if the contact belongs to another client.

### Sample JSON response
GET https://api.forecast.it/api/v1/clients/1/contacts/11

```javascript
{
   "id":11,
   "client_id":1,
   "first_name":"Jane",
   "last_name":"Dow",
   "email":"jane@example.com",
   "phone":"+1 555 0100",
   "position":"CFO",
   "status":"ACTIVE",
   "is_primary":true,
   "guest_user":false
}
```
