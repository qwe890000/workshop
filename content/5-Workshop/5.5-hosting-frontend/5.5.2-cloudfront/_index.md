---
title: "CloudFront CDN"
date: 2026-01-01
weight: 7
pre: " <b> 5.5.2. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

**Objective:** distribute Frontend content globally with low latency, default HTTPS, and efficient caching.

</div>

## Overview

CloudFront helps users access the Frontend faster through edge locations. You will create a distribution, set the S3 bucket as the origin, configure HTTPS, and verify the distribution URL.

## Main Steps

### 1. Create CloudFront Distribution

Create a new distribution, choose the Frontend S3 bucket as the origin, and configure cache behavior suitable for static content.

### 2. Configure HTTPS and Caching

Set viewer protocol policy, cache policy, and TTLs according to your content type.

### 3. Update S3 Bucket Policy

Allow CloudFront to access S3 using an `AWS:SourceArn` condition, and restrict direct public access if needed.

### 4. Verify

Open the CloudFront URL and confirm the Frontend works and resources are cached correctly.

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

**Achievement:**
- Frontend is delivered through a CDN
- Access is stable and faster
- Ready for cleanup if needed

</div>

</div>
