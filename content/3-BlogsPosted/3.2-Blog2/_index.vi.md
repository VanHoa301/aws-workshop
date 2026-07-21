---
title: "Amazon EC2 Auto Scaling Group"
date: 2026-07-13
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

<style>
  #body-inner p,
  #body-inner li {
    line-height: 1.5;
  }

  #body-inner p {
    margin: 0 0 1rem;
  }

  #body-inner li {
    margin-bottom: 1rem;
  }

  #body-inner ul,
  #body-inner ol {
    margin-top: 1rem;
    margin-bottom: 1rem;
    padding-left: 1.5rem;
  }
</style>

## Điều mình học được sau khi tìm hiểu về dịch vụ tự động mở rộng trên AWS

Xin chào mọi người,

Trong quá trình học và làm đồ án trên AWS, mình có cơ hội tìm hiểu nhiều dịch vụ thuộc nhóm Amazon EC2. Một trong những dịch vụ khiến mình ấn tượng nhất là **Amazon EC2 Auto Scaling Group (ASG)**.

Ban đầu mình nghĩ Auto Scaling chỉ đơn giản là “tự động tạo thêm EC2”. Nhưng sau khi tìm hiểu tài liệu và các bài viết từ AWS, mình nhận ra dịch vụ này không chỉ giúp mở rộng hệ thống mà còn là một phần quan trọng trong việc xây dựng ứng dụng có khả năng chịu tải cao và vận hành ổn định trên Cloud.

![Kiến trúc ứng dụng sử dụng Amazon EC2 Auto Scaling Group](/images/3-BlogsPosted/blog2-ec2-auto-scaling-architecture.svg)

## 1. Điều mình từng hiểu sai về Auto Scaling Group

Lúc mới học AWS, mình luôn có một câu hỏi:

> Một EC2 chẳng phải đã đủ để chạy website rồi sao? Tại sao phải cần nhiều EC2?

Thực tế, một EC2 hoàn toàn có thể phục vụ nhiều người dùng cùng lúc nếu có cấu hình đủ mạnh. Tuy nhiên, vấn đề không nằm ở việc một EC2 có chạy được hay không, mà là điều gì sẽ xảy ra khi lượng người dùng tăng đột biến hoặc máy chủ gặp sự cố.

Đó chính là lý do Auto Scaling Group được thiết kế.

## 2. Auto Scaling Group không chỉ để tăng thêm EC2

Nhiều người, bao gồm cả mình trước đây, thường nghĩ Auto Scaling chỉ có nhiệm vụ tạo thêm máy chủ. Sau khi tìm hiểu kỹ hơn, mình nhận ra Auto Scaling Group thực sự quản lý toàn bộ vòng đời của các EC2 Instance.

ASG có thể:

- Tự động tạo EC2 mới khi tải hệ thống tăng.
- Tự động giảm số lượng EC2 khi hệ thống ít người sử dụng.
- Tự động thay thế EC2 bị lỗi.
- Luôn duy trì đúng số lượng EC2 mà quản trị viên đã cấu hình.

Điều này giúp hệ thống hoạt động ổn định mà không cần quản trị viên theo dõi liên tục.

## 3. Điều mình thấy hay nhất là khả năng tự phục hồi

Theo mình, đây mới là điểm đáng giá nhất của Auto Scaling Group.

Giả sử hệ thống đang chạy với ba EC2 Instance. Nếu một EC2 bị lỗi hoặc không vượt qua Health Check, Auto Scaling Group sẽ tự động tạo một EC2 mới để thay thế. Toàn bộ quá trình diễn ra gần như tự động và người dùng hầu như không nhận ra phía sau hệ thống vừa có một máy chủ gặp sự cố.

Đây cũng là lý do các hệ thống production trên AWS thường sử dụng Auto Scaling Group kết hợp với **Application Load Balancer**:

1. Load Balancer phân phối request đến các EC2 đang khỏe mạnh.
2. Health Check liên tục đánh giá trạng thái của từng instance.
3. Auto Scaling Group thay thế instance bị lỗi.
4. Instance mới được đưa vào phục vụ khi đã sẵn sàng.

## 4. CloudWatch đóng vai trò rất quan trọng

Auto Scaling Group không tự “đoán” khi nào cần mở rộng. Nó có thể hoạt động dựa trên các chỉ số do Amazon CloudWatch cung cấp, ví dụ:

- CPU vượt ngưỡng 70%.
- Lượng request tăng cao.
- Network Traffic tăng mạnh.
- Một chỉ số tùy chỉnh của ứng dụng vượt ngưỡng.

CloudWatch cung cấp dữ liệu để scaling policy quyết định có cần tăng số lượng EC2 hay không. Ngược lại, khi tải giảm, Auto Scaling Group có thể giảm số lượng instance để tiết kiệm chi phí.

Nhờ đó, quá trình mở rộng và thu hẹp hệ thống có thể diễn ra tự động theo nhu cầu thực tế.

## 5. Không phải lúc nào cũng nên sử dụng Auto Scaling Group

Đây là điều nhiều người mới học AWS thường hiểu nhầm. Nếu chỉ xây dựng:

- Website cá nhân.
- Website nội bộ.
- Hệ thống demo.
- Đồ án nhỏ.

thì một EC2 duy nhất có thể đã đáp ứng đủ nhu cầu. Việc triển khai thêm Auto Scaling Group đôi khi chỉ làm tăng độ phức tạp và phát sinh chi phí.

Tuy nhiên, với hệ thống phục vụ nhiều người dùng hoặc cần đảm bảo tính sẵn sàng cao, Auto Scaling Group là một thành phần rất đáng cân nhắc.

## 6. Góc nhìn cá nhân

Sau khi tìm hiểu về Auto Scaling Group, mình nhận ra xây dựng hệ thống trên Cloud không chỉ đơn giản là tạo một EC2 rồi chạy ứng dụng. Điều quan trọng hơn là chuẩn bị khả năng mở rộng khi lượng người dùng tăng và khả năng tự phục hồi khi máy chủ gặp sự cố.

Theo mình, Auto Scaling Group thể hiện rất rõ tư duy thiết kế hệ thống của AWS: không chỉ giúp hệ thống chạy được mà còn giúp hệ thống luôn sẵn sàng trước những thay đổi trong thực tế.

## 7. Kết luận

Đối với mình, Amazon EC2 Auto Scaling Group không đơn thuần là dịch vụ tự động tạo thêm EC2. Đây là giải pháp giúp hệ thống:

- Tự động mở rộng theo nhu cầu sử dụng.
- Tăng tính sẵn sàng của ứng dụng.
- Giảm công sức vận hành.
- Tối ưu chi phí khi lưu lượng truy cập thay đổi.

Nếu mọi người đang học AWS hoặc chuẩn bị triển khai ứng dụng thực tế trên Cloud, mình nghĩ Auto Scaling Group là một dịch vụ rất đáng dành thời gian tìm hiểu.

Cảm ơn mọi người đã dành thời gian đọc bài chia sẻ. Nếu anh/chị hoặc các bạn đã từng triển khai Auto Scaling Group trong thực tế, mình rất mong được lắng nghe thêm kinh nghiệm và góc nhìn từ mọi người.
