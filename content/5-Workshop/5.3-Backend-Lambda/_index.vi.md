---
title: "Backend Lambda"
date: 2026-01-01
weight: 3
pre: " <b> 5.3. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> tạo backend Serverless xử lý logic thần số học, public API cho Frontend gọi, và đảm bảo CORS hoạt động ổn định.

</div>

## Tổng quan

Phần này hướng dẫn bạn tạo backend bằng AWS Lambda và API Gateway. Bạn sẽ có một endpoint `/calculate` có thể nhận thông tin người dùng, tính toán các chỉ số thần số học và trả kết quả JSON.

## Thứ tự thực hiện

<div style="background-color: #f8f9fa; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.25rem 0; color: #2c3e50;">

1. **5.3.1 - Tạo Lambda Function** - viết hàm tính toán Life Path, Expression, Soul Urge, Personality, Birthday
2. **5.3.2 - Cấu hình API Gateway** - tạo REST API, bật CORS, deploy stage và lấy Invoke URL

</div>

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết quả đạt được:</strong>
- Lambda `LunaGenZ-Calculation` đã chạy thử thành công
- API Gateway endpoint công khai
- Frontend có thể gọi API nhận JSON kết quả thần số học

</div>

</div>
