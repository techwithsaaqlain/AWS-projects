# Build an Event Announcement System on AWS in 2–3 Hours

**AWS Weekend Series · Project 1 of 5**
**By Saqlain | techwithsaaqlain | AWS Cloud Engineer**

---

## Overview

One of the fastest ways to become job-ready in AWS is by building real projects instead of only watching tutorials.

In this project, you'll build a **fully serverless Event Announcement System** using AWS services. Users can submit event announcements through a website, and notifications will be sent automatically via email.

No servers. No infrastructure management. Just AWS serverless services working together.

### Services Used

* Amazon S3
* Amazon SNS
* AWS Lambda
* Amazon API Gateway
* AWS IAM

### Estimated Time

**2–3 Hours**

### Estimated Cost

**Free Tier Eligible ($0.00)**

---

# What You'll Build

By the end of this project you'll have a working serverless web application where users can:

✅ Visit a website hosted on Amazon S3

✅ Subscribe to event notifications via email

✅ Create event announcements

✅ Receive event updates automatically

Everything runs serverlessly and scales automatically.

---

# Architecture Diagram

```text
+------------+
|   Browser  |
+------+-----+
       |
       v
+-------------+
| Amazon S3   |
| Static Site |
+------+------+
       |
       v
+-------------+
| API Gateway |
+------+------+
       |
       v
+-------------+
| AWS Lambda  |
+------+------+
       |
       v
+-------------+
| Amazon SNS  |
+------+------+
       |
       v
+-------------+
| Subscribers |
|   (Email)   |
+-------------+
```

### Request Flow

1. User opens website hosted in S3
2. User submits event form
3. API Gateway receives request
4. Lambda processes request
5. Lambda publishes message to SNS
6. SNS sends email notification to all subscribers

---

# Prerequisites

Before starting, ensure you have:

* AWS Account
* AWS CLI installed and configured
* Basic Python knowledge
* Valid email address for testing SNS subscriptions
* 2–3 hours of uninterrupted focus

---

# Step 1 – Create an SNS Topic

Navigate to:

```text
AWS Console → SNS → Topics → Create Topic
```

Configuration:

```text
Type: Standard
Name: EventAnnouncements
```

After creation:

1. Copy the Topic ARN
2. Create a subscription

```text
Protocol: Email
Endpoint: your-email@example.com
```

3. Confirm the subscription from your inbox

Example Topic ARN:

```text
arn:aws:sns:ap-southeast-2:123456789012:EventAnnouncements
```

---

# Step 2 – Create Lambda Function

Navigate to:

```text
AWS Console → Lambda → Create Function
```

Configuration:

```text
Author from Scratch
Function Name: event-announcement-lambda
Runtime: Python 3.12
Architecture: x86_64
```

Click Create Function.

---

# Step 3 – Add Lambda Environment Variable

Navigate to:

```text
Lambda → Configuration → Environment Variables
```

Add:

```text
Key: SNS_TOPIC_ARN
Value: <Your SNS Topic ARN>
```

Example:

```text
SNS_TOPIC_ARN=arn:aws:sns:ap-southeast-2:123456789012:EventAnnouncements
```

---

# Step 4 – Lambda Code

Replace the default Lambda code with:

```python
import boto3
import json
import os

sns_client = boto3.client('sns')

TOPIC_ARN = os.environ.get(
    'SNS_TOPIC_ARN',
    'YOUR_TOPIC_ARN'
)

def lambda_handler(event, context):
    try:
        body = json.loads(
            event.get('body', '{}')
        )

        title = body.get(
            'title',
            'New Event'
        )

        date = body.get(
            'date',
            'TBA'
        )

        details = body.get(
            'details',
            ''
        )

        message = f"""
📣 New Event Announcement!

Event: {title}
Date: {date}

Details:
{details}

Stay tuned for more updates!
"""

        sns_client.publish(
            TopicArn=TOPIC_ARN,
            Subject=f"🗓 Event: {title}",
            Message=message
        )

        return {
            "statusCode": 200,
            "headers": {
                "Access-Control-Allow-Origin": "*"
            },
            "body": json.dumps({
                "message": "Event announced successfully!"
            })
        }

    except Exception as e:
        return {
            "statusCode": 500,
            "headers": {
                "Access-Control-Allow-Origin": "*"
            },
            "body": json.dumps({
                "error": str(e)
            })
        }
```

Deploy the Lambda.

---

# Step 5 – Configure IAM Permissions

Your Lambda needs permission to publish messages to SNS.

Navigate to:

```text
Lambda
→ Configuration
→ Permissions
→ Execution Role
```

Attach:

```text
AmazonSNSFullAccess
```

For production workloads, create a least-privilege policy allowing only:

```json
{
  "Effect": "Allow",
  "Action": "sns:Publish",
  "Resource": "YOUR_TOPIC_ARN"
}
```

---

# Step 6 – Create API Gateway

Navigate to:

```text
API Gateway → Create API
```

Choose:

```text
REST API
```

Configuration:

```text
API Name: EventAnnouncementAPI
```

Create Resource:

```text
/announce
```

Create Method:

```text
POST
```

Integration Type:

```text
Lambda Function
```

Select:

```text
event-announcement-lambda
```

Enable CORS.

Deploy API:

```text
Stage Name: prod
```

Example endpoint:

```text
https://abc123.execute-api.ap-southeast-2.amazonaws.com/prod/announce
```

Copy this URL.

---

# Step 7 – Create Frontend Website

Create a file called:

```text
index.html
```

Paste:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Event Announcement System</title>
</head>
<body>

<h2>Create Event</h2>

<form id="eventForm">
    <input type="text"
           id="title"
           placeholder="Event Title"
           required>

    <br><br>

    <input type="date"
           id="date"
           required>

    <br><br>

    <textarea id="details"
              placeholder="Event Details"
              required></textarea>

    <br><br>

    <button type="submit">
        Submit Event
    </button>
</form>

<script>

const API_URL =
'https://YOUR_API_GATEWAY_URL/prod/announce';

document.getElementById('eventForm')
.addEventListener('submit',
async function(e){

    e.preventDefault();

    const payload = {
        title:
            document.getElementById('title').value,

        date:
            document.getElementById('date').value,

        details:
            document.getElementById('details').value
    };

    const response = await fetch(
        API_URL,
        {
            method:'POST',
            headers:{
                'Content-Type':'application/json'
            },
            body: JSON.stringify(payload)
        }
    );

    const result =
        await response.json();

    alert(result.message);
});

</script>

</body>
</html>
```

Replace:

```text
YOUR_API_GATEWAY_URL
```

with your deployed API Gateway endpoint.

---

# Step 8 – Host Website on Amazon S3

Create an S3 bucket.

Example:

```text
event-announcement-demo-saqlain
```

Enable:

```text
Static Website Hosting
```

Upload:

```text
index.html
```

Bucket Policy:

```json
{
  "Version":"2012-10-17",
  "Statement":[
    {
      "Sid":"PublicRead",
      "Effect":"Allow",
      "Principal":"*",
      "Action":"s3:GetObject",
      "Resource":"arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
```

Save.

Website URL:

```text
http://YOUR_BUCKET_NAME.s3-website-ap-southeast-2.amazonaws.com
```

---

# Step 9 – Test End-to-End

Open your website URL.

Fill in:

```text
Title: AWS Workshop
Date: 2026-06-20
Details: Hands-on AWS session
```

Click Submit.

Expected Result:

✅ API Gateway receives request

✅ Lambda executes

✅ SNS publishes message

✅ Email notification received

---

# Cost Breakdown

| Service     | Free Tier           |
| ----------- | ------------------- |
| S3          | 5 GB Storage        |
| Lambda      | 1 Million Requests  |
| API Gateway | 1 Million Calls     |
| SNS         | 1 Million Publishes |
| IAM         | Always Free         |

### Estimated Monthly Cost

```text
$0.00
```

for learning and portfolio usage.

---

# What You'll Learn

By completing this project you'll gain hands-on experience with:

* Static website hosting using Amazon S3
* Lambda development with Python
* API Gateway integrations
* SNS email notifications
* IAM permissions and security
* Event-driven serverless architectures
* AWS Free Tier best practices

These are common topics in AWS interviews and the AWS Certified Solutions Architect Associate exam.

---

# Suggested Enhancements

Once the base project is working, extend it further:

### Beginner

* Store events in DynamoDB
* Display upcoming events

### Intermediate

* Add Amazon Cognito authentication
* Build frontend using React

### Advanced

* Use Amazon SES for HTML emails
* Add CloudWatch monitoring
* Create CI/CD pipeline using GitHub Actions

---

# AWS Weekend Series Roadmap

### Project 1

✅ Event Announcement System

**Services:** S3, Lambda, SNS, API Gateway

### Project 2

CSV Data Pipeline

**Services:** S3, Lambda, Glue, QuickSight

### Project 3

Automated Receipt Processor

**Services:** Textract, SES, DynamoDB, Lambda

### Project 4

Serverless Cloud Dictionary

**Services:** Amplify, Lambda, API Gateway, DynamoDB

### Project 5

Two-Tier To-Do Application

**Services:** EC2, RDS, ALB, VPC

---

# Connect With Me

📺 YouTube: @techwithsaaqlain

💼 LinkedIn: linkedin.com/in/techwithsaaqlain

🐙 GitHub: github.com/techwithsaaqlain

📧 Email: [techwithsaaqlain@gmail.com](mailto:techwithsaaqlain@gmail.com)

---

If this project helped you, give it a ⭐ on GitHub, share it with your network, and tag me when you build your own version.

Happy Learning 🚀
