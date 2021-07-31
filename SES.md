Simple email service

Scalable and highly availble email: Designed to help maarketing teams and application developers send marketing, notification, and transactional emails to their customer using pay as you go model
Send and REceive emails: Can also be used to receive emails with incoming mails delivered to an s3 bucket
Trigger lambda and SNS: Incoming emails can be used to trigger Lambda functions and SNS notifications
Automated Emails for ex: Notification that there is a new post in a discussion you moderate for ex Online purchases: purchase confirmations, shipping notifications and order status updates Marketing Emails: Marketing communications, advertisements, newsletters, special offers, new products and Black Friday specials

SES: Email messaging service Can trigger a lambda function or SNS notification Can be used for both incoming and outgoing email An email address is all tht is required to start sending messages for email only

SNS: Pub/Sub messaging service; formats include SMS, HTTP, SQS, email can trigger a Lambda function Can fanout messages to a large number of recipients (replicate and push messages to multiple endpoints and formats) Consumers must subsrcribe to a topic to receive the notifications no used for receiving notifications