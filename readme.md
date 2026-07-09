# AWS Bedrock Code Generation Project

A simple serverless code generation project built as part of the **Zero To Mastery – Build AI Apps with AWS Bedrock** course.

This project exposes an API endpoint using **Amazon API Gateway**, triggers an **AWS Lambda** function, calls an **Anthropic Claude model through Amazon Bedrock**, and saves the generated code output into an **Amazon S3 bucket**.

## Architecture

![Architecture Diagram](./architecture.png)

## What This Project Does

The flow is simple:

1. A user sends a code generation request to an API Gateway HTTP endpoint.
2. API Gateway triggers the Lambda function.
3. Lambda reads the user request from the event body.
4. Lambda sends a prompt to Anthropic Claude through Amazon Bedrock.
5. Bedrock returns generated code.
6. Lambda saves the generated code into an S3 bucket.
7. The API returns a success response.
