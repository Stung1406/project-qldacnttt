# 05. Kiểm Soát Thay Đổi Phạm Vi (Change Request & Change Log)

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Trung Kiên — MSV `2451160800` — Dev / QA (`TK`, GitHub: `kienbest`)

---

## 1. Mục Đích

Tệp tài liệu này quy định chi tiết quy trình tiếp nhận, đánh giá tác động, phê duyệt và theo dõi các yêu cầu thay đổi phạm vi (**Change Request - CR**) trong quá trình nghiên cứu và phát triển hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập, đảm bảo dự án không bị trôi phạm vi (**Scope Creep**) và bám sát mục tiêu SMART.

---

## 2. Quy Trình Xử Lý Yêu Cầu Thay Đổi (Change Control Workflow)

1. **Khởi tạo yêu cầu (Submit CR):** Thành viên phát hiện nhu cầu thay đổi (từ thực tế lập trình, dữ liệu mẫu hoặc góp ý của GVHD) điền thông tin theo Biểu mẫu CR ở Mục 4.
2. **Sàng lọc sơ bộ (Screen):** Kiểm tra yêu cầu có trùng lặp hoặc vi phạm ranh giới **Out-of-Scope** hay không.
   - **Quy tắc bắt buộc với Tech Stack đã chốt:** Mọi thay đổi liên quan đến **Frontend: React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued (`Node.js 20.x LTS`)**, **Backend & Phân tích: Python 3.11 + FastAPI + pydantic + pandas + difflib (gồm pipeline phân loại prompt 2 lớp cố định: Rule-based Keyword & Regex Classifier + Gemini API)**, **CSDL: SQLite 3 (`src/database/app.db`)**, **Tích hợp AI: Google Gemini API (gemini-2.5-flash, Free Tier) kèm chế độ mặc định & fallback Replay Log JSON (`AI_MODE=replay`)**, hoặc **Kiểm thử: Pytest + Vitest + Postman** đều phải được lập thành Change Request (CR) trước khi thực hiện. Việc thay đổi framework, thư viện, ngôn ngữ, cơ sở dữ liệu, API bên thứ ba, cơ chế replay log hoặc cấu hình tương đương đều thuộc phạm vi quy tắc này.
3. **Đánh giá tác động (Impact Analysis):** Phân tích ảnh hưởng theo 4 khía cạnh:
   - *Phạm vi (Scope):* Các gói công việc WBS (`1.x.x`) và sản phẩm bàn giao (`D1`–`D5`) bị ảnh hưởng.
   - *Tiến độ (Schedule):* Nguy cơ chậm mốc nộp bài hoặc mốc thử nghiệm.
   - *Nhân lực / Nỗ lực (Effort):* Khối lượng công việc tăng/giảm cho từng vai trò (BA, Tech Lead, Dev, QA).
   - *Chất lượng & Rủi ro (Quality & Risk):* Rủi ro tương thích kỹ thuật, bảo mật dữ liệu dấu vết hoặc độ tin cậy chỉ số.
4. **Phê duyệt (Approve / Reject / Defer):** Ra quyết định theo thẩm quyền tại Mục 3. Đối với mọi thay đổi liên quan đến Tech Stack đã chốt nêu tại Mục 2, CR chỉ được chấp thuận sau khi có chữ ký phê duyệt của cả **Tech Lead (`MA`)** và **PM (`ST`)**; không được tự ý triển khai trước hoặc coi là thay đổi kỹ thuật nhỏ.
5. **Cập nhật tài liệu chuẩn cơ sở (Baseline Update):** Khi CR được chấp thuận, cập nhật lại `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md` và ghi vào Nhật ký thay đổi (Mục 5).

---

## 3. Tiêu Chí Phân Loại & Thẩm Quyền Phê Duyệt

| Mức độ | Ví dụ tình huống trong đề tài | Ảnh hưởng tiến độ | Thẩm quyền phê duyệt |
| :-: | :--- | :--- | :--- |
| **Thấp** | Điều chỉnh định dạng biểu đồ trên Dashboard hoặc bổ sung 1 trường dữ liệu phụ trong log bản nháp | Không làm đổi mốc (Milestone) | Nhóm trưởng (PM - Nguyễn Sơn Tùng) |
| **Trung bình** | Thay đổi công thức tính một chỉ số quá trình hoặc thay đổi cách thu thập log tương tác AI từ API sang form nhập chuẩn hóa | Cần điều chỉnh lịch làm việc trong tuần | Họp cả 5 thành viên thống nhất & PM chốt |
| **Cao** | Bổ sung/loại bỏ một sản phẩm bàn giao (`D1`–`D5`) hoặc thay đổi đối tượng thử nghiệm chính của đề tài | Có nguy cơ ảnh hưởng mốc nghiệm thu | Nhóm thống nhất + xin phê duyệt của GVHD (Đỗ Oanh Cường) |
| **Bắt buộc theo quy tắc Tech Stack** | Mọi thay đổi liên quan đến **Frontend: React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued (`Node.js 20.x LTS`)**, **Backend & Phân tích: Python 3.11 + FastAPI + pydantic + pandas + difflib (gồm pipeline phân loại prompt 2 lớp cố định: Rule-based Keyword & Regex Classifier + Gemini API)**, **CSDL: SQLite 3 (`src/database/app.db`)**, **Tích hợp AI: Google Gemini API (gemini-2.5-flash, Free Tier) kèm chế độ mặc định & fallback Replay Log JSON (`AI_MODE=replay`)**, hoặc **Kiểm thử: Pytest + Vitest + Postman** | Xác định riêng theo đánh giá tác động của CR | Phải lập CR và phải được **Tech Lead (`MA`)** **và** **PM (`ST`)** phê duyệt trước khi đổi; PM (`ST`) không được duyệt thay mà chưa có phê duyệt của Tech Lead (`MA`) |

---

## 4. Biểu Mẫu Yêu Cầu Thay Đổi (Change Request Form - Mẫu Chuẩn)

```markdown
### Mã yêu cầu: CR-001
- **Ngày đề xuất:** DD/MM/YYYY
- **Người đề xuất:** [Họ và tên thành viên]
- **Hạng mục / Mã WBS liên quan:** [Ví dụ: 1.3.2 - Module thu thập dấu vết bài làm & AI]
- **Mô tả thay đổi đề xuất:** [Ví dụ: Bổ sung bộ lọc phân loại 4 nhóm mục đích sử dụng prompt AI thay vì lưu văn bản thô]
- **Lý do thay đổi:** [Ví dụ: Giúp Dashboard giảng viên trực quan hơn theo góp ý chuyên môn]
- **Đánh giá tác động:**
  - Phạm vi: [Cập nhật trường `category` trong CSDL và biểu đồ Dashboard]
  - Tiến độ: [Tăng thêm 01 ngày công, không trễ mốc tuần]
  - Nhân lực: [Dev/QA phụ trách cập nhật schema và test lại]
- **Quyết định:** [Chấp thuận / Từ chối / Hoãn]
- **Người phê duyệt & Ngày duyệt:** [Nguyễn Sơn Tùng - DD/MM/YYYY]
```

---

## 5. Nhật Ký Theo Dõi Thay Đổi Phạm Vi (Change Log)

| Mã CR | Ngày đề xuất | Người đề xuất | Nội dung thay đổi tóm tắt | Mã WBS ảnh hưởng | Mức tác động | Trạng thái | Ngày cập nhật tài liệu |
| :-: | :-: | :--- | :--- | :-: | :-: | :-: | :-: |
| `CR-01` ([Issue #25](https://github.com/Stung1406/project-qldacnttt/issues/25)) | `16/12/2026` | Nguyễn Trung Kiên (`kienbest`) | Đề xuất bổ sung module chấm điểm tự động thay thế giảng viên và tích hợp quản lý học phí LMS (mô phỏng kiểm soát Scope Creep) | Vi phạm trực tiếp 02 mục Out-of-Scope (`02_tuyen_bo_pham_vi.md` Mục 2.2 #1 & #2) | **Cao** | **Từ chối (`Not planned`)** — PM (`ST`) & nhóm khóa bác bỏ | `16/12/2026` *(Giữ nguyên Scope Baseline `16` gói, `460h`, `0 VNĐ`)* |
