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

Toàn bộ hồ sơ quản lý dự án và mã nguồn (nếu có) được đặt trong thư mục nhóm `nhom09-66httt2/` theo cấu trúc quy định:

```text
nhom09-66httt2/
├── danhsachnhom.md              # Tệp tin thông tin nhóm này
├── README.md                    # Tổng quan dự án và hướng dẫn xem tài liệu/chạy demo
├── docs/                        # Hồ sơ quản lý dự án và báo cáo đồ án
│   ├── 01_project_charter/      # Tôn chỉ dự án, tuyên bố phạm vi
│   ├── 02_ke_hoach/             # WBS, biểu đồ Gantt (.mpp/.xlsx), kế hoạch chi phí và nhân lực
│   ├── 03_giam_sat_rui_ro/      # Sổ đăng ký rủi ro, biên bản họp, báo cáo tiến độ
│   └── baocao_doan.pdf          # Báo cáo tổng kết đồ án
└── src/                         # (Nếu có) Mã nguồn sản phẩm / prototype minh họa
    ├── backend/
    ├── frontend/
    └── database/
```

---

## 4. Hướng Dẫn Mở Tài Liệu Và Thực Thi Mã Nguồn (Nếu Có)

### 4.1. Công cụ và môi trường yêu cầu
- Công cụ quản lý dự án & thiết kế: Git, GitHub, GitHub Projects ([QLDACNTT — nhom09-66httt2](https://github.com/users/Stung1406/projects/13)), Visual Studio Code, Draw.io (diagrams.net), Figma (Free Tier).
- Hệ điều hành (phát triển prototype): Windows 10/11 (hỗ trợ chạy tương đương trên Linux/macOS).
- Nền tảng thực thi (phát triển prototype): Node.js >= 18.x (Frontend React/Next.js + Chart.js), Python >= 3.10 (Backend FastAPI/phân tích dữ liệu) hoặc Node.js/Express.
- Cơ sở dữ liệu (chạy cục bộ): SQLite (mặc định tối ưu tài nguyên) hoặc PostgreSQL >= 15 cục bộ.

### 4.2. Các bước mở tài liệu và chuẩn bị khởi chạy
1. Bước 1: Clone kho lưu trữ `https://github.com/Stung1406/project-qldacnttt` và chuyển sang nhánh nhóm `nhom09-66httt2`.
2. Bước 2: Mở bộ hồ sơ quản lý dự án tại `nhom09-66httt2/projects/01-nckh/` (`01-pham-vi-du-an/`, `02-github-projects/`, `03-uoc-luong-nguon-luc/`) bằng Visual Studio Code hoặc xem trực tiếp trên GitHub, đồng thời theo dõi tiến độ trực tuyến tại GitHub Project #13.
3. Bước 3: Đối với giai đoạn triển khai prototype (từ `WBS 1.3.1` trong `nhom09-66httt2/src/`): sao chép `.env.example` thành `.env` (mặc định `AI_MODE=replay` không cần API trả phí), cài đặt gói phụ thuộc (`npm install` cho `src/frontend`, `pip install -r requirements.txt` cho `src/backend`), khởi tạo CSDL cục bộ tại `src/database/` và khởi chạy dịch vụ trên `localhost`.
