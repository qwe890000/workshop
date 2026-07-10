---
title: "Workshop"
weight: 5
chapter: true
pre: " <b> 5. </b> "
---

# Deploy LunaGenZ Serverless

## Deployment Order

This workshop guides you through deploying **LunaGenZ** - a Numerology application - on AWS Serverless architecture.

To deploy successfully, follow these steps in order:

| Step | Section | Description |
|------|---------|-------------|
| 1 | **5.1 - Overview** | Understand the overall architecture |
| 2 | **5.2 - Prerequisites** | Prepare AWS account and tools |
| 3 | **5.3 - Backend (Lambda)** | Deploy Lambda for numerology calculation |
| 4 | **5.4 - Backend (API Gateway)** | Create REST API endpoint |
| 5 | **5.5 - Create PDF Report** | Lambda auto-generates PDF |
| 6 | **5.6 - Frontend (S3)** | Deploy Frontend to S3 |
| 7 | **5.7 - Frontend (CloudFront)** | Global content distribution |
| 8 | **5.8 - Cleanup** | Clean up resources |

## Detailed Deployment Flow

```
Prerequisites
     ↓
[BACKEND]
Lambda (Calculation) → API Gateway → Lambda (PDF)
     ↓
[FRONTEND]
S3 Hosting → CloudFront CDN
     ↓
Cleanup
```

## Architecture Diagram

![LunaGenZ Architecture](/images/lunagenz-architecture.svg)

## Step-by-Step Details

### Step 1-2: Preparation
- Create AWS account (if not already)
- Install AWS CLI and configure credentials
- Prepare frontend and backend code

### Step 3-5: Serverless Backend
- **5.3.1 - Create Lambda Function**: Write Lambda function to calculate numerology indices (license plate, birthdate, name)
- **5.3.2 - Configure API Gateway**: Create REST API for frontend to call Lambda
- **5.4 - Create PDF Report**: Write Lambda function using PDF generation library

### Step 6-7: Frontend Hosting
- **5.5.1 - S3 Hosting**: Upload static files to S3 bucket, enable static website hosting
- **5.5.2 - CloudFront CDN**: Create CloudFront distribution for global high-speed content delivery

### Step 8: Cleanup
- Delete created resources to avoid charges

## Technologies Used

| Service | Purpose |
|---------|---------|
| **Amazon S3** | Static website storage |
| **CloudFront** | Global CDN |
| **AWS Lambda** | Serverless compute (Backend) |
| **API Gateway** | REST API endpoint |
| **CloudWatch** | Monitoring & Logging |

## Estimated Time

| Section | Time |
|---------|------|
| Preparation | 15-20 minutes |
| Backend (Lambda + API) | 30-45 minutes |
| Lambda PDF Generator | 15-20 minutes |
| S3 + CloudFront | 20-30 minutes |
| **Total** | **~1.5 - 2 hours** |

## Next Step

Go to **Overview** section to understand the overall application architecture.
