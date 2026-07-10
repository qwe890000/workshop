---
title: "CloudFront CDN"
date: 2026-01-01
weight: 7
pre: " <b> 5.5.2. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> phân phối nội dung Frontend toàn cầu với độ trễ thấp, HTTPS mặc định và caching hiệu quả.

</div>

## Tổng quan

CloudFront giúp người dùng truy cập Frontend nhanh hơn thông qua mạng edge locations. Bạn sẽ tạo distribution, gắn S3 bucket làm origin, cấu hình HTTPS và kiểm tra URL phân phối.

## Các bước chính

### 1. Tạo CloudFront Distribution

Tạo distribution mới, chọn origin là S3 bucket frontend và cấu hình cache behavior phù hợp cho file tĩnh.

### 2. Cấu hình HTTPS và caching

Đặt viewer protocol policy, cache policy và TTL theo loại nội dung của bạn.

### 3. Cập nhật S3 bucket policy

Cho phép CloudFront truy cập S3 bằng điều kiện `AWS:SourceArn`, hạn chế truy cập công khai trực tiếp nếu cần.

### 4. Kiểm tra

Mở CloudFront URL và xác nhận trang frontend hoạt động, tài nguyên được cache đúng.

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết quả đạt được:</strong>
- Frontend được phân phối qua CDN
- Truy cập ổn định và nhanh hơn
- Sẵn sàng cho bước dọn dẹp nếu cần

</div>

</div>
