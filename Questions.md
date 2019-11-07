# Hearken Questions API V1 Documentation

General Request Format for question index

Endpoint: `https://api.wearehearken.com/api/v1/questions`

Method: `GET`

## Authentication

You must obtain an API key. At present there is no self-service process. 
Please contact support@wearehearken.com to request an API key.

The preferred method of authentication is to send your API key in an
authorization header within your request

Header Format: `Authorization: Bearer <api-key>`

### Getting an API Key
API Keys are scoped to the permissions of the EMS user that owns the key. 
In the near future it will be possible to further constrain these permissions.

## Errors
The following Error codes will be returned from the API

* 401 Not Authorized - when request does not have valid credentials
* 403 Forbidden - when user is not allowed to perform the requested action
* 400 Bad Request - when there is an error with the client request
* 404 Not Found - when client requests a resource that does not exist
* 5xx - internal server errors

The content type of an error response is always application/json and returns an object that contains an `error` key, with some description of the error.

## Request Parameters

Request parameters should be sent as query string parameters.

`_limit` - Limit number of results returned to client with each request.

`_offset` - Skip this many results before returning results to client.

`_select` - Limit response to the given top-level fields (see "Responses" below)

`organization_id` - Limit results to the given comma-separated list of organization IDs. By default, questions from all accessible organizations will be returned

`list_id` - limit results to the given comma-separated list of question list ids. By default, questions will not be filtered by list

`source` - limit results to the given source. Example: `source=prompt_embed:123` would return questions that were submitted from an embed with the ID `123`

`created_at` - filter by creation time, given as milliseconds since midnight on January 1st, 1970. Ranges and inequalities may be specified by providing one or more of the following keys:
- `created_at_gte` - created_at is greater than or equal to given value
- `created_at_lte` - created_at is less than or equal to given value
- `created_at_gt` - created_at is greater than given value
- `created_at_lt` - created_at is less than given value
