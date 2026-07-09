# AWS for SDETs

Senior SDETs do not need to be cloud architects, but they should understand enough AWS to test cloud-hosted systems, debug failures, and automate environment workflows.

## Useful AWS Services

Common services in test environments:

- EC2 for virtual machines.
- S3 for object storage.
- RDS for managed relational databases.
- DynamoDB for NoSQL storage.
- Lambda for serverless functions.
- API Gateway for API endpoints.
- ECS or EKS for container workloads.
- CloudWatch for logs and metrics.
- IAM for identity and access management.
- SQS and SNS for messaging.

## Testing Considerations

Cloud testing often involves configuration, permissions, queues, eventual consistency, and observability. A test may pass locally but fail in cloud because of IAM permissions, network rules, missing environment variables, or asynchronous processing.

## IAM

IAM controls access. Least privilege is important for test automation credentials. Test users and roles should have only the permissions required for the tests.

## Observability

CloudWatch logs and metrics help SDETs diagnose failures. For asynchronous systems, tests may need polling with timeout instead of immediate assertions.

## Interview Summary

A senior SDET should understand the AWS services used by the application, validate cloud integrations, use logs and metrics for debugging, and keep automation credentials secure.
