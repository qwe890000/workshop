---
title: "Chuẩn bị"
date: 2026-01-01
weight: 2
pre: " <b> 5.2. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> chuẩn bị đầy đủ tài khoản, công cụ và quyền cần thiết để thực hiện workshop mà không bị gián đoạn.

</div>

## Yêu cầu trước khi bắt đầu

### Tài khoản và quyền truy cập

- **AWS Account** đã đăng ký và có quyền tạo Lambda, API Gateway, S3, CloudFront
- **IAM user/role** có quyền cơ bản để làm việc với các dịch vụ AWS

### Công cụ trên máy local

- **AWS CLI v2** đã cài đặt và cấu hình credentials
- **Terraform >= 1.5.0** để quản lý hạ tầng dưới dạng code
- **Node.js >= 18.x** để chạy và build frontend/backend
- **Git** để clone source code
- **Code editor:** VS Code hoặc editor bạn thường dùng

### Source code

- Clone dự án LunaGenZ về máy
- Đảm bảo có đủ thư mục Frontend, Backend, script tạo PDF

<div style="background-color: #fff8e1; border-left: 4px solid #f39c12; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #2c3e50;">

<strong>Lưu ý:</strong> nếu bạn chưa cấu hình AWS CLI, hãy hoàn thành bước đó trước để tránh lỗi quyền trong các bước sau.

</div>

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết quả đạt được:</strong>
- Tài khoản AWS và công cụ đã sẵn sàng
- Source code đã có trên máy local
- Sẵn sàng bắt đầu với <a href="5.3-backend-lambda/" style="color: #1b5e20; font-weight: 600; text-decoration: none;">Backend Lambda</a>

</div>

</div>
