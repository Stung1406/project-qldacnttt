# 02. Tuyên Bố Phạm Vi Dự Án (Project Scope Statement)

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Thanh Thúy — MSV `2451160835` — Dev / QA (`TT`, GitHub: `thuyst45-pixel`)

---

## 1. Danh Mục Sản Phẩm Bàn Giao (Deliverables) & Tiêu Chí Nghiệm Thu

| Mã SP | Tên sản phẩm bàn giao | Mô tả chi tiết sản phẩm | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :-: | :--- | :--- | :--- |
| `D1` | **Báo cáo tổng quan nghiên cứu & Mô hình chỉ số đánh giá** | Tổng hợp các nghiên cứu về Learning Analytics, đánh giá dựa trên quá trình (process-based assessment) và đề xuất bộ chỉ số định lượng (tần suất chỉnh sửa, mức độ tiến triển bản nháp, tỷ lệ/cách thức sử dụng prompt AI) | Có tối thiểu 10–15 tài liệu tham khảo chuẩn học thuật; bộ chỉ số có công thức/định nghĩa rõ ràng và được GVHD thông qua |
| `D2` | **Hồ sơ phân tích & thiết kế hệ thống** | Tài liệu đặc tả yêu cầu (SRS), danh sách ca sử dụng (Use Cases), sơ đồ kiến trúc hệ thống (`Draw.io`), thiết kế CSDL `SQLite 3` (ERD) và wireframe giao diện Dashboard (`Figma Free`) | Đầy đủ đặc tả cho 2 vai trò chính (Sinh viên, Giảng viên), sơ đồ nhất quán, không xung đột luồng dữ liệu |
| `D3` | **Hệ thống phần mềm prototype** | Ứng dụng web phát triển trên bộ công nghệ chuẩn duy nhất: Frontend `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (trên `Node.js 20.x LTS`); Backend `Python 3.11 + FastAPI + pydantic + pandas + difflib`; CSDL cục bộ `SQLite 3` (`src/database/app.db`); AI tạo sinh `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON` (`AI_MODE=replay` mặc định), gồm: (1) Module ghi nhận lịch sử chỉnh sửa/bản nháp bài làm; (2) Module ghi nhận nhật ký tương tác AI; (3) Module tính toán chỉ số quá trình & phân loại prompt 2 lớp; (4) Dashboard giảng viên | Chạy ổn định trên môi trường cục bộ (`localhost`), thực hiện trơn tru luồng ghi nhận dấu vết -> phân tích -> hiển thị báo cáo; >= 85% test case chức năng đạt trên `Pytest + Vitest + Postman` |
| `D4` | **Bộ dữ liệu thử nghiệm & Báo cáo đánh giá thực nghiệm** | Tập dữ liệu dấu vết học tập tổng hợp/ẩn danh theo `03` kịch bản hành vi (tự làm hoàn toàn, dùng AI hỗ trợ phản biện, phụ thuộc AI) kèm kết quả phân tích đối chiếu | Chốt **`25` phiên làm việc ẩn danh** (`SV_01`–`SV_05` × 5 phiên, đạt chuẩn ngưỡng tối thiểu `20–30` phiên) dạng seed `SQLite 3` & `Replay Log JSON`; bảng so sánh chỉ số thể hiện rõ sự khác biệt giữa 3 nhóm hành vi |
| `D5` | **Hồ sơ quản lý dự án & Báo cáo tổng kết NCKH** | Toàn bộ tài liệu quản lý dự án (Phạm vi, WBS, RACI, Tiến độ, Rủi ro), báo cáo tổng kết đề tài (`baocao_doan.pdf`) và slide thuyết trình | Đúng cấu trúc thư mục quy chuẩn trên GitHub, đủ thông tin thành viên, không lỗi định dạng, sẵn sàng bảo vệ |

---

## 2. Phân Định Phạm Vi Dự Án

### 2.1. Trong phạm vi (In-Scope)
Những hạng mục công việc và chức năng **bắt buộc thực hiện** trong phạm vi đề tài nghiên cứu khoa học:
1. **Nghiên cứu & đề xuất mô hình đánh giá:** Tổng quan tài liệu và xây dựng bộ tiêu chí/chỉ số đánh giá quá trình học tập dựa trên dấu vết (số lần chỉnh sửa, độ biến thiên nội dung giữa các bản nháp, thời gian/chuỗi thao tác, đặc trưng tương tác với AI).
2. **Quản lý phiên làm việc & dấu vết bài làm của sinh viên:**
   - Tạo bài tập/nhiệm vụ học tập và cho phép sinh viên thực hiện, lưu nhiều phiên bản bản nháp (snapshots/revisions) vào CSDL `SQLite 3` (`src/database/app.db`).
   - Lưu vết lịch sử chỉnh sửa (diff giữa các phiên bản theo dòng thời gian bằng `difflib` và hiển thị bằng `react-diff-viewer-continued`).
3. **Ghi nhận & phân loại dấu vết tương tác AI:**
   - Cung cấp khung ghi nhận và tích hợp lịch sử prompt/phản hồi từ `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm chế độ mặc định và fallback cục bộ duy nhất `Replay Log JSON` (`AI_MODE=replay`) gắn với từng bài tập.
   - Phân loại 4 nhóm mục đích tương tác AI (gợi ý ý tưởng, giải thích khái niệm, sửa lỗi, sinh nội dung trực tiếp) theo pipeline 2 lớp cố định: Lớp 1 `Rule-based Keyword & Regex Classifier` cục bộ (`Python 3.11 + pandas`) kết hợp Lớp 2 xác minh bổ sung qua `Google Gemini API (gemini-2.5-flash, Free Tier)` và tự động fallback về Lớp 1 + `Replay Log JSON`.
4. **Phân tích & trực quan hóa trên Dashboard giảng viên:**
   - Tổng hợp dòng thời gian quá trình làm bài (Learning Process Timeline) của từng sinh viên trên giao diện `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (chạy trên `Node.js 20.x LTS`).
   - Hiển thị các chỉ số định lượng (xử lý qua `Python 3.11 + FastAPI + pydantic + pandas + difflib` đọc từ `SQLite 3`) và biểu đồ `Chart.js` hỗ trợ giảng viên tham khảo khi chấm điểm/đánh giá năng lực.
5. **Thử nghiệm, kiểm thử & hoàn thiện hồ sơ NCKH:** Xây dựng dữ liệu mẫu, kiểm thử chức năng, đánh giá kết quả và viết báo cáo NCKH của nhóm.

### 2.2. Ngoài phạm vi (Out-of-Scope)
Những hạng mục **không thực hiện** trong giai đoạn dự án này nhằm kiểm soát nguồn lực và tránh trôi phạm vi (Scope Creep):
1. **Không xây dựng hệ thống quản lý đào tạo (LMS) hoàn chỉnh:** Không làm các chức năng hành chính như quản lý học phí, thời khóa biểu, điểm danh hay quản trị toàn trường.
2. **Không tự động chấm điểm thay thế hoàn toàn giảng viên:** Hệ thống đóng vai trò *hỗ trợ ra quyết định* (Decision Support) dựa trên bằng chứng dữ liệu, không tự động kết luận kỷ luật hay ra điểm số cuối cùng không cần giảng viên xét duyệt.
3. **Không tự huấn luyện mô hình ngôn ngữ lớn (LLM) riêng:** Tích hợp `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm chế độ mặc định và fallback cục bộ duy nhất `Replay Log JSON` (`AI_MODE=replay`) cùng `Rule-based Keyword & Regex Classifier`, không train và không fine-tune LLM riêng từ đầu.
4. **Không xây dựng ứng dụng di động (Mobile App Native) hoặc plugin IDE chuyên sâu cho mọi phần mềm:** Tập trung vào phiên bản Web App chuẩn (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` trên `Node.js 20.x LTS`, kết nối `Python 3.11 + FastAPI + pydantic + pandas + difflib` và `SQLite 3` tại `src/database/app.db`) đáp ứng minh họa đầy đủ luồng nghiệp vụ.
5. **Không triển khai vận hành quy mô toàn trường (Production scale):** Dừng ở mức hệ thống prototype chạy thử nghiệm trên môi trường cục bộ (`localhost`) với `SQLite 3` và tập dữ liệu kiểm thử.

---

## 3. Các Giả Định (Assumptions)

- **Về nhân lực:** Cả 05 thành viên nhóm `nhom09-66httt2` duy trì tham gia đầy đủ, thực hiện đúng vai trò và cập nhật tiến độ đều đặn qua GitHub.
- **Về dữ liệu thử nghiệm:** Nhóm tự xây dựng bộ dữ liệu tổng hợp/ẩn danh gồm 25 phiên làm việc (5 tài khoản giả lập SV_01–SV_05 × 5 phiên) dạng seed `SQLite 3` và `Replay Log JSON` mô phỏng sát thực tế quá trình làm bài có sử dụng AI.
- **Về hạ tầng & API:** Bộ công nghệ chuẩn duy nhất (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` trên `Node.js 20.x LTS`; `Python 3.11 + FastAPI + pydantic + pandas + difflib`; `SQLite 3` tại `src/database/app.db`; pipeline phân loại 2 lớp `Rule-based Keyword & Regex Classifier` + `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm chế độ mặc định và fallback cục bộ duy nhất `Replay Log JSON` với `AI_MODE=replay`) hoạt động ổn định trong suốt thời gian phát triển và thử nghiệm.
- **Về hướng dẫn chuyên môn:** Giảng viên hướng dẫn (thầy Đỗ Oanh Cường) xem xét và phản hồi định hướng ở các mốc quan trọng để nhóm kịp thời hiệu chỉnh.

---

## 4. Các Ràng Buộc (Constraints)

- **Ràng buộc về thời gian:** Phải hoàn thành từng nhiệm vụ quản lý dự án theo đúng lịch trình học phần QLDACNTT và tiến độ chung của đề tài NCKH.
- **Ràng buộc về nhân lực:** Quy mô nhóm cố định 05 sinh viên lớp `66HTTT2`, thời gian làm việc phân bổ song song với lịch học các môn khác.
- **Ràng buộc về công nghệ (Tech Stack cố định):** Web App prototype bắt buộc triển khai thống nhất bằng 01 bộ công nghệ duy nhất: Frontend `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (trên `Node.js 20.x LTS`); Backend `Python 3.11 + FastAPI + pydantic + pandas + difflib`; CSDL cục bộ `SQLite 3` (`src/database/app.db`); AI tạo sinh `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm chế độ mặc định và fallback cục bộ duy nhất `Replay Log JSON` (`AI_MODE=replay`); phân loại 4 nhóm mục đích prompt theo pipeline 2 lớp cố định (`Rule-based Keyword & Regex Classifier` cục bộ + xác minh bổ sung qua `Google Gemini API (gemini-2.5-flash, Free Tier)` có fallback về Lớp 1 + `Replay Log JSON`); kiểm thử bằng `Pytest + Vitest + Postman`. Tuyệt đối không sử dụng framework hay cơ sở dữ liệu thay thế ngoài Change Request đã duyệt theo `05_kiem_soat_thay_doi_pham_vi.md`.
- **Ràng buộc về chi phí:** Chi phí triển khai bằng **0 VNĐ**; sử dụng hoàn toàn công nghệ mã nguồn mở, lưu trữ cục bộ bằng `SQLite 3` (`src/database/app.db`) và gói miễn phí (`Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON` cục bộ với `AI_MODE=replay`).
- **Ràng buộc về đạo đức & bảo mật dữ liệu:** Dữ liệu dấu vết và prompt thử nghiệm phải được ẩn danh (anonymize) khi đưa vào báo cáo nghiên cứu, không chứa khóa bí mật (`.env`, API key) khi đẩy lên GitHub.
- **Ràng buộc về quy chuẩn nộp bài:** Toàn bộ tài liệu và mã nguồn phải tuân thủ cấu trúc thư mục, nhánh `nhom09-66httt2` và quy tắc commit của học phần.
