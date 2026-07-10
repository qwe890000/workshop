---
title: "Configure API Gateway"
weight: 4
chapter: true
pre: " <b> 5.3.2. </b> "
---

# Configure API Gateway

## Introduction

To allow Frontend to call the Lambda function, you need to set up API Gateway.

## Create API Gateway

### Step 1: Create REST API
- Access **API Gateway** in AWS Console
- Select **Create API**
- Choose **REST API** and click **Build**
- API name: `LunaGenZ-API`
- Select **Create API**

### Step 2: Create Resource
- Select **Actions** → **Create Resource**
- Resource name: `/calculate`
- Select **Create Resource**

### Step 3: Create POST Method
- Select the `/calculate` resource
- Select **Actions** → **Create Method**
- Select **POST** from dropdown
- Check **Use Lambda Proxy integration**
- Enter Lambda function name: `LunaGenZ-Calculation`
- Select **Save**

### Step 4: Enable CORS
- Select **Actions** → **Enable CORS**
- Click **Enable CORS and replace existing CORS headers**
- This allows Frontend to send requests to the API without cross-origin errors

### Step 5: Deploy API
- Select **Actions** → **Deploy API**
- Select **[New Stage]**
- Stage name: `prod`
- Click **Deploy**
- Save the **Invoke URL** (e.g., `https://abc123.execute-api.ap-southeast-1.amazonaws.com/prod/calculate`)

## Test API

```bash
# Test calculation endpoint
curl -X POST https://<api-id>.execute-api.ap-southeast-1.amazonaws.com/prod/calculate \
  -H "Content-Type: application/json" \
  -d '{"name": "John Doe", "birthdate": "1990-01-15"}'
```

---

## Next Steps

Proceed to **Create PDF Function** to set up automatic PDF report generation.
