# Decoupled Microservices Architecture Using SNS & SQS

## 📖 Project Summary

This project demonstrates how to improve availability and fault tolerance by decoupling application components using Amazon SNS and Amazon SQS.

A message producer publishes events to an SNS topic, which fans out messages to multiple subscribers including SQS queues, Lambda functions, HTTP endpoints, and streaming services.

Dead Letter Queues (DLQ) are implemented for failure handling.

---

## 🏗 Architecture Diagram

![Architecture](architecture-diagram.png)

---

## 🧱 AWS Services Used

- Amazon SNS
- Amazon SQS
- AWS Lambda
- Amazon Kinesis Data Firehose
- IAM

---

## 🚀 Architecture Overview

1. Message producer sends event to SNS topic.
2. SNS fans out message to:
   - SQS Queue #1
   - SQS Queue #2
   - AWS Lambda
   - HTTP endpoint
   - Kinesis Firehose
3. Each consumer processes message independently.
4. Failed messages are routed to a Dead Letter Queue.

---

## 🔑 Key Design Principles

- Loose coupling
- Asynchronous communication
- Fault isolation
- Horizontal scalability
- Retry & failure handling