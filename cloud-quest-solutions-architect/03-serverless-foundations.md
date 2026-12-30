# 03 - Serverless Computing

**Services used:** AWS Lambda, Amazon CloudWatch Logs
**Language:** Python

## Problem
The IT department of the city's first amusement park wanted to collect visitor feedback and respond to complaints in real time, without the cost and maintenance of servers.

## Solution
Used an AWS Lambda function, invoked synchronously, to process feedback and return a response immediately.

## Steps
1. Created a Lambda function.
2. Changed the code and deployed it.
3. Tested it with a test event.
4. Checked the logs in CloudWatch.
5. DIY: modified the code to return a feeling based on `emoji_type`.

## Code
```python
import json

def lambda_handler(event, context):
    emoji_type = event["emoji_type"]
    message = event["message"]

    print(emoji_type)
    print(message)

    feeling = None

    if emoji_type == 0:
        feeling = "Positive"
    elif emoji_type == 1:
        feeling = "Neutral"
    else:
        feeling = "Negative"

    response = {
        "message": message,
        "feeling": feeling,
    }

    return response
```

## Output
Test event: `MyTestEvent` (Succeeded)
```json
{
  "message": "Hello world!",
  "feeling": "Neutral"
}
```

## What I learned
- Lambda runs code without me managing any servers.
- A synchronous invocation waits and returns the response to the caller.
- `print()` output appears in CloudWatch Logs.

## Possible improvement
Validate the input, and store feedback in a database such as DynamoDB so it can be organized and reviewed later.
