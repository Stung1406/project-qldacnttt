# 01. Tổng Quan Và Mục Tiêu Dự Án

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Sơn Tùng — MSV `2451160848` — Nhóm trưởng / PM (`ST`, GitHub: `Stung1406`)

---

## 1. Thông Tin Chung Về Đề Tài NCKH

- **Tên đề tài NCKH:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh
- **Lĩnh vực nghiên cứu:** Hệ thống thông tin, Phân tích dữ liệu học tập (Learning Analytics), Ứng dụng AI trong giáo dục (AI in Education)
- **Thời gian thực hiện dự kiến:** Học kỳ I năm học 2026–2027 (theo tiến độ học phần QLDACNTT và đề tài NCKH)
- **Tài liệu đầu vào tham chiếu:** Bộ hồ sơ đề cương và phạm vi NCKH của nhóm `nhom09-66httt2` (lưu trữ trực tiếp tại `nhom09-66httt2/projects/01-nckh/01-pham-vi-du-an/`).

---

## 2. Bối Cảnh Và Bài Toán Thực Tiễn Cần Giải Quyết

### 2.1. Bối cảnh hiện tại
- Sự phổ biến nhanh chóng của các công cụ AI tạo sinh (ChatGPT, Claude, Gemini, GitHub Copilot...) giúp sinh viên tăng tốc độ tra cứu, viết báo cáo và lập trình, nhưng đồng thời làm thay đổi bản chất quá trình làm bài tập và đồ án.
- Phương pháp đánh giá truyền thống chủ yếu dựa trên **sản phẩm đầu ra cuối cùng** (bài nộp PDF/DOCX hoặc mã nguồn hoàn chỉnh) nên khó phân biệt giữa bài làm do sinh viên tự tư duy, bài có sự hỗ trợ hợp lý của AI và bài sao chép thụ động.
- Các công cụ phát hiện văn bản AI hiện hành thường có tỷ lệ dương tính giả cao, thiếu bằng chứng minh bạch về quá trình tư duy, sửa lỗi và tiến bộ của sinh viên theo thời gian.

### 2.2. Bài toán đặt ra
- **Vấn đề cốt lõi cần giải quyết:** Làm thế nào để thu thập, chuẩn hóa và phân tích các **dấu vết quá trình học tập** (lịch sử chỉnh sửa, các phiên bản bản nháp, nhật ký thao tác và nhật ký tương tác/prompt với AI) nhằm hỗ trợ giảng viên đánh giá **năng lực thực chất** của sinh viên một cách khách quan, minh bạch và có căn cứ dữ liệu.
- **Nguyên nhân:** Thiếu nền tảng hợp nhất ghi nhận liên tục chuỗi biến đổi từ bản nháp đầu tiên đến sản phẩm cuối, thiếu bộ chỉ số định lượng phản ánh mức độ đóng góp cá nhân và cách sử dụng AI.
- **Ý nghĩa khoa học và thực tiễn:**
  - *Về khoa học:* Đề xuất mô hình/tiêu chí đánh giá định hướng quá trình (process-oriented assessment) kết hợp phân tích dấu vết học tập và tương tác AI.
  - *Về thực tiễn:* Giúp giảng viên có dashboard trực quan, bảng minh chứng dữ liệu rõ ràng khi chấm điểm, đồng thời khuyến khích sinh viên sử dụng AI một cách có trách nhiệm và minh bạch.

---

## 3. Mục Tiêu Dự Án Theo Tiêu Chí SMART

### 3.1. Mục tiêu tổng quát
Nghiên cứu cơ sở lý thuyết về đánh giá năng lực định hướng quá trình trong kỷ nguyên AI tạo sinh, từ đó thiết kế và xây dựng hệ thống phần mềm thử nghiệm (prototype) có khả năng thu thập, phân tích dấu vết học tập (lịch sử chỉnh sửa, bản nháp, tương tác AI) và trực quan hóa báo cáo hỗ trợ giảng viên đánh giá năng lực sinh viên minh bạch, có căn cứ dữ liệu.

### 3.2. Mục tiêu cụ thể (phân tích theo SMART)

| STT | Mục tiêu cụ thể | Specific (Cụ thể) | Measurable (Đo lường được) | Achievable (Khả thi) | Relevant (Phù hợp) | Time-bound (Thời hạn) |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Khảo sát & tổng quan nghiên cứu về đánh giá quá trình học tập và dấu vết AI | Tổng hợp các nghiên cứu trong/ngoài nước về Learning Analytics, process mining và đánh giá trong bối cảnh AI tạo sinh | Tối thiểu 10–15 tài liệu khoa học uy tín; 01 báo cáo tổng quan & bộ 6–8 chỉ số đánh giá quá trình | Nhóm 05 sinh viên HTTT có nền tảng tìm kiếm, tổng hợp tài liệu và hướng dẫn của GVHD | Tạo nền tảng lý thuyết và cơ sở khoa học cho bộ chỉ số của hệ thống | Hoàn thành Giai đoạn 1 (`M1: 2026-11-02 → 2026-11-20`) |
| 2 | Xây dựng kiến trúc & cơ sở dữ liệu lưu trữ dấu vết học tập | Thiết kế đặc tả yêu cầu, lược đồ CSDL `SQLite 3 (src/database/app.db)` cho bản nháp, diff chỉnh sửa, log tương tác AI và phân tích đóng góp | 01 tài liệu đặc tả SRS (`10–12` Use Cases), sơ đồ kiến trúc (`Draw.io`), lược đồ ERD `06` bảng `SQLite 3 (src/database/app.db)` và `06` wireframe (`Figma Free`) với đầy đủ thực thể dấu vết | Phù hợp năng lực BA/Tech Lead của nhóm với stack chuẩn đã chốt: Frontend `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (`Node.js 20.x LTS`), Backend `Python 3.11 + FastAPI + pydantic + pandas + difflib`, CSDL `SQLite 3 (src/database/app.db)`, AI `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON (AI_MODE=replay)` | Là khung xương kỹ thuật để phát triển prototype chính xác | Hoàn thành Giai đoạn 2 (`M2: 2026-11-19 → 2026-12-02`) |
| 3 | Phát triển hệ thống prototype thu thập, phân tích dấu vết & Dashboard giảng viên | Xây dựng module ghi nhận phiên bản bản nháp, log prompt AI, phân loại 4 nhóm prompt theo pipeline 2 lớp cố định, tính toán chỉ số quá trình và hiển thị biểu đồ cho giảng viên | Hệ thống chạy ổn định đủ `03` luồng cốt lõi trên `localhost` (nộp/chỉnh sửa nháp lưu diff, ghi nhận & phân loại tương tác AI, Dashboard đánh giá giảng viên) trên đúng 01 Tech Stack chuẩn duy nhất | Sử dụng stack web đã chốt cứng, chia module rõ ràng cho Tech Lead/Dev/QA trong nhóm | Hiện thực hóa trực tiếp mục tiêu của đề tài NCKH | Hoàn thành Giai đoạn 3 (`M3: 2026-12-03 → 2027-01-04`) |
| 4 | Thử nghiệm, đánh giá hệ thống & hoàn thiện báo cáo NCKH | Chạy thử nghiệm tích hợp trên bộ dữ liệu tổng hợp/ẩn danh, đo lường chỉ số và hoàn thiện báo cáo tổng kết | Đánh giá trên bộ dữ liệu chuẩn **`25` phiên làm việc ẩn danh** (`SV_01`–`SV_05` × 5 phiên), đạt tỷ lệ vượt qua **$\ge 85\%$ trên `30` Test Cases** (`Pytest + Vitest + Postman`), hoàn thiện báo cáo thực nghiệm, `docs/baocao_doan.pdf`, slide và video demo dự phòng (`OBS Studio`) | Sử dụng bộ dữ liệu seed `SQLite 3` & `Replay Log JSON` (`AI_MODE=replay`) và kịch bản kiểm thử nội bộ | Đảm bảo minh chứng khoa học và đủ điều kiện nghiệm thu | Hoàn thành Giai đoạn 4–5 (`M4–M5: 2026-12-21 → 2027-01-31`, tổng `91` ngày lịch) |

---

## 4. Sản Phẩm Cốt Lõi Dự Kiến

| STT | Tên sản phẩm cốt lõi | Mô tả ngắn gọn | Hình thức thể hiện |
| :-: | :--- | :--- | :--- |
| 1 | Bộ hồ sơ nghiên cứu & đặc tả hệ thống | Tổng quan tài liệu khoa học, mô hình bộ chỉ số đánh giá quá trình, tài liệu phân tích thiết kế (SRS, ERD, kiến trúc) | Tài liệu Markdown / PDF |
| 2 | Hệ thống phần mềm prototype đánh giá năng lực qua dấu vết học tập | Ứng dụng web gồm không gian làm bài/lưu lịch sử chỉnh sửa & bản nháp cùng Dashboard giảng viên (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` trên `Node.js 20.x LTS`), module ghi nhận tương tác `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON (AI_MODE=replay)`, bộ phân tích chỉ số & phân loại prompt 2 lớp (`Python 3.11 + FastAPI + pydantic + pandas + difflib`), CSDL `SQLite 3 (src/database/app.db)` và bộ kiểm thử `Pytest + Vitest + Postman` | Mã nguồn (`frontend`, `backend`, `database`) + Bản chạy demo trên `localhost` |
| 3 | Bộ dữ liệu thử nghiệm & Báo cáo thực nghiệm | Tập dữ liệu dấu vết học tập mẫu (lịch sử phiên bản, log tương tác AI) và kết quả phân tích, đánh giá mức độ minh bạch/khả dụng của hệ thống | Dữ liệu JSON/CSV/SQL + Báo cáo thực nghiệm & Slide bảo vệ |

---

## 5. Danh Sách Các Bên Liên Quan Chính (Stakeholders)

| STT | Bên liên quan | Vai trò đối với dự án | Nhu cầu / Mối quan tâm chính | Mức độ ảnh hưởng | Chiến lược phối hợp |
| :-: | :--- | :--- | :--- | :-: | :--- |
| 1 | **Giảng viên hướng dẫn (Đỗ Oanh Cường)** | Định hướng chuyên môn, góp ý phạm vi, giám sát tiến độ và nghiệm thu | Tính khoa học của bộ chỉ số đánh giá, tính thực tiễn của hệ thống, tuân thủ quy chuẩn quản lý dự án | Cao | Báo cáo tiến độ theo từng mốc, trao đổi trực tiếp/qua GitHub PR |
| 2 | **Nhóm thực hiện (`nhom09-66httt2`)** | Trực tiếp nghiên cứu, phân tích, lập trình, kiểm thử và viết báo cáo | Phân công công việc rõ ràng, không trùng lặp, kiểm soát tiến độ và tỷ lệ đóng góp minh bạch | Cao | Họp nhóm định kỳ hàng tuần, quản lý công việc qua WBS & nhánh Git riêng |
| 3 | **Giảng viên bộ môn / Người đánh giá (Nhóm người dùng chính)** | Sử dụng Dashboard để xem dấu vết quá trình học tập và ra quyết định chấm điểm | Giao diện trực quan, dễ hiểu, có bằng chứng rõ ràng về mức độ tự làm vs sử dụng AI | Cao | Lấy ý kiến góp ý mẫu giao diện (mockup) và thử nghiệm tính khả dụng |
| 4 | **Sinh viên (Đối tượng thực hành trên hệ thống)** | Tạo bài làm, lưu các phiên bản nháp và lịch sử tương tác AI khi làm bài | Trải nghiệm soạn thảo/nộp bài mượt mà, ghi nhận công bằng nỗ lực cá nhân, bảo mật dữ liệu | Trung bình | Khảo sát nhu cầu trải nghiệm và chạy thử nghiệm kịch bản làm bài mẫu |
| 5 | **Hội đồng đánh giá NCKH / Bộ môn HTTT** | Thẩm định giá trị học thuật, tính mới và khả năng ứng dụng của đề tài | Báo cáo chuẩn mực, số liệu thực nghiệm thuyết phục, demo ổn định | Cao | Chuẩn bị đầy đủ hồ sơ, tài liệu minh chứng và kịch bản demo dự phòng |
