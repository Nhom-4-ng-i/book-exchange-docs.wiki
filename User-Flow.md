# 1. User Flow – Đăng nhập bằng Gmail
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
<img width="397" height="710" alt="Screenshot 2025-10-09 at 17 43 39" src="https://github.com/user-attachments/assets/fe1f51bd-290c-4e63-9979-d850a6684d64" />


# 2. User Flow - Tìm kiếm theo tên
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
<img width="419" height="672" alt="Screenshot 2025-10-09 at 17 52 27" src="https://github.com/user-attachments/assets/703a275a-a728-4701-afad-5a5b12f5b94b" />


# 3. User Flow – Đăng bài bán sách / tài liệu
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

## Diagram
<img width="1307" height="304" alt="Screenshot 2025-10-09 at 16 00 14" src="https://github.com/user-attachments/assets/81dd855b-33e1-456d-a9be-522d70e608dc" />


# 4. User Flow – Quản lý bài đăng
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
<img width="621" height="669" alt="QLBD drawio" src="https://github.com/user-attachments/assets/acb6e7e4-2296-4d64-b652-b724d886e08e" />

# 5. User Flow - Giao Dịch
## Mục tiêu
Giúp người mua gửi yêu cầu mua sách/tài liệu và giúp người bán xác nhận giao dịch một cách rõ ràng, tránh trùng lặp, đồng thời cập nhật trạng thái bài đăng chính xác.
## Mô tả các bước
1. Người mua tìm thấy bài đăng phù hợp và nhấn nút “Đặt mua”.
2. Hệ thống tạo Yêu cầu giao dịch mới với trạng thái ban đầu “Chờ xác nhận” và gửi thông báo đến người bán.
3. Người bán mở ứng dụng và xem chi tiết yêu cầu giao dịch.
4. Người bán lựa chọn:
> * Chấp nhận → Hệ thống cập nhật:
>> * Bài đăng chuyển sang trạng thái “Đang chờ giao dịch” (tạm khóa để tránh nhiều người đặt mua trùng).
>> * Hiện thông tin liên hệ (email/số điện thoại) của cả hai bên để tự sắp xếp gặp trực tiếp.
> * Từ chối → Hệ thống cập nhật:
>> * Yêu cầu giao dịch sang trạng thái “Bị từ chối”.
>> * Bài đăng giữ nguyên trạng thái ban đầu (tiếp tục hiển thị công khai).
5. Sau khi bên bán chấp nhận, người mua và người bán liên hệ trực tiếp ngoài ứng dụng để thỏa thuận thời gian/địa điểm giao dịch.
6. Khi giao dịch thực tế hoàn tất, người bán nhấn “Đã bán” trên ứng dụng.
7. Hệ thống cập nhật bài đăng sang trạng thái “Đã bán” và ẩn khỏi kết quả tìm kiếm.

## Diagram
<img width="298" height="483" alt="Screenshot 2025-10-09 at 16 08 09" src="https://github.com/user-attachments/assets/05ab80a7-d110-467c-8556-dc3dfd67735b" />


# 6. User Flow – Giỏ hàng
## Mục tiêu
Cho phép người mua dễ dàng theo dõi trạng thái các đơn hàng của mình, đồng thời có thể hủy yêu cầu giao dịch trong trường hợp đặt nhầm hoặc thay đổi quyết định trước khi người bán xác nhận.
## Mô tả các bước
1. Người mua đăng nhập vào hệ thống.
2. Từ menu hoặc trang cá nhân, người mua chọn mục “Giỏ hàng / Đơn hàng của tôi”.
3. Hệ thống hiển thị danh sách tất cả các yêu cầu giao dịch mà người mua đã tạo, bao gồm:
> * Tên sách / tài liệu.
> * Giá.
> * Tên người bán.
> *Trạng thái hiện tại (Chờ xác nhận / Đang chờ giao dịch / Đã bán / Bị từ chối).
4. Người mua có thể xem chi tiết từng đơn hàng.
5. Nếu đơn hàng đang ở trạng thái “Chờ xác nhận”, người mua có quyền:
> * Nhấn “Hủy đơn” nếu đặt nhầm → Hệ thống cập nhật trạng thái đơn hàng sang “Đã hủy”.
> * Giữ nguyên để chờ người bán xác nhận.
6. Hệ thống cập nhật trạng thái và hiển thị thông báo:
> * “Hủy đơn thành công” nếu người dùng chọn hủy.
> *“Đơn hàng đang chờ người bán xác nhận” nếu giữ nguyên.
7. Người mua có thể quay lại danh sách để tiếp tục theo dõi hoặc đặt mua sản phẩm khác.

## Diagram

<img width="414" height="733" alt="Screenshot 2025-10-09 at 23 36 28" src="https://github.com/user-attachments/assets/18175c86-b525-4484-9dd3-4acb8de0cf60" />


