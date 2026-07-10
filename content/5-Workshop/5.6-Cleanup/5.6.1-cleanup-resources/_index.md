---
title: "Cleanup Resources"
date: 2026-01-01
weight: 6
pre: " <b> 5.6.1. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

**Objective:** delete all AWS resources created in the workshop, following the correct order to avoid dependency errors and additional charges after completion.

</div>

## Overview

You will delete resources from the most dependent services to the least: CloudFront, API Gateway, Lambda, S3 buckets, and IAM roles.

## Main Steps

### 1. Delete CloudFront Distribution

Disable the distribution first, wait until it becomes **Disabled**, then delete the distribution.

### 2. Delete API Gateway

Select the deployed API and delete it, including the stage and related resources.

### 3. Delete Lambda Functions

Delete the created Lambda functions. If there are Lambda Layers, delete them before or after no functions reference them.

### 4. Delete S3 Buckets

Empty each bucket before deletion to avoid "bucket not empty" errors.

### 5. Delete IAM Roles and Policies

Delete any custom roles and policies created specifically for this workshop.

## Confirmation

Re-check the following services to ensure no excess resources remain:
- Lambda functions
- API Gateways
- S3 buckets
- CloudFront distributions
- IAM roles

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

**Closing Note:** this submission is from our internship group. We sincerely thank the company for taking the time to follow up and for your valuable feedback.

</div>

</div>
