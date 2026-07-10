---
title: "Triển khai Frontend lên S3"
date: 2026-01-01
weight: 5
pre: " <b> 5.5.1. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> lưu trữ file frontend trên S3, bật static website hosting và cấp quyền truy cập phù hợp để CloudFront hoặc người dùng có thể mở được.

</div>

## Tổng quan

Bạn sẽ tạo bucket S3, upload các file frontend, bật static website hosting và cấu hình bucket policy để phục vụ nội dung tĩnh.

## Các bước chính

### 1. Tạo S3 bucket

Tạo bucket có tên phù hợp, chọn region và giữ các tùy chọn mặc định ban đầu.

### 2. Bật Static Website Hosting

Bật tính năng Static website hosting, đặt index document và error document.

### 3. Upload file Frontend

Upload `index.html`, `styles.css`, `app.js` và các asset cần thiết lên bucket.

### 4. Cấu hình Bucket Policy

Mở block public access nếu bạn cần truy cập trực tiếp, sau đó thêm bucket policy cho phép `s3:GetObject`.

### 5. Kiểm tra

Mở endpoint static website để xác nhận trang frontend đã hiển thị đúng.

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết quả đạt được:</strong>
- Bucket S3 chứa đầy đủ file frontend
- Trang web tĩnh có thể mở được
- Sẵn sàng để CloudFront gắn vào ở bước tiếp theo

</div>

</div>
