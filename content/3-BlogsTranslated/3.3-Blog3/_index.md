---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---
{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy verbatim** for your report, including this warning.
{{% /notice %}}

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Building LunaGENZ – A Personalized Numerology System on Serverless AWS with Generative AI</h2>

<p style="margin-bottom: 1rem;">After a period of self-study, our team started our final graduation project: LunaGENZ – a system that uses AI to interpret personalized numerology.</p>

<p style="margin-bottom: 1rem;">I am writing this post not to show off, but to document the architecture decisions and the mistakes we encountered along the way. I hope it will be useful for anyone working on a similar project, and I welcome feedback from experienced mentors to help the team improve.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">1. Why We Chose Serverless Architecture</h2>

<p style="margin-bottom: 1rem;">The initial goal was to avoid managing servers and keep costs suitable for a student project without stable revenue. The team chose:</p>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Frontend: Next.js deployed via AWS Amplify
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Backend: API Gateway + AWS Lambda
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Database: Amazon DynamoDB (On-demand mode)
  </li>
</ul>

<p style="margin-bottom: 1.5rem;">The pay-per-use model keeps infrastructure costs very low during testing, which fits a product without real users. This approach matched our specific needs at this stage, though we recognize serverless also involves trade-offs as traffic grows.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">2. Timeout Issues and How We Solved Them with Amazon SQS</h2>

<p style="margin-bottom: 1rem;">Initially, the system called AI to generate content and export a PDF in the same request. Because these steps take time, the system repeatedly hit timeout errors due to the API Gateway's 29-second limit.</p>

<p style="margin-bottom: 1rem;">Our solution was to split the workflow using Amazon SQS. The user request only pushes a message to the queue and returns a "processing" response. A separate background Lambda picks up the message, calls AI, generates the PDF, and sends it to the user's email via Amazon SES. This removes the timeout issue and reduces data loss risk when errors occur.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">3. Choosing the AI Model</h2>

<p style="margin-bottom: 1rem;">We used Claude 3 Haiku through Amazon Bedrock instead of larger models. The reason is simple: our Vietnamese numerology interpretation task does not require complex reasoning, so a smaller, faster, lower-cost model is a more reasonable choice than using the strongest available model.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">4. Security and CI/CD</h2>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    The payment flow was separated into its own Webhook Handler, independent from the AI interpretation flow.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Sensitive keys are stored in AWS Secrets Manager instead of being hardcoded.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    The entire frontend and backend are automatically deployed through GitLab CI/CD. Errors and performance are monitored with CloudWatch.
  </li>
</ul>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Key Takeaways</h2>

<p style="margin-bottom: 1rem;">This was the first time the team applied serverless architecture at this scale, so there are still many areas to optimize. For example, error handling when the background Lambda fails, and cost control at real traffic scale are still open challenges we have not fully tested yet.</p>

<p style="margin-bottom: 0;">Since this is also the first project involving external stakeholders, we know there are still many mistakes. We really appreciate everyone who took the time to read this post, and we welcome suggestions to help us improve.</p>

</div>
