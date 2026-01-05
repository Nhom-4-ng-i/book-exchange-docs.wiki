# 1. User Flow – Đăng nhập bằng Gmail
## Mục tiêu
Người dùng có thể truy cập hệ thống một cách nhanh chóng mà không cần đăng ký thủ công.
## Mô tả các bước
1. Người dùng mở ứng dụng.
2. Người dùng chọn "Đăng nhập bằng Gmail".
3. Chuyển hướng đến trang đăng nhập Google.
4. Sau khi xác người dùng chấp nhận quyền truy cập:
> * Nếu người dùng chấp nhận → Đăng nhập thành công → Hiển thị thông báo đăng nhập thành công → Chuyển đến trang chủ.
> * Nếu người dùng không chấp nhận → Hiển thị thông báo lỗi hoặc yêu cầu thử lại.
5. Kết thúc quy trình.

## Diagram
<img width="50%" alt="DNGG drawio" src="https://github.com/user-attachments/assets/47f9ccda-0be2-46f6-b71a-6f08cd342472" />

## Link Diagram: https://drive.google.com/file/d/12evAgPRJ_JyCy5t_ZS22bnFh-IiLMmSL/view?usp=sharing

# 2. User Flow - Tìm kiếm theo tên
## Mục tiêu
Giúp người dùng (người mua) dễ dàng tìm thấy sách hoặc tài liệu mong muốn bằng cách nhập từ khóa tên sách, đảm bảo quá trình tra cứu nhanh và chính xác.
## Mô tả các bước
1. Người dùng mở trang chủ hoặc trang danh sách sách / tài liệu.
2. Người dùng nhìn thấy thanh tìm kiếm ở đầu trang.
3. Người dùng nhập tên sách / tài liệu vào ô tìm kiếm.
4. Người dùng nhấn nút tìm kiếm.
5. Hệ thống hiển thị kết quả tìm kiếm:
> * Nếu có kết quả → Hiển thị danh sách các bài đăng phù hợp → Người dùng chọn bài đăng để xem chi tiết.
> * Nếu không có kết quả → Hiển thị thông báo “Không tìm thấy kết quả phù hợp”.
6. Kết thúc quy trình.

## Diagram
<img width="50%" alt="TK drawio" src="https://github.com/user-attachments/assets/a1f61ea9-3829-4db0-ab06-77ed3ab15221" />

## Link Diagram: https://drive.google.com/file/d/1LPjt0N82TC7J7Vb0lolqlVayW4Z4NdOM/view?usp=sharing

# 3. User Flow – Đăng bài bán sách / tài liệu
## Mục tiêu
Cho phép người dùng (người bán) đăng bài bán sách hoặc tài liệu của mình lên hệ thống một cách nhanh chóng, thuận tiện và hiển thị công khai để người mua có thể dễ dàng tìm thấy.
## Mô tả các bước
1. Người dùng nhấn nút "Đăng bài" trên ứng dụng.
2. Ứng dụng kiểm tra xem người dùng đã đăng nhập hay chưa.
> * Nếu chưa đăng nhập → Chuyển đến trang đăng nhập, người dùng nhập thông tin đăng nhập → Sau khi đăng nhập thành công, chuyển về trang Home → Người dùng nhấn lại nút “Đăng bài”.
> * Nếu đã đăng nhập → Chuyển đến form điền thông tin bài đăng.
3. Người dùng điền các thông tin cần thiết trong form bài đăng.
4. Người dùng nhấn núy "Đăng bài".
> * Nếu chưa hoàn tất điền thông tin → Hiển thị lỗi hoặc yêu cầu điền đầy đủ → Quay lại form.
> * Nếu hợp lệ → hiển thị phần xem trước bài đăng.
5. Người dùng bấm "Tiếp tục" để xác nhận đăng.
6. ứng dụng hiển thị thông báo "Đăng bài thành công".
7. Kết thúc quy trình.

## Diagram

<img width="50%" alt="Screenshot 2025-10-10 at 00 43 48" src="https://github.com/Nhom-4-ng-i/book-exchange-docs/blob/main/Bản%20sao%20của%20mobile-Đăng%20bài.drawio.png" />

## Link Diagram: https://drive.google.com/file/d/1hcKdUgXWD_k8ivByV3XsfVPcRf0nmP2x/view?usp=sharing

# 4. User Flow – Quản lý bài đăng
## Mục tiêu
Cho phép người bán quản lý toàn bộ các bài đăng mà họ đã tạo, giúp việc chỉnh sửa, cập nhật hoặc gỡ bài trở nên chủ động và thuận tiện.

## Mô tả các bước
1. Người dùng đăng nhập vào ứng dụng.
2. Người dùng chọn mục “Quản lý bài đăng”.
3. Hệ thống hiển thị danh sách các bài đăng của người dùng.
4. Người dùng có thể thực hiện các hành động:
> * Xem bài đăng → Hiển thị danh sách bài đăng.
> * Chỉnh sửa thông tin bài đăng → Cập nhật thông tin bài đăng → Người dùng Xác nhận lưu thay đổi.
> * Xóa bài đăng → Người dùng xác nhận xóa.
5. Hiển thị thông báo thành công (hoặc lỗi nếu có vấn đề).
6. Người dùng có thể quay lại danh sách và tiếp tục thao tác với bài khác.
7. Kết thúc quy trình.

## Diagram
<img width="50%" alt="QLBD drawio" src="https://github.com/user-attachments/assets/be8e82d9-3c16-42cc-b623-db94982cd54e" />

## Link Diagram: https://drive.google.com/file/d/10YGyz9WZhYh_w8HVVx9cgIsw2p763w3B/view?usp=sharing

# 5. User Flow - Giao Dịch
## Mục tiêu
Giúp người mua gửi yêu cầu mua sách/tài liệu và giúp người bán xác nhận giao dịch một cách rõ ràng, tránh trùng lặp, đồng thời cập nhật trạng thái bài đăng chính xác.
## Mô tả các bước
1. Người mua tìm thấy bài đăng phù hợp.  
2. Người mua nhấn nút “Đặt mua”.  
3. Ứng dụng hiển thị thông báo “Yêu cầu giao dịch đang chờ xác nhận”.  
4. Người bán mở ứng dụng và xem yêu cầu giao dịch.  
5. Hệ thống hiển thị lựa chọn “Người mua chấp nhận?”  
> * Nếu Người mua chấp nhận →  
>   - Bài đăng chuyển sang trạng thái “Đang chờ giao dịch (Tạm khóa)”.  
>   - Cả hai bên nhận được thông tin liên hệ (email/số điện thoại).  
>   - Người mua và người bán liên hệ bên ngoài ứng dụng để hẹn gặp.  
>   - Sau khi giao dịch thành công, người bán nhấn “Đã bán” để kết thúc bài đăng.  
> * Nếu Người mua không chấp nhận →  
>   - Yêu cầu giao dịch bị từ chối, bài đăng vẫn hiển thị công khai.  
>   - Người mua nhận thông báo từ chối và có thể tìm bài đăng khác.  
6. Kết thúc quy trình.

## Diagram

<img width="50%" alt="Screenshot 2025-10-10 at 00 42 22" src="https://github.com/Nhom-4-ng-i/book-exchange-docs/blob/main/Bản%20sao%20của%20mobile-Giao%20dịch.drawio.png" />

## Link Diagram: https://drive.google.com/file/d/1hcKdUgXWD_k8ivByV3XsfVPcRf0nmP2x/view?usp=sharing

# 6. User Flow – Giỏ hàng
## Mục tiêu
Cho phép người mua dễ dàng theo dõi trạng thái các đơn hàng của mình, đồng thời có thể hủy yêu cầu giao dịch trong trường hợp đặt nhầm hoặc thay đổi quyết định trước khi người bán xác nhận.
## Mô tả các bước
1. Người dùng chọn mục “Giỏ hàng” trên ứng dụng.  
2. Ứng dụng kiểm tra xem có danh sách yêu cầu giao dịch hay không.  
> * Nếu không có → Hiển thị thông báo “Không có danh sách yêu cầu”.  
> * Nếu có → Hiển thị danh sách yêu cầu giao dịch.  
3. Người dùng chọn xem chi tiết đơn hàng hoặc xóa đơn hàng.  
> * Nếu chọn xem chi tiết đơn hàng → Ứng dụng hiển thị thông tin chi tiết đơn hàng.  
> * Nếu chọn xóa đơn hàng → Người dùng nhấn nút “Xóa đơn hàng”, sau đó hiển thị thông báo “Xóa thành công”.  
4. Kết thúc quy trình.

## Diagram

<img width="50%" alt="Screenshot 2025-10-10 at 00 45 41" src="https://github.com/Nhom-4-ng-i/book-exchange-docs/blob/main/Bản%20sao%20của%20mobile-Giỏ%20hàng.drawio.png" />

## Link Diagram: https://drive.google.com/file/d/1hcKdUgXWD_k8ivByV3XsfVPcRf0nmP2x/view?usp=sharing

