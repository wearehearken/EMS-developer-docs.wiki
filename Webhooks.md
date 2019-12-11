# Webhooks
EMS provides webhook support for integrating Hearken data with other systems.

## Setting up a webhook
We are working on setting up a self-serve UI for webhooks. But until then, please reach out to support@wearehearken.com to see how you can integrate your webhooks.

## Schema

All EMS webhooks have the following fields

| Property name       	| Description                                                                                                                                                   	|
|---------------------	|---------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| `id`                	| A numerical id associated with the webhook run                                                                                                                	|
| `_event`            	| The name of the event that triggered the webhook. Eg: `new_organization_audience_member`                                                                      	|
| `_type`             	| The class or type of the object in the webhook payload, Eg: `organization_audience_member_webhook`                                                                    	|
| `_created_at`       	| Unix timestamp in seconds for when the webhook run is created                                                                                                            	|
| `_retry_count`      	| An integer starting at 0 indicating the number of attempts made to deliver this webhook. Unless specified otherwise, every webhook attempts 3 times before marking as failed. |
| `organization` 	| The organization object                                                                                                                                  	|
| `payload`           	| The object that triggered the webhook                                                                                                                         	|

### Example
```json
{
  "_event": "new_question",
  "_type": "question_webhook",
  "organization": {
    "id": 2,
    "name": "Webhook Example",
    "slug": "webhook-example",
    "_type": "organization",
    "created_at": 1429064494000,
    "updated_at": 1509740787769
  },
  "payload": {},
  "retry_count": 0,
  "id": 1,
  "_created_at": 1572464410
}
```

## Audience members webhook

### Available triggers

| Event                                  	| Description                                                                              	|
|----------------------------------------	|------------------------------------------------------------------------------------------	|
| `new_organization_audience_member`     	| Triggered when a new audience member is added to your organization                       	|
| `updated_organization_audience_member` 	| Triggered when an existing audience member's details are updated. Eg: new question added 	|


#### Payload schema

The payload for `organization_audience_member` contains the following properties

| Property name       	| Description                                                           	|
|---------------------	|-----------------------------------------------------------------------	|
| `id`                	| Unique identifier for the audience member in your organization        	|
| `name`              	| Audience member's name if available                                   	|
| `email `            	| Email address                                                         	|  
| `earliest_activity_at` 	| Unix timestamp in milliseconds for the first recorded activity by the audience member 	|
| `latest_activity_at`   	| Unix timestamp in milliseconds for the last recorded activity by the audience member  	|
| `opt_in_lists `     	| An array of opt-in list objects. See table below for more info        	|
| `questions_asked`   	| The total number of questions submitted by the audience member        	|
| `questions_active`  	| The number of questions that were not deleted or quarantined          	|
| `votes_cast`        	| The number of votes that were cast by the audience member             	|
| `vote_counted`      	| The number of votes that were not deleted                             	|
| `_type`      	        | The type of the object (`organization_audience_member`)                                      |

### Opt-in list schema

`opt_in_lists` property above is an array of objects that have the following fields

| Property             	| Description                                                                                                                                       	|
|----------------------	|---------------------------------------------------------------------------------------------------------------------------------------------------	|
| `id`                 	| Unique identifier for the opt-in list                                                                                                             	|
| `name`               	| Name of the list                                                                                                                                  	|
| `metadata`           	| Any metadata associated with the list. This field can be used to store external ids or information needed to map opt-in lists to external systems 	|
| `earliest_opt_in_at`    	| Unix timestamp in milliseconds for the first time the audience member opted in to the list                                                                        	|
| `latest_opt_in_at`      	| Unix timestamp in milliseconds for the most recent time the audience member opted in to the list                                                                  	|
| `latest_opt_in_text` 	| The most recent text associated with the opt-in checkbox on the embed  
| `_type` 	| The type of the object (`opt_in_list_membership`)                                                                              	|

## Example

```json
{
  "_event": "new_organization_audience_member",
  "_type": "organization_audience_member_webhook",
  "organization": {
    "id": 2,
    "name": "Webhook Example",
    "slug": "webhook-example",
    "_type": "organization",
    "created_at": 1429064494000,
    "updated_at": 1509740787769
  },
  "payload": {
    "id": 12345,
    "name": "Art Askworthy",
    "email": "art@askworthy.com",
    "earliest_activity_at": 1572464410321,
    "latest_activity_at": 1572464410321,
    "opt_in_lists": [
      {
        "id": 2345,
        "name": "Daily briefing newsletter",
        "metadata": "daily_briefing",
        "earliest_opt_in_at": 1572464410234,
        "latest_opt_in_at": 1572464410234,
        "latest_opt_in_text": "Send me the daily briefing",
        "_type": "opt_in_list_membership"
      },
      {
        "id": 3456,
        "name": "All opt-ins",
        "metadata": null,
        "earliest_opt_in_at": 1572464410126,
        "latest_opt_in_at": 1572464410126,
        "latest_opt_in_text": "Send me the daily briefing",
        "_type": "opt_in_list_membership"
      }
    ],
    "questions_asked": 1,
    "questions_active": 1,
    "votes_cast": 0,
    "vote_counted": 0,
    "_type": "organization_audience_member"
  },
  "_retry_count": 0,
  "id": 5678,
  "_created_at": 1572464410
}
```