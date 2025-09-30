## Xác định mục tiêu nghiên cứu 
Sau khi khảo sát nhu cầu của sinh viên, nhóm nhận thấy việc trao đổi, mua bán sách/tài liệu cũ vẫn chưa có nền tảng chuyên biệt và hiệu quả. Do đó, mục tiêu nghiên cứu của chương này là:
* Phân tích tối thiểu 5 giải pháp hiện tại có liên quan đến việc trao đổi sách/tài liệu cũ.
* Tìm ra điểm mạnh, điểm yếu và khoảng trống của từng giải pháp.
* Xác định cơ sở để chứng minh rằng cần có một ứng dụng mới – Exchange Old Books, nhằm phục vụ trực tiếp cho nhu cầu của sinh viên.

## Xây dựng bộ tiêu chí đánh giá

**Tiền đề**  
Bộ tiêu chí này được xây dựng dựa trên kết quả khảo sát **147** phản hồi (đa số 18–24 tuổi, 132/147 là sinh viên). Những vấn đề nổi bật thu được từ khảo sát: nhiều bài đăng bị **spam**, **thông tin thiếu** (tên, mã môn, tình trạng), **bài bị trôi**, khó **kiểm chứng người bán**, và nhu cầu rõ ràng về **lọc theo môn/ngành, tình trạng, giá, vị trí**. Đồng thời có độ sẵn sàng dùng bản beta cao (125/147 = ~85% Sẵn sàng/Hoàn toàn sẵn sàng).

**Nguyên tắc xây dựng tiêu chí**
- Mỗi tiêu chí **đo lường được** bằng thang điểm/nhãn cụ thể.  
- Có **hướng dẫn chấm** và **mapping** rõ ràng từ câu hỏi khảo sát sang tiêu chí.  
- Chia thành hai nhóm chính: **Tính năng (Functional)** và **Trải nghiệm người dùng (UX)** để thuận tiện phân tích.

### 1. Danh sách tiêu chí, thang đo và lý do (mapping từ khảo sát)

#### A. Nhóm Tính năng (Functional)
1. **Khả năng đăng bán / tìm kiếm sách**  
   - *Lý do (survey):* đa số người dùng từng/muốn đăng tìm sách.  
   - *Thang đo:* Có = 1, Không = 0 → map sang 0–100 (0 / 100).  
   - *Câu khảo sát liên quan:* “Bạn đã từng mua hoặc thanh lý…?”, “Bạn sẽ sử dụng kênh nào…”.

2. **Bộ lọc tìm kiếm chi tiết (ngành, môn, mã môn, tình trạng, giá, vị trí)**  
   - *Lý do:* tính năng này được chọn nhiều trong mục “tính năng cần thiết”.  
   - *Thang đo:* 0 = Không có; 1 = Có lọc cơ bản (giá, khu vực); 2 = Có lọc chuyên sâu (ngành, môn, mã môn, tình trạng) → quy về 0/50/100.  
   - *Câu khảo sát liên quan:* “Khi trao đổi/tìm kiếm… những tính năng nào là cần thiết?”

3. **Cơ chế trao đổi trực tiếp (offline trong trường / hiển thị vị trí)**  
   - *Lý do:* người dùng muốn giao dịch trong khuôn viên để giảm chi phí & tiện lợi.  
   - *Thang đo:* Có = 100; Không = 0.

4. **Cơ chế kiểm duyệt & chống spam (report, verification, moderation)**  
   - *Lý do:* nhiều phản hồi về spam, khó kiểm chứng người bán.  
   - *Thang đo:* 0 = Không; 1 = Có cơ bản (report); 2 = Có đầy đủ (report + verification + duyệt tin) → 0/50/100.

5. **Thông báo theo yêu cầu / Watchlist / Wishlist**  
   - *Lý do:* khảo sát cho thấy người dùng muốn nhận thông báo khi có sách đúng nhu cầu.  
   - *Thang đo:* Có = 100; Không = 0.

6. **Chi phí / Phí giao dịch (tác động đến quyết định người dùng)**  
   - *Lý do:* một số ý kiến lo ngại phí hoa hồng.  
   - *Thang đo:* 0 = Phí cao; 1 = Phí thấp; 2 = Miễn phí hoặc phí tượng trưng → map 0/50/100.

#### B. Nhóm Trải nghiệm người dùng (UX)
1. **Dễ sử dụng (Usability)**  
   - *Thang đo:* 1–5 (map tuyến tính sang 0–100: 1→0, 2→25, 3→50, 4→75, 5→100).  
   - *Câu khảo sát liên quan:* rating/nhận xét về giao diện, tốc độ thao tác.

2. **Giao diện phù hợp với sinh viên (UI phù hợp)**  
   - *Thang đo:* Thấp = 0; Trung bình = 50; Cao = 100.  
   - *Lý do:* nhiều phản hồi mong muốn giao diện thân thiện, mobile-first.

3. **Tốc độ thao tác (Số bước/Thời gian thực hiện thao tác chính)**  
   - *Thang đo:* Chậm = 0; Vừa = 50; Nhanh = 100.  
   - *Ghi chú:* có thể đo bằng user test / heuristic.

4. **Khả năng dùng trên di động (Mobile friendly / Responsive)**  
   - *Thang đo:* Có = 100; Không = 0.

### 2. Trọng số gợi ý (weights)
Để tổng hợp thành **1 điểm tổng (0–100)**, đề xuất gán trọng số dựa trên mức quan tâm từ khảo sát (tính năng quan trọng hơn UX nhưng UX vẫn rất quan trọng):

- Nhóm Tính năng (Functional): **60% tổng**  
  - Bộ lọc chi tiết: 18%  
  - Kiểm duyệt & chống spam: 12%  
  - Đăng/tìm sách: 10%  
  - Trao đổi trực tiếp: 10%  
  - Thông báo theo yêu cầu: 6%  
  - Chi phí/Phí giao dịch: 4%

- Nhóm UX: **40% tổng**  
  - Dễ sử dụng: 18%  
  - Giao diện phù hợp: 10%  
  - Tốc độ thao tác: 7%  
  - Mobile friendly: 5%

### 3. Hướng dẫn chấm & tổng hợp điểm (step-by-step)
1. **Thu thập dữ liệu** cho mỗi giải pháp từ: trải nghiệm trực tiếp, tính năng mô tả, và phản hồi khảo sát.  
2. **Quy đổi** mọi tiêu chí về thang 0–100 theo mô tả ở mục 1.  
3. **Nhân với trọng số** tương ứng rồi cộng lại:  (Trọng số tính theo tỷ lệ phần trăm; chuẩn hóa để tổng = 100).  
4. **So sánh** các giải pháp theo điểm tổng; nêu rõ ưu/nhược điểm chính kèm số liệu minh chứng (ví dụ: “Facebook: điểm tổng 45/100 — nhiều người dùng nhưng thiếu bộ lọc chuyên sâu; 62% người khảo sát báo gặp spam”).  
5. **Kèm nguồn**: với mỗi điểm ghi rõ nguồn (ví dụ: “survey: 63% chọn ‘Nhiều bài đăng spam’”; “quan sát: không có bộ lọc theo mã môn”).

### 4. Mapping tiêu chí ↔ câu hỏi khảo sát (ví dụ)
- **Bộ lọc tìm kiếm chi tiết** ← câu: *“Khi trao đổi/tìm kiếm… tính năng nào là cần thiết?”* (tần suất chọn `Tìm kiếm theo môn học`, `Lọc theo tình trạng`, `Lọc theo giá`, `Lọc theo vị trí`).  
- **Kiểm duyệt & chống spam** ← câu: *“Khi sử dụng kênh hiện tại, bạn thường gặp khó khăn nào?”* (Nhiều bài đăng spam, Khó kiểm chứng uy tín).  
- **Dễ sử dụng / Giao diện / Tốc độ thao tác** ← các câu rating về mức độ hài lòng và nhận xét mở.  
- **Thông báo theo yêu cầu** ← câu chọn `Thông báo khi có sách mới đúng nhu cầu`, `wishlist`.

### 5. Ví dụ áp dụng nhanh (minh hoạ)
- Tổng phản hồi: **147**.  
- *Insight ví dụ:* 125/147 (~85%) **sẵn sàng** dùng bản beta → chứng minh tính khả thi triển khai MVP.  
- *Tính năng ưu tiên theo khảo sát (top picks):* `Tìm kiếm theo môn học`, `Lọc theo tình trạng`, `Lọc theo vị trí`, `Thông báo`, `Liên hệ trực tiếp` — do đó các tiêu chí liên quan được gán trọng số cao hơn.

## Thực tế trải nghiệm giải pháp
Sau khi khảo sát nhu cầu của gần 150 Học sinh/Sinh viên của các trường Trung học/Đại học khu vực thành phố Hồ Chí Minh thì nhóm tôi thu được kết quả như sau:
<img width="875" height="437" alt="image" src="https://github.com/user-attachments/assets/1dcea906-e647-4dd1-ab28-007e96d66762" />

### Nền tảng Facebook - Các group, các page pass sách cũ, các nhóm học tập của trường Đại học
* **Ưu điểm:**
> * Dễ tiếp cận, nhiều sinh viên đã quen dùng, thông tin trao đổi phong phú.
> * Có một cộng đồng rộng lớp với nhiều người có cùng nhu cầu.
> * Dễ tham gia vào các group, dễ dàng đăng bài.

* **Nhược điểm:**
> * <img width="861" height="680" alt="image" src="https://github.com/user-attachments/assets/49d5a32b-7fb0-4546-847b-531d67b91fb1" />
> * Không nêu rõ tình trạng và thông tin chi tiết của sách, dẫn đến việc dễ bị mua sách không chất lượng như mong muốn.
> * <img width="860" height="679" alt="image" src="https://github.com/user-attachments/assets/08b4c704-864b-4f4d-a3b2-6ea9d833cc1f" />
> * Không rõ thông tin người bán sách, dẫn đến việc dễ bị lừa đảo, bị scam.
> * <img width="1919" height="801" alt="image" src="https://github.com/user-attachments/assets/a46888a2-8f72-42c0-8a27-33f950a6e8df" />
> * Không có tính năng tìm kiếm bộ lọc, khó tìm sách mong muốn.
> * Không có khu vực, địa điểm trao đổi cụ thể dẫn đến việc khi tìm được sách mong muốn nhưng địa điểm trao đổi lại quá xa.
> * Đăng bài dễ bị trôi, gặp spam.

* **Khoảng trống:**
> * Cộng đồng quá rộng lớn dẫn đến việc phạm vi thể loại sách quá rộng dẫn đến việc tìm sách phù hợp với học tập bị hạn chế.

### Nền tảng Shopee, Chợ tốt
* **Ưu điểm:**
> * Thông tin người dùng được kiểm duyệt, giảm thiểu việc bị scam.
> * Được chọn khu vực cụ thể.
> * Có hỗ trợ bộ lọc tìm kiếm giúp tìm kiếm sách mong muốn dễ dàng.

* **Nhược điểm:**
> * <img width="1919" height="872" alt="image" src="https://github.com/user-attachments/assets/3ea27b83-6acf-4193-bf6b-6454faf1a376" />
> * Không kiểm duyệt các loại sách đăng lên, dẫn đến việc môi trường trao đổi sách bị ảnh hưởng.
> * Không chuyên biệt cho sinh viên, nhiều thông tin rao vặt khác khiến khó tập trung tìm sách/tài liệu.
> * Không hỗ trợ trao đổi trực tiếp trong trường, chi phí vận chuyển làm giảm tính tiện lợi.
> * Có nhiều loại sản phẩm không phải là sách được đăng lên, sách cũng Không được phân loại theo môn/ngành gây khó khăn cho người dùng.

* **Khoảng trống:**
> * Tiền mua/bán sách bị chia hoa hồng với nền tảng.

### Thư viện, câu lạc bộ trao đổi sách
* **Ưu điểm:**
> * Được kiểm tra tình trạng sách trực tiếp.
> * Quy trình minh bạch, không sợ bị scam.
* **Nhược điểm:**
> * Phải đến trực tiếp địa điểm để thực hiện trao đổi.
> * Bị khó khăn trong việc kiểm duyệt tình trạng vì có nhiều yêu cầu về tình trạng cao, quy tắc, quy trình.
* **Khoảng trống:**
> * Thường là cho tặng, quyên góp vào thư viện, không được trả phí.

### Báo cáo nghiên cứu thị trường
Dựa trên khảo sát và trải nghiệm trực tiếp, nhóm tiến hành phân tích so sánh các nền tảng/giải pháp hiện tại với ứng dụng Exchange Old Books theo bộ tiêu chí đã xây dựng.
| Giải pháp               | Dễ sử dụng | Bộ lọc tìm kiếm chi tiết | Cơ chế trao đổi trực tiếp      | Kiểm duyệt/Chống spam | Mức độ phù hợp SV | Ghi chú chính                                                                 |
|--------------------------|------------|---------------------------|--------------------------------|-----------------------|-------------------|-------------------------------------------------------------------------------|
| Facebook Group/Page      | Vừa        | Không                    | Có, nhưng không rõ ràng        | Không                 | Trung bình        | Nhiều người tham gia nhưng khó tìm sách, dễ scam, thông tin trôi nhanh.      |
| Shopee, Chợ Tốt          | Dễ         | Có (theo danh mục chung) | Không (đa số qua ship COD)     | Có                    | Thấp              | Phù hợp TMĐT, nhưng không chuyên biệt cho sinh viên, tốn phí & hoa hồng.     |
| Thư viện/CLB trao đổi sách | Khó       | Không                    | Có, tại chỗ                    | Có                    | Trung bình        | Minh bạch nhưng quy trình phức tạp, thường thiên về tặng hơn là trao đổi.    |
| Exchange Old Books       | Dễ         | Có (ngành, môn, tình trạng, giá, vị trí) | Có, trực tiếp trong trường | Có (report & duyệt)  | Cao               | Nền tảng chuyên biệt, lọc chi tiết, giao diện thân thiện, phù hợp sinh viên. |

### Điều kiện hoàn thành
* Khảo sát thực tế gần 150 học sinh/sinh viên tại TP. Hồ Chí Minh về nhu cầu trao đổi, mua bán sách cũ.
* Trải nghiệm trực tiếp các nền tảng phổ biến: Facebook Group/Page, Shopee, Chợ Tốt, và mô hình thư viện/câu lạc bộ trao đổi sách.
* Ghi nhận ưu/nhược điểm của từng giải pháp thông qua ảnh chụp màn hình minh chứng và ý kiến phản hồi từ người dùng.
* Xây dựng bộ tiêu chí khách quan, chia thành nhóm Tính năng và Trải nghiệm người dùng, để đảm bảo đánh giá công bằng.
* Tổng hợp kết quả thành bảng so sánh, minh chứng khoảng trống thị trường và làm cơ sở cho đề xuất giải pháp mới.

### Kết luận
Qua phân tích có thể thấy:
1. Điểm mạnh của các giải pháp hiện tại
> - Facebook/Zalo Group có cộng đồng lớn, dễ tiếp cận.
> - Shopee/Chợ Tốt có hệ thống thương mại điện tử chuyên nghiệp, hỗ trợ thanh toán và giao hàng.
> - Thư viện/CLB trao đổi sách đảm bảo minh bạch, hạn chế rủi ro scam.
> - Đa dạng nguồn sách: Người dùng có thể dễ dàng tìm kiếm nhiều loại sách từ học thuật đến giải trí.
> - Nền tảng phổ biến, dễ tiếp cận: Các kênh như Facebook Marketplace, nhóm cộng đồng, hay các sàn TMĐT quen thuộc với sinh viên.
> - Tiện lợi trong giao dịch: Một số nền tảng hỗ trợ nhắn tin nhanh, trao đổi trực tiếp giữa người mua và người bán.
> - Khả năng tiết kiệm chi phí: Người mua có thể tìm được sách giá rẻ hơn so với mua mới.

2. Khoảng trống chưa được giải quyết
> - Thiếu nền tảng chuyên biệt cho sinh viên.
> - Chưa tối ưu cho trao đổi trực tiếp trong khuôn viên trường (giảm chi phí, tăng tiện lợi).
> - Chưa có cơ chế kiểm chứng chất lượng sách → Người mua lo ngại tình trạng sách không như mô tả.  
> - Thiếu tính năng quản lý giao dịch → Không theo dõi được lịch sử mua bán, khó giải quyết tranh chấp.  
> - Giao diện chưa tối ưu cho sinh viên → Khó tìm kiếm sách học tập theo môn học, trường hoặc nhu cầu cụ thể.  
> - Chưa có hệ thống đánh giá đáng tin cậy → Độ tin cậy của người bán chưa được đảm bảo.  
> - Không có tính năng hỗ trợ học tập mở rộng → Như gợi ý tài liệu liên quan, chia sẻ review học phần.  
> - Không có tính năng thông báo sách mà người dùng muốn khi có.

3. Hướng đi của ứng dụng nhóm đề xuất
Ứng dụng mà nhóm phát triển sẽ tập trung giải quyết các vấn đề còn thiếu:  
> - Giao diện thân thiện, dễ sử dụng.
> - Xây dựng hệ thống đánh giá và xác thực để tăng niềm tin giữa người mua và người bán.  
> - Tối ưu trải nghiệm cho sinh viên: Cho phép lọc sách theo môn học, ngành, trường học, giá, tình trạng sách.  
> - Tích hợp quản lý giao dịch: Theo dõi lịch sử mua bán, hỗ trợ xác nhận tình trạng sách.  
> - Tăng cường yếu tố cộng đồng: Cho phép sinh viên review sách, chia sẻ kinh nghiệm học tập.  
> - Hướng đến một nền tảng chuyên biệt cho sinh viên: Khác biệt so với các kênh TMĐT hoặc group chung, giúp tập trung đúng đối tượng và nhu cầu.  
