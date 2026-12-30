# Danh Sách Nhóm Và Phân Công Nhiệm Vụ

## 1. Thông Tin Chung

- **Tên nhóm:** `nhom09-66httt2`
- **Tên lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (66HTTT2)
- **Tên đề tài / dự án:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

---

## 2. Danh Sách Thành Viên

| STT | Họ và Tên | Mã Sinh Viên | Lớp Sinh Hoạt | Vai Trò Trong Dự Án | Nhiệm Vụ Phân Công | Tỷ Lệ Đóng Góp (%) | Email |
| :-: | :--- | :-: | :-: | :--- | :--- | :-: | :--- |
| 1 | Nguyễn Sơn Tùng | 2451160848 | 66HTTT2 | Nhóm trưởng (PM) | Lập Project Charter, WBS, quản lý tiến độ và điều phối nhóm | 100% | 2451160848@e.tlu.edu.vn |
| 2 | Nguyễn Thị Minh Anh | 2451160744 | 66HTTT2 | Thành viên (Tech Lead/Dev) | Thiết kế kiến trúc, phát triển mã nguồn và tích hợp hệ thống | 100% | 2451160744@e.tlu.edu.vn |
| 3 | Nguyễn Thanh Thúy | 2451160835 | 66HTTT2 | Thành viên (Dev/QA) | Ước lượng chi phí, quản lý rủi ro, kiểm thử và xây dựng demo | 100% | 2451160835@e.tlu.edu.vn |
| 4 | Phạm Đức Anh | 2451160746 | 66HTTT2 | Thành viên (BA) | Phân tích yêu cầu, quản lý phạm vi, xây dựng tài liệu đặc tả | 100% | 2451160746@e.tlu.edu.vn |
| 5 | Nguyễn Trung Kiên | 2451160800 | 66HTTT2 | Thành viên (Dev/QA) | Phát triển chức năng, lập kế hoạch kiểm thử và viết tài liệu | 100% | 2451160800@e.tlu.edu.vn |

---

## 3. Cấu Trúc Thư Mục Và Danh Mục Bàn Giao (Deliverables)

Toàn bộ hồ sơ quản lý dự án và cấu trúc mã nguồn chuẩn được đặt trọn vẹn trong thư mục nhóm `nhom09-66httt2/` theo cấu trúc quy định của học phần và 5 khối hồ sơ thực hành (`projects/01-nckh/`):

```text
nhom09-66httt2/
├── danhsachnhom.md                        # Tệp tin thông tin nhóm này
├── README.md                              # Tổng quan dự án, Tech Stack chốt cứng và hướng dẫn tra cứu
├── projects/01-nckh/                      # Hồ sơ quản trị dự án chính thức (TH1–TH4 & Đồ án Cuối kỳ)
│   ├── 01-pham-vi-du-an/                  # TH1: Tổng quan, Scope Statement, WBS (3–4 cấp), RACI, CR
│   ├── 02-github-projects/                # TH2: Cấu hình Project #13, ánh xạ WBS–Issues, cân bằng tải
│   ├── 03-uoc-luong-nguon-luc/            # TH3: RBS, PERT, cân bằng nguồn lực, Checklist, dự toán 0 VNĐ
│   ├── 04-lich-bieu-va-duong-gang/        # TH4: PDM, đường găng CPM, Gantt, nén tiến độ & Checklist
│   └── 05-do-an-cuoi-ky/                  # Đồ án Cuối kỳ CSE392: Baseline, EVM/Risk, QA/Comm, HSMT, Đóng dự án & Slide
├── docs/                                  # Khung thư mục báo cáo tổng kết theo chuẩn repo (giữ .gitkeep đến khi xuất baocao_doan.pdf)
│   ├── 01_project_charter/
│   ├── 02_ke_hoach/
│   ├── 03_giam_sat_rui_ro/
│   └── baocao_doan.pdf                    # Báo cáo tổng kết đề tài NCKH (hoàn thiện ở WBS 1.5.1)
└── src/                                   # Khung mã nguồn prototype (giữ .gitkeep, triển khai từ WBS 1.3.1)
    ├── backend/
    ├── frontend/
    └── database/
```

---

## 4. Hướng Dẫn Mở Tài Liệu Và Thực Thi Mã Nguồn Prototype

### 4.1. Công cụ và môi trường yêu cầu
- Công cụ quản lý dự án & thiết kế: `Visual Studio Code`, `Draw.io` (sơ đồ kiến trúc/ERD), `Figma Free` (wireframe UI/UX), `Git + GitHub + GitHub Projects #13` ([QLDACNTT — nhom09-66httt2](https://github.com/users/Stung1406/projects/13)).
- Hệ điều hành (phát triển prototype): `Windows 10/11`.
- Frontend & Biểu đồ: `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (trên `Node.js 20.x LTS`).
- Backend & Phân tích dữ liệu: `Python 3.11 + FastAPI + pydantic + pandas + difflib`.
- Cơ sở dữ liệu: `SQLite 3` (`src/database/app.db`).
- Tích hợp AI tạo sinh: `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON` cục bộ (`AI_MODE=replay` mặc định).
- Kiểm thử & Tài liệu/Demo: `Pytest`, `Vitest`, `Postman`, `OBS Studio`, `PowerPoint`, `Markdown-to-PDF`.

### 4.2. Các bước mở tài liệu và chuẩn bị khởi chạy
1. Bước 1: Clone kho lưu trữ `https://github.com/Stung1406/project-qldacnttt` và chuyển sang nhánh nhóm `nhom09-66httt2`.
2. Bước 2: Mở trọn bộ 5 khối hồ sơ quản lý dự án tại `nhom09-66httt2/projects/01-nckh/` (`01-pham-vi-du-an/`, `02-github-projects/`, `03-uoc-luong-nguon-luc/`, `04-lich-bieu-va-duong-gang/`, `05-do-an-cuoi-ky/`) bằng `Visual Studio Code` và theo dõi tiến độ trực tuyến tại [GitHub Project #13](https://github.com/users/Stung1406/projects/13).
3. Bước 3: Đối với giai đoạn triển khai prototype (từ `WBS 1.3.1` trong `nhom09-66httt2/src/`): sao chép `.env.example` thành `.env` (`AI_MODE=replay` mặc định không cần API trả phí), cài đặt gói phụ thuộc (`npm install` cho `src/frontend`, `pip install -r requirements.txt` cho `src/backend`), khởi tạo CSDL `SQLite 3` tại `src/database/app.db` và khởi chạy dịch vụ trên `localhost`.
