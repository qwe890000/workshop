---
title: "Create Lambda Function"
date: 2026-01-01
weight: 3
pre: " <b> 5.3.1. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

**Objective:** create a Lambda function to handle numerology logic, package the required metrics, and return a clearly structured JSON result.

</div>

## Overview

The Calculation Lambda is the core logic processor for LunaGenZ. At this stage, you will create an IAM role, write calculation code, deploy it, and verify with a test event.

## Main Steps

### 1. Create IAM Role

Create a role for Lambda with basic permissions to write logs. If Lambda needs to read/write S3 later, add an inline policy for the corresponding bucket.

### 2. Create Lambda Function

Create a function with Node.js 20.x runtime, x86_64 architecture, and attach the newly created role. Use a clear name such as `LunaGenZ-Calculation`.

### 3. Write Calculation Code

Replace the default code with a handler that accepts `name` and `birthdate`, then calculates:
- Life Path Number
- Expression Number
- Soul Urge Number
- Personality Number
- Birthday Number
- Corresponding interpretations

### 4. Test Lambda

Create a test event, for example:

```json
{
  "body": "{\"name\": \"John Smith\", \"birthdate\": \"1990-05-15\"}"
}
```

If successful, you will receive a response JSON with `statusCode: 200` and a `data` object.

### 5. Advanced Options

- Add environment variables for log level and name length limits
- Add CloudWatch alarms if you want to track errors
- Optimize memory/timeout if needed

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

**Achievement:**
- Lambda can now calculate numerology metrics
- Test event succeeded
- API Gateway can call this Lambda in the next step

</div>

</div>
