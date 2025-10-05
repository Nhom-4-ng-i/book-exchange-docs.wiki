## 📅 Lộ trình phát triển (Roadmap)

> Mục tiêu: ra mắt nhanh một **MVP** dùng được, sau đó mở rộng theo nhu cầu thực tế của sinh viên — ưu tiên tính tiện dụng, độ tin cậy và giảm rào cản giao dịch trực tiếp.

**Hành trình 5 giai đoạn**  
🟢 **G1 — Nền tảng (MVP)** → 🟡 **G2 — Dùng sâu / Học tập** → 🔵 **G3 — Giao dịch & Kết nối** → 🟣 **G4 — Beta thử nghiệm** → ⭐ **G5 — Mở rộng & Tinh chỉnh**

### 🟢 Giai đoạn 1 — Nền tảng (MVP)
**Cái cần có để “vận hành” ngay:**
- Thiết kế UI/UX đơn giản, thân thiện, dễ thao tác trên di động.
- Form đăng chuẩn (tên, tác giả, môn, mã môn, trạng thái, giá, ảnh, vị trí, liên hệ,...).  
- Danh sách & tìm kiếm cơ bản.  
- Danh sách sách đã đăng của người dùng và chức năng xóa/sửa.  

**Tiêu chí hoàn thành:** sinh viên có thể đăng và tìm thấy sách trong vòng < 3 bước.

### 🟡 Giai đoạn 2 — Tăng giá trị cho người dùng
**Mở rộng trải nghiệm:**
- Bộ lọc theo ngành, mức giá, tình trạng, mã môn.  
- Wishlist / theo dõi cuốn sách; thông báo khi có sách trùng yêu cầu.  
- Giao diện tối ưu cho thao tác nhanh (one-tap upload ảnh, autosave). 

**Đo lường:** tỉ lệ chuyển đổi từ xem → liên hệ ≥ X% (đặt sau khảo sát).

### 🔵 Giai đoạn 3 — Kết nối & Giao dịch an toàn
**Giảm friction giao dịch offline:**
- Chat nội bộ/nhắn nhanh & nút “hẹn trao tay” kèm vị trí gợi ý.  
- Xác thực tài khoản (email trường / mã SV) và cơ chế report/block.  
- Hệ thống đánh giá cơ bản sau giao dịch.  

**Kỳ vọng:** giảm spam, tăng tin cậy giữa người bán/mua.

### 🟣 Giai đoạn 4 — Thử nghiệm Beta
**Triển khai giới hạn để tinh chỉnh:**
- Mở cho 1–2 lớp hoặc 1 khoa làm nhóm Beta.  
- Thu thập feedback có cấu trúc (usability test, bug report, NPS).  
- Tối ưu hiệu năng, xử lý lỗi phổ biến.  

**Kết luận Beta:** danh sách fix & priorities cho bản chính thức.

### ⭐ Giai đoạn 5 — Mở rộng & Tối ưu
**Lên bản mạnh mẽ hơn:**
- Tự động trích xuất thông tin từ ảnh bìa (OCR/AI) để gợi ý điền form.  
- Đồng bộ/backup đám mây, chia sẻ theo nhóm học tập.  
- Ra mắt chính thức, mở rộng nhiều trường/TP.

---

## 🧪 Kế hoạch thử nghiệm (Testing) — tiếp cận thực tế, thu thập bằng chứng

> Nguyên tắc: test nhanh — sửa nhanh — test lại. Ưu tiên kiểm thử trải nghiệm đặt/ tìm / liên hệ.

### Giai đoạn A — Test cơ bản (Sanity & Usability)
* **Đối tượng:** nhóm 10–20 bạn bè cùng trang lứa.  
* **Mục tiêu:** kiểm tra luồng đăng/tìm/liên hệ, phát hiện lỗi lớn.  
* **Cách làm:** test kịch bản (post sách mới → tìm → liên hệ → hẹn trao tay). Ghi log lỗi và thời gian thao tác.

### Giai đoạn B — Pilot (Beta mở rộng)
* **Đối tượng:** 50–200 người.  
* **Mục tiêu:** thu thập phản hồi đa dạng, kiểm tra hành vi thực tế (tần suất đăng, tỉ lệ chuyển đổi).  
* **Công cụ:** form phản hồi + bảng khảo sát ngắn + analytics cơ bản (số lượt tìm, liên hệ, báo cáo spam).

### Giai đoạn C — Stress & Edge Cases
* **Mục tiêu:** kiểm thử hiệu năng khi có nhiều bài đăng/ảnh, bảo mật cơ bản (xác thực email, report abuse).  
* **Phương pháp:** giả lập nhiều request, test upload ảnh lớn, test thao tác trên mạng yếu.

### Tiêu chí chấp nhận (Acceptance)
- Người dùng mới có thể hoàn thành việc đăng sách trong ≤ 2 phút.  
- Tìm kiếm trả về kết quả phù hợp (precision cơ bản).  
- Tốc độ load trang/trang danh sách < 2s với điều kiện bình thường.  
- Hệ thống report/block hoạt động và có log xử lý.
