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
| `_created_at`       	| Unix timestamp in milliseconds for when the webhook run is created                                                                                                            	|
| `_retry_count`      	| An integer starting at 0 indicating the number of attempts made to deliver this webhook. Unless specified otherwise, every webhook attempts 3 times before marking as failed. |
| `organization` 	| The organization object                                                                                                                                  	|
| `payload`           	| The object that triggered the webhook                                                                                                                         	|

### General Webhook Example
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
  "_created_at": 1572464410223
}
```

## Audience Members Webhook

### Available triggers

| Event                                  	| Description                                                                              	|
|----------------------------------------	|------------------------------------------------------------------------------------------	|
| `new_organization_audience_member`     	| Triggered when a new audience member is added to your organization                       	|
| `updated_organization_audience_member` 	| Triggered when an existing audience member's details are updated. Eg: new question asked 	|


#### Audience members payload schema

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
| `_type`      	        | The type of the object (`organization_audience_member`)                       |
| `created_at`      	| Unix timestamp in milliseconds for when organization audience member is created                                             |
| `updated_at`      	| Unix timestamp in milliseconds for when organization audience member is updated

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

## Audience Member Webhook Example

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
    "_type": "organization_audience_member",
    "created_at": 1572464410321,
    "updated_at": 1572464410321
  },
  "_retry_count": 0,
  "id": 5678,
  "_created_at": 1572464410987
}
```

## Questions Webhook

### Available triggers

| Event                                  	| Description                                                                              	|
|----------------------------------------	|------------------------------------------------------------------------------------------	|
| `new_question`     	| Triggered when a new question is added to your organization                       	|
| `updated_question` 	| Triggered when an existing existing question's details are updated. Eg: question status is changed 	|


#### Question Payload schema

The payload for `question` contains the following properties

| Property name       	| Description                                                           	|
|---------------------	|-----------------------------------------------------------------------	|
| `id`                	        | Unique identifier for the question in your organization
| `prompt`              	| The source embed prompt  
| `embed_name`            	| The name of the source embed       
| `opt_in_response`            	| Boolean  
| `anonymous`            	| Boolean   
| `display_text`            	| Display text of question submission  
| `original_text`            	| Original question submission text                                           	
| `approved`            	| Boolean 
| `deleted`            	        | Boolean
| `quarantined`            	| Boolean
| `hidden`            	        | Boolean
| `source_url`            	| The location of the source embed  
| `reporter`            	| The reporter, if assigned  
| `notes`            	        | Notes, if available   
| `question_status`            	| The question status object    
| `lists`            	        | An array of list objects that include the question 
| `answers`            	        | An array of answer objects, if available 
| `postcode`            	| Postcode, if available  
| `source`            	        | The type of embed with the embed id, Eg: `prompt_embed:123` 
| `custom_fields`            	| An array of custom fields, if available 
| `organization_audience_member`| The audience member object, if available
| `_type`      	                | The type of the object (`question`)           
| `_created_at`      	        | Unix timestamp in milliseconds for when question is created          
| `_updated_at`      	        | Unix timestamp in milliseconds for when question is updated

## Question Webhook Example

```json
{
  "_event": "updated_question",
  "_type": "question_webhook",
  "organization": {
    "id": 2,
    "name": "Webhook Example",
    "slug": "webhook-example",
    "_type": "organization",
    "created_at": 1429064494000,
    "updated_at": 1509740787769
  },
  "payload": {
    "id": 12345678,
    "prompt": "What do you wonder about running for Congress that you'd like Jenny to cover on the podcast? ",
    "embed_name": "Webhook Demonstration Embed",
    "opt_in_response": true,
    "anonymous": false,
    "display_text": "I wonder what the stats are on beating an incumbent based on age of population?",
    "original_text": "I wonder what the stats are on beating an incumbent based on age of population?",
    "approved": false,
    "deleted": false,
    "quarantined": false,
    "hidden": false,
    "source_url": "https://www.wearehearken.com/faq",
    "reporter": "Codey M.",
    "notes": "Review this question at next planning meeting",
    "question_status": {
      "id": 123,
      "name": "New",
      "_type": "question_status",
      "created_at": 1468430366771,
      "updated_at": 1468430366771
    },
    "lists": {
      "_type": "collection",
      "total_objects": 1,
      "offset": 0,
      "data": [
        {
          "id": 12345,
          "name": "Webhook Example List",
          "question_count": 1,
          "_type": "list",
          "created_at": 1570451318186,
          "updated_at": 1570451318186
        }
      ],
      "limit": 10
    },
    "answers": {
      "_type": "collection",
      "total_objects": 1,
      "offset": 0,
      "data": [
        {
          "id": 4321,
          "label": "Example Answer",
          "url": "https://www.wearehearken.com/resources",
          "_type": "answer",
          "created_at": 1588110005285,
          "updated_at": 1588110005285
        }
      ],
      "limit": 10
    },
    "postcode": "98121",
    "source": "prompt_embed:123",
    "custom_fields": [
      {
        "name": "Postal Code",
        "value": "98121",
        "type": "postal_code",
        "required": true
      }
    ],
    "organization_audience_member": {
      "id": 2233,
      "name": "Art Askworthy",
      "email": "art@askworthy.com",
      "_type": "organization_audience_member"
    },
    "created_at": 1572561753652,
    "updated_at": 1572561753652,
    "_type": "question"
  },
  "_retry_count": 0,
  "id": 5680,
  "_created_at": 1576014410223
}
```
## Votes Webhook

### Available triggers

| Event                                  	| Description                                                                              	|
|----------------------------------------	|------------------------------------------------------------------------------------------	|
| `new_vote`     	| Triggered when a new vote is added to your organization                       	|
| `updated_vote` 	| Triggered when an existing vote's details are updated. Eg: audience member information is added to the vote, or the vote is marked as suspicious	|


#### Audience members payload schema

The payload for `vote` contains the following properties

| Property name       	| Description                                                           	|
|---------------------	|-----------------------------------------------------------------------	|
| `id`                	| Unique identifier for the vote in your organization        	|
| `opt_in_text`         | Opt in text, if available                                   	|
| `opt_in_response`            	| Opt in response, if available                                                        	|  
| `deleted` 	| Boolean 	|
| `marked_as_suspicious`   	| Boolean	|
| `voting_round `     	| The voting round object       	|
| `question`   	| The question object that was voted for       	|
| `source`  	| The embed type and ID         	|
| `organization_audience_member`        	| The organization audience member object, if available             	|
| `_type`      	        | The type of the object (`vote`)                       |
| `created_at`      	| Unix timestamp in milliseconds for when the vote is created                                             |
| `updated_at`      	| Unix timestamp in milliseconds for when the vote is updated

## Vote Webhook Example

```json
{
  "_event": "updated_vote",
  "_type": "vote_webhook",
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
    "opt_in_text": "Sign me up for your newsletter!",
    "opt_in_response": true,
    "deleted": false,
    "marked_as_suspicious": false,
    "voting_round": {
      "id": 456,
      "question_count": 3,
      "name": "What Should We Investigate Next?",
      "vote_count": 54,
      "starts_at": 1575187200000,
      "ends_at": 1608796799999,
      "_type": "voting_round",
      "created_at": 1575922399387,
      "updated_at": 1579106631459
    },
    "question": {
      "id": 54321,
      "display_text": "Where will the next train station be built?",
      "_type": "question"
    },
    "source": "voting_embed:11",
    "organization_audience_member": {
      "id": 2233,
      "email": "art@askworthy.com",
      "_type": "organization_audience_member",
      "name": null,
    },
    "_type": "vote",
    "created_at": 1581444199281,
    "updated_at": 1581444218898
  },
  "_retry_count": 0,
  "id": 5690,
  "_created_at": 1581444218993
}
```
