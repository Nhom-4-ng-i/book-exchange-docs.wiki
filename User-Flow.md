# User Flow – Đăng nhập bằng Gmail
## Mục tiêu
Người dùng có thể truy cập hệ thống một cách nhanh chóng mà không cần đăng ký thủ công.
## Mô tả các bước
1. Người dùng mở trang web và chọn Đăng nhập bằng Gmail.
2. Hệ thống chuyển hướng đến trang xác thực của Google.
3. Người dùng chấp nhận quyền truy cập (email, tên, avatar, …).
4. Sau khi xác thực thành công:
> * Nếu là người dùng mới → Hệ thống tự động tạo tài khoản mới.
> * Nếu là người dùng cũ → Hệ thống tải thông tin và đăng nhập vào hệ thống.
5. Người dùng được chuyển đến trang chủ hoặc dashboard cá nhân.
## Diagram
<img width="614" height="518" alt="image" src="https://github.com/user-attachments/assets/31a69301-887d-4a1d-8c0e-c1505148d642" />

# User Flow - Tìm kiếm theo tên
## Mục tiêu
Giúp người dùng (người mua) dễ dàng tìm thấy sách hoặc tài liệu mong muốn bằng cách nhập từ khóa tên sách, đảm bảo quá trình tra cứu nhanh và chính xác.
## Mô tả các bước
1. Người dùng mở trang chủ hoặc trang danh sách sách.
2. Người dùng nhìn thấy thanh tìm kiếm ở đầu trang.
3. Người dùng nhập tên sách / tài liệu vào ô tìm kiếm.
4. Hệ thống xử lý và truy vấn cơ sở dữ liệu để tìm các bài đăng có tên tương ứng.
5. Hệ thống hiển thị kết quả tìm kiếm:
> * Nếu có kết quả → Hiển thị danh sách các bài đăng phù hợp (tên, ảnh, giá, người bán, trạng thái).
> * Nếu không có kết quả → Hiển thị thông báo “Không tìm thấy sách phù hợp”.
6. Người dùng có thể:
> * Nhấn vào chi tiết sách để xem thêm thông tin hoặc đặt mua.
> * Quay lại trang trước để nhập từ khóa khác.

## Diagram
<img width="614" height="541" alt="image" src="https://github.com/user-attachments/assets/24a577bc-b1a4-41e6-bbbb-85146f687997" />

# User Flow – Đăng bài bán sách / tài liệu
## Mục tiêu
Cho phép người dùng (người bán) đăng bài bán sách hoặc tài liệu của mình lên hệ thống một cách nhanh chóng, thuận tiện và hiển thị công khai để người mua có thể dễ dàng tìm thấy.
## Mô tả các bước
1. Người dùng đăng nhập vào hệ thống và chọn mục “Đăng bài bán sách” trên thanh menu hoặc trang chính.
2. Giao diện đăng bài xuất hiện, hiển thị các trường cần nhập:
> * Ảnh bìa hoặc ảnh thật của sách (bắt buộc ít nhất 1 ảnh).
> * Tên sách hoặc tài liệu.
> * Giá bán.
> * Tình trạng sách (Mới, Tốt, Đã qua sử dụng, ...).
> * Mô tả chi tiết, Nhà xuất bản, Tác giả, Năm xuất bản (không bắt buộc).
3. Người dùng nhập đầy đủ thông tin cần thiết.
4. Hệ thống kiểm tra tính hợp lệ của các trường thông tin.
5. Sau khi kiểm tra hợp lệ:
> * Nếu thiếu thông tin → Hệ thống hiển thị thông báo lỗi và yêu cầu người dùng bổ sung.
> * Nếu hợp lệ → Cho phép người dùng xem trước bài đăng.
6. Người dùng nhấn nút “Đăng bài” để xác nhận.
7. Hệ thống thực hiện:
> * Tải (upload) ảnh lên máy chủ.
> * Gửi dữ liệu bài đăng (JSON) đến API /v1/posts.
> * Lưu bài đăng vào cơ sở dữ liệu với trạng thái ban đầu là Active hoặc Pending (nếu cần kiểm duyệt).
8. Sau khi đăng thành công:
> * Hiển thị thông báo “Đăng bài thành công”.
> * Bài đăng xuất hiện trong danh sách công khai cho mọi người dùng khác.
9. Nếu mất kết nối mạng trong quá trình đăng:
> * Hệ thống tự động lưu bài đăng ở trạng thái Nháp (Draft).
> * Khi có mạng trở lại, hệ thống sẽ tự động gửi lại hoặc cho phép người dùng đăng thủ công.
10. Người dùng có thể truy cập mục “Quản lý bài đăng” để xem, chỉnh sửa hoặc xóa bài đăng bất kỳ lúc nào.
<img width="1284" height="780" alt="Screenshot 2025-10-08 at 19 36 50" src="https://github.com/user-attachments/assets/6f3e6461-250c-40d9-8761-09f5a5e6027d" />



# User Flow – Quản lý bài đăng
## Mục tiêu
Cho phép người bán quản lý toàn bộ các bài đăng mà họ đã tạo, giúp việc chỉnh sửa, cập nhật hoặc gỡ bài trở nên chủ động và thuận tiện.

## Mô tả các bước
1. Người dùng đăng nhập vào hệ thống.
2. Từ Dashboard / Trang cá nhân, người dùng chọn mục “Quản lý bài đăng”.
3. Hệ thống hiển thị danh sách các bài đăng của người dùng (tên sách, giá, trạng thái, ngày tạo).
4. Người dùng có thể thực hiện các hành động:
> * Chỉnh sửa thông tin bài đăng (giá, mô tả, hình ảnh, trạng thái).
> * Xóa bài đăng khi không còn bán.
> * Cập nhật trạng thái bài đăng (ví dụ: “Đang bán” → “Đang chờ giao dịch” → “Đã bán”).
5. Hệ thống lưu thay đổi vào cơ sở dữ liệu và cập nhật giao diện.
6. Hiển thị thông báo thành công (hoặc lỗi nếu có vấn đề).
7. Người dùng có thể quay lại danh sách và tiếp tục thao tác với bài khác.

## Diagram
<img width="638" height="424" alt="image" src="https://github.com/user-attachments/assets/aeb771bf-5642-44f9-a990-3be68428cf21" />

# User Flow - Giao Dịch
## Mục tiêu
Giúp người mua gửi yêu cầu mua sách hoặc tài liệu mong muốn, đồng thời giúp người bán quản lý và xác nhận giao dịch một cách rõ ràng, tránh trùng lặp đơn và đảm bảo bài đăng được cập nhật đúng trạng thái.
## Mô tả các bước
1. Người mua duyệt danh sách bài đăng và tìm thấy cuốn sách hoặc tài liệu mong muốn.
2. Người mua nhấn nút “Đặt mua” trên bài đăng.
3. Hệ thống tạo một Yêu cầu giao dịch (Transaction Request) mới với trạng thái ban đầu là “Chờ xác nhận”.
4. Hệ thống gửi thông báo đến người bán về yêu cầu đặt mua này.
5. Người bán mở ứng dụng và xem chi tiết yêu cầu giao dịch.
6. Người bán có thể lựa chọn:
> * Chấp nhận yêu cầu → Hệ thống cập nhật:Gửi thông tin liên hệ (email hoặc số điện thoại) của cả hai bên để họ tự sắp xếp việc gặp gỡ.
> * Từ chối yêu cầu → Hệ thống cập nhật: Yêu cầu giao dịch sang trạng thái “Bị từ chối”.
7. Nếu yêu cầu được chấp nhận, người mua và người bán sẽ tự liên hệ ngoài ứng dụng để thống nhất thời gian và địa điểm giao dịch thực tế (ví dụ: tại thư viện hoặc khuôn viên trường).
8. Sau khi giao dịch hoàn tất, người bán mở ứng dụng và nhấn nút “Đã bán”.
9. Hệ thống cập nhật: "Đã Bán".
<img width="1435" height="772" alt="Screenshot 2025-10-08 at 17 42 24" src="https://github.com/user-attachments/assets/8680530f-3e34-4ab7-b3e6-a55b7e955bd5" />
