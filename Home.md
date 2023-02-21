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

``POST {{base_url}}/v1/process/audio``

Select body, and then select file. Upload an MP3 to transcribe. 

Response:

```
{
    "conversationId": "5123658961387520",
    "jobId": "424636ca-d1a3-4687-8fb8-4f7659f2debc"
}
```

## Functionality

What can you do using the Symbl AI API?
