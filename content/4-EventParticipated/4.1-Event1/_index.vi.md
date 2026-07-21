---
title: "FCAJ Community Day"
date: 2026-05-23
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

## Bài thu hoạch FCAJ Community Day

**Ngày tham dự:** 23/05/2026  
**Vai trò:** Người tham dự

### Mục đích của sự kiện

- Định hướng nghề nghiệp và chiến lược phát triển cho kỹ sư CNTT trong bối cảnh AI phát triển mạnh.
- Chia sẻ best practices về Prompt Engineering và cách cung cấp Context để làm việc với AI hiệu quả.
- Hướng dẫn áp dụng kiến trúc Multi-Agent ở cấp độ doanh nghiệp, giải quyết bài toán phức tạp nhưng vẫn tuân thủ bảo mật.
- Cập nhật cơ chế tính phí mới và các tính năng bảo mật nâng cao của Amazon CloudFront.

### Danh sách diễn giả

- **Nguyễn Gia Hưng** – Solution Architect, AWS Việt Nam; người sáng lập SC.
- **Tình Trương** – Platform Engineer, Gotam X.
- **Hải Anh** – Pacific Việt Nam.
- **Nguyễn Tuấn Thịnh** – DevOps Engineer.
- **Uyển và Thảo** – Đội thi Hackathon, dự án UTM Morpo.
- **Vy Lam** – Chuyên gia triển khai hệ thống AI cho ngân hàng VBBank.

## Nội dung nổi bật

### Định hướng nghề nghiệp trong kỷ nguyên AI

Nghịch lý Jevons cho thấy khi AI làm giảm chi phí tạo phần mềm, nhu cầu phần mềm có thể tăng mạnh và tạo ra thêm công việc mới.

Các công việc như sửa lỗi do AI sinh ra, bảo trì hệ thống, AI DevOps và Platform Engineering sẽ ngày càng quan trọng. Để cạnh tranh, kỹ sư cần kết hợp bằng đại học, nền tảng kỹ thuật vững, hiểu nghiệp vụ doanh nghiệp và có sản phẩm thực tế thay vì chỉ có demo.

### Tối ưu Context cho AI

Cần tránh tư duy “Internet Buller”, nhồi quá nhiều plugin, rule và dữ liệu không liên quan vào AI. Việc thay đổi Context liên tục có thể làm mô hình mất tập trung và đưa ra câu trả lời sai lệch.

Context nên hẹp nhưng sâu, xác định rõ **Goal**, **Role** và **Format** dựa trên nghiệp vụ thực tế. AI Mindset và khả năng áp dụng AI đúng cách là kỹ năng quan trọng khi tham gia thị trường lao động.

### Giảm thiểu độ lệch của LLM

LLM là một Probabilistic Engine nên kết quả có thể thay đổi giữa các lần chạy, kể cả khi temperature bằng 0. Sai khác có thể đến từ tính toán số thực trên GPU và các kỹ thuật Inference Optimization của nhà cung cấp.

Các giải pháp được đề xuất:

- Chạy nhiều lần để tìm kết quả chung.
- Tự host model khi phù hợp.
- Sử dụng JSON Mode.
- Thực hiện kiểm thử liên tục.
- Thiết kế hệ thống downstream để xử lý output sai định dạng hoặc không ổn định.

### Tối ưu chi phí và bảo mật với Amazon CloudFront

Flat Rate Pricing cung cấp các gói Free, Pro, Business và Premium, tích hợp AWS WAF để giảm nguy cơ Bill Spike do DDoS hoặc traffic bất thường.

VPC Origin giúp ẩn Origin Server khỏi public internet và chỉ cho phép kết nối nội bộ với CloudFront. CloudFront còn hỗ trợ mTLS, giới hạn truy cập theo địa lý và chống DDoS tại Edge.

### Kinh nghiệm Hackathon 36 giờ

Dự án Morpo là một trình editor tạo giao diện bằng AI, chuyển ảnh chụp hoặc bản vẽ tay thành HTML/CSS. Người dùng có thể chỉnh sửa trực tiếp trên giao diện thay vì yêu cầu AI tạo lại toàn bộ, qua đó tiết kiệm token.

Bài học quan trọng là:

- Tập trung vào một vấn đề thực tế.
- Tránh Feature Creep.
- Phân chia công việc rõ ràng.
- Giữ sức khỏe trong quá trình thi.

### Xây dựng Enterprise Multi-Agent System

Case study tập trung vào đánh giá tín dụng cho startup không có tài sản thế chấp, chủ yếu dựa trên Intellectual Property.

Multi-Agent phù hợp khi Context quá lớn và cần nhiều vai trò chuyên môn như tài chính, nghiên cứu thị trường và quản trị rủi ro. Chia nhỏ vai trò giúp hạn chế Context Window phình to và giảm sai lệch kiến thức.

Doanh nghiệp cần:

- Guardrails cho input và output.
- Cơ chế chống Prompt Injection.
- Output Filtering.
- Rotate API Key.
- Audit Trail.
- Knowledge Transfer có chọn lọc, chỉ sử dụng dữ liệu mà chuyên gia thực tế cần thay vì đưa nguyên tài liệu dài cho AI.

## Những gì học được

### Tư duy thiết kế

- **Business-first:** Bắt đầu bằng các câu hỏi ai sử dụng, sử dụng gì và tại sao cần sử dụng theo phương pháp Working Backwards.
- Hệ thống không chỉ cần hoạt động mà còn phải an toàn, đáng tin cậy và có Audit Trail để xác định trách nhiệm.
- Mọi quyết định áp dụng AI cần gắn với nhu cầu người dùng và giá trị kinh doanh cụ thể.

### Kiến trúc kỹ thuật

- Hiểu rủi ro của MCP Attack Vector và tầm quan trọng của việc cô lập quyền truy cập của Agent.
- Nắm được tư duy Infrastructure as Code, sử dụng Terraform để quản lý và tự động hóa hạ tầng.
- Multi-Agent Orchestration nên áp dụng nguyên tắc chia để trị, mỗi Agent có một Role và Goal rõ ràng.
- Hệ thống downstream cần chủ động kiểm tra và xử lý output không ổn định của LLM.

### Chiến lược hiện đại hóa

- Không nên quá phụ thuộc vào AI mà bỏ qua kỹ năng Core Backend như mã hóa mật khẩu và triển khai JWT Authentication.
- AI Engineer trong doanh nghiệp trước hết cần là Software Engineer có khả năng tích hợp AI an toàn.
- Trước khi triển khai cần tính ROI bằng dữ liệu thực tế để thuyết phục các bên liên quan.

## Ứng dụng vào công việc

- **Cải thiện cách sử dụng LLM:** Chuẩn hóa Prompt, loại bỏ rule thừa và cung cấp Context phù hợp để output ổn định hơn.
- **Bảo mật dự án:** Áp dụng CloudFront để lọc request không mong muốn và VPC Origin để bảo vệ Origin Server.
- **Thiết kế Multi-Agent:** Chia quy trình thành Agent nghiên cứu, Agent review và Agent tổng hợp thay vì giao mọi nhiệm vụ cho một chatbot.
- **Luyện tập IaC:** Học Terraform để quản lý hạ tầng thay cho thao tác thủ công trên AWS Console.
- **Bổ sung kiểm thử:** Thiết kế downstream validation cho JSON và các output do AI tạo ra.

## Trải nghiệm trong sự kiện

Sự kiện mang tính định hướng cao, giúp tôi có góc nhìn thực tế hơn về khả năng và giới hạn của AI trong môi trường doanh nghiệp.

### Học hỏi từ chuyên gia thực chiến

Các chia sẻ bao quát từ chiến lược nghề nghiệp trong ngành IT đến quy trình đánh giá tín dụng nội bộ của ngân hàng. Nội dung tập trung vào cách kỹ sư thích nghi, phát triển và tạo ra giá trị thực tế.

### Bài học về Security Mindset

Những cảnh báo về việc sao chép code từ ChatGPT vào production cho thấy AI output luôn cần được review và kiểm thử. Các tình huống bị từ chối cài ứng dụng do nguy cơ rò rỉ dữ liệu nhấn mạnh vai trò quan trọng của bảo mật trong doanh nghiệp.

### Bài học từ Hackathon

Cách các đội quản lý thời gian và loại bỏ tính năng bề nổi để tập trung vào trải nghiệm cốt lõi mang lại nhiều kinh nghiệm cho dự án cá nhân. Một sản phẩm giải quyết tốt một vấn đề thực tế có giá trị hơn sản phẩm có quá nhiều tính năng chưa hoàn thiện.

## Bài học rút ra

- AI phát triển không làm kỹ sư phần mềm hết vai trò, nhưng yêu cầu kỹ sư nâng cấp năng lực thiết kế hệ thống, quản lý quy trình và hiểu nghiệp vụ.
- Kiến thức Backend, Security và Infrastructure as Code là nền tảng để triển khai GenAI an toàn.
- Hệ thống doanh nghiệp phải hoạt động an toàn, đáng tin cậy và phục vụ đúng nhu cầu người dùng, không chỉ đơn thuần là chạy được.

## Tổng kết

Sự kiện giúp tôi xây dựng tư duy thực tế hơn về nghề nghiệp, Prompt Engineering, Multi-Agent, Amazon CloudFront, bảo mật và cách triển khai AI ở cấp độ doanh nghiệp.
