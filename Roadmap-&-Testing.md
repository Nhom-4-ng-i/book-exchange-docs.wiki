## 📅 Lộ trình phát triển (Roadmap)

> **Mục tiêu:** Ra mắt nhanh một **MVP** có thể vận hành, sau đó mở rộng và tối ưu theo nhu cầu thực tế của sinh viên — ưu tiên: tiện dụng, đáng tin cậy, giảm rào cản giao dịch trực tiếp.

**Trình tự các giai đoạn:**  
🧩 **G0 — Product Design & Validation** → 🟢 **G1 — MVP** → 🟡 **G2 — Mở rộng (Tăng giá trị)** → 🟣 **G3 — Beta** → ⭐ **G4 — Mở rộng & Tối ưu** → 🎓 **G5 — Final Presentation**

### 🧩 G0 — Product Design & Validation
**Mục tiêu:** Hoàn thiện concept, khảo sát và tài liệu để chuyển G1.  
- Nghiên cứu nhu cầu sinh viên, thu thập dữ liệu thực tế.  
- Thiết kế giao diện, wireframe, flow chính và prototype xác thực.  
- Chuẩn bị spec kỹ thuật, acceptance criteria cho MVP.

---

### 🟢 G1 — MVP (Nền tảng)
**Mục tiêu:** Triển khai phiên bản vận hành với chức năng cốt lõi.  
**Yêu cầu tối thiểu để vận hành:**
- UI/UX đơn giản, mobile-first.  
- Form đăng chuẩn (tên, tác giả, môn, mã môn, trạng thái, giá, ảnh, vị trí, liên hệ).  
- Danh sách sách, tìm kiếm cơ bản, trang quản lý sách của user (sửa/xóa).  
**Tiêu chí hoàn thành:** người dùng đăng & tìm thấy sách trong ≤ 3 bước.

---

### 🟡 G2 — Mở rộng (Tăng giá trị)
**Mục tiêu:** Nâng cao trải nghiệm và tăng tỷ lệ chuyển đổi.  
- Bộ lọc theo ngành, mức giá, tình trạng, mã môn.  
- Wishlist / theo dõi; thông báo khi có sách khớp yêu cầu.  
- Tối ưu thao tác (one-tap upload ảnh, autosave).  
**Đo lường:** tỉ lệ xem → liên hệ đạt ngưỡng (xác định sau khảo sát).

---

### 🟣 G3 — Beta thử nghiệm
**Mục tiêu:** Triển khai giới hạn để thu feedback có cấu trúc và tinh chỉnh.  
- Mở cho 1–2 lớp hoặc 1 khoa làm nhóm Beta.  
- Thực hiện usability test, bug report, NPS.  
- Tối ưu hiệu năng, sửa lỗi phổ biến.  
**Kết quả mong đợi:** danh sách fix & priorities cho bản chính thức.

---

### ⭐ G4 — Mở rộng & Tối ưu
**Mục tiêu:** Chuẩn bị để scale và hoàn thiện tính năng nâng cao.  
- Tự động nhận dạng thông tin bìa (OCR/AI).  
- Backup đám mây & chia sẻ theo nhóm học tập.  
- Lên kế hoạch mở rộng ra nhiều trường/TP.

---

### 🎓 G5 — Final Presentation
**Mục tiêu:** Hoàn thiện sản phẩm & trình bày kết quả.  
- Tổng hợp dữ liệu thử nghiệm, metrics, feedback.  
- Chuẩn bị báo cáo, slide, video demo và case-study.  
- Trình bày trước giảng viên / hội đồng; chuyển sang kế hoạch ra mắt.

---

> **Lưu ý:** Các acceptance criteria (ví dụ: đăng sách ≤ 2 phút, load danh sách < 2s, report/block hoạt động) và kế hoạch test (Sanity → Pilot → Stress) vẫn áp dụng xuyên suốt các giai đoạn; bạn có thể cập nhật trạng thái (On Track / In Progress / Completed) từng hàng dựa trên checklist thực tế.

---

# 🧪 Kế hoạch thử nghiệm (Testing Plan)

> ⚙️ Nguyên tắc: **test nhanh — sửa nhanh — test lại.**  
> Ưu tiên kiểm thử trải nghiệm *đăng / tìm / liên hệ*.

### Giai đoạn A — Test cơ bản (Sanity & Usability)
- **Đối tượng:** 10–20 sinh viên.  
- **Mục tiêu:** kiểm tra luồng đăng–tìm–liên hệ, phát hiện lỗi lớn.  
- **Phương pháp:** test theo kịch bản cụ thể; ghi log & thời gian thao tác.

### Giai đoạn B — Pilot (Beta mở rộng)
- **Đối tượng:** 50–200 người.  
- **Mục tiêu:** thu phản hồi thực tế, đo tần suất đăng, tỷ lệ chuyển đổi.  
- **Công cụ:** khảo sát ngắn, feedback form, analytics cơ bản.

### Giai đoạn C — Stress & Edge Cases
- **Mục tiêu:** kiểm thử hiệu năng, bảo mật, ổn định.  
- **Phương pháp:** test nhiều request đồng thời, upload ảnh lớn, mạng yếu.

---

# ✅ Tiêu chí chấp nhận (Acceptance)
- Người dùng mới có thể đăng sách trong ≤ 2 phút.  
- Kết quả tìm kiếm chính xác theo từ khóa cơ bản.  
- Tốc độ load danh sách < 2s trong điều kiện bình thường.  
- Hệ thống report/block hoạt động và có log xử lý.  