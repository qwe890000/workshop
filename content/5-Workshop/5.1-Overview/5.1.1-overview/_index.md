---
title: "Overview"
weight: 1
chapter: true
pre: " <b> 5.1. </b> "
---

# Overview

## Introduction to LunaGenZ

LunaGenZ is a Numerology application designed to compute and generate detailed personal numerology reports. The entire application is built on an **AWS Serverless architecture** to ensure high availability, scalability, and cost optimization.

## Architecture Overview

In this workshop, you will deploy the following main components:

### 1. Frontend (Amazon S3 & CloudFront)
A static user interface built with HTML/CSS/JS or a framework. It is hosted on S3 and distributed globally via CloudFront.

### 2. Backend (Amazon API Gateway & AWS Lambda)
Core numerology logic is processed by AWS Lambda functions, safely triggered through API Gateway.

### 3. PDF Report Generation (AWS Lambda)
A dedicated serverless function automatically compiles calculation results into a downloadable PDF report.

## Architecture Diagram

![LunaGenZ Architecture](/images/lunagenz-architecture.svg)

## Workflow

1. **User** accesses the website via **CloudFront**
2. **CloudFront** delivers content from the **S3 bucket**
3. User enters information (Full Name, Date of Birth)
4. **Frontend** sends a request to **API Gateway**
5. **API Gateway** triggers the **Lambda Function**
6. **Lambda** calculates and returns the result
7. When needed, the **Lambda PDF Generator** creates a PDF report

## What Will You Build?

By the end of this workshop, you will have a complete Serverless application running on AWS, including a Frontend interface, Backend numerology processing logic, and automated PDF report generation.

---

## Next Steps

Move on to the **Prerequisites** section to get started.
