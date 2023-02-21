This is part of Ashley's technical writing portfolio. Ashley is not affiliated with symbl.ai.

# Sample Simbl AI API Documentation 

## Introduction 

Simbl AI API offers conversation intelligence as a Service to businesses. 

### What is Conversation Intelligence?

Conversation Intelligence uses AI to process and transcribe conversations across channels in real-time or asynchronously. It leverages data  from conversations to improve performance in sales. 

## What is Conversation Intelligence as a Service?

## How to Connect to the Symbl AI API

To connect to the Symbl AI API, you need to connect to https://platform.symbl.ai/ base URL. You also need to create an account at platform.symbl.ai

## How to Authenticate to the Symbl AI API

1. Log into your Symbl AI account.
2. Click on your app id and app secret to copy them.
3. Use your app id and app secret to generate your auth token. You will need your auth token to make any API calls. 

## Endpoints for this operation:
## Functionality

What can you do with the Symbl.ai API?

As a developer using the Symbl.ai API, you can:

  * submit and transcribe audio conversations with AI
  * get conversation data

## Submit and Transcribe an Audio Conversation with AI

``POST {{base_url}}/v1/process/audio``

Select body, and then select file. Upload an MP3 to transcribe. 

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



## Functionality

What can you do using the Symbl AI API?
