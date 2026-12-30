# 03. Cấu Trúc Phân Rã Công Việc (WBS - Work Breakdown Structure)

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Thị Minh Anh — MSV `2451160744` — Tech Lead / Dev (`MA`, GitHub: `minhanh137`)

---

## Đường Cơ Sở Tech Stack Đã Chốt (Baseline Kỹ Thuật Duy Nhất)

Toàn bộ dự án thống nhất sử dụng **01 bộ công nghệ cố định duy nhất** dưới đây (không sử dụng framework hay cơ sở dữ liệu thay thế; mọi đề xuất thay đổi stack kỹ thuật bắt buộc phải đi qua quy trình Yêu cầu thay đổi tại `05_kiem_soat_thay_doi_pham_vi.md`):

- **Frontend & Biểu đồ:** `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (trên `Node.js 20.x LTS`)
- **Backend & Phân tích dữ liệu:** `Python 3.11 + FastAPI + pydantic + pandas + difflib`
- **Cơ sở dữ liệu:** `SQLite 3` (`src/database/app.db`)
- **Tích hợp AI tạo sinh:** `Google Gemini API (gemini-2.5-flash, Free Tier)` cho kiểm chứng trực tuyến (`AI_MODE=live`), kèm chế độ vận hành mặc định và fallback cục bộ duy nhất là `Replay Log JSON` (`AI_MODE=replay`, `0 VNĐ`)
- **Cơ chế phân loại 4 nhóm mục đích prompt AI (chốt cho gói `1.3.3`):** Pipeline 2 lớp cố định — **Lớp 1 (mặc định cục bộ):** bộ phân loại theo quy tắc từ khóa và biểu thức chính quy (`Rule-based Keyword & Regex Classifier`) trong `Python 3.11 + pandas`; **Lớp 2 (bổ sung khi bật `AI_MODE=live`):** gọi `Google Gemini API (gemini-2.5-flash, Free Tier)` cho các ca nhập nhằng và tự động fallback về Lớp 1 + `Replay Log JSON` khi chạm ngưỡng RPM/RPD.
- **Công cụ thiết kế, kiểm thử & tài liệu:** `Visual Studio Code`, `Draw.io`, `Figma Free`, `Git + GitHub + GitHub Projects #13`, `Pytest`, `Vitest`, `Postman`, `OBS Studio`, `PowerPoint`, `Markdown-to-PDF`.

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
| `1.1.1` | 3 | Xác định mục tiêu, phạm vi & lập kế hoạch dự án | Chốt tên đề tài NCKH, viết mục tiêu SMART, tuyên bố In-Scope và Out-of-Scope, lập WBS, ma trận RACI và kế hoạch kiểm soát thay đổi | Bộ tài liệu phạm vi (`01_tong_quan...` đến `05_kiem_soat...`) |
| `1.1.2` | 3 | Nghiên cứu tổng quan tài liệu | Tìm kiếm, đọc và tổng hợp các bài báo khoa học về Learning Analytics, theo dõi quá trình viết và lập trình (revision history) cùng thách thức từ AI tạo sinh | Báo cáo tổng quan tài liệu (Literature Review) & danh mục trích dẫn |
| `1.1.3` | 3 | Xây dựng bộ chỉ số đánh giá quá trình | Định nghĩa tập chỉ số định lượng phản ánh quá trình học tập (số lần sửa, biên độ thay đổi bản nháp, tần suất và loại hình prompt AI, tiến trình thời gian) | Tài liệu đặc tả công thức và thang đo bộ chỉ số đánh giá |
| `1.2.1` | 3 | Khảo sát nhu cầu & đặc tả yêu cầu (SRS) | Thu thập góc nhìn từ giảng viên và sinh viên; mô tả yêu cầu chức năng, phi chức năng và Use Case cho 2 tác nhân (Sinh viên, Giảng viên) | Tài liệu đặc tả yêu cầu phần mềm (SRS) |
| `1.2.2` | 3 | Thiết kế kiến trúc & luồng dữ liệu dấu vết | Thiết kế kiến trúc tổng thể `React 18 + TypeScript + Vite` – `Python 3.11 + FastAPI + pydantic` – `SQLite 3 (src/database/app.db)` – `Google Gemini API (gemini-2.5-flash, Free Tier) kèm Replay Log JSON (AI_MODE=replay)` và luồng ghi nhận sự kiện chỉnh sửa, lưu bản nháp, lưu prompt AI | Sơ đồ kiến trúc hệ thống & biểu đồ tuần tự (Sequence Diagram) vẽ trên `Draw.io` |
| `1.2.3` | 3 | Thiết kế CSDL (ERD) & UI/UX Dashboard | Thiết kế các bảng thực thể (`Users`, `Assignments`, `Submissions`, `Revisions`, `AIInteractions`, `Metrics`) cho `SQLite 3 (src/database/app.db)` và wireframe màn hình làm bài + Dashboard trên `Figma Free` | Lược đồ ERD, script DDL `SQLite 3` và bản thiết kế giao diện trên `Figma Free` |
| `1.3.1` | 3 | Thiết lập môi trường & khung dự án | Khởi tạo cấu trúc mã nguồn trong `src/frontend` (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` trên `Node.js 20.x LTS`), `src/backend` (`Python 3.11 + FastAPI + pydantic + pandas + difflib`), `src/database` (`SQLite 3` tại `src/database/app.db`), cấu hình `.env.example` với `AI_MODE=replay` mặc định và cơ chế xác thực cơ bản | Khung ứng dụng `React 18` + `FastAPI` + `SQLite 3 (src/database/app.db)` chạy được trên localhost và script khởi tạo CSDL |
| `1.3.2` | 3 | Phát triển module thu thập dấu vết bài làm & AI | Lập trình giao diện sinh viên làm bài và nộp bản nháp bằng `React 18 + TypeScript + Vite + Tailwind CSS + react-diff-viewer-continued`, Backend dùng `Python 3.11 + FastAPI + pydantic + difflib` tự động lưu lịch sử phiên bản (diff) vào `SQLite 3 (src/database/app.db)` và ghi nhận nhật ký hỏi đáp (prompt và response) qua `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON (AI_MODE=replay)` | Module ghi nhận bản nháp (`react-diff-viewer-continued`, `difflib`) & nhật ký tương tác AI (`Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON`) hoạt động ổn định trên `SQLite 3 (src/database/app.db)` |
| `1.3.3` | 3 | Phát triển module phân tích & tính toán chỉ số | Cài đặt service xử lý dữ liệu dấu vết bằng `Python 3.11 + FastAPI + pydantic + pandas + difflib`, tính toán bộ chỉ số quá trình theo mục `1.1.3` và cài đặt **pipeline phân loại 4 nhóm mục đích prompt 2 lớp cố định** (Lớp 1 `Rule-based Keyword & Regex Classifier` cục bộ + Lớp 2 xác minh qua `Google Gemini API (gemini-2.5-flash, Free Tier)` với fallback về Lớp 1 + `Replay Log JSON`) | Service phân tích dấu vết (`Python 3.11 + FastAPI + pydantic + pandas + difflib`) & pipeline phân loại 2 lớp xuất bộ chỉ số theo từng bài nộp |
| `1.3.4` | 3 | Phát triển Dashboard cho giảng viên | Xây dựng giao diện Dashboard giảng viên bằng `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` kết nối API `FastAPI` đọc từ `SQLite 3 (src/database/app.db)` hiển thị dòng thời gian chỉnh sửa (timeline), so sánh các bản nháp, thống kê tương tác AI và bảng tổng hợp hỗ trợ đánh giá | Dashboard giảng viên (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`) kết nối dữ liệu thực từ Backend `FastAPI` và `SQLite 3 (src/database/app.db)` |
| `1.4.1` | 3 | Xây dựng dữ liệu mẫu & kịch bản kiểm thử | Tạo bộ dữ liệu seed `SQLite 3 (src/database/app.db) và Replay Log JSON` mô phỏng các hồ sơ học tập điển hình (tự lực, dùng AI hỗ trợ hợp lý, phụ thuộc AI) và bộ test case chức năng chạy ở chế độ mặc định `AI_MODE=replay` cho `Pytest`, `Vitest`, `Postman` | Bộ dữ liệu seed `SQLite 3 (src/database/app.db) và Replay Log JSON` cùng tài liệu Test Plan & Test Cases (`Pytest`, `Vitest`, `Postman`) |
| `1.4.2` | 3 | Kiểm thử, đo lường & hiệu chỉnh hệ thống | Thực hiện kiểm thử tích hợp toàn luồng ở chế độ mặc định `AI_MODE=replay` bằng `Pytest` (Backend), `Vitest` (Frontend) và `Postman` (API) trên bộ dữ liệu seed `SQLite 3 (src/database/app.db) và Replay Log JSON`, ghi nhận lỗi (bug log), đo độ chính xác chỉ số và tinh chỉnh giao diện cùng thuật toán | Báo cáo kết quả kiểm thử (`Pytest`, `Vitest`, `Postman`) và bản vá lỗi |
| `1.4.3` | 3 | Phân tích kết quả thực nghiệm | Tổng hợp số liệu chạy trên tập dữ liệu mẫu bằng `Python 3.11 + pandas`, đối chiếu khả năng phân biệt quá trình học tập của hệ thống so với chỉ xem bài nộp cuối | Báo cáo đánh giá thực nghiệm & biểu đồ phân tích số liệu |
| `1.5.1` | 3 | Viết báo cáo tổng kết đề tài NCKH | Tổng hợp toàn bộ quá trình nghiên cứu, thiết kế, cài đặt và kết quả thực nghiệm thành báo cáo NCKH hoàn chỉnh, chuẩn hóa sơ đồ `Draw.io` và xuất bản bằng `Markdown-to-PDF` | Tệp báo cáo tổng kết (`docs/baocao_doan.pdf` xuất bằng `Markdown-to-PDF`) |
| `1.5.2` | 3 | Chuẩn bị slide & kịch bản demo | Thiết kế slide trình bày súc tích các đóng góp chính bằng `PowerPoint` và chuẩn bị kịch bản demo trực tiếp (kèm video dự phòng quay bằng `OBS Studio`) | Slide thuyết trình (`PowerPoint`) & kịch bản cùng video demo dự phòng (`OBS Studio`) |
| `1.5.3` | 3 | Nghiệm thu nội bộ & nộp bài đúng quy chuẩn | Kiểm tra chéo toàn bộ tài liệu, mã nguồn trong `Visual Studio Code`, xóa tệp thừa, xác nhận `danhsachnhom.md` và hoàn tất Pull Request trên `Git + GitHub + GitHub Projects #13` | Hồ sơ dự án hoàn chỉnh trên nhánh `nhom09-66httt2` |

---

## 3. Phân Rã Đầu Việc Con (WBS Cấp 4, ≤ 18 Giờ/Đầu Việc) Cho Các Gói Cấp 3 Có E > 25 Giờ

Nhằm giữ nguyên cấu trúc **16 gói WBS Cấp 3** khớp 1-1 với **16 GitHub Issues (`#9`–`#24`)** và mạng CPM, đồng thời kiểm soát tiến độ chi tiết hàng tuần (mỗi đầu việc con $\le 18$ giờ-người), **10 gói WBS Cấp 3 có $E > 25$ giờ** (tổng $341$ giờ; 6 gói còn lại có $E \le 25$ giờ gồm `1.1.3`, `1.2.2`, `1.3.1`, `1.4.3`, `1.5.2`, `1.5.3` giữ nguyên mức Cấp 3 với tổng $119$ giờ) được phân rã chi tiết xuống **WBS Cấp 4** dưới đây:

| Gói Cấp 3 (`E` gốc) | Mã WBS Cấp 4 | Tên đầu việc con (Work Activity) | Nỗ lực $E$ (giờ) | Đầu ra / Mốc kiểm tra |
| :---: | :---: | :--- | ---: | :--- |
| **`1.1.1`** *(30h)* | `1.1.1.1` | Soạn 05 tệp phạm vi, WBS, RACI & quy trình CR | 15 | Bộ hồ sơ `01`–`05` trong `01-pham-vi-du-an/` |
| | `1.1.1.2` | Họp kickoff & họp tuần 1–3 (3 buổi × 1h × 5 TV) | 15 | Biên bản họp & phân công đầu kỳ |
| **`1.1.2`** *(33h)* | `1.1.2.1` | Tìm lọc & đọc sâu 12–15 bài báo khoa học | 18 | Phiếu tóm tắt 12–15 bài báo Learning Analytics & GenAI |
| | `1.1.2.2` | Lập bảng so sánh hướng tiếp cận & danh mục trích dẫn | 6 | Ma trận đối chiếu nghiên cứu & danh mục trích dẫn chuẩn |
| | `1.1.2.3` | Viết báo cáo Literature Review ~12 trang | 9 | Báo cáo tổng quan tài liệu hoàn chỉnh |
| **`1.2.1`** *(31h)* | `1.2.1.1` | Khảo sát 10–15 phiếu GV/SV & đặc tả 10–12 Use Cases | 10 | Tổng hợp khảo sát & danh sách Use Cases 2 tác nhân |
| | `1.2.1.2` | Biên soạn tài liệu SRS ~20 trang | 9 | Tài liệu đặc tả yêu cầu phần mềm SRS |
| | `1.2.1.3` | Họp định kỳ tuần 4–6 phần ST, MA, TT, ĐA (3 buổi × 1h × 4 TV) | 12 | Biên bản đồng bộ SRS và phạm vi giai đoạn 2 |
| **`1.2.3`** *(27h)* | `1.2.3.1` | Thiết kế ERD 06 bảng & viết script DDL `SQLite 3` | 11 | Lược đồ ERD & script DDL `SQLite 3` (`src/database/`) |
| | `1.2.3.2` | Thiết kế 06 màn hình wireframe trên `Figma Free` | 16 | Bộ 06 wireframe không gian sinh viên & Dashboard trên `Figma Free` |
| **`1.3.2`** *(42h)* | `1.3.2.1` | Xây 4–5 API `FastAPI + pydantic + difflib` lưu snapshot/diff vào `SQLite 3` & kết nối `Gemini API Free Tier` + `Replay Log JSON` | 16 | Bộ API thu thập bản nháp, diff và log AI hoạt động trên `localhost` |
| | `1.3.2.2` | Xây UI Editor & Diff bằng `React 18 + TypeScript + Vite + Tailwind CSS + react-diff-viewer-continued` | 18 | Giao diện làm bài, xem lịch sử phiên bản & khung tương tác AI |
| | `1.3.2.3` | Tích hợp luồng autosave, diff & AI logger | 8 | Luồng End-to-End từ Editor tới `SQLite 3 (src/database/app.db)` |
| **`1.3.3`** *(35h)* | `1.3.3.1` | Cài đặt 6–8 công thức chỉ số quá trình bằng `Python 3.11 + pandas + difflib` | 15 | Module tính toán bộ chỉ số định lượng theo `1.1.3` |
| | `1.3.3.2` | Cài đặt pipeline phân loại 4 nhóm prompt 2 lớp (`Rule-based` + `Gemini API` & `Replay Log JSON`) & API metrics | 14 | Pipeline phân loại 2 lớp & endpoint trả về chỉ số |
| | `1.3.3.3` | Tích hợp pipeline đọc và ghi `SQLite 3` (`src/database/app.db`) | 6 | Kết quả chỉ số lưu ổn định trong bảng `Metrics` |
| **`1.3.4`** *(58h)* | `1.3.4.1` | Xây dựng view bảng tổng hợp & Learning Process Timeline bằng `React 18 + TypeScript + Tailwind CSS` | 16 | Giao diện bảng theo dõi sinh viên & dòng thời gian quá trình |
| | `1.3.4.2` | Xây dựng view so sánh diff side-by-side (`react-diff-viewer-continued`) & biểu đồ tương tác AI (`Chart.js`) | 16 | Màn hình đối chiếu bản nháp & biểu đồ phân bổ prompt AI |
| | `1.3.4.3` | Tích hợp E2E với `FastAPI` + `SQLite 3` | 6 | Dashboard giảng viên hiển thị dữ liệu thật từ Backend |
| | `1.3.4.4` | Họp nhóm định kỳ tuần 7–8 (`2 tuần × 5h`) | 10 | Biên bản họp sprint & kiểm soát tiến độ nửa đầu M3 |
| | `1.3.4.5` | Họp nhóm định kỳ tuần 9–10 (`2 tuần × 5h`) | 10 | Biên bản họp sprint & nghiệm thu tích hợp nửa cuối M3 |
| **`1.4.1`** *(30h)* | `1.4.1.1` | Sinh, chuẩn hóa & làm sạch 25 phiên mẫu ẩn danh (`SV_01`–`SV_05`) dạng seed `SQLite 3` & `Replay Log JSON` | 14 | Bộ dữ liệu mẫu 25 phiên ẩn danh sẵn sàng nạp vào `app.db` |
| | `1.4.1.2` | Soạn Test Plan & 30 Test Cases cho `Pytest`, `Vitest`, `Postman` | 6 | Tài liệu Test Plan & 30 Test Cases chuẩn |
| | `1.4.1.3` | Họp định kỳ tuần 11–12 (2 buổi × 1h × 5 TV) | 10 | Biên bản đồng bộ kiểm thử và chốt dữ liệu thực nghiệm |
| **`1.4.2`** *(27h)* | `1.4.2.1` | Chạy 30 Test Cases tích hợp & hiệu chỉnh trọng số chỉ số và biểu đồ | 13 | Kết quả chạy test ban đầu & bảng tinh chỉnh trọng số |
| | `1.4.2.2` | Lập bug log, vá 10–15 lỗi & kiểm thử hồi quy `AI_MODE=replay` | 14 | Bug log đã đóng & Test Report đạt $\ge 85\%$ pass rate |
| **`1.5.1`** *(28h)* | `1.5.1.1` | Viết Chương 1–3 & chuẩn hóa sơ đồ `Draw.io` | 14 | Bản thảo Chương 1–3 kèm toàn bộ sơ đồ kiến trúc/ERD |
| | `1.5.1.2` | Viết Chương 4–5, phụ lục, trích dẫn & xuất `docs/baocao_doan.pdf` bằng `Markdown-to-PDF` | 14 | Tệp `docs/baocao_doan.pdf` hoàn chỉnh sẵn sàng nộp |
| **Tổng** | **28 đầu việc** | **Tổng hợp 10 gói Cấp 3 có $E > 25$ giờ (100% đầu việc con $\le 18$h; cộng 6 gói $\le 25$ giờ = `119h` $\to$ `460h`)** | **341** | **Khớp 100% Baseline $E = 460{,}00$ giờ trong bảng PERT** |
