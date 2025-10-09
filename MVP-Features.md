# MVP Features
## 1. Đăng nhập bằng Gmail
Người dùng sử dụng tài khoản Gmail để đăng nhập vào hệ thống. Việc này giúp người dùng truy cập nhanh chóng mà không cần tạo tài khoản thủ công.

## 2. Tìm kiếm theo tên
Người dùng nhập vào tên sách / tài liệu cần tìm và hệ thống sẽ hiển thị ra các bài đăng bán có tên sách tương ứng.

## 3. Đăng bài
Người dùng đăng bài để bán sách / tài liệu. Người dùng sẽ nhập các thông tin như ảnh bìa sách, tên sách, nhà xuất bản, tình trạng sách, v.v. Sau khi nhập xong các thông tin cần thiết thì chỉ cần nhấn **"Đăng bài"** để bài xuất hiện trong danh sách công khai.

## 4. Quản lý bài đăng
Người dùng có thể:
  - Xem danh sách các bài đăng của mình  
  - Chỉnh sửa thông tin  
  - Xóa bài khi không còn bán  
  - Cập nhật trạng thái bài đăng (ví dụ: *“Đang chờ giao dịch”*, *“Đã bán”*)

## 5. Giao dịch
Khi người mua tìm thấy bài đăng có sách hoặc tài liệu mong muốn, họ có thể nhấn nút **“Đặt mua”** để gửi yêu cầu đến người bán. Hệ thống sẽ tạo một **yêu cầu giao dịch** với trạng thái ban đầu là **“Chờ xác nhận”**.

Người bán sau đó sẽ nhận được thông báo về yêu cầu này và có thể lựa chọn:
- **Chấp nhận**: Bài đăng được chuyển sang trạng thái **“Đang chờ giao dịch”**, nhằm tránh việc có nhiều người khác cùng đặt mua cùng lúc.  
- **Từ chối**: Yêu cầu bị hủy và bài đăng vẫn giữ nguyên trạng thái ban đầu.

Sau khi yêu cầu được chấp nhận, người mua và người bán có thể liên hệ trực tiếp với nhau thông qua các thông tin liên hệ (như email hoặc số điện thoại) để thống nhất thời gian và địa điểm giao dịch thực tế.

Khi quá trình trao đổi sách hoàn tất, người bán sẽ nhấn nút **“Đã bán”** để đánh dấu rằng giao dịch đã thành công. Bài đăng lúc này sẽ được chuyển sang trạng thái **“Đã bán”** và không còn hiển thị trong danh sách tìm kiếm nữa.

## 6. Giỏ hàng
Người dùng có thể:
  - Xem danh sách các cuốn sách mình đang chờ xác nhận hoặc đang giao dịch
  - Hủy đơn

---

# Impact–Effort Matrix
<img width="330" height="279" alt="ImportEffortMatrix" src="https://github.com/user-attachments/assets/6ad8304e-d2fb-4c31-a40a-63b1a33f7094" />

Việc lựa chọn các tính năng trên cho bản phát hành MVP dựa trên mục tiêu: Tạo ra phiên bản sản phẩm khả dụng tối thiểu, cho phép người dùng trải nghiệm luồng giá trị chính: Đăng nhập, Đăng bài, Quản lý, Tìm kiếm, Giao dịch, Giỏ hàng.

## 1. Đăng nhập bằng Gmail
- Là bước đầu tiên giúp định danh và xác thực người dùng.  
- Giảm rào cản đăng ký, tăng khả năng tiếp cận người dùng mới.  
- Giúp hệ thống hạn chế tài khoản giả mạo, đảm bảo tính minh bạch cho các giao dịch sau này.

## 2. Tìm kiếm theo tên
- Là tính năng cốt lõi giúp người mua tìm thấy sách mong muốn nhanh chóng.
- Tăng trải nghiệm người dùng và đảm bảo tính hữu dụng của nền tảng.
- Nếu không có tìm kiếm, việc kết nối giữa người mua và người bán sẽ trở nên khó khăn.

## 3. Đăng bài
- Là nguồn dữ liệu đầu vào của hệ thống, nếu không có bài đăng thì không có sản phẩm để tìm kiếm hoặc giao dịch.  
- Cung cấp thông tin chi tiết về sách, đảm bảo người mua có đầy đủ dữ liệu trước khi liên hệ.  
- Là nền tảng cho mọi hoạt động khác của ứng dụng.

## 4. Quản lý bài đăng
- Cho phép người bán chủ động chỉnh sửa, cập nhật hoặc gỡ bài khi cần.  
- Giúp người dùng có thể quản lý được các thông tin mình đã đăng.

## 5. Giao dịch
- Giúp hiện thực hóa việc trao đổi sách.  
- Quy trình “Đặt mua → Xác nhận → Liên hệ → Hoàn tất” giúp đảm bảo giao dịch có kiểm soát và minh bạch.  
- Giúp người bán quản lý yêu cầu mua, người mua biết rõ tình trạng đơn hàng.  
- Dù có độ phức tạp cao hơn, nhưng đây là tính năng bắt buộc để hệ thống hoạt động đúng mục tiêu.

## 6. Giỏ hàng
- Cho phép người mua chủ động theo dõi trạng thái của các đơn hàng.
- Giúp người mua có thể hủy đơn nếu lỡ ấn nhầm.

---

| **Tính năng** | **Mức độ ảnh hưởng (Impact)** | **Nỗ lực thực hiện (Effort)** | **Mức ưu tiên** | **Giải thích / Nhận xét** |
|:--|:--:|:--:|:--:|:--|
| **Đăng nhập bằng Gmail** | Cao | Thấp | 1 | Giúp người dùng truy cập nhanh, giảm rào cản đăng ký. Là bước nền để định danh và xác thực tài khoản. |
| **Tìm kiếm theo tên** | Cao | Trung bình | 1 | Là tính năng cốt lõi giúp người mua tìm thấy sản phẩm mong muốn. Trực tiếp tạo ra giá trị cho người dùng. |
| **Đăng bài** | Cao | Trung bình | 1 | Là nguồn dữ liệu đầu vào cho hệ thống. Nếu không có bài đăng, nền tảng không thể vận hành. |
| **Giao dịch** | Rất cao | Cao | 1 | Là tính năng chính tạo nên giá trị của ứng dụng. Giúp kết nối người mua – người bán, hiện thực hóa quy trình trao đổi. Cần hoàn thiện đầu tiên. |
| **Giỏ hàng** | Trung bình | Cao | 2 | Tăng trải nghiệm người mua, cho phép theo dõi và hủy đơn. |
| **Quản lý bài đăng** | Trung bình | Trung bình | 2 | Giúp người bán chỉnh sửa, cập nhật hoặc gỡ bài khi cần. Tăng khả năng kiểm soát nội dung của người dùng. |