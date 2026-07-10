---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<h1 style="font-size: 2rem; font-weight: 800; margin-top: 2.5rem; margin-bottom: 0.75rem; color: #2c3e50;">LunaGenZ - Serverless Numerology Web Application</h1>
<p style="font-size: 1.25rem; font-weight: 500; color: #7f8c8d; margin-top: 0; margin-bottom: 2rem;">Hệ thống Ứng dụng Thần Số Học tự động hoá trên nền tảng AWS Serverless</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">1. Tổng quan dự án</h2>

<p style="margin-bottom: 1rem;">LunaGenZ là nền tảng ứng dụng Thần Số Học được xây dựng <strong>dành riêng cho Gen Z</strong>, cho phép người dùng tra cứu các chỉ số cá nhân hóa dựa trên ngày sinh và họ tên. Hệ thống tự động tạo ra báo cáo chi tiết dưới dạng PDF và gửi trực tiếp qua email.</p>

<p style="margin-bottom: 1.5rem;">Để đảm bảo tính <strong>linh hoạt</strong>, <strong>ổn định</strong> và <strong>tối ưu chi phí</strong> trong giai đoạn MVP, nền tảng áp dụng kiến trúc 100% AWS Serverless và sử dụng giải pháp tạo PDF nội bộ thay vì phụ thuộc vào các dịch vụ Generative AI của bên thứ ba.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">2. Vấn đề cần giải quyết & Giải pháp</h2>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Vấn đề hiện tại</h3>

<p style="margin-bottom: 1rem;">Thị trường hiện có nhiều ứng dụng thần số học, nhưng đa số yêu cầu người dùng trả phí ngay từ đầu hoặc thiết kế không thân thiện với Gen Z. <strong>Ban đầu</strong>, nhóm dự định dùng Generative AI như Amazon Bedrock để tạo báo cáo cá nhân hóa. Tuy nhiên, việc tích hợp LLM tiềm ẩn <strong>rủi ro chi phí không thể kiểm soát</strong> với MVP và làm <strong>tăng độ trễ</strong>.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Giải pháp kỹ thuật (Fallback Strategy)</h3>

<p style="margin-bottom: 1rem;">LunaGenZ quyết định <strong>chuyển hướng (Pivot)</strong> sang xây dựng hệ thống tạo báo cáo nội bộ vững chắc. Giải pháp này sử dụng kiến trúc Event-Driven hoàn toàn Serverless:</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
  <thead style="background-color: #3498db; color: white;">
    <tr>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Thành phần</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Công nghệ</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Mục đích</th>
    </tr>
  </thead>
  <tbody style="background-color: #f8f9fa;">
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Frontend</strong></td>
      <td style="padding: 0.875rem;">Next.js + AWS Amplify</td>
      <td style="padding: 0.875rem;">Giao diện người dùng</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>API Layer</strong></td>
      <td style="padding: 0.875rem;">Amazon API Gateway</td>
      <td style="padding: 0.875rem;">Tiếp nhận HTTP requests</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Compute</strong></td>
      <td style="padding: 0.875rem;">AWS Lambda (Node.js)</td>
      <td style="padding: 0.875rem;">Xử lý logic, tạo PDF</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Database</strong></td>
      <td style="padding: 0.875rem;">Amazon DynamoDB</td>
      <td style="padding: 0.875rem;">Lưu trữ request metadata</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Storage</strong></td>
      <td style="padding: 0.875rem;">Amazon S3</td>
      <td style="padding: 0.875rem;">Lưu trữ file PDF</td>
    </tr>
    <tr style="background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Email</strong></td>
      <td style="padding: 0.875rem;">Amazon SES</td>
      <td style="padding: 0.875rem;">Gửi email tự động</td>
    </tr>
  </tbody>
</table>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">3. Lợi ích và Hoàn vốn đầu tư</h2>

<p style="margin-bottom: 1rem;">Chiến lược sử dụng trình tạo PDF nội bộ mang lại những lợi ích cốt lõi:</p>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    <strong>Chi phí bằng $0</strong> cho việc gọi API AI bên thứ ba
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    <strong>Thời gian phản hồi nhanh</strong> vì không phụ thuộc vào LLM
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    <strong>Kiểm soát 100%</strong> định dạng báo cáo đầu ra
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    <strong>Tự động scale</strong> khi có lượng truy cập lớn
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    <strong>Chi phí ban đầu gần như bằng $0</strong> nhờ tận dụng AWS Free Tier
  </li>
</ul>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">4. Kiến trúc giải pháp</h2>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Các Dịch vụ AWS sử dụng</h3>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
  <thead style="background-color: #3498db; color: white;">
    <tr>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Dịch vụ</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Vai trò</th>
    </tr>
  </thead>
  <tbody style="background-color: #f8f9fa;">
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>AWS Amplify</strong></td>
      <td style="padding: 0.875rem;">Hosting cho ứng dụng web Next.js với tính năng CI/CD tự động</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Amazon API Gateway</strong></td>
      <td style="padding: 0.875rem;">Cửa ngõ tiếp nhận HTTP requests từ Frontend</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>AWS Lambda</strong></td>
      <td style="padding: 0.875rem;">Chạy các hàm xử lý logic (Node.js) tính toán thần số học, render PDF</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Amazon DynamoDB</strong></td>
      <td style="padding: 0.875rem;">Cơ sở dữ liệu NoSQL tốc độ cao, lưu trữ lịch sử tra cứu</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Amazon S3</strong></td>
      <td style="padding: 0.875rem;">Object Storage lưu trữ an toàn các file báo cáo PDF</td>
    </tr>
    <tr style="background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Amazon SES</strong></td>
      <td style="padding: 0.875rem;">Dịch vụ gửi thư điện tử tự động đính kèm file PDF</td>
    </tr>
  </tbody>
</table>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Luồng hoạt động</h3>

<ol style="margin-bottom: 1.5rem; padding-left: 1.5rem;">
  <li style="margin-bottom: 0.5rem;">Khách hàng nhập Họ tên và Ngày sinh trên giao diện Next.js</li>
  <li style="margin-bottom: 0.5rem;">Frontend gọi API đẩy dữ liệu qua Amazon API Gateway</li>
  <li style="margin-bottom: 0.5rem;">AWS Lambda Function tiếp nhận request, tính toán các chỉ số cá nhân</li>
  <li style="margin-bottom: 0.5rem;">Lambda gọi thư viện tạo PDF để render báo cáo</li>
  <li style="margin-bottom: 0.5rem;">Payload của request được ghi nhận lại trong Amazon DynamoDB</li>
  <li style="margin-bottom: 0.5rem;">File PDF sau khi tạo thành công được đẩy trực tiếp lên Amazon S3 Bucket</li>
  <li style="margin-bottom: 0.5rem;">Lambda gọi Amazon SES để gửi email chứa báo cáo cho người dùng</li>
</ol>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">5. Ước tính ngân sách & Chi phí</h2>

<p style="margin-bottom: 1rem;">Vì hệ thống được cấu trúc 100% dựa trên Serverless, ngân sách duy trì hàng tháng trong năm đầu là <strong>cực kỳ thấp</strong> nhờ tận dụng AWS Free Tier:</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
  <thead style="background-color: #3498db; color: white;">
    <tr>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Dịch vụ</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Giới hạn Free Tier</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Chi phí</th>
    </tr>
  </thead>
  <tbody style="background-color: #f8f9fa;">
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>AWS Lambda</strong></td>
      <td style="padding: 0.875rem;">1 triệu requests/tháng</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Amazon API Gateway</strong></td>
      <td style="padding: 0.875rem;">1 triệu REST API calls/tháng</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Amazon DynamoDB</strong></td>
      <td style="padding: 0.875rem;">25GB lưu trữ, 25 WCU/RCU</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Amazon S3</strong></td>
      <td style="padding: 0.875rem;">5GB Standard storage</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Amazon SES</strong></td>
      <td style="padding: 0.875rem;">62.000 emails/tháng</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
    <tr style="background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>AWS Amplify</strong></td>
      <td style="padding: 0.875rem;">1000 build minutes/tháng, 5GB storage</td>
      <td style="padding: 0.875rem; color: #27ae60; font-weight: bold;">$0</td>
    </tr>
  </tbody>
</table>

<div style="background-color: #e8f6f3; border-left: 4px solid #27ae60; padding: 1rem; margin-bottom: 1.5rem; border-radius: 4px;">
  <strong style="color: #27ae60;">Tổng chi phí ước tính: ~$0/tháng</strong> trong giai đoạn đầu tiên
</div>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">6. Đánh giá rủi ro</h2>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Rủi ro 1: Amazon SES Sandbox</h3>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem;">
  <tr style="background-color: #fff3cd; border-left: 4px solid #ffc107;">
    <td style="padding: 0.875rem;">
      <strong>Vấn đề:</strong> Khả năng gửi email của Amazon SES ở chế độ Sandbox bị giới hạn
    </td>
  </tr>
  <tr style="background-color: #d4edda; border-left: 4px solid #28a745;">
    <td style="padding: 0.875rem;">
      <strong>Giải pháp:</strong> Gửi yêu cầu lên AWS Support để thoát khỏi chế độ Sandbox và xác thực Domain trước khi chính thức Launch
    </td>
  </tr>
</table>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Rủi ro 2: Lambda Cold Start</h3>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem;">
  <tr style="background-color: #fff3cd; border-left: 4px solid #ffc107;">
    <td style="padding: 0.875rem;">
      <strong>Vấn đề:</strong> Lambda Cold Start làm chậm tốc độ xuất PDF khi hệ thống không có traffic trong thời gian dài
    </td>
  </tr>
  <tr style="background-color: #d4edda; border-left: 4px solid #28a745;">
    <td style="padding: 0.875rem;">
      <strong>Giải pháp:</strong> Tối ưu code Node.js, sử dụng thư viện tạo PDF nhẹ và cân nhắc Provisioned Concurrency nếu cần ở giai đoạn scale
    </td>
  </tr>
</table>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">7. Kết quả kỳ vọng</h2>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Nền tảng Serverless hoàn chỉnh với chi phí vận hành gần bằng $0
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Hệ thống tự động scale khi có lượng truy cập lớn
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Báo cáo PDF được tạo và gửi email tự động trong vài giây
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Giao diện thân thiện với Gen Z
  </li>
</ul>

</div>
