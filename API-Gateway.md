application programming Interface We use APIs to interact with web applications and applications use APIs to communicate with each other API gateway

Ability to publish, maintain and monitor APIs API gateway is a service which allows you to publish, maintain, monitor and secure APIs at any scale
A Front Door An API is like a front door for applications to access data, business logic, or functionality from your backend services, e.g. applications running on ec@, Lambda
Supported API types RESTful APIs are optimized for stateless, serverless workloads Websocket APIs are for real-time, two-way, stateful communication e.g., chat apps
Can rollback to previous deployment by selecting a stage that has the last verion of your deployment
Restful Apis REpresentational State Trnsfer Optimized for serverless and web applications Stateless : Nothing is persisted in the application or the API support JSON (a notation language that uses key-value pairs)

API gateway provides a single endpoint for all client traffic interacting with the bakend of your application

it allows you to connect to applications running on Lambda, EC2 or elastic beanstalk and services like DynaoDB and Kinesis

Supports Multiple Endpoints and targets Send each API Endpoint to a different target

Supports multiple versions Allows you to maintain multiple versions of your API so you can have different versions for your dev, testing and prod environments

Serverless :So cost effective and scalable Cloudwatch: API Gateway logs API calls, latencies and error rates to CloudWatch Throttling: API Gateway helps to manage traffic with throttling so that backend operations can withstand traffic spike and denial of service attacks

Importing APIs in API Gateway

Importing API Definition files. You can use API Gateway Import API feature to import an API using a definition file
Supported PRotocols. OpenAPI, formerly known as swagger, is supported
Create New and Update Existing APIs. You can use an OpenAPI definition file to create a new API or update an existing API Legacy Protocol For example SOAP (Simple Object Access Protocol) which returns response in XML format instead of JSON, is a legacy protocol You can congifure API gateway as a SOAP web service passthrough You can also use API Gateway transform the XML response to JSON
API Gateway Cachine

Caches your endpoint response. This reduces the number of calls made to your endpoint and can also improve the latency for requests to your to your API
TTL. When you eneable caching, API Gateway caches responses from your endpoint for a specified time-to-live (TTL) period in seconds. The default is 300 seconds
API Gateway Returns the cached response. API gateway then responds to new requests by looking up the response from the cache, instead of making a new request to your application.
API Gateway can help you improve the performance of your APIs, and the latency your end users experience, by caching the output of the API call to avoid your backend application every time

API Gateway Account Level Throttling. The purpose of API Gateway throttling is to prevent your API from being overwhelmed by too many requests. Default limits. By default, API Gateway limits the steady-state requests to 10,000 requests per second, per region Concurrent Requests. The maximm concurrent requests is 5,000 requests across all APIs, per region. You can request an increase on these limits 429 error. If you exceed 10,000 requests per second or 5,000 concurrent requests, you will receive a 429 TooManyRequests error message example. 10,000 requests in the first ms API Gateway will serve 5,000 of those requests immediately It throttles the rest within the one-second period Amazon API Gateway throttles requests to your API using the token bucket algorithm, where a token counts for a request. You can enable usage plans to restrict client request submissions to within specified request rates and quotas. This restricts the overall request submissions so that they don't go significantly past the account-level throttling limits in a Region. Amazon API Gateway provides Per-client throttling limits that are applied to clients that use API keys associated with your usage policy as client identifier.