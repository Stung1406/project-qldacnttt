# 05. Dự Toán Chi Phí, Hạ Tầng Và Nguồn Lực Phi Nhân Sự

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Thanh Thúy - MSV : 2451160835 (Dev/QA, viết tắt: `TT`)  
> **Tài liệu đối chiếu:** `danhsachnhom.md`, `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `01_co_cau_va_nang_luc_nguon_luc.md`, `02_bang_uoc_luong_pert_wbs.md`.

---

## 1. RBS 2 — Ước Lượng Hạ Tầng Tính Toán & Thiết Bị (Hardware / Compute)

### 1.1. Thiết bị cá nhân của 05 thành viên & giờ sử dụng máy kế hoạch (14 tuần)

Theo `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4.1), thông số phần cứng baseline của 05 máy tính cá nhân đã được đối soát đạt ngưỡng tối thiểu lập kế hoạch (`≥ 8–16 GB RAM`, SSD trống `≥ 30–50 GB`), đồng thời định lượng **giờ máy sử dụng** khớp 100% với tổng giờ công kỳ vọng $E$ từ `02_bang_uoc_luong_pert_wbs.md`.

- **Đơn vị đo thống nhất:** `Giờ máy` và `GB RAM` (`Giờ máy / GB RAM`).
- **Phân loại tải máy theo WBS:**
  - *Nhóm tác vụ nhẹ (văn phòng/nghiên cứu/tài liệu — `1.1.1`–`1.2.3`, `1.4.3`, `1.5.1`–`1.5.3`):* Yêu cầu tối thiểu `8 GB RAM`, dùng trình duyệt, `Visual Studio Code`, `Draw.io`, `Figma Free`, `Markdown-to-PDF` và `PowerPoint`.
  - *Nhóm tác vụ phát triển & chạy hệ thống cục bộ (`1.3.1`–`1.4.2`):* Yêu cầu khuyến nghị `8–16 GB RAM` để chạy đồng thời `Visual Studio Code`, Frontend (`React 18 + TypeScript + Vite`), Backend (`Python 3.11 + FastAPI + pandas`), CSDL cục bộ `SQLite 3` (`src/database/app.db`) và trình duyệt kiểm thử.

| Mã TV | Thành viên & Vai trò | Cấu hình đã xác nhận (`01_co_cau...`) | Ngưỡng tối thiểu lập kế hoạch (CPU / RAM / SSD / GPU) | Giờ máy WBS `1.3.1`–`1.4.2` (giờ) | Giờ máy WBS tài liệu & khác (giờ) | Tổng giờ máy cơ sở $E$ (giờ) | Tổng giờ máy gồm dự phòng 15% (giờ) | Nhu cầu RAM khuyến nghị |
| :-: | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `ST` | Nguyễn Sơn Tùng (`MSV : 2451160848` — PM) | ≥ 4 nhân/8 luồng; ≥ 8 GB RAM; SSD ≥ 40 GB; Win 11 | CPU $\ge$ 4 nhân; RAM $\ge$ 8 GB; SSD trống $\ge$ 20 GB; GPU tích hợp | 10,00 | 45,50 | **55,50** | 63,83 | 8 GB RAM |
| `MA` | Nguyễn Thị Minh Anh (`MSV : 2451160744` — Tech Lead) | ≥ 4 nhân/8 luồng; 16 GB RAM; SSD ≥ 50 GB; Win 11 | CPU $\ge$ 4 nhân/8 luồng; RAM 16 GB *(tối thiểu 8 GB)*; SSD trống $\ge$ 40 GB; GPU tích hợp | 61,00 | 54,50 | **115,50** | 132,83 | 8–16 GB RAM |
| `TT` | Nguyễn Thanh Thúy (`MSV : 2451160835` — Dev/QA) | ≥ 4 nhân/8 luồng; 8–16 GB RAM; SSD ≥ 40 GB; Win 11 | CPU $\ge$ 4 nhân/8 luồng; RAM 8–16 GB; SSD trống $\ge$ 30 GB; GPU tích hợp | 61,50 | 35,50 | **97,00** | 111,55 | 8–16 GB RAM |
| `ĐA` | Phạm Đức Anh (`MSV : 2451160746` — BA) | ≥ 4 nhân; ≥ 8 GB RAM; SSD ≥ 30 GB; Win 10/11 | CPU $\ge$ 4 nhân; RAM $\ge$ 8 GB; SSD trống $\ge$ 20 GB; GPU tích hợp | 12,00 | 74,50 | **86,50** | 99,48 | 8 GB RAM |
| `TK` | Nguyễn Trung Kiên (`MSV : 2451160800` — Dev/QA) | ≥ 4 nhân/8 luồng; 8–16 GB RAM; SSD ≥ 40 GB; Win 10/11 | CPU $\ge$ 4 nhân/8 luồng; RAM 8–16 GB; SSD trống $\ge$ 30 GB; GPU tích hợp | 67,50 | 38,00 | **105,50** | 121,33 | 8–16 GB RAM |
| **Tổng** | **05 máy cá nhân** | **Đã xác nhận đạt chuẩn baseline** | **Tận dụng 100% thiết bị sẵn có (`0 VNĐ` mua sắm)** | **212,00** | **248,00** | **460,00** | **529,00** | **8–16 GB/máy** |

*(Lưu ý làm tròn: Các ô giờ gồm dự phòng 15% của từng thành viên hiển thị 2 chữ số thập phân; tổng chính xác là $460{,}00 \times 1{,}15 = 529{,}00$ giờ máy, khớp tuyệt đối `02_bang_uoc_luong_pert_wbs.md`.)*

---

### 1.2. Tài nguyên Cloud / Hosting thử nghiệm & Môi trường cục bộ

Nhất quán với ràng buộc không triển khai quy mô toàn trường (*Out-of-Scope*) và ưu tiên chạy cục bộ (*localhost*) trong `02_tuyen_bo_pham_vi.md`:

| Tài nguyên hạ tầng | Chế độ sử dụng | Thông số kỹ thuật tiêu chuẩn | Định lượng cam kết trong Baseline | Chi phí (VNĐ) |
| :--- | :--- | :--- | :--- | ---: |
| **Localhost (`Node.js 20.x LTS` + `Python 3.11` + `SQLite 3`)** | **Chính (Bắt buộc)** | • Frontend (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`): ~0,5–1,0 GB RAM<br>• Backend (`Python 3.11 + FastAPI + pydantic + pandas + difflib`): ~0,3–0,8 GB RAM<br>• Database (`SQLite 3` tại `src/database/app.db`): ~0,1 GB RAM<br>• Lưu trữ mã nguồn + `node_modules`/`.venv` + DB mẫu: `< 3 GB` SSD | Chạy đồng thời ở mức `2–4 GB RAM` trên máy phát triển (`212,00` giờ máy cho `1.3.1`–`1.4.2`) | **0 VNĐ** |
| **Cloud Hosting / Managed DB / VPS / GPU Cloud** | **Không sử dụng** | Không thuê VPS, không thuê Cloud GPU, không dùng Managed DB từ xa | `0 tháng thuê`; `0 GB RAM cloud`; `0 GPU-hours` | **0 VNĐ** |

---

### 1.3. Bảng liên kết Hạ tầng (RBS 2) với các gói công việc WBS (`1.3.1`–`1.4.2` & toàn dự án)

| Nhóm / Mã WBS | Tên gói công việc | Giờ công $E$ (giờ) | Hạ tầng tính toán & thiết bị sử dụng | Ghi chú ràng buộc kỹ thuật |
| :-: | :--- | ---: | :--- | :--- |
| `1.1.1`–`1.2.3` | Khởi tạo, tổng quan tài liệu, SRS, kiến trúc, ERD & wireframe | 168,00 | 05 Laptop cá nhân (mức nhẹ: $\ge 8$ GB RAM) | Không cần GPU, không cần môi trường server. |
| `1.3.1` | Thiết lập môi trường phát triển, khung BE/FE & CSDL | 20,00 | Laptop cá nhân (`MA`, `TK`, `TT`) + Localhost (`Node.js 20.x LTS` + `Python 3.11` + `SQLite 3`) | Chạy ổn định ở mức `2–4 GB RAM` ứng dụng trên máy phát triển. |
| `1.3.2` | Phát triển module ghi nhận lịch sử chỉnh sửa, bản nháp & tương tác AI | 42,00 | Laptop cá nhân (`MA`, `TT`, `TK`) + Localhost (FE `React 18` + BE `FastAPI` + `SQLite 3`) | Kiểm thử cơ chế *autosave* & *diff* trên bộ nhớ cục bộ. |
| `1.3.3` | Phát triển module tính toán chỉ số quá trình & phân loại tương tác AI | 35,00 | Laptop cá nhân (`MA`, `TK`) + Localhost (`Python 3.11 + FastAPI + pandas + difflib`) | Xử lý hoàn toàn bằng CPU trên máy cục bộ; không dùng dịch vụ GPU cloud. |
| `1.3.4` | Phát triển Dashboard trực quan hóa dấu vết quá trình cho giảng viên | 58,00 | Laptop cá nhân (cả 5 TV dùng khi test/họp) + Localhost E2E | Chạy đồng thời full-stack cục bộ để render Timeline, Diff và biểu đồ `Chart.js`. |
| `1.4.1` | Xây dựng bộ dữ liệu dấu vết học tập mẫu (25 phiên) & kịch bản kiểm thử | 30,00 | Laptop cá nhân + CSDL cục bộ `SQLite 3` (`src/database/app.db`) | Nạp và kiểm tra toàn vẹn tập dữ liệu `< 0,1 GB` trên máy cục bộ. |
| `1.4.2` | Kiểm thử chức năng, đo lường chỉ số & hiệu chỉnh thuật toán/giao diện | 27,00 | Laptop cá nhân (`TT`, `MA`, `TK`) + Localhost (chạy 30 Test Cases E2E) | Không triển khai lên server production ngoài. |
| `1.4.3`–`1.5.3` | Phân tích thực nghiệm, viết `baocao_doan.pdf`, slide, quay demo & nộp bài | 80,00 | 05 Laptop cá nhân (chạy demo trên localhost để quay video bằng `OBS Studio` ở `1.5.2`) | Quay màn hình cục bộ; không cần hạ tầng cloud khi bảo vệ. |

---

## 2. RBS 3 — Ước Lượng Phần Mềm, Công Cụ, API & Dữ Liệu NCKH (Software, APIs & Data)

### 2.1. Phần mềm & Công cụ phát triển (Đơn vị: `Số lượng tài khoản / Giấy phép`)

Toàn bộ phần mềm, công cụ, thư viện và hệ quản trị CSDL dưới đây đã được nhóm chốt dứt điểm, thống nhất 100% với `danhsachnhom.md` (Mục 4.1) và `02_tuyen_bo_pham_vi.md`:

| STT | Hạng mục phần mềm / công cụ | Công cụ / Thư viện đã chốt | Số lượng tài khoản / Giấy phép | Loại giấy phép / Gói sử dụng | Gói WBS sử dụng | Chi phí (VNĐ) |
| :-: | :--- | :--- | :--- | :--- | :--- | ---: |
| 1 | Trình soạn thảo mã nguồn (IDE) | **Visual Studio Code** | `05` bản cài đặt (05 máy thành viên) | Miễn phí (Microsoft Software License / OSS MIT) | `1.1.1`–`1.5.3` | **0** |
| 2 | Quản lý mã nguồn & quy trình | **Git + GitHub Free** | `05` tài khoản GitHub + `01` repository nhóm | Miễn phí (Git GPLv2; GitHub Free Plan) | `1.1.1`–`1.5.3` | **0** |
| 3 | Quản lý tiến độ (Task Board) | **GitHub Projects (#13)** | `01` board dự án (liên kết 05 tài khoản) | Miễn phí (GitHub Projects) | `1.1.1`–`1.5.3` | **0** |
| 4 | Thiết kế sơ đồ/ERD & Wireframe UI/UX | **Draw.io** (sơ đồ/ERD) + **Figma Free** (wireframe) | `05` lượt dùng Draw.io; `05` tài khoản Figma Free | Miễn phí (Apache 2.0 cho Draw.io; Figma Free Starter) | `1.2.2`, `1.2.3` | **0** |
| 5 | Nền tảng thực thi (Runtime) | **Python 3.11 + Node.js 20.x LTS** | `05` môi trường cài đặt trên máy thành viên | Mã nguồn mở (PSF License, MIT License) | `1.3.1`–`1.4.3` | **0** |
| 6 | Frontend & trực quan hóa dữ liệu | **React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued** | `01` bộ dependencies mã nguồn mở trong `src/frontend/` | Mã nguồn mở (MIT License) | `1.3.1`, `1.3.2`, `1.3.4` | **0** |
| 7 | Backend & phân tích chỉ số | **FastAPI + pydantic + pandas + difflib** | `01` bộ dependencies mã nguồn mở trong `src/backend/` | Mã nguồn mở (MIT / BSD-3-Clause / PSF License) | `1.3.1`–`1.3.3`, `1.4.3` | **0** |
| 8 | Hệ quản trị cơ sở dữ liệu (CSDL) | **SQLite 3** (`src/database/app.db`) | `01` tệp CSDL cục bộ (`src/database/app.db`) | Mã nguồn mở (Public Domain) | `1.2.3`, `1.3.1`–`1.4.2` | **0** |
| 9 | Kiểm thử, API test & tài liệu/demo | **Pytest + Vitest + Postman + OBS Studio + Markdown-to-PDF + PowerPoint** | `05` bộ công cụ trên máy thành viên (`01`–`02` máy cài `OBS Studio` quay demo) | Mã nguồn mở / Free-tier & bản quyền giáo dục trường cấp | `1.4.1`–`1.5.3` | **0** |

---

### 2.2. API bên thứ ba — API AI tạo sinh (Đơn vị: `Số lượng request / Token Input + Output`)

Theo `02_tuyen_bo_pham_vi.md`, hệ thống **không tự huấn luyện LLM** và được thiết kế theo kiến trúc tách rời lớp kết nối AI (*AI Connector / Logger*), vận hành cố định bằng **`Google Gemini API (gemini-2.5-flash, Free Tier)`** kèm cơ chế fallback duy nhất là **`Replay Log JSON`** (`AI_MODE=replay`):

1. **Chế độ Baseline mặc định (`AI_MODE=replay` — `Replay Log JSON` cục bộ, `0 VNĐ`):**
   - Sử dụng tập kịch bản *prompt–response* đã chuẩn hóa và đóng gói sẵn trong tệp `Replay Log JSON` cục bộ (`0 API token trả phí`, `0 request ngoài`).
   - Đáp ứng trọn vẹn kiểm thử luồng ghi nhận nhật ký AI (`1.3.2`), bộ phân loại 4 nhóm tương tác & tính chỉ số (`1.3.3`), hiển thị Dashboard (`1.3.4`) và đánh giá `25` phiên (`1.4.1`–`1.4.3`) ngay cả khi không có kết nối mạng.
2. **Chế độ Thử nghiệm Live API (`Google Gemini API (gemini-2.5-flash, Free Tier)`):**
   - Áp dụng khi nhóm kiểm tra kết nối thật ở gói `1.3.2`, `1.3.3`, `1.4.2` và chạy thử nghiệm trên **`20–30` phiên làm bài** (mục tiêu kế hoạch: **`25` phiên**).

| Giai đoạn / Mục đích sử dụng (`WBS`) | Định mức Request ước tính | Token trung bình / Request *(Input + Output)* | Tổng Input Tokens | Tổng Output Tokens | Tổng Tokens *(Input + Output)* | Ghi chú áp dụng |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| **1. Phát triển & Debug module AI Logger + Classifier** (`1.3.2`, `1.3.3`) | `100–150` requests *(lấy `125`)* | `800` In + `700` Out = `1.500` | `100.000` | `87.500` | **`187.500`** | Chỉ gọi live ở các ca xác minh cuối; test lặp lại dùng `Replay Log JSON`. |
| **2. Chạy thử nghiệm `20–30` phiên làm bài** *(mục tiêu `25` phiên × `5` lượt tương tác/phiên)* (`1.4.1`) | `100–150` requests *(lấy `125`)* | `800` In + `700` Out = `1.500` | `100.000` | `87.500` | **`187.500`** | 3 kịch bản hành vi (tự lực ít prompt, phản biện vừa, phụ thuộc nhiều). |
| **3. Kiểm thử tích hợp & hồi quy 30 Test Cases** (`1.4.2`) | `50–100` requests *(lấy `75`)* | `800` In + `700` Out = `1.500` | `60.000` | `52.500` | **`112.500`** | Phần lớn test hồi quy chạy bằng `Replay Log JSON` để tiết kiệm quota. |
| **Tổng cộng dải `20–30` phiên (Kế hoạch thử nghiệm Live API — `Google Gemini API`)** | **`250–400` requests** *(mốc `325`)* | **`1.500` tokens/req** | **`260.000`** | **`227.500`** | **`487.500` tokens** | **$< 0{,}5\text{–}1{,}0$ triệu tokens** toàn dự án; nằm trong hạn mức `Google Gemini API (gemini-2.5-flash, Free Tier)`. |
| **Tổng cộng chế độ Baseline (`Replay Log JSON`, `AI_MODE=replay`)** | **`0` live requests** | **0** | **0** | **0** | **`0` paid tokens** | Đảm bảo **0 VNĐ** tuyệt đối theo `01_co_cau_va_nang_luc_nguon_luc.md`. |

#### Giới hạn tốc độ gọi (RPM / TPM / RPD) của `Google Gemini API (gemini-2.5-flash, Free Tier)` & Đối chiếu nhu cầu

- **Nguồn & thời điểm tham chiếu:** Tài liệu chính thức về giới hạn tốc độ và bảng giá của Google AI (`ai.google.dev/gemini-api/docs/rate-limits`, `aistudio.google.com/docs/pricing`) cùng bảng quota trực tiếp trên Google AI Studio (`aistudio.google.com/rate-limit`), đối chiếu thêm bảng giá OpenAI (`openai.com/business/pricing/#api`: `gpt-4o-mini` `$0,15/1M` input, `$0,60/1M` output — mặt bằng chi phí đồ án sinh viên chạy `5–20` triệu tokens tốn thực tế `$5–$15` ≈ `130.000–380.000 VNĐ`, hoặc `0 VNĐ` khi tối ưu Free Tier kèm fallback cục bộ), tham chiếu tại thời điểm lập hồ sơ **12/2026**. Google áp dụng giới hạn **theo từng Project** (không tính riêng từng API key), reset RPD vào nửa đêm theo giờ Thái Bình Dương (PT), và trả về mã lỗi `429 RESOURCE_EXHAUSTED` ngay khi vượt bất kỳ ngưỡng nào trong 3 thông số dưới đây *(nhóm cần kiểm tra lại chỉ số hiển thị thực tế trên `aistudio.google.com/rate-limit` trước khi chạy test live)*:

| Thông số giới hạn | Ngưỡng tham chiếu `gemini-2.5-flash` (Free Tier) | Nhu cầu thử nghiệm của dự án (`325` requests / `487.500` tokens) | Đánh giá khả năng đáp ứng & Biện pháp kiểm soát |
| :--- | :--- | :--- | :--- |
| **RPM** *(Requests Per Minute)* | **`10` RPM** *(tham chiếu dải `10–15` RPM tùy đợt cập nhật của Google AI Studio)* | Giãn nhịp gọi khoảng `6–10` giây/request (`6–10` requests/phút) khi chạy xác minh và sinh mẫu `25` phiên (`125` requests $\approx 13\text{–}25$ phút giãn nhịp). | **Không bị nghẽn** khi cài độ trễ tối thiểu `6` giây giữa các request live; tránh gửi song song hàng loạt. |
| **TPM** *(Tokens Per Minute)* | **`250.000` TPM** | Trung bình `1.500` tokens/request (`800` Input + `700` Output). Ngay tại trần `10` RPM chỉ tiêu thụ `15.000` tokens/phút. | **Rất dư dả:** chỉ chiếm **`6,00%`** ngưỡng `250.000` TPM (`15.000 / 250.000`); tổng `487.500` tokens không gây quá tải theo phút. |
| **RPD** *(Requests Per Day)* | **`250–500` RPD** *(mốc tham chiếu `500` RPD, có thể siết về `250` RPD theo cập nhật chính sách Free Tier)* | Tổng `325` requests chia đều qua `10–14` ngày phát triển & kiểm thử ở `M3`–`M4` $\rightarrow$ trung bình **`23–33` requests/ngày**. | **Đáp ứng an toàn:** chỉ chiếm **`4,6%–13,2%`** hạn mức ngày (`250–500` RPD); kể cả dồn `125` requests cho `25` phiên vào 01 ngày vẫn dưới `50%` ngưỡng `250` RPD. |

- **Phương án thay thế ngay lập tức khi chạm giới hạn RPM/RPD hay hết quota (`0 VNĐ`):** Ngay khi hệ thống gặp lỗi `429 RESOURCE_EXHAUSTED` tại bất kỳ ngưỡng RPM/TPM/RPD nào, thành viên lập tức chuyển biến môi trường `.env` sang **`AI_MODE=replay`** để dùng **`Replay Log JSON`** cục bộ (`0` request ra ngoài, `0 VNĐ`), bảo đảm việc phát triển và kiểm thử `25` phiên không bị gián đoạn.

---

### 2.3. Dữ liệu nghiên cứu khoa học (Dataset)

| Loại dữ liệu & Mã WBS | Nguồn gốc & Thành phần | Quy mô & Dung lượng (`MB / GB`) | Công sức chuẩn bị / gán nhãn | Cam kết bảo mật & ẩn danh dữ liệu |
| :--- | :--- | :--- | :--- | :--- |
| **Tài liệu học thuật tham khảo** (`1.1.2`) | Tải hợp pháp các bài báo Open Access và bài báo qua quyền truy cập học thuật từ Google Scholar, IEEE Xplore, ACM Digital Library, Springer về *Learning Analytics*, *Process-oriented Assessment* và *GenAI in Education*. | `10–15` bài báo khoa học *(kế hoạch `12–15` bài)*; dung lượng PDF + BibTeX + ghi chú: **`~50–100 MB`** (`< 0,1 GB`). | Nằm trong `33,00` giờ của gói `1.1.2` (~`24,00` giờ tìm lọc, đọc sâu & trích xuất). | Chỉ lưu trích dẫn hợp lệ phục vụ NCKH; không chia sẻ trái phép tài liệu có bản quyền thương mại lên repository công khai. |
| **Bộ dữ liệu dấu vết học tập thử nghiệm** (`1.4.1`, `1.4.3`) | Dữ liệu **tổng hợp & mô phỏng có kiểm soát** từ bài tập mẫu học phần, chia 3 kịch bản hành vi (tự lực hoàn toàn, dùng AI hỗ trợ phản biện, phụ thuộc AI): gồm chuỗi bản nháp (`5–15` *revisions*/phiên), lịch sử *diff* và nhật ký tương tác AI (`0–10` lượt/phiên). | **`20–30` phiên làm việc** *(kế hoạch **`25` phiên** = `5` tài khoản giả lập × `5` phiên)*; định dạng JSON/CSV/SQL; dung lượng ước tính **`2–10 MB`** (**`< 0,1 GB`** cả file seed và export). | **`14,00` person-hours** gán nhãn, làm sạch, chuẩn hóa định dạng JSON/SQL và gắn nhãn 3 nhóm hành vi + 4 nhóm *prompt* *(đã tính trong gói `1.4.1` ở tệp `02`)*. | **Cam kết bắt buộc:**<br>1. **Ẩn danh 100%:** Dùng mã giả lập (`SV_01`–`SV_05`), tuyệt đối không chứa họ tên thật, MSV thật, email hay dữ liệu cá nhân.<br>2. **Bảo mật GitHub:** Tuyệt đối không commit `.env`, API key, token bí mật hay log nhạy cảm lên nhánh `nhom09-66httt2` (cấu hình `.gitignore`, chỉ giữ `.env.example`).<br>3. **An toàn API:** Không gửi thông tin định danh cá nhân (PII) lên bất kỳ API LLM bên ngoài nào. |

---

## 3. RBS 4 — Dự Toán Ngân Sách & Quỹ Dự Phòng Rủi Ro (Đơn vị: VNĐ)

### 3.1. Phần A — Chi phí trực tiếp (Out-of-pocket Cost)

Bảng dưới đây đối chiếu hai phương án để chứng minh dự án **tuân thủ tuyệt đối ràng buộc chi phí = `0 VNĐ`** trong `02_tuyen_bo_pham_vi.md`:

| STT | Khoản mục chi phí trực tiếp | Cơ sở ước lượng & Diễn giải | Phương án Tối ưu chi phí *(Baseline Free-tier)* | Phương án Dự phòng có phí nhẹ *(Nếu phát sinh)* |
| :-: | :--- | :--- | ---: | ---: |
| 1 | **Laptop cá nhân (05 máy)** | Tận dụng 100% máy tính cá nhân hiện có của 05 thành viên (`460,00` giờ máy cơ sở); không mua mới/nâng cấp. | **0 VNĐ** | **0 VNĐ** |
| 2 | **Internet & điện sinh hoạt** | Thực hiện tại nhà/ký túc xá/thư viện trường; không thuê văn phòng hay lắp đường truyền riêng cho đề tài *(chi phí sinh hoạt chung, không phát sinh tăng thêm cho dự án)*. | **0 VNĐ** | **0 VNĐ** |
| 3 | **Phần mềm, IDE, GitHub & Thư viện** | 100% sử dụng công nghệ mã nguồn mở đã chốt (`Visual Studio Code`, `Git`, `Python 3.11`, `Node.js 20.x LTS`, `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`, `FastAPI + pydantic + pandas + difflib`, `SQLite 3`, `Pytest`, `Vitest`) và gói miễn phí (`GitHub Free`, `GitHub Projects #13`, `Draw.io`, `Figma Free`, `Postman`, `OBS Studio`). | **0 VNĐ** | **0 VNĐ** |
| 4 | **Cloud Hosting / Managed DB / VPS** | Chạy toàn bộ prototype và CSDL `SQLite 3` (`src/database/app.db`) trên `localhost` (`0` tháng thuê VPS/Cloud). | **0 VNĐ** | **0 VNĐ** |
| 5 | **API AI tạo sinh (`Google Gemini API`)** | • *Tối ưu:* Dùng `Google Gemini API (gemini-2.5-flash, Free Tier)` trong hạn mức miễn phí kèm `Replay Log JSON` cục bộ (`AI_MODE=replay`, `0` token trả phí).<br>• *Dự phòng có phí nhẹ:* Nếu Free Tier gián đoạn và nhóm duyệt qua Change Request việc nạp gói credit tối thiểu `$5` (đúng sàn mặt bằng `$5–$15` của đồ án sinh viên; tỷ giá tham khảo `25.000 VNĐ/USD`) để test ~`487.500` tokens (~`325` requests). | **0 VNĐ** | **125.000 VNĐ** |
| 6 | **Khảo sát & Tài liệu tham khảo** | Khảo sát qua biểu mẫu trực tuyến miễn phí (`1.2.1`); tài liệu Open Access / thư viện trường (`1.1.2`). | **0 VNĐ** | **0 VNĐ** |
| 7 | **In ấn báo cáo `baocao_doan.pdf`** | • *Tối ưu:* Nộp bản mềm PDF qua GitHub và hệ thống học phần (`1.5.3`).<br>• *Dự phòng có phí nhẹ:* Nếu bộ môn yêu cầu nộp 01–02 cuốn bản cứng (~50 trang/cuốn, in & đóng quyển). | **0 VNĐ** | **75.000 VNĐ** |
| **Tổng A** | **Tổng chi phí trực tiếp trước dự phòng** | **Tổng chi phí tiền mặt thực chi** | **0 VNĐ** | **200.000 VNĐ** |

*(Ghi chú: Phương án Dự phòng có phí nhẹ chỉ kích hoạt khi có đề xuất và được PM cùng cả nhóm thống nhất phê duyệt theo quy trình kiểm soát thay đổi.)*

---

### 3.2. Phần B — Chi phí nhân công quy đổi giả định (Imputed Labor Cost)

> [!NOTE]
> **Ý nghĩa quản lý:** Đây là **giá trị quy đổi kinh tế giả định** để thực hành lập dự toán ngân sách dự án CNTT (tính giá thành nguồn lực theo công sức), **không phải khoản tiền mặt thực chi hay thù lao phải thanh toán** cho sinh viên.  
> **Cập nhật liên kết từ tệp `01` sang tệp `02`:** Ở `01_co_cau_va_nang_luc_nguon_luc.md`, khi chưa có bảng PERT chi tiết, nhóm tạm quy đổi trên quỹ `Available Hours` (`577,50` giờ × `50.000 VNĐ/giờ` = `28.875.000 VNĐ`). Tại tệp `05` này, chi phí nhân công quy đổi được tính chính xác theo **giờ công kỳ vọng $E = 460{,}00$ giờ** từ `02_bang_uoc_luong_pert_wbs.md` và phân tầng đơn giá theo vai trò.

#### 3.2.1. Bảng quy định đơn giá giờ công giả định theo vai trò

Cơ sở tham khảo: Mức lương thực tập sinh / bán thời gian (*IT Intern / Part-time Student Dev*) trên thị trường CNTT tại Hà Nội phổ biến ở mức khoảng `40.000–65.000 VNĐ/giờ` (xoay quanh mức tham chiếu `50.000 VNĐ/giờ` tại tệp `01`), phân hóa theo trách nhiệm điều phối và độ phức tạp kỹ thuật:

| Vai trò dự án | Thành viên đảm nhiệm | Đơn giá giả định (VNĐ/giờ) | Cơ sở quy định đơn giá |
| :--- | :--- | ---: | :--- |
| **Tech Lead / Dev** | Nguyễn Thị Minh Anh (`MA`) | **60.000** | Dẫn dắt kiến trúc hệ thống, thiết kế DB, phát triển các module lõi (`1.3.1`–`1.3.3`) có $\sigma$ cao nhất. |
| **Nhóm trưởng (PM)** | Nguyễn Sơn Tùng (`ST`) | **55.000** | Điều phối nhóm, chịu trách nhiệm phạm vi, quản lý tiến độ, RACI và nghiệm thu tổng kết (`1.1.1`, `1.4.3`, `1.5.1`–`1.5.3`). |
| **Business Analyst (BA)** | Phạm Đức Anh (`ĐA`) | **50.000** | Nghiên cứu tổng quan tài liệu, khảo sát, viết SRS, quản lý phạm vi và tổng hợp báo cáo NCKH (`1.1.2`, `1.2.1`, `1.5.1`). |
| **Dev / QA** | Nguyễn Thanh Thúy (`TT`), Nguyễn Trung Kiên (`TK`) | **45.000** | Phát triển giao diện/module, chuẩn bị dữ liệu 25 phiên, lập kế hoạch & chạy 30 Test Cases, dự toán chi phí & rủi ro (`1.2.3`, `1.3.2`, `1.3.4`, `1.4.1`, `1.4.2`). |

#### 3.2.2. Bảng tính chi phí nhân công quy đổi theo từng thành viên (khớp 100% $E$ tệp `02`)

| Mã TV | Họ và tên | Vai trò | Tổng giờ công $E$ (giờ) | Đơn giá (VNĐ/giờ) | Chi phí nhân công cơ sở (VNĐ) | Tỷ trọng chi phí (%) |
| :-: | :--- | :--- | ---: | ---: | ---: | ---: |
| `ST` | Nguyễn Sơn Tùng (`MSV : 2451160848`) | PM | 55,50 | 55.000 | 3.052.500 | 13,03% |
| `MA` | Nguyễn Thị Minh Anh (`MSV : 2451160744`) | Tech Lead/Dev | 115,50 | 60.000 | 6.930.000 | 29,59% |
| `TT` | Nguyễn Thanh Thúy (`MSV : 2451160835`) | Dev/QA | 97,00 | 45.000 | 4.365.000 | 18,64% |
| `ĐA` | Phạm Đức Anh (`MSV : 2451160746`) | BA | 86,50 | 50.000 | 4.325.000 | 18,47% |
| `TK` | Nguyễn Trung Kiên (`MSV : 2451160800`) | Dev/QA | 105,50 | 45.000 | 4.747.500 | 20,27% |
| **Tổng B** | **Toàn nhóm (05 thành viên)** | **5 vai trò** | **460,00** | *(TB ~50.913)* | **23.420.000** | **100,00%** |

#### 3.2.3. Bảng phân bổ chi phí nhân công quy đổi theo 05 Giai đoạn / Milestone (`M1`–`M5`)

Kiểm tra chéo theo chiều dọc các Milestone từ bảng phân bổ 16 gói WBS trong `02_bang_uoc_luong_pert_wbs.md`:

| Milestone | Giai đoạn WBS | Giờ `ST` *(55k)* | Giờ `MA` *(60k)* | Giờ `TT` *(45k)* | Giờ `ĐA` *(50k)* | Giờ `TK` *(45k)* | Tổng $E$ (giờ) | Chi phí cơ sở (VNĐ) | Dự phòng 15% (VNĐ) | Tổng gồm dự phòng (VNĐ) |
| :-: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `M1` | `1.1` Khởi tạo & Nghiên cứu (T1–T3) | 18,50 | 14,50 | 6,00 | 30,00 | 17,00 | **86,00** | 4.422.500 | 663.375 | 5.085.875 |
| `M2` | `1.2` Phân tích & Thiết kế (T4–T6) | 6,00 | 27,50 | 17,50 | 22,00 | 9,00 | **82,00** | 4.272.500 | 640.875 | 4.913.375 |
| `M3` | `1.3` Xây dựng Prototype (T7–T10) | 7,00 | 50,00 | 43,00 | 7,00 | 48,00 | **155,00** | 7.830.000 | 1.174.500 | 9.004.500 |
| `M4` | `1.4` Thử nghiệm & Đánh giá (T11–T12) | 8,00 | 13,00 | 23,50 | 11,00 | 19,50 | **75,00** | 3.705.000 | 555.750 | 4.260.750 |
| `M5` | `1.5` Tổng kết & Bàn giao (T13–T14) | 16,00 | 10,50 | 7,00 | 16,50 | 12,00 | **62,00** | 3.190.000 | 478.500 | 3.668.500 |
| **Tổng** | **Toàn dự án (`1.1`–`1.5`)** | **55,50** | **115,50** | **97,00** | **86,50** | **105,50** | **460,00** | **23.420.000** | **3.513.000** | **26.933.000** |

#### 3.2.4. Đối chiếu dự toán với mặt bằng thực tế thị trường IT Việt Nam, chuẩn ISBSG & khung pháp lý

**(a) Đối chiếu đơn giá lương thuần từng vai trò (`176 giờ/tháng`, ITviec / TopDev / VietnamWorks):**

| Vai trò trong `nhom09-66httt2` | Đơn giá Task 03 (`VNĐ/h`) | Mặt bằng lương thuần IT Việt Nam *(lương Gross tháng $\div 176\text{h}$)* | Đánh giá độ khớp |
| :--- | ---: | :--- | :--- |
| **Tech Lead / Dev (`MA`)** | **60.000** | **Fresher Developer (0–1 năm):** `8–14 triệu/tháng` $\approx$ `45.000–80.000 VNĐ/h` | **Khớp trực tiếp** vùng trung bình Fresher Dev. |
| **Nhóm trưởng / PM (`ST`)** | **55.000** | **Khung chuẩn sinh viên năm 3–4 / Fresher:** `45.000–85.000 VNĐ/h` *(Junior BA/PM: `68k–142k/h`)* | **Khớp trực tiếp** khung quy đổi học thuật sinh viên. |
| **Business Analyst (`ĐA`)** | **50.000** | **BA Intern / SV năm 3–4:** `40.000–65.000 VNĐ/h` *(sàn Fresher BA toàn thời gian: `10–15 triệu` $\approx$ `57.000–85.000 VNĐ/h`)* | **Hợp lý cho BA sinh viên bán thời gian** (thấp hơn sàn Fresher BA toàn thời gian `7k/h`; trung bình toàn nhóm `50.913 VNĐ/h` nằm gọn trong khung `45k–85k VNĐ/h`). |
| **Dev / QA (`TT`, `TK`)** | **45.000** | **Fresher Dev:** `45.000–80.000 VNĐ/h` · **Fresher QA/Tester:** `7–11 triệu` $\approx$ `40.000–62.500 VNĐ/h` | **Khớp trực tiếp** cả 02 khung Fresher Dev và Fresher QA. |
| **Tách biệt *Outsourcing Billing Rate*** | **45k–60k** *(lương thuần)* | **Outsourcing Billing Rate VN (*Accelerance / Clutch*):** Junior ODC `~450.000–700.000 VNĐ/h` (`$18–$28/h`), Mid `625k–1.000k VNĐ/h` | **Không nhầm lẫn** sang đơn giá dịch vụ gia công quốc tế; bảo đảm chuẩn quy đổi học thuật của học phần. |

**(b) Đối chiếu quy mô nỗ lực & tỷ trọng phân bổ theo giai đoạn (Accelerance / ISBSG):**

| Tiêu chí benchmark | Giá trị của `nhom09-66httt2` (`460,00` giờ) | Chuẩn tham chiếu thị trường (*Accelerance / ISBSG*) | Kết luận đánh giá |
| :--- | :---: | :---: | :--- |
| **Tổng quy mô nỗ lực ($E$)** | **`460,00`h cơ sở** / **`529,00`h kế hoạch** *(gồm `15%` dự phòng)* | Đồ án NCKH **Loại B (Web + AI/Data Analytics): `280–550 giờ`** *(thu gọn từ Commercial MVP `600–1.000 giờ`)* | **Nằm gọn trong vùng chuẩn `280–550 giờ`** cho 05 sinh viên. |
| **Phân tích & Thiết kế (`M2`)** | `82,00h / 460,00h` = **`17,83%`** | **ISBSG:** `15% – 25%` | **Đạt chuẩn ISBSG.** |
| **Xây dựng Prototype (`M3`)** | `155,00h / 460,00h` = **`33,70%`** | **ISBSG:** `30% – 50%` | **Đạt chuẩn ISBSG.** |
| **Kiểm thử & Tích hợp (`M4` + tích hợp E2E)** | `(75,00 + 20,00) / 460,00h` = **`20,65%`** *(riêng `M4 = 16,30%`)* | **ISBSG:** `20% – 30%` | **Đạt chuẩn ISBSG** khi tính đủ `20h` tích hợp E2E (`1.3.2`–`1.3.4`). |
| **Quản lý & Họp điều phối** | `70,00h / 460,00h` = **`15,22%`** | **ISBSG:** `10% – 15%` | **Sát chuẩn ISBSG** *(phần nghiên cứu lý thuyết `M1` và báo cáo/bảo vệ `M5` là đặc thù đề tài NCKH)*. |

**(c) Chuyển đổi dự toán phần mềm nội bộ theo khung pháp lý Việt Nam & Cầu nối sang `BAC` Đồ án Cuối kỳ:**

| Mô hình dự toán | Công thức / Đơn giá áp dụng | Giá trị quy đổi (`VNĐ`) | Ý nghĩa áp dụng |
| :--- | :--- | ---: | :--- |
| **1. Lương giờ thuần sinh viên (Task 03)** | `460,00h × 45k–60k VNĐ/h` *(TB `50.913 VNĐ/h`)* + `15%` dự phòng (`3.513.000`) | `23.420.000` *(cơ sở)* / **`26.933.000`** *(gồm dự phòng)* | Quy đổi công sức học thuật phi tiền mặt (chi phí tiền mặt thực chi = **`0 VNĐ`**). |
| **2. Dự toán phần mềm nội bộ theo QĐ `671/QĐ-BTTTT` (từ nền lương thuần Task 03)** | Theo **Nghị định `73/2019/NĐ-CP`**, **Thông tư `04/2020/TT-BTTTT`** & **Quyết định `671/QĐ-BTTTT` (26/04/2024)**: $G = 1{,}4 \times 23.420.000 = 32.788.000$; chi phí chung $C = 65\% \times G = 21.312.200$; thu nhập chịu thuế tính trước $TL = 6\% \times (G + C) = 3.246.012 \implies G_{PM} = 1{,}749 \times G \approx 2{,}4486 \times \text{lương thuần}$ | **`57.346.212`** | Cho thấy tác động của hệ số kiểm thử/sửa lỗi (`1,4`), chi phí chung (`65%`) và `TL` (`6%`) khi chuyển sang dự toán nội bộ nhà nước. |
| **3. Cầu nối `BAC` Đồ án Cuối kỳ (Task 05 — EVM & HSMT)** | Áp **đơn giá nhân công nội bộ đầy đủ (*Loaded Internal Cost*)** trên nền lương thuần Junior IT (`80k–125k VNĐ/h`, TB `~111.400 VNĐ/h`) nhân hệ số chi phí chung + lợi nhuận `1,749` (đã gồm BHXH DN ~21,5%, thưởng T13, chi phí chung `65%`, `TL 6%`) → khung **`160k–240k VNĐ/h`** (`MA 240k`, `ST 220k`, `ĐA 200k`, `TT/TK 160k`, đúng khung `150k–250k VNĐ/h` đề bài CSE392, tách biệt *Outsourcing Billing Rate* `450k–700k/h`) trên giờ PERT gốc `02` Phần 6.2 + `0 VNĐ` hạ tầng + `10%` dự phòng (`8.963.000`) | `89.630.000` *(cơ sở)* / **`98.593.000`** *(khóa cứng `BAC`)* | Đầu vào duy nhất cho bài toán EVM (`Tệp 02`) và HSMT gói thầu CNTT (`Tệp 04`) trong `05-do-an-cuoi-ky/`. |

**Danh mục nguồn dữ liệu thị trường & pháp lý đối chiếu đã kiểm chứng:**
1. **ITviec** (*Báo cáo Lương IT & Thị trường Tuyển dụng IT Việt Nam 2024–2025*, `https://itviec.com/`), **TopDev** (*Vietnam IT Market Report 2024–2025*) và **VietnamWorks** (`https://www.vietnamworks.com/`).
2. **Accelerance** (*Global Software Outsourcing Rates & Trends Guide*, `https://www.accelerance.com/`) và **ISBSG** (*International Software Benchmarking Standards Group*, `https://www.isbsg.org/`).
3. **Construx** (*The Cone of Uncertainty — Steve McConnell*, `https://www.construx.com/books/the-cone-of-uncertainty/`).
4. **Cơ sở dữ liệu Quốc gia về Văn bản Pháp luật** (`https://vbpl.vn/`): Nghị định `73/2019/NĐ-CP`, Thông tư `04/2020/TT-BTTTT`, Quyết định `671/QĐ-BTTTT` (26/04/2024).
5. **Bảng giá chính thức dịch vụ AI API:** Google Gemini API (`https://aistudio.google.com/docs/pricing`) và OpenAI API (`https://openai.com/business/pricing/#api`).

---

### 3.3. Phần C — Quỹ dự phòng rủi ro (`15%`) & Tổng dự toán ngân sách dự án

Áp dụng thống nhất tỷ lệ dự phòng rủi ro **`15%`** (khớp `69,00` giờ dự phòng trên `460,00` giờ cơ sở trong `02_bang_uoc_luong_pert_wbs.md`), tách riêng dòng dự phòng cho **Chi phí trực tiếp** và **Chi phí nhân công quy đổi**:

- **Căn cứ thống kê liên kết từ `02_bang_uoc_luong_pert_wbs.md`:** Tỷ lệ dự phòng `15%` (`69,00` giờ $\leftrightarrow$ `3.513.000 VNĐ` nhân công quy đổi) tương ứng **`4,52 × σ_tổng`** ($\sigma_{\text{tổng}} = 15{,}27$ giờ, $\sum V_i = 233{,}11$), bao phủ vượt cả cận trên khoảng tin cậy **`99,73%`** ($E_{\text{tổng}} + 3\sigma_{\text{tổng}} = 505{,}80$ giờ $< 529{,}00$ giờ), đủ để hấp thụ rủi ro từ 4 gói $\sigma \ge 4{,}00$ giờ (`1.3.2`: `6,00`h, `1.3.3`: `5,67`h, `1.3.4`: `5,00`h, `1.4.2`: `4,33`h — chiếm **`48,00%`** tổng phương sai) và áp lực lịch tuần thi `M4`–`M5`.

| Thành phần dự toán ngân sách | Công thức / Cơ sở tính | Phương án Tối ưu chi phí *(Baseline — 0 VNĐ tiền mặt)* | Phương án Dự phòng có phí nhẹ *(Nếu phát sinh)* | Bản chất khoản mục |
| :--- | :--- | ---: | ---: | :--- |
| **1. Chi phí trực tiếp cơ sở (Phần A)** | Tổng mục 1–7 tại Bảng 3.1 | **0 VNĐ** | **200.000 VNĐ** | Tiền mặt thực chi |
| **2. Dự phòng rủi ro Chi phí trực tiếp (15%)** | $15\% \times \text{Phần A}$ | **0 VNĐ** | **30.000 VNĐ** | Tiền mặt dự phòng phát sinh API/in ấn |
| **Cộng nhóm I — Tổng Chi phí trực tiếp (gồm dự phòng)** | **$(1) + (2)$** | **0 VNĐ** | **230.000 VNĐ** | **Ngân sách tiền mặt tối đa** *(~46.000 VNĐ/TV)* |
| **3. Chi phí nhân công quy đổi cơ sở (Phần B)** | $\sum (E_i \times \text{Đơn giá}_i)$ (`460,00` giờ) | **23.420.000 VNĐ** | **23.420.000 VNĐ** | Giá trị quy đổi giả định *(phi tiền mặt)* |
| **4. Dự phòng rủi ro Nhân công quy đổi (15%)** | $15\% \times 23.420.000$ *(tương ứng `69,00` giờ)* | **3.513.000 VNĐ** | **3.513.000 VNĐ** | Dự phòng công sức cho $\sigma$ cao & tuần thi |
| **Cộng nhóm II — Tổng Nhân công quy đổi (gồm dự phòng)** | **$(3) + (4)$** | **26.933.000 VNĐ** | **26.933.000 VNĐ** | **Giá trị kinh tế quy đổi *(phi tiền mặt)*** |
| **TỔNG DỰ TOÁN NGÂN SÁCH DỰ ÁN** | **Nhóm I + Nhóm II** | **26.933.000 VNĐ** | **27.163.000 VNĐ** | **Baseline: 0 VNĐ tiền mặt; Phương án có phí nhẹ: tối đa 230.000 VNĐ tiền mặt** |

---

## 4. Phương Án Thay Thế Miễn Phí, Kiểm Soát Rủi Ro & Đối Chiếu Phạm Vi

### 4.1. Bảng phương án dự phòng khi thiếu tài nguyên hay hết hạn mức miễn phí

| Tình huống rủi ro tài nguyên / chi phí | Dấu hiệu nhận biết & Mức độ ảnh hưởng | Phương án thay thế miễn phí (0 VNĐ) | Gói WBS áp dụng |
| :--- | :--- | :--- | :---: |
| **Hết quota `Google Gemini API (gemini-2.5-flash, Free Tier)`** *(vượt RPM/RPD miễn phí)* | API trả lỗi `429 Too Many Requests` ở `1.3.2`, `1.3.3`, `1.4.2`. | Bảo chứng mốc **`0 VNĐ` thực chất** trước cảnh báo rủi ro dịch vụ miễn phí: toàn bộ hệ thống chạy cục bộ (`localhost` + `SQLite 3`), không phụ thuộc nền tảng cloud miễn phí dễ ngủ đông (như Render), đồng thời cài sẵn **fallback duy nhất `AI_MODE=replay`** (`Replay Log JSON` + Lớp 1 `Rule-based Keyword & Regex Classifier` cho `1.3.3`) nên vẫn bảo đảm `100%` kiểm thử (`Pytest`, `Vitest`, `Postman`) và demo ngay khi `Google Gemini API (gemini-2.5-flash, Free Tier)` chạm ngưỡng `10 RPM / 250–500 RPD`. | `1.3.2`, `1.3.3`, `1.4.1`, `1.4.2` |
| **Thiếu RAM trên máy 8 GB khi chạy đồng thời IDE + FE + BE** | CPU/RAM chạm ngưỡng $> 90\%$ khi mở đồng thời `Visual Studio Code`, trình duyệt, Vite dev server và FastAPI ở `M3`–`M4`. | 1. Chạy trực tiếp 02 tiến trình gọn nhẹ: Vite dev server (`src/frontend/`) và FastAPI (`src/backend/`) kết nối tệp CSDL cục bộ `SQLite 3` (`src/database/app.db`, `< 100 MB RAM`).<br>2. Bật `AI_MODE=replay` dùng `Replay Log JSON` cục bộ và đóng các ứng dụng nền không cần thiết để giải phóng RAM. | `1.3.1`–`1.4.3` |
| **Giới hạn số file trên `Figma Free`** | Không tạo thêm được file trên team `Figma Free`. | Chuyển phần vẽ sơ đồ kiến trúc và ERD bổ sung sang `Draw.io` (không giới hạn số sơ đồ) và quản lý checklist đầu việc bằng `GitHub Projects (#13)` trên nhánh `nhom09-66httt2`. | `1.1.1`, `1.2.2`, `1.2.3` |
| **Phát sinh chi phí ngoài kế hoạch (> 0 VNĐ)** | Thành viên đề xuất nạp credit API trả phí hay in bản cứng. | Áp dụng quy trình **Change Request (`05_kiem_soat_thay_doi_pham_vi.md`)**: chỉ được chi khi chứng minh phương án miễn phí không đáp ứng được và phải được PM cùng cả nhóm phê duyệt trước khi thực hiện. | Toàn dự án |

### 4.2. Kiểm tra chéo loại trừ chi phí các hạng mục Out-of-Scope (`02_tuyen_bo_pham_vi.md`)

| STT | Hạng mục Out-of-Scope (`02_tuyen_bo_pham_vi.md`) | Trạng thái trong Dự toán chi phí | Ngân sách phân bổ | Giải trình kiểm soát chi phí |
| :-: | :--- | :---: | ---: | :--- |
| 1 | Xây dựng LMS hoàn chỉnh (học phí, thời khóa biểu, điểm danh, quản trị trường) | **Đã loại trừ** | **0 VNĐ** | Không mua/tích hợp module LMS thương mại; chỉ làm bài tập & phiên nháp mẫu. |
| 2 | Tự động chấm điểm thay thế hoàn toàn giảng viên | **Đã loại trừ** | **0 VNĐ** | Không dùng mô hình AI chấm điểm thương mại hay dịch vụ thẩm định tự động bên thứ ba. |
| 3 | Tự huấn luyện / fine-tune mô hình LLM riêng | **Đã loại trừ** | **0 VNĐ** | **0 VNĐ** thuê GPU cloud (A100/H100), **0 VNĐ** lưu trữ corpus huấn luyện lớn. |
| 4 | Ứng dụng di động Native (iOS, Android) và plugin đa IDE | **Đã loại trừ** | **0 VNĐ** | Không đăng ký Apple Developer ($99/năm) và Google Play ($25); chỉ làm 01 Web App. |
| 5 | Triển khai vận hành quy mô toàn trường (*Production scale*) | **Đã loại trừ** | **0 VNĐ** | Không thuê server production, Load Balancer, CDN hay Managed Database dài hạn. |

---

## 5. Tự Kiểm Tra Chất Lượng & Nhất Quán Số Học

- [x] **Khớp tệp `01_co_cau_va_nang_luc_nguon_luc.md`:** Cấu hình baseline của 05 máy tính cá nhân đã được đối soát đạt ngưỡng tối thiểu trong `01` (Bảng 4.1) và `05` (Bảng 1.1); chốt dứt điểm 01 bộ Tech Stack (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`, `Python 3.11 + FastAPI + pydantic + pandas + difflib`, `SQLite 3`, `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON`), mục tiêu 25 phiên dữ liệu `< 0,1 GB`, và mốc chi phí tiền mặt Baseline = `0 VNĐ`.
- [x] **Khớp 100% tệp `02_bang_uoc_luong_pert_wbs.md`:**
  - Tổng giờ công từng thành viên: $\text{ST}=55{,}50$; $\text{MA}=115{,}50$; $\text{TT}=97{,}00$; $\text{ĐA}=86{,}50$; $\text{TK}=105{,}50 \rightarrow \text{Tổng } E = \mathbf{460{,}00\text{ giờ}}$.
  - Tổng giờ công theo Milestone: $\text{M1}=86{,}00$; $\text{M2}=82{,}00$; $\text{M3}=155{,}00$; $\text{M4}=75{,}00$; $\text{M5}=62{,}00 \rightarrow \text{Tổng } E = \mathbf{460{,}00\text{ giờ}}$.
  - Giờ làm sạch/gán nhãn dữ liệu ở `1.4.1`: **`14,00` giờ** (khớp công việc ẩn dòng 2 tệp `02`).
  - Quỹ dự phòng: **`15%`** (`69,00` giờ $\leftrightarrow$ `3.513.000 VNĐ` nhân công quy đổi, tương ứng $4{,}52 \times \sigma_{\text{tổng}}$ với $\sigma_{\text{tổng}} = 15{,}27$ giờ, vượt cận trên khoảng tin cậy `99,73%` = `505,80` giờ; `0 VNĐ` trực tiếp ở Baseline; `30.000 VNĐ` ở Phương án dự phòng có phí nhẹ).
- [x] **Đối chiếu thực tế & bảo chứng `0 VNĐ`:** Đơn giá `45.000–60.000 VNĐ/giờ` (TB ~`50.913 VNĐ/giờ`) khớp khung Fresher IT Việt Nam và tổng nỗ lực `460,00h` / `529,00h` nằm trong vùng chuẩn Đồ án NCKH Loại B (`280–550 giờ`). Toàn bộ hệ thống chạy cục bộ (`localhost` + `SQLite 3`), không phụ thuộc cloud miễn phí dễ ngủ đông (như Render) và có fallback duy nhất `AI_MODE=replay` (`Replay Log JSON` + Lớp 1 `Rule-based Keyword & Regex Classifier`), bảo chứng `0 VNĐ` khi demo & kiểm thử.
- [x] **Kiểm tra chéo phép nhân và phép cộng VNĐ:**
  - Theo thành viên: $3.052.500 + 6.930.000 + 4.365.000 + 4.325.000 + 4.747.500 = \mathbf{23.420.000\text{ VNĐ}}$; cộng 15% ($3.513.000$) = $\mathbf{26.933.000\text{ VNĐ}}$.
  - Theo Milestone: $4.422.500 + 4.272.500 + 7.830.000 + 3.705.000 + 3.190.000 = \mathbf{23.420.000\text{ VNĐ}}$; cộng 15% ($3.513.000$) = $\mathbf{26.933.000\text{ VNĐ}}$.
  - Khớp ngang = khớp dọc tuyệt đối đến từng đồng VNĐ.
- [x] **Tuân thủ phạm vi:** Không đưa chi phí train LLM, vận hành toàn trường hay các hạng mục Out-of-Scope vào dự toán.
