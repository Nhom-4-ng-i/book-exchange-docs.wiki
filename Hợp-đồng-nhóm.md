<h1 align="center">Hợp đồng nhóm</h1>

## 1. Thông tin nhóm
- **Tên nhóm:** Nhóm 4 người 
- **Trưởng nhóm (Product Owner tạm/PO):** Ngô Ngọc Triệu Mẫn (2212009)  
- **Scrum Master:** Thái Thanh Quốc Thịnh (2252781)
- **Thành viên:**  
  - Ngô Ngọc Triệu Mẫn — 2212009 
  - Thái Thanh Quốc Thịnh — 2252781
  - Trần Gia Quí — 2252694  
  - Võ Duy Hiệu — 2252224

---

## 2. Quy ước quy trình Scrum
- **Sprint length:** 2 tuần.  
- **Sprint Planning:** 3–4 giờ cho Sprint đầu, tối đa 2–3 giờ cho các Sprint sau.
- **Daily Scrum (Standup):** 15 phút mỗi ngày (online Messenger). Mỗi thành viên trả lời: (1) Hôm qua làm gì, (2) Hôm nay làm gì, (3) Vướng mắc.  
- **Sprint Review:** Khi tới hôm thuyết trình sẽ thuyết trình cho thầy và nhận feedback từ mọi người.  
- **Sprint Retrospective:** Sau Review, nhóm họp 45–60 phút để cải tiến cách làm và tìm hướng giải quyết các lỗi khi thuyết trình.  
- **Backlog Refinement:** 1 buổi mỗi tuần (30–60 phút) hoặc khi cần.

---

## 3. Vai trò & trách nhiệm
- **Product Owner (PO):**
  - Quản lý và lập kế hoạch Product Backlog, ưu tiên PBI theo giá trị.
  - Chịu trách nhiệm quản lý tiến độ của team.
  - Review các issuses của các thành viên trong nhóm.
  - Hiện thực các phần mà nhóm trưởng đã đề ra.
  - Viết code, test, tài liệu cần thiết để đạt Definition of Done.
- **Scrum Master (SM):**
  - Bảo đảm nhóm tuân thủ các quy định đã nêu ra.
  - Điều phối các buổi họp cho nhóm.
  - Nhắc nhở các thành viên về deadline của các task.
  - Hiện thực các phần mà nhóm trưởng đã đề ra.
  - Viết code, test, tài liệu cần thiết để đạt Definition of Done.
- **Development Team:**
  - Hiện thực các phần mà nhóm trưởng đã đề ra.
  - Viết code, test, tài liệu cần thiết để đạt Definition of Done.

---

## 4. Definition of Ready
Một PBI được cho vào Sprint khi thỏa các điều kiện:
1. Có tiêu đề rõ ràng + mô tả ngắn.  
2. Có "Điều kiện hoàn thành" rõ ràng.

---

## 5. Definition of Done
Một item được coi là DONE nếu:
- Code đã được merge vào nhánh main hoặc phần nội dung soạn đã được trưởng nhóm duyệt.
- PR được review bởi nhóm trưởng.

---

## 6. Quy tắc code, PR và review
- **Branching:** `main` (release), `dev` (tích hợp), feature branches `feature/<mô-tả>`.  
- **Pull Request:** Mỗi PR phải kèm issue (link), mô tả, ảnh chụp nếu làm FE.  
- **Review:** Ít nhất 1 người review trước merge.  
- **Commit message:** Tiêu chuẩn (type: scope) e.g. `feat(auth): add login endpoint` (được viết theo dạng [commit convention](https://www.conventionalcommits.org/en/v1.0.0)). Hướng dẫn cách viết nhanh trong VScode:
1. Tải Extension có tên "Conventional Commits" như hình dưới
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/10ff0f84-8bfb-4913-a19e-93e03e247876" />
2. Khi viết commit thì dùng thao tác trên bàn phím Ctrl + Shift + P rồi chọn cái "Conventional Commits"
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/3e86bf96-39ea-459f-83db-084ce1ee537b" />
3. Sau đó thực hiện lựa theo hướng dẫn của nó là hoàn thành.
---

## 7. Quản lý công việc
- **Board columns đề xuất:** Backlog → To-Do → In Progress → In Review → Done.  
- **Fields:** Assignee, Estimate (story points), Priority, Milestone (một trong: MVP Release / Beta / Final Presentation), Sprint label,... .  

---

## 8. Quy tắc chấm điểm đóng góp (tham khảo)
- **100%:** Hoàn thành nhiệm vụ được giao đúng hạn, chất lượng tốt, tích cực hỗ trợ team.  
- **80–90%:** Hoàn thành tốt, có thiếu sót nhỏ về tiến độ/chi tiết.  
- **60–70%:** Hoàn thành trung bình, cần cải thiện.  
- **10–50%:** Nhiệm vụ chưa hoàn thiện, nhiều thiếu sót.  
- **0%:** Không đóng góp.

---

## 9. Giải quyết mâu thuẫn & kỷ luật
- Trao đổi trực tiếp, tôn trọng, lắng nghe.  
- Nếu không giải quyết được: Báo cho giảng viên.  
- Không hoàn thành nhiệm vụ: nhắc nhở → cảnh cáo → trừ điểm theo quy tắc chấm điểm (cụ thể do nhóm thống nhất).

---

## 10. Cam kết của thành viên
- Tuân thủ quy tắc Scrum & hợp đồng nhóm.  
- Trả lời thông báo trong 24 giờ.  
- Cập nhật công việc trên GitHub (issue status, PR).  
- Tham gia ít nhất 90% các buổi họp theo lịch (trừ trường hợp có lý do chính đáng).