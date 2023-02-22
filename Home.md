This is part of Ashley's technical writing portfolio. Ashley is not affiliated with Symbl.ai.

# Sample Simbl.ai API Documentation 

## Introduction 

The Simbl.ai API offers conversation intelligence as a Service. 

### What is Conversation Intelligence?

Conversation Intelligence uses AI to process and transcribe conversations across channels in real-time or asynchronously. 

## How to Connect to the Symbl.ai API

Connect to the https://platform.symbl.ai/ base URL to create an account.

## How to Authenticate to the Symbl.ai API

1. Log into your account 
3. Retrieve your app_id and app_secret from the Symbl.ai platform at https://platform.symbl.ai/#/home.

### You will then need to generate a JSON web token (JWT):

If you are using Curl:

1. Set **type** to application 
2. Paste your app_id and app_secret into the code
   
You will need to include your JWT in each request you make. Your JWT token will expire after 24 hours. 

If you are using Postman, you will need to generate a token like this :

1. In the sidebar, select **Collections** > **Symbl API** > **Authentication** > **Generate Token**
2. In the upper right hand corner, switch **No Environment** to **Symbl API environment**
4. Hit the **body** tab
5. In the bottom of the workspace, you should see Javascript that looks like this: 
```
"appId": "{{app_id}}",
"appSecret": "{{app_secret}}"
```
6. Hit **Send**, and your response should show an access token.

> **_NOTE:_**  This access token will be saved as a variable inside your fork and will be used each time you send a request 

## Functionality

What can you do with the Symbl.ai API?

As a developer using the Symbl.ai API, you can:

  * submit and transcribe audio conversations with AI
  * get conversation data

## Submit and Transcribe an Audio Conversation with AI

1. Select **body** 
2. select **file** 
3. Upload the MP3 audio file you want to transcribe. 

Endpoints for this operation:

``POST {{base_url}}/v1/process/audio``

Response:

```
{
    "conversationId": "5123658961387520",
    "jobId": "424636ca-d1a3-4687-8fb8-4f7659f2debc"
}
```

``POST {{base_url}}/v1/process/audio``

Response: 

```
{
    "conversationId": "5123658961387520",
    "jobId": "424636ca-d1a3-4687-8fb8-4f7659f2debc"
}

``GET {{base_url}}/v1/job/{{job_id}}``

Response: 
```
{
    "id": "424636ca-d1a3-4687-8fb8-4f7659f2debc",
    "status": "completed"
}


``GET {{base_url}}/v1/conversations/{{conversation_id}}/messages``

Response: 

```
response: 
{
    "messages": [
        {
            "id": "5559069848371200",
            "text": "Amigo is a word that can mean so many things and I know that I know tomorrow that whatever the day may bring will be okay.",
            "from": {},
            "startTime": "2023-02-21T10:06:30.037Z",
            "endTime": "2023-02-21T10:06:43.637Z",
            "timeOffset": 1.1,
            "duration": 13.6,
            "conversationId": "5123658961387520",
            "phrases": []
        },
        {
            "id": "5701116748103680",
            "text": "Friend is a word that me can be said, so many ways.",
            "from": {},
            "startTime": "2023-02-21T10:06:44.237Z",
            "endTime": "2023-02-21T10:06:49.937Z",
            "timeOffset": 15.3,
            "duration": 5.7,
            "conversationId": "5123658961387520",
            "phrases": []
        },
        {
            "id": "5769840469475328",
            "text": "And I know that I know really know that tomorrow will be okay.",
            "from": {},
            "startTime": "2023-02-21T10:06:49.937Z",
            "endTime": "2023-02-21T10:06:57.537Z",
            "timeOffset": 21,
            "duration": 7.6,
            "conversationId": "5123658961387520",
            "phrases": []
        }
    ]
}


```
## Get Conversation Analytics

Endpoints for this operation:

``GET {{base_url}}/v1/conversations/{{conversation_id}}/analytics``

Response:
```
{
    "metrics": [
        {
            "type": "total_silence",
            "percent": 10.465,
            "seconds": 3.144
        },
        {
            "type": "total_talk_time",
            "percent": 89.535,
            "seconds": 26.9
        },
        {
            "type": "total_overlap",
            "percent": 0,
            "seconds": 0
        }
    ],
    "members": [
        {
            "name": "unknown_speaker",
            "pace": {
                "wpm": 113
            },
            "talkTime": {
                "percentage": 100,
                "seconds": 26.9
            },
            "listenTime": {
                "percentage": 0,
                "seconds": 0
            },
            "overlap": {}
        }
    ]
}
```
## Transcript 

Endpoints for this operation: 

``POST {{base_url}}/v1/conversations/{{conversation_id}}/transcript``

Response: 

```
{
    "transcript": {
        "payload": "Amigo is a word that can mean so many things and I know that I know tomorrow that whatever the day may bring will be okay. Friend is a word that me can be said, so many ways. And I know that I know really know that tomorrow will be okay.",
        "contentType": "text/markdown"
    }
}

```
## Responses 

The Symbl.ai API uses HTTP response status codes. 

| HTTP Status Codes | |
 --- | ---
| 200 - OK | Everything worked as expected. |
| 400 - Bad Request | The request was unacceptable, often due to missing a required parameter |
| 401 - Unauthorized | No valid API key provided |

| Async Text API - POST | |
 --- | ---
| 429 | Too many requests.|
> **_NOTE:_**  The Symbl.ai API has a limit on the maximum number of concurrent jobs per account. If you are looking to scale, contact [support@symbl.ai](mailto:support@symbl.ai).


