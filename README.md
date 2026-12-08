# Hello CDK: Lambda + API Gateway

[![CI](https://github.com/DulajDil/AWS_CDK_Deployments/actions/workflows/ci.yml/badge.svg)](https://github.com/DulajDil/AWS_CDK_Deployments/actions/workflows/ci.yml)

A small AWS CDK app that deploys a "Hello, world" API: one TypeScript Lambda behind API Gateway. A clean starting point for serverless APIs.

**Built with:** AWS CDK · Lambda (Node.js 20) · API Gateway · TypeScript · Jest

---

## How it works

```mermaid
flowchart LR
    Client -->|HTTP request| API[API Gateway<br/>stage: dev]
    API --> Lambda[Lambda<br/>lambda/index.ts]
    Lambda -->|JSON response| Client
```

Every request returns:

```json
{ "message": "Hello, world", "timestamp": "2026-02-05T11:25:35.489Z", "path": "/" }
```

---

## Deploy

You need Node.js 20+ and the AWS CLI with a profile.

```bash
npm install
export AWS_PROFILE=your-profile

npx cdk bootstrap   # first time only
npx cdk deploy
```

The API URL is printed when the deploy finishes. Try it:

```bash
curl https://<api-id>.execute-api.<region>.amazonaws.com/dev/
```

---

## Project layout

```
bin/      CDK app entry point
lib/      the stack (Lambda + API Gateway)
lambda/   the Lambda handler
test/     Jest snapshot test
```

## Test

```bash
npm test
```

## Remove

```bash
npx cdk destroy
```
