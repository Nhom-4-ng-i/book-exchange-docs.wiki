## Xác định mục tiêu nghiên cứu 
Sau khi khảo sát nhu cầu của sinh viên, nhóm nhận thấy việc trao đổi, mua bán sách/tài liệu cũ vẫn chưa có nền tảng chuyên biệt và hiệu quả. Do đó, mục tiêu nghiên cứu của chương này là:
* Phân tích tối thiểu 5 giải pháp hiện tại có liên quan đến việc trao đổi sách/tài liệu cũ.
* Tìm ra điểm mạnh, điểm yếu và khoảng trống của từng giải pháp.
* Xác định cơ sở để chứng minh rằng cần có một ứng dụng mới – Exchange Old Books, nhằm phục vụ trực tiếp cho nhu cầu của sinh viên.

***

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

***

## Danh sách và thực tế trải nghiệm giải pháp

Sau khi khảo sát nhu cầu của gần 150 Học sinh/Sinh viên của các trường Trung học/Đại học khu vực thành phố Hồ Chí Minh thì nhóm tôi thu được kết quả như sau:
<p align="center">
<img width="875" height="437" alt="image" src="https://github.com/user-attachments/assets/1dcea906-e647-4dd1-ab28-007e96d66762" />
</p>

### Facebook Marketplace - Các group, các page pass sách cũ, các nhóm học tập của trường Đại học
* **Lý do chọn giải pháp**  
> * Là kênh được nhiều sinh viên sử dụng nhất để mua bán đồ cũ, trong đó có sách.  
> * Miễn phí đăng tin, dễ tiếp cận, có sẵn trong ứng dụng Facebook quen thuộc.  
> * Nhiều người bán, nguồn sách đa dạng. 

* **Ưu điểm:**
> * Giao diện quen thuộc, dễ tiếp cận, nhiều sinh viên đã quen dùng, thông tin trao đổi phong phú.
> * Có một cộng đồng rộng lớp với nhiều người có cùng nhu cầu.
> * Dễ tham gia vào các group, dễ dàng đăng bài.
> * Có tìm kiếm chung cho tất cả bài viết

* **Nhược điểm:**
<p align="center">
<img src="https://scontent.fsgn5-14.fna.fbcdn.net/v/t1.15752-9/552699600_765095529687020_2540091303661557992_n.jpg?_nc_cat=101&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeHcOBMTmJD9VSUaxawcwrDXrqhTs_2YxKOuqFOz_ZjEo2MKdPY7QCVF-ZIav7TWj6Fak5UCdoLGMYcbxBP-3n1H&_nc_ohc=n7HKhzpsUHcQ7kNvwH69Wws&_nc_oc=AdnGin57YBftxll75P9uoZMHDChE4jhsIYCFsOm1nd7D0rXv5OBDNHPbSGVrYtu4uVI&_nc_zt=23&_nc_ht=scontent.fsgn5-14.fna&oh=03_Q7cD3QE7v0z96UkO32YBWrbpoxbCYqzgXMm3Y0yEiyDik1_Daw&oe=69039E79" width="20%" />
</p>

> * Không nêu rõ tình trạng và thông tin chi tiết của sách, dẫn đến việc dễ bị mua sách không chất lượng và không như yêu cầu như mong muốn hoặc muốn biết chi tiết về phần gì phải thao tác hỏi liên tục với người bán (nếu nhiều người dẫn đến người bán phải gửi đi gửi lại 1 đoạn tin nhắn cho nhiều người nhiều lần).
> * Không rõ thông tin người bán sách, dẫn đến việc dễ bị lừa đảo.
> * Giá cả không rõ ràng.

<p align="center">
<img src="https://scontent.fsgn5-14.fna.fbcdn.net/v/t1.15752-9/552699600_765095529687020_2540091303661557992_n.jpg?_nc_cat=101&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeHcOBMTmJD9VSUaxawcwrDXrqhTs_2YxKOuqFOz_ZjEo2MKdPY7QCVF-ZIav7TWj6Fak5UCdoLGMYcbxBP-3n1H&_nc_ohc=n7HKhzpsUHcQ7kNvwH69Wws&_nc_oc=AdnGin57YBftxll75P9uoZMHDChE4jhsIYCFsOm1nd7D0rXv5OBDNHPbSGVrYtu4uVI&_nc_zt=23&_nc_ht=scontent.fsgn5-14.fna&oh=03_Q7cD3QE7v0z96UkO32YBWrbpoxbCYqzgXMm3Y0yEiyDik1_Daw&oe=69039E79" width="20%" />
</p>

> * Không có tính năng bộ lọc dẫn đến khó tìm kiếm theo ý mình, khó tìm sách mong muốn (do không phải lúc nào người đăng pass cũng để giá và tên sách ở mô tả làm cho lúc tìm thì không ra những bài viết đó).
> * Không có khu vực, địa điểm trao đổi cụ thể dẫn đến việc khi tìm được sách mong muốn nhưng địa điểm trao đổi lại quá xa.
> * Đăng bài dễ bị trôi, gặp spam.

* **Khoảng trống:**
> * Cộng đồng quá rộng lớn dẫn đến việc phạm vi thể loại sách quá rộng dẫn đến việc tìm sách phù hợp với học tập bị hạn chế.

### Nền tảng Shopee

* **Lý do chọn giải pháp**  
> Ứng dụng Thương mại điện tử lớn, có hệ thống đánh giá uy tín, nhiều shop đăng sách cũ.  

* **Ưu điểm:**
> * Có bộ lọc, tìm kiếm dễ.
> * Người bán có đánh giá, hạn chế lừa đảo.
> * Giao dịch an toàn qua sàn.

* **Nhược điểm:**
<p align="center">
<img src="https://scontent.fsgn5-14.fna.fbcdn.net/v/t1.15752-9/551069516_1317826019727749_6025046962236515608_n.jpg?_nc_cat=101&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeF6obKB5wicrLAstpthQxH1IStyZClKKjohK3JkKUoqOpJDjQ9EIdnqFc5zm44k7hIoW2Kr7o2nVr7eOR7w9PWZ&_nc_ohc=2cbQWGaL1L0Q7kNvwGwq38P&_nc_oc=Adm92meD-6Wf-N3johK-Vtw97IjvbmmHWFcWgcOwxIlgQRDWHmRrsW4DphXkw0jNMZY&_nc_zt=23&_nc_ht=scontent.fsgn5-14.fna&oh=03_Q7cD3QExD3bWfkaaNg3mj__MXWYjvUD5a99OzPS06zVvgRELaw&oe=69038FE3"  width="20%" />
</p>

> * Ít sách chuyên ngành → chủ yếu là tiểu thuyết, kỹ năng khó tìm kiếm các sách chuyên ngành, tài liệu học tập.

<p align="center">
  <img src="https://scontent.fsgn5-9.fna.fbcdn.net/v/t1.15752-9/551830468_826558886381816_3198838054798056760_n.jpg?_nc_cat=102&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeFQAP_q5PgSqk6B0MXsHEsRF5j_CLiR9iwXmP8IuJH2LDqifc1gjWqn8hBCyB2rxn0tozp6n9X4Nzj3wV-iPDXf&_nc_ohc=CMb6DssvSdIQ7kNvwFKrTK7&_nc_oc=Adk9EPmhM-jM2H4GXcqWYbjmtpYkf3Izi2tqgfErzz1COwXohQlQhCzh62EovkdJtMU&_nc_zt=23&_nc_ht=scontent.fsgn5-9.fna&oh=03_Q7cD3QF_4Ebnb0g_el9P3d-_tL_-gKhKFu-ex53Az3yLVZ4zWQ&oe=69038AFC" width="30%"/>
  <img src="https://scontent.fsgn5-5.fna.fbcdn.net/v/t1.15752-9/552958357_1667214977278888_4683381171034878117_n.jpg?_nc_cat=100&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeHMWo3ksHeuyZmXfgG5flW5UwqRnk8fpytTCpGeTx-nK4jlZzrLTZzaBjeXxKJ9YuX9h0TAmaSFhrQrOwPx6cRp&_nc_ohc=mnOS4ygtZJUQ7kNvwEQqm3w&_nc_oc=AdktpoTYTOnFrz6lj0bSaF1NZ8dFBpLCqyjyK2rdr1n--mTECoVXAQUSWD1J7xnqrD8&_nc_zt=23&_nc_ht=scontent.fsgn5-5.fna&oh=03_Q7cD3QHC0XcSXnE0wnzHEeeoAAbk1VVEg6ywIUxMlkOgocHhHQ&oe=69038C90" width="30%"/>
  <img src="https://scontent.fsgn5-14.fna.fbcdn.net/v/t1.15752-9/551619371_811189108122594_1442321638066584952_n.jpg?_nc_cat=106&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeGE0YRC-e87mmwrmBlRJ4KGJ0xQL8N2F2QnTFAvw3YXZMDcAeYcEoSgmJiLSmJfK9cq1DOvYvMcGyGsKONzfJEz&_nc_ohc=aY42WUpgR1EQ7kNvwHwzr6Y&_nc_oc=AdmaWm5MR5BQ700qptF2qwngmr2Ny1TMzl9BOI_cD1fMJmzS-lr9sc18BPxuLtjf6Q0&_nc_zt=23&_nc_ht=scontent.fsgn5-14.fna&oh=03_Q7cD3QHZiNthdFmEEBy1hjaIgSd64mo6eKI8PzcmsIuZ2LRfJw&oe=69037958" width="30%"/>
</p>

> * Các thao tác quá phức tạp để đăng sách.  
> * Có tiền hoa hồng và các chi phí khác dù bán chỉ 1 quyển duy nhất.  
> * Luật lệ nhiều về quy trình do app làm rộng rãi, đăng được nhiều loại hàng.  

* **Khoảng trống:**
> * Không tập trung cho nhu cầu sinh viên.

### Nền tảng Chợ tốt

* **Lý do chọn giải pháp**  
> * Ứng dụng Thương mại điện tử lớn, có hệ thống đánh giá uy tín, nhiều shop đăng sách cũ.  

* **Ưu điểm:**
<p align="center">
  <img src="https://scontent.fsgn5-10.fna.fbcdn.net/v/t1.15752-9/552137804_1944543869660877_4647959045124629326_n.jpg?_nc_cat=107&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeG3jLxoy_6n4GlxrbMRpcS1U_wJX-iKrV1T_Alf6IqtXQFQMY6sqxff0OY-oVG9_0fEuzxmjCslZyjYCMAyybGu&_nc_ohc=Yhk2sxnHyWcQ7kNvwG2muaP&_nc_oc=Adlm2bxIchcXuCJIUd4mvMQ8QxCUFpnkmlF275lEPA5znTv_84DxZGhmB0fNY7ztQh8&_nc_zt=23&_nc_ht=scontent.fsgn5-10.fna&oh=03_Q7cD3QGMpDocTtMINIkGKzfBd4Msszb46Jq1gHypq3saqZAcZQ&oe=69039520" width="30%"/>
  <img src="https://scontent.fsgn5-5.fna.fbcdn.net/v/t1.15752-9/554042883_777176141610354_2341417216388143683_n.jpg?_nc_cat=100&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeFxcryTxlC8OO48t5stRtntfNvQBGlIG4B829AEaUgbgJBa9cvBBDaZVZkAAWlbSkeeOiuHq_HXRMvEpb5Trc0l&_nc_ohc=gYqh71e1UvcQ7kNvwHHBOgV&_nc_oc=AdnTAoTNYQdMy_6o5JuPI6ur4r-cN0ZxxUu4SK78m-52KizL_OLv12PhB3cRGHXVzQI&_nc_zt=23&_nc_ht=scontent.fsgn5-5.fna&oh=03_Q7cD3QGmVY2uX23Y4aR436rZjE6AebprBS6jOA0yZMf0w43hdA&oe=6903A6FD" width="30%"/>
  <img src="https://scontent.fsgn5-9.fna.fbcdn.net/v/t1.15752-9/552642955_1309904940678734_7460817205810276456_n.jpg?_nc_cat=105&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeHSupaMfNK_2osoOZ2W7UBJrQzYNRZ_W1atDNg1Fn9bVuhTNu957PHyuqBkm91587sYZM1ArsY6TFwTFzxDPxDa&_nc_ohc=OvIMr5N-opUQ7kNvwGJeo4z&_nc_oc=AdmCU4QMuTWBXyX14_3oJQB7SMxi0W94ehy6Ar9YWtp7lx-PPWywvjaikWItIVhY7cI&_nc_zt=23&_nc_ht=scontent.fsgn5-9.fna&oh=03_Q7cD3QGvOJfy8HMVvLBsrmZimPY2kX1Em8YTYnO6RBP7ODTlcA&oe=69037E4F" width="30%"/>
</p>

> * Giao diện dễ hiểu, dễ sử dụng.  
> * Dễ đăng bán, dễ tìm kiếm theo khu vực.  
> * Có nhiều người bán lẻ.  
> * Có bộ lọc nâng cao (giá, tình trạng, địa điểm).  

* **Nhược điểm:**
<p align="center">
<img  width="20%"  src="https://scontent.fsgn5-12.fna.fbcdn.net/v/t1.15752-9/552683519_1427810224984928_3767260051632316519_n.jpg?_nc_cat=103&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeHBPbrLmtskuDsoZFVoWr--zJxMmhPVs_TMnEyaE9Wz9NFcuC6_HLda9YeUhHu7YHeCUxNt2aySUO5XtObtjFJh&_nc_ohc=oX1FdIPwVeQQ7kNvwGWo8cj&_nc_oc=AdmCiomeRTOaovgVItFvDBgBYK1Vp-s_5ewOgaRfGm9bDC9VIIeMgteMLq8VzZGeJB8&_nc_zt=23&_nc_ht=scontent.fsgn5-12.fna&oh=03_Q7cD3QGc_eB3SbHpMEU2kQo8REO2XbwdHADxgQu6Zjc2-jjXhg&oe=69039DD0" />
</p>

> * Ít sách chuyên ngành → chủ yếu là bán đồ cũ, loại đồ bán quá rộng và ít người pass sách cũ trên nền tảng.
> * Phạm vi quá rộng dẫn đến không chuyên sau cho người đang cần tài liệu và sách để học.

* **Khoảng trống:**
> Không tập trung cho nhu cầu sinh viên.

### Nền tảng ThriftBooks

* **Lý do chọn giải pháp**  
> Đây là một trong những ứng dụng thương mại điện tử chuyên về sách lớn nhất tại Mỹ, có uy tín lâu năm, hệ thống đánh giá rõ ràng, kho sách phong phú cả sách mới lẫn sách cũ.

* **Ưu điểm:**
<p align="center">
  <img src="https://scontent.fsgn5-12.fna.fbcdn.net/v/t1.15752-9/552981958_1587821838857192_1284707597111936304_n.jpg?_nc_cat=103&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeEYVDWuG_OE_eEJMAitdRPjnZUxGNL-WjadlTEY0v5aNgp799_9c5YTpK7nUF-XQx5ZKjXpCg-flLZXWQ0uXG2A&_nc_ohc=4PQtrADufpUQ7kNvwGO4hTM&_nc_oc=Adnl3mmCxtn8c52LFY16-5QtMQ_6FhneQY_1jUT9lmZ_VGgG2lrG_cc3npWhQdwS2kk&_nc_zt=23&_nc_ht=scontent.fsgn5-12.fna&oh=03_Q7cD3QGjG4Dk8waP8H81Wd8vKotx0rmCTtAhYm1b6BHehYTpYQ&oe=6903A5A3" width="30%"/>
  <img src="https://scontent.fsgn5-5.fna.fbcdn.net/v/t1.15752-9/554049644_660732113766652_8675852632657225495_n.jpg?_nc_cat=100&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeGqhd4GqjZu6ekZi19ErYDQ95EBzzeSlrH3kQHPN5KWsTOQoMnOqOZJXquOrKdJ8fYJH0mmWEi-7wOfekd2GXYq&_nc_ohc=yDnEofwBNwgQ7kNvwHkebL8&_nc_oc=Adk2b-1IpgKRHz_Ff1oQa-GPfoJsqw81MBso1dWTtKrVaADXRsnzgPDJYm0F6QXLLpc&_nc_zt=23&_nc_ht=scontent.fsgn5-5.fna&oh=03_Q7cD3QGRir4Hsxmus3vsKsb9P2-rmHyeQV1t48p3IC3gzVoEzA&oe=69038C9B" width="30%"/>
  <img src="https://scontent.fsgn5-10.fna.fbcdn.net/v/t1.15752-9/553564739_1588591602106381_1051914888294297528_n.jpg?_nc_cat=107&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeFm5LE73pvPi0CTd9AVP3q53_TdNhoeOyff9N02Gh47J9tUXLXN1mcfrPuBlDyqJ-4qVoeLqrVGYMH2rDmrQj7P&_nc_ohc=YgLNRgZVQB8Q7kNvwGFAMve&_nc_oc=AdkMBraN_AJvzWZUYdxggM_p5I5BGS70vqoVcuK_NV8lnY5gHVv6620GhFpr6OkyJOQ&_nc_zt=23&_nc_ht=scontent.fsgn5-10.fna&oh=03_Q7cD3QH7NLdlSj8tcSYQBBrpBV2yetDqiRSDeygWUz_d77vQ6Q&oe=69038339" width="30%"/>
</p>

> * Kho sách cực kỳ lớn, nhiều thể loại (giáo trình, văn học, truyện, sách tham khảo).  
> * Có hệ thống xếp hạng chất lượng sách (New, Like New, Good, Acceptable).  
> * Giá thành thường rẻ hơn mua mới.  
> * Giao diện dễ dùng, có bộ lọc nâng cao (giá, thể loại, tình trạng sách).  

* **Nhược điểm:**
> * Không có sách chuyên sâu của trường nếu học ở Việt Nam như sách chương trình dạy Giải tích 1 của đại học Bách Khoa,... .
> * Ứng dụng chưa phổ biến tại Việt Nam → mua bán chủ yếu ở thị trường Mỹ.
> * Chi phí vận chuyển về VN cao, thời gian giao lâu.
> * Không có tính năng trao đổi trực tiếp giữa sinh viên trong nước.

* **Khoảng trống:**
> Mặc dù mạnh về sách quốc tế, nhưng chưa đáp ứng được nhu cầu sinh viên Việt Nam cần pass nhanh sách giáo trình, tài liệu học tập với chi phí thấp và trong phạm vi nội địa.

### Nền tảng VNUHCM Libraries

* **Lý do chọn giải pháp**  
> Đây là hệ thống thư viện điện tử của Đại học Quốc gia TP.HCM, cung cấp tài nguyên học thuật phong phú cho sinh viên, giảng viên và nhà nghiên cứu trong khối ĐHQG.

* **Ưu điểm:**
<p align="center">
  <img src="https://scontent.fsgn5-14.fna.fbcdn.net/v/t1.15752-9/553942602_822126160497786_5949139640335607023_n.jpg?_nc_cat=101&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeGv_R6Ja_uB33N0L69pgXA91qdBD5VjgRHWp0EPlWOBEUAyIoLqnhXl8EAu3tOAO4_SZlptzSOr1PbCDNTp-pb5&_nc_ohc=GWE4hWqeLQAQ7kNvwE8OVgm&_nc_oc=AdnZQZMc4OR0SES42ORp2Xr5HHbZa_rd1WHmQVeOezzhCMeHLLB0dMy5sr19IuWwvvE&_nc_zt=23&_nc_ht=scontent.fsgn5-14.fna&oh=03_Q7cD3QEwFUcnKa71ZAdz5wssTbmHJ6tpW_9nzSJ6ZJFO4c9gDA&oe=69038288" width="30%"/>
  <img src="https://scontent.fsgn5-15.fna.fbcdn.net/v/t1.15752-9/552406643_1132021772197465_5479194416680047477_n.jpg?_nc_cat=111&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeFTtiS4W2K6gK_Spkc8-NS2IzQ4b3EJYicjNDhvcQliJw0ap5a8TL8gLGD6r-2CA_28BnGbnH96u7sh3tEfaOEw&_nc_ohc=iL1x6s8fbQAQ7kNvwGSukyD&_nc_oc=AdlUcwwvFwohiWGvGlvDN1fgj05vRMxMStJumfatZY2rpyXn6IaehKHwcA08x72ShvI&_nc_zt=23&_nc_ht=scontent.fsgn5-15.fna&oh=03_Q7cD3QGHj70uLfUJ29axAse153Vf_24Hn__GbfKmg9Tp0yyjpA&oe=69039C43" width="30%"/>
</p>

> * Kho tài liệu học thuật chính thống, bao gồm giáo trình, luận văn, tạp chí khoa học.  
> * Có liên kết với nhiều cơ sở dữ liệu quốc tế (Springer, IEEE, Elsevier…).  
> * Giao diện đơn giản, hỗ trợ tìm kiếm.  
> * Giao diện dễ dùng, có bộ lọc nâng cao (giá, thể loại, tình trạng sách).  
> * Dễ dàng truy cập bằng tài khoản sinh viên trong hệ thống ĐHQG.
> * Không tốn chi phí thuê sách.

* **Nhược điểm:**
> * Hạn chế truy cập: chỉ sinh viên và giảng viên ĐHQG mới sử dụng được đầy đủ tính năng.
> * Chưa hỗ trợ thu gom sách hoặc pass sách cho sinh viên / chỉ xử lý được bên phía người mua còn người bán thì chưa.
> * Chưa có nhiều tài liệu scan sẵn, nhiều sách vẫn cần đến thư viện mượn bản giấy.
> * Có thời hạn mượn và thời gian gia hạn nhất định.
> * Yêu cầu về bảo quản sách mượn nghiêm ngạch.

* **Khoảng trống:**
> Mặc dù mạnh về tài liệu học thuật và cơ sở dữ liệu quốc tế, nhưng chưa đáp ứng được nhu cầu chia sẻ và trao đổi sách trực tiếp giữa sinh viên. Điều này tạo ra khoảng trống cho một ứng dụng hỗ trợ pass giáo trình, tài liệu cũ, hoặc mượn – cho mượn nhanh trong nội bộ sinh viên, giúp tiết kiệm thời gian.

***

## Báo cáo nghiên cứu thị trường

**Tổng quan**  
Sau khi khảo sát thực tế **147** học sinh / sinh viên (TP. HCM) và trực tiếp trải nghiệm nhiều nền tảng (Facebook groups, Shopee, Chợ Tốt, ThriftBooks, hệ thống thư viện VNUHCM), nhóm tiến hành so sánh các giải pháp hiện có theo bộ tiêu chí đã xây dựng (Tính năng & UX). Kết quả cho thấy mặc dù mỗi nền tảng có điểm mạnh riêng, nhưng vẫn tồn tại nhiều **khoảng trống** quan trọng đối với nhu cầu trao đổi—mua bán sách **dành cho sinh viên** (lọc theo môn/ngành, giao dịch nội bộ trường, kiểm duyệt chất lượng, tránh spam, v.v.).

> **Một vài insight từ khảo sát (147 phản hồi)**  
> - Khoảng **70%** người tham gia từng gặp khó khăn khi tìm / pass sách cũ (nguyên nhân chính: thông tin thiếu, bài trôi, khó tìm theo môn).  
> - **Top tính năng** được mong muốn (số lượt chọn / % trên 147 phản hồi):
>   - **Tìm kiếm theo môn học / ngành** — **103** (70.1%)  
>   - **Lọc theo tình trạng sách (mới/khá/rách...)** — **92** (62.6%)  
>   - **Lọc theo giá (miễn phí, <50k, 50–100k, ...)** — **89** (60.5%)  
>   - **Lọc theo vị trí (cùng trường, gần khuôn viên...)** — **69** (46.9%)  
>   - **Liên hệ trực tiếp với người cho/bán** — **63** (42.9%)  
>   - **Xem trước ảnh / preview nội dung** — **58** (39.5%)  
>   - **Theo dõi / tạo “wishlist” sách muốn** — **54** (36.7%)  
>   - **Thông báo khi có sách mới đúng nhu cầu** — **40** (27.2%)  
> - Khoảng **~85%** người khảo sát cho biết **sẵn sàng** thử bản beta nếu có nền tảng phù hợp.
### Ma trận so sánh

| Giải pháp                        | Dễ sử dụng (1–5) | Bộ lọc tìm kiếm chi tiết                       | Cơ chế trao đổi trực tiếp                       | Kiểm duyệt / Chống spam      | Mức độ phù hợp SV | Ghi chú chính                                                                 |
|----------------------------------|:-----------------:|:----------------------------------------------:|:-----------------------------------------------:|:----------------------------:|:-----------------:|:-------------------------------------------------------------------------------|
| **Facebook Group / Marketplace** | 3 (Vừa)            | **Không** (chung, không theo môn)              | Có — nhưng không chính thức / không tiện         | Yếu                         | Trung bình        | Cộng đồng lớn; bài trôi nhanh; thiếu lọc theo ngành/môn; rủi ro scam.         |
| **Shopee**                       | 4 (Dễ)             | Có (theo danh mục / keyword)                    | **Không** (đa số ship COD)                       | Trung bình / Có (sàn kiểm soát) | Thấp             | An toàn giao dịch; ít sách chuyên ngành; phí & ship cao.                      |
| **Chợ Tốt**                      | 3–4 (Dễ)           | Có (khu vực, giá, tình trạng)                   | Có (gặp trực tiếp theo khu vực)                  | Yếu → Trung bình            | Trung bình        | Tốt cho đồ cũ; giao diện & quảng cáo rối; chưa chuyên cho sách học.           |
| **ThriftBooks**                  | 4 (Dễ)             | Có (thể loại, tình trạng)                       | Không (mua bán / ship quốc tế)                   | Cao (uy tín, đánh giá)      | Thấp             | Kho sách lớn, chuẩn hoá chất lượng; không phù hợp trao đổi nội địa VN.        |
| **VNUHCM Libraries**             | 4 (Dễ, với SV ĐHQG)| Có (tìm kiếm học thuật nâng cao)                | Không (mượn / tra cứu nội bộ)                     | Cao                         | Cao (với SV ĐHQG) | Tài nguyên học thuật chính thống; không hỗ trợ pass/mua bán giữa SV.          |
| **Exchange Old Books (đề xuất)** | 4–5 (Dễ)           | **Có** (ngành, môn, mã môn, tình trạng, giá, vị trí) | Có — Ưu tiên trao đổi trực tiếp trong trường   | Có (report / verification / moderation) | Cao   | Nền tảng chuyên biệt: lọc sâu, verify SV, thông báo wishlist, hỗ trợ giao dịch nội bộ. |

### Kết luận
Qua phân tích có thể thấy:
1. Điểm mạnh của các giải pháp hiện tại
> - Facebook / Group: Cộng đồng lớn, tiếp cận nhanh, phù hợp trao đổi trực tiếp trong khuôn viên trường.  
> - Shopee / Chợ Tốt: Hệ thống giao dịch nền tảng, có cơ chế đánh giá/kiểm soát người bán; hỗ trợ tìm kiếm cơ bản.  
> - ThriftBooks: Kho sách phong phú và phân hạng chất lượng (hữu ích cho thị trường quốc tế).  
> - VNUHCM Libraries: Tài nguyên học thuật chính thống, phù hợp nghiên cứu và tra cứu giáo trình chuẩn.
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
> - Thông báo & lưu trữ yêu cầu sách (wishlist) chưa phổ biến → người dùng phải tự dò tìm nhiều lần.

3. Hướng đi của ứng dụng nhóm đề xuất
Ứng dụng mà nhóm phát triển sẽ tập trung giải quyết các vấn đề còn thiếu:  
> - Cố gắng tập trung phù hợp với loại người dùng đã đề ra.
> - Giao diện thân thiện, dễ sử dụng.
> - Xây dựng hệ thống đánh giá và xác thực để tăng niềm tin giữa người mua và người bán.  
> - Tối ưu trải nghiệm cho sinh viên: Cho phép lọc sách theo môn học, ngành, trường học, giá, tình trạng sách.  
> - Tích hợp quản lý giao dịch: Theo dõi lịch sử mua bán, hỗ trợ xác nhận tình trạng sách.  
> - Tăng cường yếu tố cộng đồng: Cho phép sinh viên review sách, chia sẻ kinh nghiệm học tập.  
> - Hướng đến một nền tảng chuyên biệt cho sinh viên: Khác biệt so với các kênh TMĐT hoặc group chung, giúp tập trung đúng đối tượng và nhu cầu. 
> - Tích hợp đặt lịch hẹn, gợi ý **điểm trao đổi trong khuôn viên**, tuỳ chọn “chỉ trao tay trong trường”.
> - Bắt buộc các trường thông tin tối thiểu khi đăng (tên sách, mã môn, ảnh, tình trạng) để đảm bảo chất lượng dữ liệu.
> - Cho phép người dùng **theo dõi** đầu sách hoặc **đăng nhu cầu**, nhận thông báo khi có sách phù hợp.
> - Giảm số bước đăng tin; form chuẩn hóa (bắt buộc trường môn, mã môn, ảnh); tối ưu UX cho thao tác nhanh trên điện thoại.
