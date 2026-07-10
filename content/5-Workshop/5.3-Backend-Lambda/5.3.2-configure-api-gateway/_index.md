---
title: "Configure API Gateway"
date: 2026-01-01
weight: 4
pre: " <b> 5.3.2. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

**Objective:** create a public REST API for the Frontend to call Lambda, enable full CORS support, and obtain the endpoint URL for integration.

</div>

## Overview

API Gateway is the main entry point of the system. At this stage, you will create an API, a `/calculate` resource, a POST method, enable CORS, deploy a stage, and record the Invoke URL for the Frontend.

## Main Steps

### 1. Create REST API

Create a REST API Gateway with Regional endpoint type, and name it `LunaGenZ-API`.

### 2. Create Resource

Create a `/calculate` resource and enable CORS while creating the resource.

### 3. Create POST Method

Add the POST method, select Lambda proxy integration, and attach `LunaGenZ-Calculation`. Re-enable CORS for the method if necessary.

### 4. Deploy API

Create a `prod` stage, deploy the API, and record the Invoke URL. You will use this URL in the Frontend.

### 5. Update Frontend

Add `API_URL` to the Frontend configuration and write a function to call the API and receive the JSON result.

### 6. Test API

Verify with curl, Postman, or browser to ensure the API returns the correct JSON structure.

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

**Achievement:**
- API Gateway REST API is deployed
- Public endpoint is working
- Frontend can successfully call the backend

</div>

</div>
