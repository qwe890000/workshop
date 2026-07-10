---
title: "Workshop"
date: 2026-01-01
weight: 5
chapter: false
pre: " 5. "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu lab:</strong> triển khai hệ thống LunaGenZ từ Frontend đến Backend, tự động sinh PDF báo cáo thần số học, rồi triển khai production bằng S3 + CloudFront trên AWS.

</div>

## Sơ đồ kiến trúc

<div style="text-align: left; margin: 1.5rem 0; padding: 0.75rem; background-color: #f8f9fa; border-radius: 8px; border: 1px solid #e9ecef;">
  <img src="/images/lunagenz-architecture.svg" alt="LunaGenZ Architecture" style="max-width: 100%; height: auto; border-radius: 6px;" />
</div>

<div style="background-color: #f8f9fa; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.25rem 0; color: #2c3e50;">

Hệ thống gồm: Frontend Next.js/AWS Amplify, API Gateway, Lambda tính toán thần số học, DynamoDB lưu metadata, S3 lưu báo cáo PDF, SES gửi email tự động, CloudFront phân phối nội dung.

</div>

## Nội dung chính

### 1. Tổng quan
Tổng quan về LunaGenZ, kiến trục AWS Serverless, luồng hoạt động chính và kết quả bạn sẽ có sau workshop.

### 2. Chuẩn bị
Công cụ cần có: tài khoản AWS, AWS CLI, Terraform, Node.js, kiến thức cơ bản về Serverless.

### 3. Backend (Lambda + API Gateway)
Tạo Lambda, cấu hình API Gateway, bật CORS, deploy API và tích hợp với Frontend.

### 4. Báo cáo PDF
Tạo Lambda generator, render báo cáo từ các chỉ số thần số học, lưu S3 và trả URL.

### 5. Hosting Frontend
Đưa Frontend lên S3/Amplify, cấu hình CloudFront, HTTPS, DNS và rewrite cho SPA.

### 6. Dọn dẹp
Xóa đúng thứ tự tài nguyên để tránh phát sinh chi phí.

<div style="background-color: #fff8e1; border-left: 4px solid #f39c12; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #2c3e50;">

<strong>Lưu ý:</strong> nếu bạn muốn đọc nhanh, bắt đầu từ <a href="5.2-prerequisites/" style="color: #2980b9; font-weight: 600; text-decoration: none;">Chuẩn bị</a>, rồi theo từng bước theo thứ tự 5.3 → 5.4 → 5.5 → 5.6.

</div>

</div>

## Các sự kiện đã tham gia

### Event 1 – FCAJ Community Day

**Thời gian:** 23/05/2026  
**Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh  
**Vai trò:** Người tham dự

Sự kiện **FCAJ Community Day** tập trung vào các chủ đề Công nghệ, Cloud, DevOps và Platform Engineering, giúp người tham dự cập nhật tư duy nghề nghiệp và kỹ năng thực chiến.

### Event 2 – Meeting 30/5

**Thời gian:** 30/5/2026  
**Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh  
**Vai trò:** Người tham dự

Sự kiện **Meeting 30/5** mang đến góc nhìn đa chiều về DevOps, AWS, kỹ năng mềm và cách xây dựng sản phẩm công nghệ có ý nghĩa thực tế.
