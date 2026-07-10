---
title: "Triển khai Frontend"
date: 2026-01-01
weight: 5
pre: " <b> 5.5. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> đưa giao diện người dùng lên AWS, phân phối nội dung toàn cầu qua CloudFront và đảm bảo Frontend kết nối được Backend.

</div>

## Tổng quan

Phần này hướng dẫn bạn upload Frontend lên S3/Amplify, cấu hình CloudFront, HTTPS, DNS và rewrite rule cho SPA routing.

## Thứ tự thực hiện

<div style="background-color: #f8f9fa; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.25rem 0; color: #2c3e50;">

1. **5.5.1 - S3 Hosting** - tạo bucket, upload file, bật static website hosting và bucket policy
2. **5.5.2 - CloudFront CDN** - tạo distribution, gắn origin S3, bật HTTPS và kiểm tra truy cập

</div>

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết quả đạt được:</strong>
- Frontend đã có thể truy cập công khai
- Nội dung được phân phối qua CDN
- Người dùng cuối có thể gọi được backend qua giao diện

</div>

</div>
