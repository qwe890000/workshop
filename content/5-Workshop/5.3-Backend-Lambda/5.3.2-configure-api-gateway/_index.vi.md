---
title: "Cấu hình API Gateway"
date: 2026-01-01
weight: 4
pre: " <b> 5.3.2. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> tạo REST API công khai để Frontend gọi Lambda, bật CORS đầy đủ và lấy endpoint URL để tích hợp.

</div>

## Tổng quan

API Gateway là điểm vào chính của hệ thống. Ở bước này, bạn sẽ tạo API, resource `/calculate`, method POST, bật CORS, deploy stage và lấy Invoke URL cho Frontend.

## Các bước chính

### 1. Tạo REST API

Tạo API Gateway kiểu REST API, endpoint type Regional, đặt tên `LunaGenZ-API`.

### 2. Tạo Resource

Tạo resource `/calculate`, bật CORS khi tạo resource.

### 3. Tạo Method POST

Thêm POST method, chọn Lambda proxy integration, gắn `LunaGenZ-Calculation`. Bật lại CORS cho method nếu cần.

### 4. Deploy API

Tạo stage `prod`, deploy API và ghi nhận Invoke URL. Bạn sẽ dùng URL này ở Frontend.

### 5. Cập nhật Frontend

Thêm `API_URL` vào cấu hình Frontend và viết hàm gọi API nhận JSON kết quả.

### 6. Test API

Kiểm tra bằng curl, Postman hoặc browser để xác nhận API trả về đúng cấu trúc JSON.

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết quả đạt được:</strong>
- API Gateway REST API đã deploy
- Endpoint công khai hoạt động
- Frontend đã có thể gọi backend thành công

</div>

</div>
