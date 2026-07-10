---
title: "Tạo Lambda Function"
date: 2026-01-01
weight: 3
pre: " <b> 5.3.1. </b> "
---

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50; text-align: left; padding-left: 0.25rem;">

<div style="background-color: #f0f7ff; border-left: 4px solid #3498db; padding: 1rem 1.25rem; border-radius: 8px; margin: 1.25rem 0; color: #1f2d3d;">

<strong>Mục tiêu:</strong> tạo Lambda xử lý logic thần số học, đóng gói các chỉ số cần thiết và trả kết quả JSON có cấu trúc rõ ràng.

</div>

## Tổng quan

Lambda Calculation là trái tim xử lý logic của LunaGenZ. Ở bước này, bạn sẽ tạo IAM role, viết code tính toán, deploy và kiểm tra bằng test event.

## Các bước chính

### 1. Tạo IAM Role

Tạo role cho Lambda với quyền cơ bản để ghi log. Nếu Lambda cần đọc/ghi S3 sau này, hãy thêm inline policy cho bucket tương ứng.

### 2. Tạo Lambda Function

Tạo function với runtime Node.js 20.x, architecture x86_64, và gắn role vừa tạo. Đặt tên rõ ràng, ví dụ `LunaGenZ-Calculation`.

### 3. Viết code tính toán

Thay thế code mặc định bằng hàm xử lý nhận `name` và `birthdate`, rồi tính:
- Life Path Number
- Expression Number
- Soul Urge Number
- Personality Number
- Birthday Number
- interpretation tương ứng

### 4. Test Lambda

Tạo test event, ví dụ:

```json
{
  "body": "{\"name\": \"John Smith\", \"birthdate\": \"1990-05-15\"}"
}
```

Nếu thành công, bạn sẽ nhận được response JSON có `statusCode: 200` và object `data`.

### 5. Tùy chọn nâng cao

- Thêm environment variables cho log level và giới hạn độ dài tên
- Thêm CloudWatch alarms nếu muốn theo dõi lỗi
- Tối ưu memory/timeout nếu cần

<div style="background-color: #e8f5e9; border-left: 4px solid #2ecc71; padding: 1rem 1.25rem; border-radius: 6px; margin: 1.5rem 0; color: #1b2e1b;">

<strong>Kết quả đạt được:</strong>
- Lambda đã có thể tính toán chỉ số thần số học
- Test event thành công
- API Gateway có thể gọi Lambda này ở bước tiếp theo

</div>

</div>
