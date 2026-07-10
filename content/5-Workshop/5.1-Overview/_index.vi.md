---
title: "Tổng quan"
date: 2026-01-01
weight: 1
pre: " <b> 5.1. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> hiểu rõ kiến trúc tổng quát của LunaGenZ, luồng dữ liệu chính, và kết quả bạn sẽ xây dựng được sau workshop.

</div>

## Giới thiệu về LunaGenZ

LunaGenZ là ứng dụng Thần Số Học được xây dựng hoàn toàn trên **kiến trúc Serverless của AWS**. Hệ thống tập trung vào tính sẵn sàng cao, khả năng mở rộng và tối ưu chi phí.

## Kiến trúc tổng quan

Trong workshop này, bạn sẽ triển khai các thành phần chính sau:

- **Frontend:** Amazon S3 + CloudFront, hoặc AWS Amplify.
- **Backend:** Amazon API Gateway + AWS Lambda.
- **Báo cáo PDF:** Lambda chuyên dụng + S3.
- **Tự động hóa:** DynamoDB lưu metadata, SES gửi email.

<div style="text-align: left; margin: 1.25rem 0; padding: 0.75rem; background-color: #f8f9fa; border-radius: 8px; border: 1px solid #e9ecef;">
  <img src="/images/lunagenz-architecture.svg" alt="LunaGenZ Architecture" style="max-width: 100%; height: auto; border-radius: 6px;" />
</div>

## Luồng hoạt động

<div style="background-color: #f8f9fa; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.25rem 0; color: #2c3e50;">

1. Người dùng truy cập website qua **CloudFront**
2. **CloudFront** phân phối nội dung từ **S3 bucket**
3. Người dùng nhập họ tên và ngày sinh
4. **Frontend** gửi request đến **API Gateway**
5. **API Gateway** kích hoạt **Lambda Calculation**
6. **Lambda** tính toán và trả kết quả JSON
7. Khi cần báo cáo, **Lambda PDF Generator** tạo PDF, lưu **S3**, sau đó trả URL hoặc gửi qua **SES**

</div>

## Bạn sẽ xây dựng gì?

Sau khi hoàn thành workshop, bạn sẽ có một ứng dụng Serverless hoàn chỉnh chạy trên AWS, bao gồm: giao diện người dùng, backend xử lý thần số học, báo cáo PDF tự động và pipeline triển khai production.

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết quả đạt được:</strong>
- Hiểu rõ luồng dữ liệu của LunaGenZ trên AWS
- Biết vai trò của từng thành phần trong kiến trúc Serverless
- Sẵn sàng bắt đầu với phần <a href="5.2-prerequisites/" style="color: #1b5e20; font-weight: 600; text-decoration: none;">Chuẩn bị</a>

</div>

</div>
