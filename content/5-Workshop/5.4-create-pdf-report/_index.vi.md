---
title: "Tạo báo cáo PDF"
date: 2026-01-01
weight: 4
pre: " <b> 5.4. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> thêm khả năng sinh báo cáo PDF từ kết quả thần số học, lưu lên S3 và trả link tải cho người dùng.

</div>

## Tổng quan

Phần này hướng dẫn bạn tạo Lambda chuyên dụng để render template báo cáo, tạo PDF và upload lên S3. Đây là bước giúp workshop có sản phẩm cuối cụ thể và thực tế hơn.

## Luồng xử lý

<div style="background-color: #f8f9fa; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.25rem 0; color: #2c3e50;">

1. Nhận dữ liệu thần số học từ backend
2. Render template HTML báo cáo
3. Chuyển HTML thành PDF
4. Upload PDF lên S3
5. Trả URL tải về cho Frontend

</div>

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết quả đạt được:</strong>
- Lambda PDF Generator đã tạo được báo cáo
- Báo cáo được lưu trên S3
- Người dùng có thể nhận được link tải PDF

</div>

</div>
