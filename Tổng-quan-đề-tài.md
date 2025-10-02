## Giới thiệu đề tài
Dự án được thực hiện bởi nhóm 4 sinh viên Trường Đại học Bách Khoa TP.HCM.
* **Tên dự án**: Dự án Trao đổi Sách Cũ.
* **Slogan**: _Save money, share knowledge_.
* **Mục đích ngắn gọn**: Giúp sinh viên tiết kiệm chi phí, tái sử dụng sách cũ và lan toả tri thức.

Trong môi trường học tập, sách và tài liệu là nguồn tri thức quan trọng đối với sinh viên. Đặc biệt trong bối cảnh hiện nay, nhu cầu học tập và nghiên cứu của học sinh, sinh viên ngày càng gia tăng, kéo theo đó là nhu cầu về sách, tài liệu học tập. Tuy nhiên, giá thành sách mới thường khá cao, trong khi nhiều sinh viên có điều kiện kinh tế hạn chế. Thực tế cho thấy sau khi kết thúc một học phần, đa số sinh viên không còn nhu cầu sử dụng sách/tài liệu đã học, dẫn đến việc tồn đọng với số lượng lớn. Điều này không chỉ chiếm không gian lưu trữ mà còn gây lãng phí khi sinh viên khóa sau lại phải mua mới với chi phí cao.

Hiện nay, việc trao đổi hoặc bán lại sách cũ chủ yếu diễn ra tự phát trên các nhóm mạng xã hội như Facebook, Zalo. Hạn chế của cách làm này là thông tin dễ bị trôi, thiếu phân loại theo ngành học/môn học, khó tìm kiếm và không có cơ chế kiểm duyệt. Do đó, nhu cầu về một nền tảng tập trung, chuyên biệt cho việc trao đổi, mua bán và chia sẻ sách/tài liệu cũ trong cộng đồng sinh viên là hết sức cần thiết.

Xuất phát từ vấn đề trên, nhóm chúng tôi đề xuất xây dựng ứng dụng di động **“Trao đổi Sách Cũ cho Sinh viên”** – một nền tảng kết nối người có nhu cầu thanh lý sách/tài liệu với người cần tìm mua, đảm bảo tiện lợi, tiết kiệm, và tối ưu trải nghiệm người dùng.

## Mục tiêu và ý nghĩa
### Mục tiêu
* Xây dựng một ứng dụng mobile (Android và IOS) có giao diện thân thiện, dễ sử dụng, tập trung hỗ trợ sinh viên trong việc đăng bán, tìm kiếm và liên hệ trao đổi sách/tài liệu cũ.
* Cung cấp cơ chế tìm kiếm và bộ lọc hiệu quả theo nhiều tiêu chí: ngành học, môn học, mã môn, trạng thái sách, vị trí, khoảng giá.  
* Thiết kế form đăng sách/tài liệu chuẩn gồm: tên sách/tài liệu, tác giả, môn học, mã môn, trạng thái (mới / chưa đọc / khá / rách), giá, hình ảnh, vị trí (khuôn viên trường / vị trí hẹn), phương thức trao đổi (gặp trực tiếp), thông tin liên hệ (số điện thoại / Messenger / liên hệ qua app). 
* Nơi sinh viên đăng sách/tài liệu muốn pass, tìm kiếm sách/tài liệu cần mua, và liên hệ trực tiếp.
* Giao dịch offline (gặp trao tận tay, app chỉ là trung gian để người mua và người bán có thể trao đổi với nhau) và hiển thị thông tin vị trí, thời gian gợi ý để thuận tiện thỏa thuận.  
* Áp dụng cơ chế kiểm duyệt nhẹ nhằm hạn chế spam và rao vặt: xác thực gmail cùng các chức năng report, flag, blocking; kèm hệ thống đánh giá/feedback cơ bản. 
* Gửi thông báo khi có sách/tài liệu phù hợp theo yêu cầu người dùng.

### Ý nghĩa
* Giúp sinh viên tiết kiệm chi phí học tập nhờ việc tận dụng lại sách/tài liệu cũ.
* Tạo ra một kênh trao đổi tập trung, minh bạch và đáng tin cậy hơn so với các nhóm mạng xã hội dàn trải.
* Góp phần giảm lãng phí sách, khuyến khích tinh thần chia sẻ tri thức, đồng thời hỗ trợ phát triển cộng đồng học tập bền vững.

## Đối tượng sử dụng và phạm vi ứng dụng
### Đối tượng sử dụng
* Học sinh/Sinh viên các trường trung học, đại học, cao đẳng có nhu cầu thanh lý/trao đổi sách/tài liệu tại thành phố Hồ Chí Minh hay rộng hơn là cả nước.
* Cựu sinh viên có nhu cầu thanh lý/trao đổi sách/tài liệu.
* Các câu lạc bộ, thư viện trường có nhu cầu tặng hoặc thu gom sách/tài liệu.
### Phạm vi ứng 
* Ứng dụng hoạt động chủ yếu trong môi trường học tập: lớp học, thư viện, ký túc xá.
* Thời điểm sử dụng tập trung vào cuối kỳ/đầu kỳ khi sinh viên cần bán hoặc mua sách/tài liệu, trước mỗi kỳ thi khi cần ôn tập, hoặc khi chuyển nhà, ra trường.
* Giai đoạn đầu triển khai trong phạm vi sinh viên trong khu vực, về lâu dài có thể mở rộng quy mô cho cộng đồng sinh viên trong nước hay hơn thế nữa là sinh viên quốc tế.

## Điều kiện hoàn thành
* **Kỹ thuật:** Đội ngũ lập trình nắm vững công nghệ phát triển ứng dụng di động, cơ sở dữ liệu, bảo mật thông tin và thiết kế trải nghiệm người dùng.

* **Hạ tầng:** Máy chủ lưu trữ dữ liệu, đường truyền mạng tương đối ổn định, công cụ phát triển.

* **Nhân lực:** Phân chia rõ ràng các vai trò: phát triển frontend, backend.

* **Thời gian:** Có kế hoạch cụ thể cho từng giai đoạn: khảo sát – phân tích yêu cầu – thiết kế – lập trình – kiểm thử – triển khai.

## Kết luận
Giới thiệu tổng quan về đề tài **“Ứng dụng Trao đổi Sách Cũ cho Sinh viên”** bao gồm lý do chọn đề tài, mục tiêu – ý nghĩa, đối tượng và phạm vi ứng dụng, cùng những điều kiện cần thiết để hoàn thành. Đây là nền tảng định hướng quan trọng cho các chương tiếp theo, trong đó nhóm sẽ trình bày chi tiết về cơ sở lý thuyết, phân tích yêu cầu, thiết kế hệ thống và quá trình triển khai ứng dụng.