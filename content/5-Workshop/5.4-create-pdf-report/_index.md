---
title: "Create PDF Report"
date: 2026-01-01
weight: 4
pre: " <b> 5.4. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

**Objective:** add the ability to generate a PDF report from numerology results, save it to S3, and return a download link to the user.

</div>

## Overview

This section guides you to create a dedicated Lambda function to render the report template, generate a PDF, and upload it to S3. This step makes the workshop deliver a concrete and practical final product.

## Processing Flow

<div style="background-color: #f8f9fa; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.25rem 0; color: #2c3e50;">

1. Receive numerology data from the backend
2. Render the HTML report template
3. Convert HTML to PDF
4. Upload PDF to S3
5. Return download URL to the Frontend

</div>

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

**Achievement:**
- Lambda PDF Generator successfully created the report
- Report was saved on S3
- Users can receive the PDF download link

</div>

</div>
