---
title: "Workshop"
date: 2026-01-01
weight: 5
chapter: false
pre: " 5. "
---
{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy it verbatim** for your report, including this warning.
{{% /notice %}}

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Lab Goal:</strong> Deploy the LunaGenZ system from Frontend to Backend, automatically generate numerology PDF reports, and deploy to production using S3 + CloudFront on AWS.

</div>

## Architecture Diagram

<div style="text-align: left; margin: 1.5rem 0; padding: 0.75rem; background-color: #f8f9fa; border-radius: 8px; border: 1px solid #e9ecef;">
  <img src="/images/lunagenz-architecture.svg" alt="LunaGenZ Architecture" style="max-width: 100%; height: auto; border-radius: 6px;" />
</div>

<div style="background-color: #f8f9fa; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.25rem 0; color: #2c3e50;">

The system includes: Next.js/AWS Amplify frontend, API Gateway, Lambda numerology calculation, DynamoDB metadata storage, S3 PDF report storage, SES automatic email, and CloudFront content delivery.

</div>

## Main Content

### 1. Overview
Overview of LunaGenZ, AWS Serverless architecture, main workflow and what you will build after the workshop.

### 2. Prerequisites
Required tools: AWS account, AWS CLI, Terraform, Node.js and basic Serverless knowledge.

### 3. Backend (Lambda + API Gateway)
Create Lambda, configure API Gateway, enable CORS, deploy API and integrate with Frontend.

### 4. PDF Report
Create Lambda generator, render reports from numerology metrics, store in S3 and return URL.

### 5. Hosting Frontend
Deploy Frontend to S3/Amplify, configure CloudFront, HTTPS, DNS and SPA rewrite.

### 6. Cleanup
Delete resources in the correct order to avoid unexpected charges.

<div style="background-color: #fff8e1; border-left: 4px solid #f39c12; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #2c3e50;">

<strong>Note:</strong> if you want a quick read, start from <a href="5.2-prerequisites/" style="color: #2980b9; font-weight: 600; text-decoration: none;">Prerequisites</a>, then follow each step in order: 5.3 → 5.4 → 5.5 → 5.6.

</div>

</div>

## Events Participated

### Event 1 – FCAJ Community Day

**Date:** 23/05/2026  
**Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City  
**Role:** Attendee

The **FCAJ Community Day** focused on Technology, Cloud, DevOps and Platform Engineering topics, helping attendees update their professional thinking and hands-on skills.

### Event 2 – Meeting 30/5

**Date:** 30/5/2026  
**Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City  
**Role:** Attendee

The **Meeting 30/5** offered diverse perspectives on DevOps, AWS, soft skills and how to build meaningful technology products.
