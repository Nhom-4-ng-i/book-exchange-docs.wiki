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

<img width="50%" alt="Screenshot 2025-10-10 at 00 43 48" src="https://scontent.fsgn5-5.fna.fbcdn.net/v/t1.15752-9/553754424_1933415237558396_4067990400441829361_n.png?_nc_cat=108&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeHRTl_wio2V0X-x2vzyLXKmJ8d1OLj5zyMnx3U4uPnPIwQWfC47Wh7eSKGsFf-x4De2ecfoYFmGg7sCNVh6ZfVQ&_nc_ohc=TH5Oa6vndCQQ7kNvwFW7X6v&_nc_oc=Adk7F2vltoVGYTYRr24zPY_G-HROEKMj_RBepu15h-kDy5EtgdvX24FzZxdYqL0gPO8&_nc_zt=23&_nc_ht=scontent.fsgn5-5.fna&oh=03_Q7cD3gHC_zRMaQfrJZ-yHzLCoA543WntVYo0WXIWWOVsoBdTHg&oe=690F5F59" />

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

<img width="50%" alt="Screenshot 2025-10-10 at 00 42 22" src="https://scontent.fsgn5-5.fna.fbcdn.net/v/t1.15752-9/553447296_1325662369053767_2544911713991122445_n.png?_nc_cat=108&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeH2zk22A98TBYolX1Mj1Q9pe7_9zY2mjxZ7v_3NjaaPFu098P9EJliGcv9y0ckDQRIGbUBF1cvUwqUXMoLbLBUV&_nc_ohc=pHoTN6BtemUQ7kNvwGfZmBW&_nc_oc=AdmRrWYfl3IN_VrgyUtwOtukE_KtkFZY06KuzkiRA8hKnB2o4trTdgbQVFcHt-Tl724&_nc_zt=23&_nc_ht=scontent.fsgn5-5.fna&oh=03_Q7cD3gFLqRLN6TXP7ERGuMPfpKTi08FGexKIWJtwmMJ9YMXkNA&oe=690F8172" />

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

<img width="50%" alt="Screenshot 2025-10-10 at 00 45 41" src="https://scontent.fsgn5-5.fna.fbcdn.net/v/t1.15752-9/554817717_829934882944194_3899796145262631785_n.png?_nc_cat=108&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeH1UJvz0_16wU4CXYXdzUpF0Du28pLMWxfQO7byksxbF_pl5_UxwhfAK8ZSnc3-vcFMgzDfeKd8z4NMQPIdDJdL&_nc_ohc=3QWhFIF51usQ7kNvwE4-f22&_nc_oc=AdmpWiKNQLN2qbqD5byFhasqKb9Q8_zJnSvenys1wuXQ3l8o3j4rlnfMxtd4NUm0kwU&_nc_zt=23&_nc_ht=scontent.fsgn5-5.fna&oh=03_Q7cD3gEntxMFMgNLOzx2Mh9In_aDYMQq_AcUHwxqQPxlXSIO4A&oe=690F7E61" />

## Link Diagram: https://drive.google.com/file/d/1hcKdUgXWD_k8ivByV3XsfVPcRf0nmP2x/view?usp=sharing

