# Nhóm 09 - 66HTTT2 (`nhom09-66httt2`)

## 1. Giới Thiệu Dự Án

- **Tên nhóm:** `nhom09-66httt2`
- **Tên đề tài / dự án:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh
- **Lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (66HTTT2)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Mô tả ngắn gọn:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh. Đề tài tập trung thu thập, phân tích lịch sử chỉnh sửa, bản nháp và tương tác với AI nhằm hỗ trợ giảng viên đánh giá năng lực thực chất của sinh viên một cách minh bạch và có căn cứ dữ liệu.

---

## 2. Thành Viên Nhóm (5 Thành Viên)

| STT | Họ và Tên | Mã Sinh Viên | Lớp | Vai Trò |
| :-: | :--- | :-: | :-: | :--- |
| 1 | Nguyễn Sơn Tùng | 2451160848 | 66HTTT2 | Nhóm trưởng (PM) |
| 2 | Nguyễn Thị Minh Anh | 2451160744 | 66HTTT2 | Thành viên (Tech Lead/Dev) |
| 3 | Nguyễn Thanh Thúy | 2451160835 | 66HTTT2 | Thành viên (Dev/QA) |
| 4 | Phạm Đức Anh | 2451160746 | 66HTTT2 | Thành viên (BA) |
| 5 | Nguyễn Trung Kiên | 2451160800 | 66HTTT2 | Thành viên (Dev/QA) |

---

## 3. Cấu Trúc Thư Mục Nhóm

- [danhsachnhom.md](./danhsachnhom.md): Danh sách thành viên, vai trò, phân công nhiệm vụ và hướng dẫn chi tiết.
- `projects/01-nckh/`: Bộ hồ sơ quản lý dự án Đề tài NCKH — đồng bộ tiến độ trên [GitHub Project #13](https://github.com/users/Stung1406/projects/13):
  - `01-pham-vi-du-an/`: Tổng quan và mục tiêu dự án, Tuyên bố phạm vi (Scope Statement), WBS (3–4 cấp), Ma trận RACI và Quy trình kiểm soát thay đổi phạm vi (Change Request).
  - `02-github-projects/`: Cấu hình [GitHub Project #13](https://github.com/users/Stung1406/projects/13), bảng ánh xạ WBS ↔ GitHub Issues (`#9`–`#24`), phân công và cân bằng tải.
  - `03-uoc-luong-nguon-luc/`: Cơ cấu & năng lực nguồn lực, bảng ước lượng PERT theo WBS, đánh giá & cân bằng nguồn lực, checklist kiểm tra ước lượng và dự toán chi phí & hạ tầng (`0 VNĐ`).
  - `04-lich-bieu-va-duong-gang/`: Quan hệ phụ thuộc & thời lượng, mạng công việc PDM và đường găng CPM, biểu đồ Gantt & tối ưu tiến độ (Schedule Baseline) và checklist kiểm tra lịch biểu.
  - `05-do-an-cuoi-ky/`: Hồ sơ Đồ án Cuối kỳ CSE392 (Milestone `#6 M_FINAL`, hạn khóa kho `2027-01-14`): Project Charter & khóa 3 Baseline, Chi phí EVM & Rủi ro, Chất lượng & Truyền thông, Hồ sơ gói thầu rút gọn, Đánh giá đóng dự án (`F01–F12`), Slide bảo vệ và ảnh Board/Roadmap cuối kỳ.
- `docs/`: Khung thư mục báo cáo tổng kết theo chuẩn kho học phần *(toàn bộ tài liệu quản trị chi tiết đặt trong `projects/01-nckh/`; các thư mục con giữ `.gitkeep` đến khi xuất báo cáo tổng kết `baocao_doan.pdf` ở WBS `1.5.1`)*:
  - `01_project_charter/`: Tôn chỉ dự án (Project Charter), tuyên bố phạm vi dự án.
  - `02_ke_hoach/`: Cấu trúc phân rã công việc (WBS), kế hoạch tiến độ (Gantt `.mpp`/`.xlsx`), kế hoạch chi phí, nhân lực.
  - `03_giam_sat_rui_ro/`: Sổ đăng ký rủi ro (Risk Register), biên bản họp nhóm, báo cáo tiến độ định kỳ.
  - `baocao_doan.pdf`: Báo cáo tổng kết đồ án và slide thuyết trình *(bổ sung khi hoàn thiện)*.
- `src/`: Mã nguồn sản phẩm / prototype minh họa:
  - `backend/`: Mã nguồn phía máy chủ (`Python 3.11 + FastAPI + pydantic + pandas + difflib`).
  - `frontend/`: Mã nguồn giao diện người dùng (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`).
  - `database/`: Kịch bản khởi tạo, dữ liệu mẫu và tệp CSDL `SQLite 3` (`src/database/app.db`).

---

## 4. Tech Stack Chuẩn Đã Chốt Duy Nhất

Toàn bộ dự án thống nhất sử dụng **01 bộ công nghệ chuẩn duy nhất** dưới đây (khớp 100% với [danhsachnhom.md](./danhsachnhom.md) Mục 4.1 và [03_wbs_phan_ra_cong_viec.md](./projects/01-nckh/01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md); mọi đề xuất thay đổi bắt buộc tuân thủ quy trình Change Request tại [05_kiem_soat_thay_doi_pham_vi.md](./projects/01-nckh/01-pham-vi-du-an/05_kiem_soat_thay_doi_pham_vi.md)):

- **Hệ điều hành (phát triển prototype):** `Windows 10/11`
- **Frontend & Biểu đồ:** `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (trên `Node.js 20.x LTS`)
- **Backend & Phân tích dữ liệu:** `Python 3.11 + FastAPI + pydantic + pandas + difflib`
- **Cơ sở dữ liệu:** `SQLite 3` (`src/database/app.db`)
- **Tích hợp AI tạo sinh:** `Google Gemini API (gemini-2.5-flash, Free Tier)` cho kiểm chứng trực tuyến (`AI_MODE=live`), kèm chế độ mặc định và fallback cục bộ duy nhất `Replay Log JSON` (`AI_MODE=replay`, `0 VNĐ`)
- **Phân loại 4 nhóm mục đích prompt AI:** Pipeline 2 lớp cố định — Lớp 1 cục bộ `Rule-based Keyword & Regex Classifier` (`Python 3.11 + pandas`) kết hợp Lớp 2 xác minh bổ sung qua `Google Gemini API (gemini-2.5-flash, Free Tier)` và tự động fallback về Lớp 1 + `Replay Log JSON`
- **Kiểm thử:** `Pytest + Vitest + Postman`
- **Quản lý dự án, thiết kế & tài liệu/demo:** `Visual Studio Code`, `Draw.io`, `Figma Free`, `Git + GitHub + GitHub Projects #13` ([GitHub Project #13](https://github.com/users/Stung1406/projects/13)), `OBS Studio`, `PowerPoint`, `Markdown-to-PDF`

---

## 5. Hướng Dẫn Đọc Tài Liệu & Chạy Demo

1. Xem thông tin thành viên và phân công công việc tại [danhsachnhom.md](./danhsachnhom.md).
2. Tra cứu trọn bộ 5 khối hồ sơ quản lý dự án trong thư mục `projects/01-nckh/` (`01`–`04` cho Task 01–04 và `05-do-an-cuoi-ky/` cho Đồ án Cuối kỳ CSE392), cùng bảng tiến độ trực tuyến trên [GitHub Project #13](https://github.com/users/Stung1406/projects/13).
3. Tham khảo Mục 4 trong [danhsachnhom.md](./danhsachnhom.md) để cài đặt môi trường theo Tech Stack chuẩn đã chốt (`AI_MODE=replay` mặc định), khởi tạo CSDL `SQLite 3` (`src/database/app.db`) và chạy demo trên `localhost` từ thư mục `src/`.
