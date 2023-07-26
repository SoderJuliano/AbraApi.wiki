# How read a notification?

### Endpoint PATCH

`Host: abra-api.top`<br>
`PATCH /notification/{id}
{
  "id": "string",
  "key": "string"
}`

### Description

This endpoint set the variable "read" as true and update the dateUpdated with the current date and time.
