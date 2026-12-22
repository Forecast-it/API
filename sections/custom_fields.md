# Custom fields (Beta)

Custom fields are available for PROJECT, PHASE, TIME_REG, TASK, CLIENT and CLIENT_CONTACT. CLIENT and CLIENT_CONTACT need the client and contact custom fields feature on your account. For setting custom field value for an entity the custom field for that entity type have to be defined in the admin UI.

## Set custom fields (Update APIs)

Setting the value for a custom field can be done using the same API endpoints as used to update the entity. The endpoint just needs to be suffixed with `/custom_fields`, and the body should be the wanted custom-field keys and values. The keys for the entity type must be pre-defined in the admin UI.

API endpoints:

- Project: `PUT /projects/{projectId}/custom_fields`
- Phase: `PUT /projects/{projectId}/phases/{phaseId}/custom_fields`
- Time registration: `PUT /time_registrations/{time_registrationId}/custom_fields`
- Task: `PUT /v3/tasks/{taskId}/custom_fields`
- Client: `PUT /clients/{clientId}/custom_fields`
- Client contact: `PUT /clients/{clientId}/contacts/{contactId}/custom_fields`

### Sample JSON request

```json
{
  "key1": "value1",
  "key2": "value2",
  "key3": "value3"
}
```

### Clients and client contacts

Only the fields you send are changed. If any key or value is not valid, the request returns a 400 error and nothing is saved.

|Field type | Value to send|
|------------ | -------------|
|Dropdown | Object with the ID of the option, `{"id": 12}`. See [Get custom field options](#get-custom-field-options)|
|Multi-select | String with a JSON list of option IDs, `"[\"12\",\"15\"]"`|
|Any type | `null` or `""` clears the value|

PUT https://api.forecast.it/api/v1/clients/1/custom_fields

```json
{
  "tier": {"id": 12},
  "regions": "[\"21\",\"22\"]",
  "account_number": "A-1001"
}
```

The response has the saved values, with the names of the chosen options:

```json
{
  "tier": "Gold",
  "regions": "Europe, Asia",
  "account_number": "A-1001"
}
```

PUT https://api.forecast.it/api/v1/clients/1/contacts/11/custom_fields

```json
{
  "newsletter": "Yes",
  "nickname": null
}
```

## Get custom fields

For getting custom fields along with the entity, the parameter `?includeCustomFields=true` has to be added to the end of the get APIs for that entity type.

### Sample JSON response

```json
{
    ...,

    "custom_fields": {
		"key1": "value1",
		"key2": "value2",
		"key3": "value3"
	}
}
```

## Get custom field options

For getting custom field options for a dropdown type custom field.

Entity type must be one of: "PROJECT", "PHASE", "TASK", "TIME_REG", "CLIENT" or "CLIENT_CONTACT".

Key refers to the key of the custom field.


* `GET /custom_fields/{entityType}/{key}/options` - Returns all connected projects.

### Sample JSON response

```json
[
   {
    "id": 1,
    "name": "Option 1"
   },
   {
    "id": 2,
    "name": "Option 2"
   },
   ...
]
```