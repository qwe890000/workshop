---
title: "Event 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

# Bài thu hoạch “Meeting 30/5”

**Tên sự kiện:** Meeting 30/5  
**Thời gian:** 30/5/2026  
**Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh  
**Vai trò:** Người tham dự

## Mục Đích Của Sự Kiện

Sự kiện **Meeting 30/5** được tổ chức với mục tiêu tạo ra một không gian chia sẻ kiến thức thực tế, kết nối các thành viên trong cộng đồng công nghệ và mang lại những góc nhìn thiết thực về sự nghiệp lẫn kỹ năng mềm. Cụ thể, sự kiện hướng đến các mục tiêu chính sau:

- **Chia sẻ best practices trong công việc:** Các diễn giả chia sẻ kinh nghiệm thực tế về cách làm việc hiệu quả, cách vượt qua khó khăn trong dự án và cách xây dựng tác phong chuyên nghiệp.
- **Giới thiệu phương pháp thoát khỏi sự lười biếng và tự tin trong công việc:** Đây là chủ đề mang tính kỹ năng mềm, giúp người tham gia nhận diện nguyên nhân gốc rễ của sự trì hoãn và xây dựng tâm lý tự tin để dám hành động.
- **Giới thiệu cách học AWS:** Cung cấp lộ trình học tập hiệu quả, kết hợp giữa lý thuyết và thực hành, giới thiệu các công cụ hỗ trợ như AWS Cloud Quest và Floci để người mới có thể học AWS một cách an toàn và tiết kiệm chi phí.
- **Giới thiệu về trang web "Tử Vi Đại Việt":** Một dự án công nghệ kết hợp tri thức truyền thống với công nghệ hiện đại, minh họa cách áp dụng kiến thức kỹ thuật vào một lĩnh vực đặc thù.

## Danh Sách Diễn Giả

Sự kiện quy tụ nhiều diễn giả đến từ nhiều lĩnh vực khác nhau, mang đến những chia sẻ đa dạng và thực tế:

- **Trần Minh Quân** - *The Hidden Iceberg of a Project: DevOps Before Disaster*
- **Trần Hữu Nghĩa** - *A comprehensive astrology platform for the new generation, combining traditional knowledge with modern technology*
- **Phạm Quang Thái** - *How Cloud Architecture Powers Modern Multiplayer Games*
- **Nguyễn Thị Quỳnh Như** - *Why We Always Need Confidence*
- **Khắc Uy** - *The Iceberg of Procrastination When "Laziness" Is Just the Tip of Fear*
- **Huỳnh Thái Linh** - *Level Up Your AWS Skills with Cloud Quest and Floci*
- **The Baller** - *Hackathon - More like "HA! A tons, of fun"*

## Nội Dung Nổi Bật

### The Hidden Iceberg of a Project: DevOps Before Disaster

**Trần Minh Quân** đã chia sẻ về những khó khăn thường gặp khi triển khai dự án, đặc biệt là các vấn đề về DevOps mà nhiều người thường bỏ qua cho đến khi gặp sự cố nghiêm trọng.

#### Những khó khăn khi làm dự án

- **Thiếu quy trình CI/CD tự động:** Việc triển khai thủ công dễ xảy ra lỗi và mất nhiều thời gian.
- **Không có monitoring và logging:** Khi hệ thống gặp sự cố, việc xác định nguyên nhân trở nên rất khó khăn.
- **Thiếu tài liệu hóa:** Kiến thức nằm ở một vài người, khi họ nghỉ việc thì dự án gặp rủi ro cao.
- **Không chuẩn hóa môi trường:** Sự khác biệt giữa development, staging và production gây ra lỗi "works on my machine".

#### Bản thân vượt qua thế nào

- Áp dụng **Infrastructure as Code (IaC)** bằng Terraform/CloudFormation để quản lý hạ tầng một cách nhất quán.
- Thiết lập **CI/CD pipeline** tự động với các bước kiểm tra chất lượng code, security scan và automated testing.
- Xây dựng **monitoring system** với các metric quan trọng và alerting để phát hiện sự cố sớm.
- Tạo **văn hóa documentation** trong team, yêu cầu mọi thay đổi đều phải được ghi chú rõ ràng.

#### Bài học kinh nghiệm

- **DevOps không chỉ là công cụ, mà là văn hóa:** Cần sự hợp tác giữa development và operations team.
- **"Prevention is better than cure":** Nên đầu tư vào monitoring và automation từ sớm thay vì đợi sự cố xảy ra mới sửa chữa.
- **Tài liệu hóa là đầu tư dài hạn:** Giúp giảm rủi ro khi có biến động nhân sự và tăng tốc độ onboarding cho thành viên mới.

### A comprehensive astrology platform for the new generation, combining traditional knowledge with modern technology

**Trần Hữu Nghĩa** đã giới thiệu dự án **"Tử Vi Đại Việt"** - một nền tảng công nghệ kết hợp tri thức truyền thống về tử vi với công nghệ hiện đại, hướng đến thế hệ trẻ.

#### Giới thiệu về trang web Tử Vi Đại Việt

- Đây là một **nền tảng tử vi trực tuyến** sử dụng công nghệ web hiện đại để phân tích và luận giải lá số tử vi.
- Mục tiêu là **bảo tồn và lan tỏa tri thức văn hóa truyền thống** thông qua giao diện số thân thiện, dễ tiếp cận.
- Định hướng phát triển thành một **ecosystem** bao gồm cả mobile app và cộng đồng người dùng.

#### Lý do tại sao lại chọn làm đề tài này

- **Giá trị văn hóa:** Tử vi là một phần quan trọng của văn hóa Việt Nam, nhưng hiện tại chưa có nhiều sản phẩm số chất lượng cao.
- **Nhu cầu thị trường:** Người trẻ ngày nay quan tâm đến văn hóa truyền thống nhưng cần giao diện hiện đại, dễ hiểu.
- **Thách thức kỹ thuật:** Kết hợp logic truyền thống với kiến trúc hiện đại là một bài toán thú vị về mặt công nghệ.

#### Những tính năng của trang web

- **Tra cứu lá số tử vi:** Nhập thông tin ngày giờ sinh, hệ thống tự động tính toán và hiển thị lá số.
- **Luận giải chi tiết:** Giải thích từng cung, sao, vị trí và ý nghĩa trong lá số.
- **Giao diện responsive:** Tối ưu cho cả desktop và mobile.
- **Cộng đồng:** Tính năng chia sẻ và thảo luận về các lá số.

#### Kiến trúc, logic, layer của trang web

- **Frontend:** Sử dụng React/Vue để xây dựng giao diện động, tương tác tốt.
- **Backend:** API RESTful hoặc GraphQL để xử lý logic nghiệp vụ và tính toán lá số tử vi.
- **Database:** Lưu trữ thông tin người dùng và lịch sử tra cứu.
- **Logic tử vi:** Thuật toán tính toán lá số dựa trên các quy tắc truyền thống, được tối ưu hóa bằng code.

#### Bài học và kinh nghiệm

- **Làm việc với domain knowledge đặc thù:** Cần hợp tác chặt chẽ với chuyên gia về tử vi để đảm bảo tính chính xác của nội dung.
- **UX cho nội dung phức tạp:** Cần thiết kế cách trình bày thông tin sao cho dễ hiểu, không gây rối loạn cho người dùng.
- **Balance giữa truyền thống và hiện đại:** Giữ được giá trị cốt lõi của văn hóa nhưng thể hiện bằng công nghệ hiện đại.

### How Cloud Architecture Powers Modern Multiplayer Games

**Phạm Quang Thái** đã chia sẻ về cách áp dụng kiến trúc đám mây để xây dựng hệ thống game multiplayer hiện đại, đáp ứng các yêu cầu về độ trễ thấp và khả năng mở rộng.

#### Ứng dụng Cloud Architecture vào Game Multiplayer

- Sử dụng **AWS GameLift** hoặc dịch vụ tương tự để quản lý các game session, tự động scale theo số lượng người chơi.
- **Microservices architecture:** Tách biệt các service như matchmaking, chat, leaderboard, inventory để dễ bảo trì và mở rộng.
- **Serverless functions:** Xử lý các tác vụ không thời gian thực như xử lý kết quả trận đấu, gửi thông báo.

#### Cách thiết kế hệ thống có độ trễ thấp và độ tin cậy cao

- **Edge computing:** Sử dụng CDN và edge functions để giảm độ trễ cho người chơi ở các khu vực khác nhau.
- **Caching strategy:** Cache dữ liệu thường xuyên truy cập như thông tin player profile, game config tại edge locations.
- **Database optimization:** Sử dụng database phù hợp cho từng loại dữ liệu (relational cho user data, NoSQL cho game state).

#### Giải pháp đồng bộ dữ liệu giữa các người chơi trong thời gian thực

- **Real-time messaging:** Sử dụng WebSocket hoặc server-sent events để đồng bộ trạng thái game giữa các người chơi.
- **Conflict resolution:** Implement các cơ chế xử lý xung đột khi nhiều người chơi tác động vào cùng một tài nguyên.
- **Event sourcing:** Lưu trữ lịch sử thay đổi dưới dạng events, giúp dễ dàng debug và reconstruct game state.

### Why We Always Need Confidence

**Nguyễn Thị Quỳnh Như** đã chia sẻ về tầm quan trọng của sự tự tin trong công việc và cuộc sống, cùng những cách thức để xây dựng và duy trì sự tự tin.

#### Sự tự tin không phải là cái tôi (Ego) hay sự hoàn hảo, mà là dám thử ngay cả khi lo lắng

- **Tự tin ≠ Tự mãn:** Sự tự tin thực sự đến từ việc chuẩn bị kỹ càng và dám đối mặt với thử thách, chứ không phải từ sự kiêu ngạo.
- **Chấp nhận không hoàn hảo:** Hiểu rằng không ai là hoàn hảo, quan trọng là có dám bước ra khỏi vùng an toàn để học hỏi.
- **Tập trung vào giá trị mang lại:** Thay vì lo lắng về việc mình có đủ giỏi không, tập trung vào việc mình có thể đóng góp gì cho team và dự án.

#### Hậu quả của sự thiếu tự tin

- **Bỏ lỡ cơ hội:** Từ chối các thử thách mới, các vai trò quan trọng vì sợ không đủ năng lực.
- **Chịu áp lực vô hình:** Liên tục so sánh bản thân với người khác, cảm thấy bất an về năng lực của mình.
- **Tài năng bị che giấu:** Không dám chia sẻ ý kiến, không dám đề xuất giải pháp mới, khiến giá trị của bản thân không được thể hiện.

#### Nguyên nhân sâu xa

- **Hội chứng kẻ mạo danh (Imposter Syndrome):** Cảm giác mình không xứng đáng với thành công đạt được, sợ bị người khác phát hiện là "kẻ lừa đảo".
- **Hiệu ứng Dunning-Kruger:** Người có năng lực thấp thường đánh giá quá cao bản thân, trong khi người có năng lực cao lại thường nghi ngờ bản thân nhiều hơn.

#### Vai trò của sự tự tin

- **Giúp kết nối mọi người:** Người tự tin dễ gần, dễ giao tiếp và xây dựng mối quan hệ tốt trong team.
- **Dám chịu trách nhiệm:** Tự tin để dám nhận nhiệm vụ khó, dám đưa ra quyết định và chịu trách nhiệm về kết quả.
- **Là cầu nối giúp phát huy kỹ năng kỹ thuật:** Kỹ năng kỹ thuật chỉ thực sự thể hiện giá trị khi bạn có đủ tự tin để chia sẻ, trình bày và áp dụng chúng vào thực tế.

#### Cách "Hack" sự tự tin

- **Chuẩn bị kỹ càng để giảm bớt sợ hãi:** Nghiên cứu kỹ trước khi thuyết trình, luyện tập trước khi quan trọng.
- **Ăn mừng những chiến thắng nhỏ:** Ghi nhận và tận hưởng những thành công dù nhỏ, giúp xây dựng tự tin tích cực.
- **Áp dụng "Quy tắc 5 giây":** Khi có ý định làm điều gì đó, đếm ngược 5-4-3-2-1 và hành động ngay, không để bộ não có thời gian tìm lý do từ chối.

### The Iceberg of Procrastination When "Laziness" Is Just the Tip of Fear

**Khắc Uy** đã đi sâu vào bản chất của sự trì hoãn, chỉ ra rằng "lười biếng" thường chỉ là phần nổi của tảng băng, còn phần chìm là nỗi sợ hãi.

#### Bản chất của sự trì hoãn

- **20-30% là lười biếng thực sự:** Phần nhỏ liên quan đến việc thiếu động lực hoặc không muốn làm việc khó.
- **70-80% là do nỗi sợ hãi:** Sợ không đủ giỏi, sợ bị phán xét, sợ thất bại, sợ không đáp ứng kỳ vọng.

#### Cái giá của sự trì hoãn (The Guilt Loop)

- **Tránh né công việc** → Giảm áp lực tạm thời → Căng thẳng hơn vì biết mình đang trì hoãn → Trì hoãn nhiều hơn.
- Đây là một vòng lặp tiêu cực, càng trì hoãn thì càng cảm thấy tội lỗi và càng khó bắt đầu.

#### Giải pháp vượt qua sự trì hoãn

- **Hành động tạo ra sự tự tin (Action > Confidence):** Đừng chờ đến khi tự tin mới hành động, hãy hành động trước thì tự tin sẽ đến sau.
- **Quy tắc 5 phút:** Chỉ cần hứa với bản thân rằng mình sẽ làm việc đó trong 5 phút. Thường thì khi đã bắt đầu, bạn sẽ tiếp tục làm thêm.
- **Tinh thần "Go Build":** Triển khai nhanh, sửa lỗi sớm, không chờ đợi sự hoàn hảo. Hoàn thiện tốt hơn sự hoàn hảo ban đầu.

### Level Up Your AWS Skills with Cloud Quest and Floci

**Huỳnh Thái Linh** đã chia sẻ lộ trình học AWS hiệu quả, kết hợp giữa lý thuyết, thực hành và công cụ hỗ trợ, giúp người học tiết kiệm chi phí và thời gian.

#### Những thách thức khi học AWS thực hành

- **Lo ngại về chi phí:** Chi phí cho hạ tầng AWS có thể rất cao nếu không quản lý tốt, đặc biệt là với người mới học.
- **Quên xóa tài nguyên:** Để chạy các lab thực tế, dễ quên tắt hoặc xóa các tài nguyên, gây tốn phí không cần thiết.
- **Thiết kế lab phức tạp:** Tự xây dựng môi trường lab từ đầu tốn nhiều thời gian và dễ gặp lỗi.

#### Giới thiệu AWS Cloud Quest

- **Học AWS qua trò chơi:** Cloud Quest là nền tảng học AWS dạng game hóa, biến việc học kiến thức đám mây thành một trò chơi thực tế ảo.
- **Miễn phí và an toàn:** Người học có thể thực hành trong môi trường ảo, không tốn chi phí hạ tầng thực tế.
- **Phù hợp cho người mới:** Giao diện trực quan, hướng dẫn từng bước, giúp người mới dễ dàng tiếp cận các khái niệm phức tạp.

#### Giới thiệu Open Source Floci

- **Công cụ giả lập dịch vụ AWS tại local:** Floci cho phép chạy local các dịch vụ AWS như S3, Lambda, DynamoDB thông qua Docker containers.
- **Không tốn phí:** Học thực hành tại local hoàn toàn miễn phí, không lo về chi phí AWS.
- **Tốc độ cao:** Chạy local nên phản hồi nhanh, không phụ thuộc vào mạng internet.

#### Kết hợp lộ trình học tập hiệu quả

- **Cloud Quest (Tư duy):** Bắt đầu với Cloud Quest để hiểu các khái niệm cơ bản và tư duy thiết kế hệ thống đám mây.
- **Floci (Code & Test nhanh):** Sau khi có tư duy, sử dụng Floci để viết code và test các kịch bản thực tế một cách nhanh chóng.
- **Real AWS (Triển khai thực tế):** Cuối cùng, triển khai lên AWS thực tế để làm quen với console, pricing và các vấn đề thực tế.

### Hackathon - More like "HA! A tons, of fun"

**The Baller** đã chia sẻ trải nghiệm thú vị về các cuộc Hackathon, khuyến khích người tham gia bước ra khỏi vùng an toàn và xây dựng sản phẩm trong thời gian ngắn.

#### Hackathon là gì

- **Sự kiện giải quyết vấn đề thực tế:** Hackathon là cuộc thi mà các đội thi cùng giải quyết một bài toán thực tế trong thời gian giới hạn.
- **Tạo ra sản phẩm mẫu (MVP):** Trong thời gian ngắn (thường 24-48 giờ), các đội phải hoàn thành một phiên bản khả thi của sản phẩm.
- **Đa lĩnh vực:** Hackathon không chỉ dành cho developer mà còn cho designer, product manager, business analyst...

#### Tại sao nên tham gia

- **Học qua thực hành:** Áp dụng kiến thức vào dự án thực tế, gặp và giải quyết các vấn đề thực tế hơn là học lý thuyết suông.
- **Trải nghiệm dự án thực tế:** Làm việc trong môi trường giống như startup, với deadline thực tế và yêu cầu sản phẩm.
- **Mở rộng mối quan hệ (networking):** Gặp gỡ các developer, designer, entrepreneur khác, xây dựng network quan trọng.
- **Tính sáng tạo:** Buộc phải nghĩ ra giải pháp sáng tạo trong điều kiện thời gian và nguồn lực hạn chế.

#### Trải nghiệm tham gia dự án SynthHunter và Vortex

- **SynthHunter:** Hệ thống phân loại âm thanh AI - một dự án kết hợp machine learning và xử lý tín hiệu số.
- **Vortex:** Hệ thống tuyển dụng - ứng dụng công nghệ để tối ưu hóa quy trình tuyển dụng và matching ứng viên với vị trí phù hợp.
- **Bài học:** Các dự án này cho thấy cách kết hợp nhiều công nghệ khác nhau để giải quyết một vấn đề phức tạp.

#### Những bài học kinh nghiệm

- **Bắt đầu từ bài toán thực tế:** Đừng cố gắng tìm vấn đề cho công nghệ, hãy bắt đầu từ nhu cầu thực tế rồi tìm công nghệ phù hợp.
- **Kiên trì với khó khăn:** Trong Hackathon, thời gian rất ngắn, dễ nản lòng khi gặp khó khăn, nhưng kiên trì sẽ có kết quả.
- **Liên tục thử nghiệm:** Không sợ thử nghiệm, nhiều ý tưởng ban đầu có thể không khả thi, nhưng việc thử nghiệm giúp tìm ra giải pháp tốt.
- **Tận dụng tối đa công cụ:** Sử dụng các công cụ có sẵn, thư viện mã nguồn mở để tiết kiệm thời gian và tập trung vào logic cốt lõi.

## Những Gì Học Được

#### Tư Duy Làm Việc

- **Business-first mindset:** Luôn bắt đầu từ bài toán kinh doanh thực tế trước khi nghĩ về công nghệ.
- **Ubiquitous language:** Cần có ngôn ngữ chung giữa business và tech để giảm hiểu lầm.
- **Phòng cháy từ sớm:** Monitoring, CI/CD và documentation nên được đầu tư ngay từ giai đoạn đầu, không đợi sự cố xảy ra.

#### Kỹ Năng Mềm

- **Hành động trước, tự tin đến sau:** Đừng chờ hoàn hảo mới bắt đầu, hãy dùng “quy tắc 5 phút” để tạo đà.
- **Chuẩn bị kỹ để giảm sợ:** Thuyết trình hoặc phát biểu tốt hơn khi đã luyện tập và nắm rõ nội dung.
- **Thành thạo công cụ mới:** AWS Cloud Quest giúp hình thành tư duy, Floci giúp thử nghiệm nhanh, còn AWS thực tế giúp làm quen chi phí và vận hành thật.

#### Kiến Trúc Kỹ Thuật

- **Kiến trúc game đám mây:** Cần cân bằng giữa độ trễ thấp, độ tin cậy cao và khả năng mở rộng.
- **Tử vi số như case study:** Kết hợp tri thức truyền thống với kiến trúc hiện đại đòi hỏi domain knowledge sâu và thiết kế UX rõ ràng.
- **Modernization không vội vàng:** Chuyển đổi kiến trúc cần roadmap, 7Rs và đo lường ROI từng giai đoạn.

## Ứng Dụng Vào Công Việc

- **Áp dụng DevOps:** Thiết lập CI/CD, logging và monitoring cho project hiện tại từ bây giờ.
- **Xây dựng thói quen học AWS:** Bắt đầu bằng Cloud Quest, luyện lab nhanh bằng Floci, sau đó mới lên AWS thật.
- **Quản lý trì hoãn:** Áp dụng quy tắc 5 phút và tinh thần “Go Build” cho các task bị kéo dài.
- **Tăng cường tự tin:** Chuẩn bị kỹ trước các buổi thuyết trình hoặc review, ghi nhận tiến bộ nhỏ.
- **Tham khảo Tử Vi Đại Việt:** Học cách biến domain knowledge đặc thù thành sản phẩm số dễ hiểu.

## Trải nghiệm trong event

Tham gia sự kiện **"Meeting 30/5"** là một trải nghiệm rất bổ ích, giúp tôi có cái nhìn toàn diện hơn về cả kỹ năng mềm lẫn kiến thức kỹ thuật thực tế. Qua các bài chia sẻ thực tế và đa dạng từ các diễn giả, tôi rút ra được nhiều bài học quý giá:

### Học hỏi từ các diễn giả có chuyên môn cao

- Hiểu rõ hơn về các kiến trúc đám mây hiện đại và cách triển khai dự án thực tế thông qua các case study như **"Tử Vi Đại Việt"**, **Hackathon**, hay **Game Multiplayer**.
- Các diễn giả không chỉ chia sẻ kiến thức kỹ thuật mà còn chia sẻ **cách tư duy** để giải quyết vấn đề, đặc biệt là cách xử lý các tình huống bất ngờ trong dự án.

### Phát triển kỹ năng mềm

- Nhận ra tầm quan trọng của **sự tự tin** trong công việc, đặc biệt là cách đối mặt với nỗi sợ hãi để vượt qua sự trì hoãn.
- Học được cách **quản lý thời gian và năng lượng** hiệu quả, không chỉ làm việc chăm chỉ mà còn làm việc thông minh.
- Hiểu rõ vai trò của **giao tiếp và làm việc nhóm** trong các dự án công nghệ, đặc biệt là khi làm việc với các team đa năng.

### Trải nghiệm kỹ thuật thực tế

- Học được cách tối ưu hóa việc học AWS qua **Cloud Quest** và **Floci**, cũng như cách nhìn nhận toàn diện vấn đề trước khi bắt tay vào triển khai thông qua mô hình **tảng băng trôi của DevOps**.
- Hiểu rõ hơn về **kiến trúc microservices** và **event-driven architecture**, cách thiết kế hệ thống có khả năng mở rộng và chịu lỗi tốt.
- Nhận thức được tầm quan trọng của **monitoring và logging** trong dự án, không chỉ để phát hiện lỗi mà còn để tối ưu hiệu năng hệ thống.

### Kết nối và trao đổi

- Sự kiện tạo cơ hội gặp gỡ và trao đổi trực tiếp với các chuyên gia, đồng nghiệp có cùng đam mê công nghệ.
- Thông qua các buổi chia sẻ, tôi học được cách **đặt câu hỏi đúng đắn**, cách **lắng nghe và tiếp thu** kinh nghiệm từ người khác.

### Bài học rút ra

- **Cân bằng giữa kỹ năng cứng và mềm:** Kỹ năng kỹ thuật giúp bạn làm việc, nhưng kỹ năng mềm giúp bạn thăng tiến.
- **Học tập suốt đời:** Công nghệ thay đổi rất nhanh, cần liên tục cập nhật kiến thức và thích ứng với thay đổi.
- **Dám thử nghiệm và thất bại:** Thất bại là một phần của quá trình học tập, quan trọng là rút ra bài học và tiếp tục tiến lên.
- **Xây dựng network:** Mối quan hệ chuyên nghiệp là một tài sản quý giá trong sự nghiệp, giúp mở ra nhiều cơ hội mới.

> Tổng thể, sự kiện **Meeting 30/5** không chỉ cung cấp kiến thức kỹ thuật mà còn giúp tôi thay đổi cách tư duy về sự nghiệp, học cách cân bằng giữa công việc và cuộc sống, xây dựng thái độ tích cực và tự tin để đối mặt với các thử thách trong môi trường làm việc thực tế.
