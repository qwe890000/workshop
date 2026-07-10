---
title: "Create PDF Function"
date: 2026-01-01
weight: 5
pre: " <b> 5.4.1. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

**Objective:** create a dedicated Lambda function that receives numerology data, renders a report, and outputs a downloadable PDF.

</div>

## Overview

This Lambda focuses on a single task: generating a PDF report from calculated numerology data. You will write an HTML template, create a PDF, and upload it to S3.

## Main Steps

### 1. Create Lambda Function

Create a `LunaGenZ-PDFGenerator` function, choosing a runtime suitable for your PDF generation approach.

### 2. Configure Layer if needed

If you use libraries sensitive to the Lambda environment, package them as a layer or bundle them with the function.

### 3. Write PDF Rendering Code

- Create an HTML template based on numerology metrics
- Convert HTML to PDF
- Upload PDF to S3
- Return download URL

### 4. Verify Result

Send sample data to Lambda and verify that the PDF has been uploaded to the correct bucket and is accessible.

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

**Achievement:**
- PDF report is automatically generated
- File is stored on S3
- Users receive the PDF download link

</div>

</div>
