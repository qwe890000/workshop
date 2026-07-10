---
title: "Deploy Frontend"
date: 2026-01-01
weight: 5
pre: " <b> 5.5. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

**Objective:** bring the user interface onto AWS, distribute content globally through CloudFront, and ensure the Frontend can connect to the Backend.

</div>

## Overview

This section guides you through uploading the Frontend to S3/Amplify, configuring CloudFront, HTTPS, DNS, and rewrite rules for SPA routing.

## Order of Execution

<div style="background-color: #f8f9fa; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.25rem 0; color: #2c3e50;">

1. **5.5.1 - S3 Hosting** - create bucket, upload files, enable static website hosting and bucket policy
2. **5.5.2 - CloudFront CDN** - create distribution, attach S3 origin, enable HTTPS, and verify access

</div>

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

**Achievement:**
- Frontend is publicly accessible
- Content is distributed through a CDN
- End users can call the backend through the interface

</div>

</div>
