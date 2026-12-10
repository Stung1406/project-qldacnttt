# 03. Cấu Trúc Phân Rã Công Việc (WBS - Work Breakdown Structure)

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** [Nguyễn Thị Minh Anh - 2451160744]

---

## 1. Sơ Đồ Cây WBS (3 Cấp)

```text
1.0 Hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập (AI tạo sinh)
├── 1.1 Khởi tạo & Nghiên cứu cơ sở lý thuyết
│   ├── 1.1.1 Xác định mục tiêu, phạm vi & lập kế hoạch quản lý dự án
│   ├── 1.1.2 Nghiên cứu tổng quan tài liệu về Learning Analytics & đánh giá quá trình
│   └── 1.1.3 Xây dựng bộ tiêu chí & chỉ số đánh giá năng lực qua dấu vết học tập và AI
├── 1.2 Phân tích yêu cầu & Thiết kế hệ thống
│   ├── 1.2.1 Khảo sát nhu cầu giảng viên/sinh viên & đặc tả yêu cầu (SRS)
│   ├── 1.2.2 Thiết kế kiến trúc hệ thống & luồng thu thập dấu vết học tập/AI
│   └── 1.2.3 Thiết kế cơ sở dữ liệu (ERD) & nguyên mẫu giao diện (UI/UX Dashboard)
├── 1.3 Xây dựng & Tích hợp hệ thống prototype
│   ├── 1.3.1 Thiết lập môi trường phát triển, khung Backend/Frontend & CSDL
│   ├── 1.3.2 Phát triển module ghi nhận lịch sử chỉnh sửa, bản nháp & tương tác AI
│   ├── 1.3.3 Phát triển module tính toán chỉ số quá trình & phân loại tương tác AI
│   └── 1.3.4 Phát triển Dashboard trực quan hóa dấu vết quá trình cho giảng viên
├── 1.4 Thử nghiệm, Kiểm thử & Đánh giá kết quả
│   ├── 1.4.1 Xây dựng bộ dữ liệu dấu vết học tập mẫu & kịch bản kiểm thử
│   ├── 1.4.2 Kiểm thử chức năng, đo lường chỉ số & hiệu chỉnh thuật toán/giao diện
│   └── 1.4.3 Phân tích kết quả thực nghiệm & đánh giá hiệu quả hỗ trợ chấm điểm
└── 1.5 Tổng kết, Hoàn thiện hồ sơ & Bàn giao
    ├── 1.5.1 Viết báo cáo tổng kết đề tài NCKH (`baocao_doan.pdf`)
    ├── 1.5.2 Chuẩn bị slide thuyết trình & kịch bản chạy demo hệ thống
    └── 1.5.3 Rà soát nghiệm thu nội bộ, kiểm tra chuẩn GitHub & nộp bài
```

---

## 2. Từ Điển WBS (WBS Dictionary)

| Mã WBS | Cấp | Tên gói công việc (Work Package) | Mô tả chi tiết công việc | Đầu ra dự kiến (Deliverable/Output) |
| :-: | :-: | :--- | :--- | :--- |
| `1.1.1` | 3 | Xác định mục tiêu, phạm vi & lập kế hoạch dự án | Chốt tên đề tài NCKH, viết mục tiêu SMART, tuyên bố In-Scope/Out-of-Scope, lập WBS, ma trận RACI và kế hoạch kiểm soát thay đổi | Bộ tài liệu phạm vi (`01_tong_quan...` đến `05_kiem_soat...`) |
| `1.1.2` | 3 | Nghiên cứu tổng quan tài liệu | Tìm kiếm, đọc và tổng hợp các bài báo khoa học về Learning Analytics, theo dõi quá trình viết/lập trình (revision history) và thách thức từ AI tạo sinh | Báo cáo tổng quan tài liệu (Literature Review) & danh mục trích dẫn |
| `1.1.3` | 3 | Xây dựng bộ chỉ số đánh giá quá trình | Định nghĩa tập chỉ số định lượng phản ánh quá trình học tập (số lần sửa, biên độ thay đổi bản nháp, tần suất & loại hình prompt AI, tiến trình thời gian) | Tài liệu đặc tả công thức và thang đo bộ chỉ số đánh giá |
| `1.2.1` | 3 | Khảo sát nhu cầu & đặc tả yêu cầu (SRS) | Thu thập góc nhìn từ giảng viên/sinh viên; mô tả yêu cầu chức năng, phi chức năng và Use Case cho 2 tác nhân (Sinh viên, Giảng viên) | Tài liệu đặc tả yêu cầu phần mềm (SRS) |
| `1.2.2` | 3 | Thiết kế kiến trúc & luồng dữ liệu dấu vết | Thiết kế kiến trúc tổng thể (Frontend - Backend - Database - AI Log/Analyzer) và luồng ghi nhận sự kiện chỉnh sửa, lưu bản nháp, lưu prompt AI | Sơ đồ kiến trúc hệ thống & biểu đồ tuần tự (Sequence Diagram) |
| `1.2.3` | 3 | Thiết kế CSDL (ERD) & UI/UX Dashboard | Thiết kế các bảng thực thể (`Users`, `Assignments`, `Submissions`, `Revisions`, `AIInteractions`, `Metrics`) và wireframe màn hình làm bài + Dashboard | Lược đồ ERD, script tạo bảng SQL và bản thiết kế giao diện (Figma/Draw.io) |
| `1.3.1` | 3 | Thiết lập môi trường & khung dự án | Khởi tạo cấu trúc mã nguồn trong `src/` (`frontend`, `backend`, `database`), cấu hình kết nối CSDL và cơ chế xác thực cơ bản | Khung ứng dụng chạy được trên localhost và file khởi tạo CSDL |
| `1.3.2` | 3 | Phát triển module thu thập dấu vết bài làm & AI | Lập trình giao diện sinh viên làm bài/nộp bản nháp, tự động lưu lịch sử phiên bản (diff) và ghi nhận lịch sử hỏi đáp (prompt/response) với AI | Module ghi nhận bản nháp & nhật ký tương tác AI hoạt động ổn định |
| `1.3.3` | 3 | Phát triển module phân tích & tính toán chỉ số | Cài đặt dịch vụ xử lý dữ liệu dấu vết, tính toán bộ chỉ số quá trình theo mục `1.1.3` và gắn nhãn loại hình sử dụng AI | API/Service phân tích dấu vết và xuất bộ chỉ số theo từng bài nộp |
| `1.3.4` | 3 | Phát triển Dashboard cho giảng viên | Xây dựng giao diện hiển thị dòng thời gian chỉnh sửa (timeline), so sánh các bản nháp, thống kê tương tác AI và bảng tổng hợp hỗ trợ đánh giá | Dashboard giảng viên hoàn chỉnh kết nối dữ liệu thực từ Backend |
| `1.4.1` | 3 | Xây dựng dữ liệu mẫu & kịch bản kiểm thử | Tạo tập dữ liệu mô phỏng các hồ sơ học tập điển hình (tự lực, dùng AI hỗ trợ hợp lý, phụ thuộc AI) và bộ test case chức năng | Bộ dữ liệu thử nghiệm (JSON/SQL) và tài liệu Test Plan / Test Cases |
| `1.4.2` | 3 | Kiểm thử, đo lường & hiệu chỉnh hệ thống | Thực hiện kiểm thử tích hợp toàn luồng, ghi nhận lỗi (bug log), đo độ chính xác chỉ số và tinh chỉnh giao diện/thuật toán | Báo cáo kết quả kiểm thử (Test Report) và bản vá lỗi |
| `1.4.3` | 3 | Phân tích kết quả thực nghiệm | Tổng hợp số liệu chạy trên tập dữ liệu mẫu, đối chiếu khả năng phân biệt quá trình học tập của hệ thống so với chỉ xem bài nộp cuối | Báo cáo đánh giá thực nghiệm & biểu đồ phân tích số liệu |
| `1.5.1` | 3 | Viết báo cáo tổng kết đề tài NCKH | Tổng hợp toàn bộ quá trình nghiên cứu, thiết kế, cài đặt và kết quả thực nghiệm thành báo cáo NCKH hoàn chỉnh | Tệp báo cáo tổng kết (`docs/baocao_doan.pdf`) |
| `1.5.2` | 3 | Chuẩn bị slide & kịch bản demo | Thiết kế slide trình bày súc tích các đóng góp chính và chuẩn bị kịch bản demo trực tiếp (kèm video/ảnh dự phòng) | Slide thuyết trình & kịch bản demo |
| `1.5.3` | 3 | Nghiệm thu nội bộ & nộp bài đúng quy chuẩn | Kiểm tra chéo toàn bộ tài liệu, mã nguồn, xóa tệp thừa, xác nhận `danhsachnhom.md` và hoàn tất Pull Request trên GitHub | Hồ sơ dự án hoàn chỉnh trên nhánh `nhom09-66httt2` |
