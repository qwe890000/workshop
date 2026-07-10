---
title: "Tạo Lambda PDF Generator"
date: 2026-01-01
weight: 5
pre: " <b> 5.4.1. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> tạo Lambda chuyên dụng nhận dữ liệu thần số học, render báo cáo và xuất ra PDF có thể tải xuống.

</div>

## Tổng quan

Lambda này tập trung vào một nhiệm vụ duy nhất: tạo PDF báo cáo từ dữ liệu đã tính. Bạn sẽ viết HTML template, tạo PDF và upload lên S3.

## Các bước chính

### 1. Tạo Lambda Function

Tạo function `LunaGenZ-PDFGenerator`, đặt runtime phù hợp với cách bạn tạo PDF.

### 2. Cấu hình Layer nếu cần

Nếu dùng thư viện nhạy cảm với môi trường Lambda, hãy đóng gói thành layer hoặc bundle cùng function.

### 3. Viết code render PDF

- Tạo HTML template theo các chỉ số thần số học
- Chuyển HTML sang PDF
- Upload PDF lên S3
- Trả URL tải về

### 4. Kiểm tra kết quả

Gửi dữ liệu mẫu vào Lambda, kiểm tra xem PDF đã được upload đúng bucket và có thể truy cập không.

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết quả đạt được:</strong>
- PDF báo cáo được sinh tự động
- File được lưu trên S3
- Người dùng nhận được link tải PDF

</div>

</div>
