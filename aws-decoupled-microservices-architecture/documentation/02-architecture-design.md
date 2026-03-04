# Architecture Design

## Producer Layer

- Application publishes message to SNS topic.

## Messaging Layer

- SNS handles fan-out to multiple subscribers.

## Consumer Layer

- Multiple SQS queues
- Lambda function
- HTTP endpoint
- Streaming service

Each consumer operates independently.