---
title: "Dọn dẹp Resources"
date: 2026-01-01
weight: 6
pre: " <b> 5.6.1. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> xóa tất cả tài nguyên AWS đã tạo trong workshop, theo đúng thứ tự để tránh lỗi phụ thuộc và chi phí phát sinh sau khi kết thúc.

</div>

## Tổng quan

Bạn sẽ xóa theo thứ tự từ dịch vụ phụ thuộc nhiều hơn sang ít hơn: CloudFront, API Gateway, Lambda, S3 buckets và IAM roles.

## Các bước chính

### 1. Xóa CloudFront Distribution

Disable distribution trước, đợi chuyển sang **Disabled**, sau đó xóa distribution.

### 2. Xóa API Gateway

Chọn API đã deploy và xóa, bao gồm stage và các resource liên quan.

### 3. Xóa Lambda Functions

Xóa các Lambda functions đã tạo. Nếu có Lambda Layers, hãy xóa layer trước hoặc sau khi không còn function nào tham chiếu.

### 4. Xóa S3 Buckets

Empty từng bucket trước khi xóa để tránh lỗi bucket not empty.

### 5. Xóa IAM Roles và Policies

Xóa các role/policy custom được tạo riêng cho workshop này.

## Xác nhận

Kiểm tra lại các dịch vụ sau để đảm bảo không còn tài nguyên thừa:
- Lambda functions
- API Gateways
- S3 buckets
- CloudFront distributions
- IAM roles

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết thúc bài:</strong> đây là bài nộp của nhóm thực tập chúng em. Xin chân thành cảm ơn Quý công ty đã dành thời gian theo dõi và đóng góp những ý kiến quý báu.

</div>

</div>
