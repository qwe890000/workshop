---
title: "Deploy Frontend on S3"
date: 2026-01-01
weight: 5
pre: " <b> 5.5.1. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

**Objective:** store Frontend files on S3, enable static website hosting, and grant appropriate access so CloudFront or users can open the site.

</div>

## Overview

You will create an S3 bucket, upload Frontend files, enable static website hosting, and configure a bucket policy to serve static content.

## Main Steps

### 1. Create S3 Bucket

Create a bucket with an appropriate name, choose a region, and keep default initial settings.

### 2. Enable Static Website Hosting

Enable Static website hosting, and set the index document and error document.

### 3. Upload Frontend Files

Upload `index.html`, `styles.css`, `app.js`, and any required assets to the bucket.

### 4. Configure Bucket Policy

Turn off block public access if direct access is needed, then add a bucket policy allowing `s3:GetObject`.

### 5. Verify

Open the static website endpoint to confirm the Frontend page is displayed correctly.

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

**Achievement:**
- S3 bucket contains all Frontend files
- Static website is accessible
- Ready for CloudFront integration in the next step

</div>

</div>
