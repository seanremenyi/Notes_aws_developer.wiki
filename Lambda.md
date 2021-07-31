Serverless Compute Run your code in AWS without provisioning any servers Labda takes care of everything required to run your code, including the runtime environment Supported Languages Java, Go, PowerShell, Noda.js, C#, Python and Ruby Upload your code to lambda and you are good to go. Enterprise Features. Auto-scaling and high availability are already baked-in to the Lambda service

You are charged based on the number of requests, their duration and the amount of memory used by your lambda function

Requests first 1 million requests per month are free then $0.20 per month per 1 million requests
Duration You are charged in millisecond increments The price depends on the amount of memory you allocate to your lambda function
Price per GB-second $0.00001667 per GB-second a function that uses 512 MB and runs for 100ms 0.5Gbx 0.1 s = 0.05 GB-s, we would be charged $0.0000000083 first 400,000GBs per month are free
Event driven architecture

Event driven Lambda functions can be automatically triggered by other AWS services or called directly from any web or mobile app
Triggered by events These events could be changes made to data in an s3 bucket, or Dynamodb table
Triggered by User Requests. You can use API Gateway to configure an HTTP endpoint allowing you to trigger your function at any time using an HTTP request
AWS services that can invoke Lambda functions. dynamoDB, Kinesis, SQS, Application Load Balancer, Api gateway, Alexa, Cloudfront, S3, SNS, SES, Cloudformation, CloudWatch, CodeComomit, CodePipeline

Extremely cost effective Pay only when your code executes Continuous Scaling Lambda scales automatically Event Driven Lambda functions are triggered by an event or action Independent Lambda functions are independent. Each event will trigger a single function it is Serverless technology know triggers