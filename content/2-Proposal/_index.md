---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy verbatim** for your report, including this warning.
{{% /notice %}}

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<h1 style="font-size: 2rem; font-weight: 800; margin-top: 2.5rem; margin-bottom: 0.75rem; color: #2c3e50;">LunaGenZ - Serverless Numerology Web Application</h1>
<p style="font-size: 1.25rem; font-weight: 500; color: #7f8c8d; margin-top: 0; margin-bottom: 2rem;">Automated Numerology Application System on AWS Serverless Platform</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">1. Project Overview</h2>

<p style="margin-bottom: 1rem;">LunaGenZ is a Numerology application platform built <strong>for Gen Z</strong>, allowing users to look up personalized numbers based on their birthdate and full name. The system automatically generates detailed PDF reports and sends them directly via email.</p>

<p style="margin-bottom: 1rem;">To ensure <strong>flexibility</strong>, <strong>stability</strong>, and <strong>cost optimization</strong> during the MVP phase, the platform uses 100% AWS Serverless architecture and an internal PDF generation solution instead of relying on third-party Generative AI services.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">2. Problem Statement & Solution</h2>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Current Problem</h3>

<p style="margin-bottom: 1rem;">The market offers many numerology and fortune-telling apps, but most require upfront payment or are not designed for a young audience such as Gen Z. <strong>Initially</strong>, the team planned to use Generative AI like Amazon Bedrock for personalized reports. However, integrating LLMs creates <strong>uncontrollable cost risks</strong> for an MVP and <strong>increases latency</strong>.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Technical Solution (Fallback Strategy)</h3>

<p style="margin-bottom: 1rem;">LunaGenZ decided to <strong>pivot</strong> to a robust internal PDF generation system. The solution uses a fully Serverless Event-Driven architecture:</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
  <thead style="background-color: #3498db; color: white;">
    <tr>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Component</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Technology</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Purpose</th>
    </tr>
  </thead>
  <tbody style="background-color: #f8f9fa;">
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Frontend</strong></td>
      <td style="padding: 0.875rem;">Next.js + AWS Amplify</td>
      <td style="padding: 0.875rem;">User interface</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>API Layer</strong></td>
      <td style="padding: 0.875rem;">Amazon API Gateway</td>
      <td style="padding: 0.875rem;">Receive HTTP requests</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Compute</strong></td>
      <td style="padding: 0.875rem;">AWS Lambda (Node.js)</td>
      <td style="padding: 0.875rem;">Process logic, generate PDF</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Database</strong></td>
      <td style="padding: 0.875rem;">Amazon DynamoDB</td>
      <td style="padding: 0.875rem;">Store request metadata</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Storage</strong></td>
      <td style="padding: 0.875rem;">Amazon S3</td>
      <td style="padding: 0.875rem;">Store PDF files</td>
    </tr>
    <tr style="background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Email</strong></td>
      <td style="padding: 0.875rem;">Amazon SES</td>
      <td style="padding: 0.875rem;">Send automated emails</td>
    </tr>
  </tbody>
</table>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">3. Benefits and Return on Investment</h2>

<p style="margin-bottom: 1rem;">The internal PDF generation strategy delivers core benefits:</p>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    <strong>$0 cost</strong> for third-party AI API calls
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    <strong>Fast response time</strong> because there is no LLM dependency
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    <strong>100% control</strong> over report output format
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    <strong>Automatic scaling</strong> when many users query at the same time
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    <strong>Near $0 initial cost</strong> thanks to the AWS Free Tier
  </li>
</ul>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">4. Solution Architecture</h2>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">AWS Services Used</h3>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
  <thead style="background-color: #3498db; color: white;">
    <tr>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Service</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Role</th>
    </tr>
  </thead>
  <tbody style="background-color: #f8f9fa;">
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>AWS Amplify</strong></td>
      <td style="padding: 0.875rem;">Hosting for the Next.js web application with automatic CI/CD</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Amazon API Gateway</strong></td>
      <td style="padding: 0.875rem;">Gateway to receive HTTP requests from the Frontend</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>AWS Lambda</strong></td>
      <td style="padding: 0.875rem;">Run Node.js functions for numerology calculation and PDF rendering</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Amazon DynamoDB</strong></td>
      <td style="padding: 0.875rem;">High-speed NoSQL database for storing search history</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Amazon S3</strong></td>
      <td style="padding: 0.875rem;">Object Storage for secure PDF report storage</td>
    </tr>
    <tr style="background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Amazon SES</strong></td>
      <td style="padding: 0.875rem;">Automated email service with PDF attachment</td>
    </tr>
  </tbody>
</table>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Workflow</h3>

<ol style="margin-bottom: 1.5rem; padding-left: 1.5rem;">
  <li style="margin-bottom: 0.5rem;">Customer enters Full Name and Birthdate on the Next.js interface</li>
  <li style="margin-bottom: 0.5rem;">Frontend sends data through Amazon API Gateway</li>
  <li style="margin-bottom: 0.5rem;">AWS Lambda Function receives the request and calculates personal numbers</li>
  <li style="margin-bottom: 0.5rem;">Lambda calls the PDF generation library to render the report</li>
  <li style="margin-bottom: 0.5rem;">Request payload is recorded in Amazon DynamoDB</li>
  <li style="margin-bottom: 0.5rem;">The generated PDF is uploaded to an Amazon S3 bucket</li>
  <li style="margin-bottom: 0.5rem;">Lambda calls Amazon SES to send the report email to the user</li>
</ol>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">5. Budget Estimation</h2>

<p style="margin-bottom: 1rem;">Because the system is fully Serverless, the estimated monthly maintenance cost during the first year is <strong>extremely low</strong> thanks to the AWS Free Tier:</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
  <thead style="background-color: #3498db; color: white;">
    <tr>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Service</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Free Tier Limit</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Cost</th>
    </tr>
  </thead>
  <tbody style="background-color: #f8f9fa;">
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>AWS Lambda</strong></td>
      <td style="padding: 0.875rem;">1 million requests/month</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Amazon API Gateway</strong></td>
      <td style="padding: 0.875rem;">1 million REST API calls/month</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Amazon DynamoDB</strong></td>
      <td style="padding: 0.875rem;">25GB storage, 25 WCU/RCU</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Amazon S3</strong></td>
      <td style="padding: 0.875rem;">5GB Standard storage</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Amazon SES</strong></td>
      <td style="padding: 0.875rem;">62,000 emails/month</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
    <tr style="background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>AWS Amplify</strong></td>
      <td style="padding: 0.875rem;">1000 build minutes/month, 5GB storage</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
  </tbody>
</table>

<div style="background-color: #e8f6f3; border-left: 4px solid #27ae60; padding: 1rem; margin-bottom: 1.5rem; border-radius: 4px;">
  <strong style="color: #27ae60;">Estimated Total Cost: ~$0/month</strong> during the initial phase
</div>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">6. Risk Assessment</h2>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Risk 1: Amazon SES Sandbox</h3>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem;">
  <tr style="background-color: #fff3cd; border-left: 4px solid #ffc107;">
    <td style="padding: 0.875rem;">
      <strong>Issue:</strong> Email sending capability of Amazon SES in Sandbox mode is limited
    </td>
  </tr>
  <tr style="background-color: #d4edda; border-left: 4px solid #28a745;">
    <td style="padding: 0.875rem;">
      <strong>Solution:</strong> Request AWS Support to exit Sandbox mode and verify the domain before public launch
    </td>
  </tr>
</table>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Risk 2: Lambda Cold Start</h3>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem;">
  <tr style="background-color: #fff3cd; border-left: 4px solid #ffc107;">
    <td style="padding: 0.875rem;">
      <strong>Issue:</strong> AWS Lambda cold start delays when there is no recent traffic, slowing PDF generation
    </td>
  </tr>
  <tr style="background-color: #d4edda; border-left: 4px solid #28a745;">
    <td style="padding: 0.875rem;">
      <strong>Solution:</strong> Optimize Node.js code, use lightweight PDF libraries, and consider Provisioned Concurrency if needed during scaling
    </td>
  </tr>
</table>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">7. Expected Outcomes</h2>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Complete Serverless platform with near $0 operating cost
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    System automatically scales when traffic is high
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    PDF reports are generated and emailed within seconds
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Gen Z-friendly interface
  </li>
</ul>

</div>
