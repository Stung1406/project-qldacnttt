# 04. Ma Trận Trách Nhiệm RACI Và Kiểm Soát Phạm Vi

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Phạm Đức Anh — MSV `2451160746` — Business Analyst (`ĐA`, GitHub: `Wayto1303`)

---

## 1. Quy Ước Ma Trận RACI

- **R (Responsible - Thực hiện):** Người trực tiếp triển khai gói công việc. *(Mỗi dòng có ít nhất một `R`.)*
- **A (Accountable - Chịu trách nhiệm chính):** Người chịu trách nhiệm cuối cùng và phê duyệt đầu ra. *(Mỗi dòng chỉ có duy nhất một `A`.)*
- **C (Consulted - Tham vấn):** Người đóng góp ý kiến chuyên môn, phản biện trước khi hoàn thiện.
- **I (Informed - Được thông báo):** Người được cập nhật kết quả và trạng thái sau khi hoàn thành.

### Danh sách nhân sự viết tắt trong bảng:
- **ST:** Nguyễn Sơn Tùng (`2451160848`) — Nhóm trưởng (PM)
- **MA:** Nguyễn Thị Minh Anh (`2451160744`) — Thành viên (Tech Lead/Dev)
- **TT:** Nguyễn Thanh Thúy (`2451160835`) — Thành viên (Dev/QA)
- **ĐA:** Phạm Đức Anh (`2451160746`) — Thành viên (BA)
- **TK:** Nguyễn Trung Kiên (`2451160800`) — Thành viên (Dev/QA)

---

## 2. Ma Trận Trách Nhiệm RACI Theo Gói Công Việc WBS

| Mã WBS | Tên gói công việc (khớp tệp `03_wbs_phan_ra_cong_viec.md`) | ST | MA | TT | ĐA | TK |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: |
| `1.1.1` | Xác định mục tiêu, phạm vi & lập kế hoạch dự án | A | C | C | R | C |
| `1.1.2` | Nghiên cứu tổng quan tài liệu | C | C | I | A/R | R |
| `1.1.3` | Xây dựng bộ chỉ số đánh giá quá trình | A | R | C | R | I |
| `1.2.1` | Khảo sát nhu cầu & đặc tả yêu cầu (SRS) | C | C | C | A/R | I |
| `1.2.2` | Thiết kế kiến trúc & luồng dữ liệu dấu vết | C | A/R | I | C | C |
| `1.2.3` | Thiết kế CSDL (ERD) & UI/UX Dashboard | I | A | R | C | C |
| `1.3.1` | Thiết lập môi trường & khung dự án | I | A/R | C | I | R |
| `1.3.2` | Phát triển module thu thập dấu vết bài làm & AI | I | A/R | R | I | R |
| `1.3.3` | Phát triển module phân tích & tính toán chỉ số | C | A/R | I | C | R |
| `1.3.4` | Phát triển Dashboard cho giảng viên | C | R | A/R | C | R |
| `1.4.1` | Xây dựng dữ liệu mẫu & kịch bản kiểm thử | C | C | A/R | C | R |
| `1.4.2` | Kiểm thử, đo lường & hiệu chỉnh hệ thống | I | R | A/R | I | R |
| `1.4.3` | Phân tích kết quả thực nghiệm | A | C | R | R | I |
| `1.5.1` | Viết báo cáo tổng kết đề tài NCKH | A | C | C | R | R |
| `1.5.2` | Chuẩn bị slide & kịch bản demo | A/R | R | C | R | C |
| `1.5.3` | Nghiệm thu nội bộ & nộp bài đúng quy chuẩn | A/R | C | C | C | C |

*(Đã nghiệm thu và khóa cứng khớp 1-1 với phân bổ giờ PERT theo vai trò `A/R/C/I` tại `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` Phần 6.2 và trường `Assignees` của `16` Issues `#9`–`#24` trên GitHub Project `#13`.)*

---

## 3. Quy Trình Kiểm Soát Phạm Vi (Scope Control)

### 3.1. Nguyên tắc kiểm soát phạm vi
- Mọi thay đổi liên quan đến bộ chỉ số đánh giá, tính năng thu thập dấu vết/tương tác AI, Dashboard giảng viên hoặc các gói WBS đã chốt phải đi qua quy trình Yêu cầu thay đổi (**Change Request - CR**).
- Ngăn chặn hiện tượng thêm tính năng tùy tiện (Scope Creep), ví dụ tự ý mở rộng sang xây dựng LMS hoàn chỉnh hay huấn luyện LLM riêng ngoài phạm vi đã duyệt.
- Bộ Tech Stack thống nhất làm đường cơ sở kỹ thuật của dự án gồm:
  - **Giao diện & biểu đồ:** `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (trên `Node.js 20.x LTS`).
  - **Backend & phân tích dữ liệu:** `Python 3.11 + FastAPI + pydantic + pandas + difflib`.
  - **Cơ sở dữ liệu:** `SQLite 3` (`src/database/app.db`).
  - **Tích hợp AI tạo sinh:** `Google Gemini API (gemini-2.5-flash, Free Tier)`; chế độ mặc định và fallback cục bộ duy nhất là `Replay Log JSON` (`AI_MODE=replay`, `0 VNĐ`).
  - **Phân loại 4 nhóm mục đích prompt:** pipeline 2 lớp cố định gồm Lớp 1 `Rule-based Keyword & Regex Classifier` chạy cục bộ và Lớp 2 xác minh bổ sung qua `Gemini API`.
  - **Thiết kế, kiểm thử & tài liệu:** `Draw.io`, `Figma Free`, `Pytest`, `Vitest`, `Postman`, `OBS Studio`, `PowerPoint`, `Markdown-to-PDF`.
- Việc thay thế, bổ sung hoặc thay đổi thành phần trong bộ Tech Stack trên phải được đề xuất và đánh giá theo quy trình CR trước khi triển khai; không tự ý chuyển sang nền tảng, dịch vụ trả phí hoặc mô hình AI tự huấn luyện ngoài phạm vi đã duyệt.

### 3.2. Các bước xử lý Yêu cầu thay đổi (Change Request)
1. **Bước 1 - Đề xuất thay đổi:** Thành viên nêu rõ hạng mục/mã WBS hoặc thành phần Tech Stack cần điều chỉnh, lý do phát sinh (ví dụ: góp ý từ GVHD Đỗ Oanh Cường, hạn chế API AI hoặc dữ liệu thu thập thực tế).
2. **Bước 2 - Đánh giá tác động:** PM (Nguyễn Sơn Tùng), BA (Phạm Đức Anh) và Tech Lead (Nguyễn Thị Minh Anh) đánh giá mức độ ảnh hưởng đến phạm vi, tiến độ, nhân lực, rủi ro kỹ thuật và khả năng tương thích/tích hợp với Tech Stack đã chốt.
3. **Bước 3 - Phê duyệt / Từ chối:**
   - Thay đổi nhỏ không ảnh hưởng mốc bàn giao: Nhóm họp và PM phê duyệt.
   - Thay đổi lớn làm thay đổi sản phẩm cốt lõi (`D1`–`D5`) hoặc tiến độ: Xin ý kiến Giảng viên hướng dẫn trước khi áp dụng.
4. **Bước 4 - Cập nhật chuẩn cơ sở & thông báo:** Sau khi được duyệt, điều chỉnh đồng bộ `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, bảng RACI và các mô tả Tech Stack liên quan; ghi nhận quyết định và nội dung thay đổi vào nhật ký thay đổi.

Chi tiết biểu mẫu Change Request và Nhật ký thay đổi được tách riêng tại [05_kiem_soat_thay_doi_pham_vi.md](./05_kiem_soat_thay_doi_pham_vi.md) do thành viên Nguyễn Trung Kiên phụ trách.
