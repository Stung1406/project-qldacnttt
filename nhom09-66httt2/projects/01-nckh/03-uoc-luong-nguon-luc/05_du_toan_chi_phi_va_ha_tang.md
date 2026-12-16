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

### 1.1. Thiết bị cá nhân của 05 thành viên & giờ sử dụng máy dự kiến (14 tuần)

Theo `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4.1), thông số phần cứng baseline của 05 máy tính cá nhân đã được đối soát đạt ngưỡng tối thiểu lập kế hoạch (`≥ 8–16 GB RAM`, SSD trống `≥ 30–50 GB`), đồng thời định lượng **giờ máy sử dụng** khớp 100% với tổng giờ công kỳ vọng $E$ từ `02_bang_uoc_luong_pert_wbs.md`.

- **Đơn vị đo thống nhất:** `Giờ máy` và `GB RAM` (`Giờ máy / GB RAM`).
- **Phân loại tải máy theo WBS:**
  - *Nhóm tác vụ nhẹ (văn phòng/nghiên cứu/tài liệu — `1.1.1`–`1.2.3`, `1.4.3`, `1.5.1`–`1.5.3`):* Yêu cầu tối thiểu `8 GB RAM`, dùng trình duyệt, VS Code, Draw.io/Figma, Word/LaTeX.
  - *Nhóm tác vụ phát triển & chạy hệ thống cục bộ (`1.3.1`–`1.4.2`):* Yêu cầu khuyến nghị `8–16 GB RAM` để chạy đồng thời IDE, Frontend, Backend, CSDL cục bộ (SQLite/PostgreSQL/Docker) và trình duyệt kiểm thử.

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

| Tài nguyên hạ tầng | Chế độ sử dụng | Hạn mức miễn phí / Thông số kỹ thuật tham chiếu | Định lượng cam kết trong Baseline | Chi phí (VNĐ) |
| :--- | :--- | :--- | :--- | ---: |
| **Localhost (Node.js + Python + SQLite/PostgreSQL)** | **Chính (Bắt buộc)** | • Frontend (React/Next.js): ~0,5–1,0 GB RAM<br>• Backend (FastAPI/Express): ~0,3–0,8 GB RAM<br>• Database (SQLite ~0,1 GB hoặc PostgreSQL ~0,5–1,0 GB RAM)<br>• Lưu trữ mã nguồn + `node_modules`/`.venv` + DB mẫu: `< 3 GB` SSD | Chạy đồng thời ở mức `2–4 GB RAM` trên máy dev (`212,00` giờ máy cho `1.3.1`–`1.4.2`) | **0 VNĐ** |
| **Local Docker / Docker Compose** | **Tùy chọn** *(dùng khi Tech Lead chốt PostgreSQL đóng gói)* | • Docker Engine + 01 container PostgreSQL (15+) + 01 container Backend/Frontend: chiếm thêm ~`1,5–2,5 GB RAM` và ~`2–4 GB` dung lượng image | `0–1` bộ Docker Compose cục bộ; nếu máy `8 GB RAM` bị nặng sẽ hạ xuống chạy trực tiếp `SQLite` / native process | **0 VNĐ** |
| **Google Colab (Free-tier)** | **Phụ trợ tùy chọn** | • Hạn mức tham khảo gói miễn phí: ~`12 GB RAM` hệ thống, đĩa tạm ~`70–100 GB`, GPU T4 ~`15 GB VRAM` với hạn mức động theo phiên/tuần *(không cố định, có thể thay đổi theo chính sách Google)* | **0 GPU-hours bắt buộc** trong baseline *(dự kiến dùng 0–10 giờ CPU/GPU miễn phí nếu cần thử nghiệm notebook phân tích văn bản/embedding nhẹ)* | **0 VNĐ** |
| **Kaggle Notebooks (Free-tier)** | **Phụ trợ thay thế Colab** | • Hạn mức tham khảo gói miễn phí: ~`30 GB RAM` CPU hoặc GPU T4/P100 tới ~`30 giờ GPU/tuần` *(tùy trạng thái xác minh tài khoản & chính sách hiện hành)*, ~`20 GB` lưu trữ dataset/output | **0 GPU-hours bắt buộc** trong baseline | **0 VNĐ** |
| **Cloud Hosting / Managed DB / VPS trả phí** | **Không sử dụng** | Không thuê VPS, không thuê Cloud GPU, không thuê Managed DB | `0 tháng thuê`; `0 GB RAM cloud cam kết` | **0 VNĐ** |

---

### 1.3. Bảng liên kết Hạ tầng (RBS 2) với các gói công việc WBS (`1.3.1`–`1.4.2` & toàn dự án)

| Nhóm / Mã WBS | Tên gói công việc | Giờ công $E$ (giờ) | Hạ tầng tính toán & thiết bị sử dụng | Ghi chú ràng buộc kỹ thuật |
| :-: | :--- | ---: | :--- | :--- |
| `1.1.1`–`1.2.3` | Khởi tạo, tổng quan tài liệu, SRS, kiến trúc, ERD & wireframe | 168,00 | 05 Laptop cá nhân (mức nhẹ: $\ge 8$ GB RAM) | Không cần GPU, không cần môi trường server. |
| `1.3.1` | Thiết lập môi trường phát triển, khung BE/FE & CSDL | 20,00 | Laptop cá nhân (`MA`, `TK`, `TT`) + Localhost + SQLite/PostgreSQL *(hoặc local Docker)* | Chạy tối thiểu `2–4 GB RAM` ứng dụng trên máy phát triển. |
| `1.3.2` | Phát triển module ghi nhận lịch sử chỉnh sửa, bản nháp & tương tác AI | 42,00 | Laptop cá nhân (`MA`, `TT`, `TK`) + Localhost (FE + BE + DB) | Kiểm thử cơ chế *autosave* & *diff* trên bộ nhớ cục bộ. |
| `1.3.3` | Phát triển module tính toán chỉ số quá trình & phân loại tương tác AI | 35,00 | Laptop cá nhân (`MA`, `TK`) + Localhost *(tùy chọn Google Colab/Kaggle free-tier nếu test embedding/clustering nhẹ)* | Không phụ thuộc GPU-hours cloud; xử lý được hoàn toàn bằng CPU. |
| `1.3.4` | Phát triển Dashboard trực quan hóa dấu vết quá trình cho giảng viên | 58,00 | Laptop cá nhân (cả 5 TV dùng khi test/họp) + Localhost E2E | Chạy đồng thời full-stack cục bộ để render Timeline, Diff và biểu đồ. |
| `1.4.1` | Xây dựng bộ dữ liệu dấu vết học tập mẫu (25 phiên) & kịch bản kiểm thử | 30,00 | Laptop cá nhân + CSDL cục bộ (`SQLite/PostgreSQL`) | Nạp và kiểm tra toàn vẹn tập dữ liệu `< 0,1 GB` trên máy local. |
| `1.4.2` | Kiểm thử chức năng, đo lường chỉ số & hiệu chỉnh thuật toán/giao diện | 27,00 | Laptop cá nhân (`TT`, `MA`, `TK`) + Localhost (chạy 30 Test Cases E2E) | Không triển khai lên server production ngoài. |
| `1.4.3`–`1.5.3` | Phân tích thực nghiệm, viết `baocao_doan.pdf`, slide, quay demo & nộp bài | 80,00 | 05 Laptop cá nhân (chạy demo trên localhost để quay video dự phòng ở `1.5.2`) | Quay màn hình cục bộ; không cần hạ tầng cloud khi bảo vệ. |

---

## 2. RBS 3 — Ước Lượng Phần Mềm, Công Cụ, API & Dữ Liệu NCKH (Software, APIs & Data)

### 2.1. Phần mềm & Công cụ phát triển (Đơn vị: `Số lượng tài khoản / Giấy phép`)

Tất cả công cụ dưới đây khớp danh mục ở `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4.3) và `danhsachnhom.md` (Mục 4.1). Riêng các thư viện framework cụ thể chưa khóa phiên bản trước khi Tech Lead (`MA`) xác nhận ở gói `1.3.1`.

| STT | Hạng mục phần mềm / công cụ | Tên công cụ / thư viện dự kiến | Số lượng tài khoản / Giấy phép | Loại giấy phép / Gói sử dụng | Gói WBS sử dụng | Chi phí (VNĐ) |
| :-: | :--- | :--- | :--- | :--- | :--- | ---: |
| 1 | Trình soạn thảo mã nguồn (IDE) | **Visual Studio Code** | `05` bản cài đặt (05 máy thành viên) | Miễn phí (Microsoft Software License / OSS MIT) | `1.1.1`–`1.5.3` | **0** |
| 2 | Quản lý mã nguồn & quy trình | **Git** + **GitHub Free** | `05` tài khoản GitHub + `01` repository nhóm | Miễn phí (Git GPLv2; GitHub Free Plan) | `1.1.1`–`1.5.3` | **0** |
| 3 | Quản lý tiến độ (Task Board) | **GitHub Projects** *(dự phòng: bảng Markdown)* | `01` board dự án (liên kết 05 tài khoản) | Miễn phí (tính năng cơ bản của GitHub) | `1.1.1`–`1.5.3` | **0** |
| 4 | Thiết kế sơ đồ & Wireframe UI/UX | **Draw.io (diagrams.net)** & **Figma (Free Starter)** | `05` lượt dùng Draw.io; `01–05` tài khoản Figma Free | Miễn phí (Apache 2.0 cho Draw.io; Figma Free Tier) | `1.2.2`, `1.2.3` | **0** |
| 5 | Nền tảng thực thi (Runtime) | **Python $\ge$ 3.10**, **Node.js $\ge$ 18.x** | `05` môi trường cài đặt trên máy thành viên | Mã nguồn mở (PSF License, MIT License) | `1.3.1`–`1.4.3` | **0** |
| 6 | Frontend & trực quan hóa dữ liệu | **React / Next.js**, thư viện diff (`diff` / `react-diff-viewer`), biểu đồ (**Chart.js** / Recharts) | `01` bộ dependencies mã nguồn mở trong `src/frontend/` | Mã nguồn mở (MIT License) | `1.3.1`, `1.3.2`, `1.3.4` | **0** |
| 7 | Backend & phân tích chỉ số | **FastAPI** hoặc **Express**, **`pandas`**, **`scikit-learn`** *(nếu phân tích chỉ số)* | `01` bộ dependencies mã nguồn mở trong `src/backend/` | Mã nguồn mở (MIT / BSD-3-Clause) | `1.3.1`–`1.3.3`, `1.4.3` | **0** |
| 8 | Hệ quản trị cơ sở dữ liệu (CSDL) | **SQLite** hoặc **PostgreSQL $\ge$ 15** cục bộ | `01` instance DB thử nghiệm cục bộ (`src/database/`) | Mã nguồn mở (Public Domain / PostgreSQL License) | `1.2.3`, `1.3.1`–`1.4.2` | **0** |
| 9 | Kiểm thử, API test & tài liệu/demo | **Pytest / Vitest**, **Postman Free**, **OBS Studio / Clipchamp**, **LaTeX / Word / Markdown-to-PDF**, **PowerPoint / Google Slides / Canva Free** | `05` tài khoản/môi trường miễn phí (`01`–`02` máy cài OBS quay demo) | Mã nguồn mở / Free-tier *(tận dụng bản quyền giáo dục nếu dùng Office/Canva)* | `1.4.1`–`1.5.3` | **0** |

---

### 2.2. API bên thứ ba — API AI tạo sinh (Đơn vị: `Số lượng request / Token Input + Output`)

Theo `02_tuyen_bo_pham_vi.md` và `01_co_cau_va_nang_luc_nguon_luc.md`, hệ thống **không tự huấn luyện LLM** và được thiết kế theo kiến trúc tách rời lớp kết nối AI (*AI Connector / Logger*), hỗ trợ **hai chế độ vận hành**:

1. **Chế độ Baseline mặc định (Ưu tiên 0 VNĐ — Replay Log / Mock Response):**
   - Sử dụng tập kịch bản *prompt–response* đã chuẩn hóa và đóng gói sẵn ở định dạng JSON (`0 API token bắt buộc`, `0 request ngoài`).
   - Đáp ứng trọn vẹn kiểm thử luồng ghi nhận nhật ký AI (`1.3.2`), bộ phân loại 4 nhóm tương tác & tính chỉ số (`1.3.3`), hiển thị Dashboard (`1.3.4`) và đánh giá `25` phiên (`1.4.1`–`1.4.3`) ngay cả khi mất mạng hoặc hết hạn mức API.
2. **Chế độ Thử nghiệm Live API (Tùy chọn Free-tier — Gemini API Free Tier hoặc OpenAI API mức thử nghiệm):**
   - Áp dụng khi nhóm kiểm tra kết nối thật ở gói `1.3.2`, `1.3.3`, `1.4.2` và sinh/chạy thử nghiệm trên **`20–30` phiên làm bài** (mục tiêu kế hoạch: **`25` phiên**).

| Giai đoạn / Mục đích sử dụng (`WBS`) | Định mức Request ước tính | Token trung bình / Request *(Input + Output)* | Tổng Input Tokens | Tổng Output Tokens | Tổng Tokens *(Input + Output)* | Ghi chú áp dụng |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| **1. Phát triển & Debug module AI Logger + Classifier** (`1.3.2`, `1.3.3`) | `100–150` requests *(lấy `125`)* | `800` In + `700` Out = `1.500` | `100.000` | `87.500` | **`187.500`** | Chỉ gọi live ở các ca xác minh cuối; test lặp lại dùng mock. |
| **2. Chạy thử nghiệm `20–30` phiên làm bài** *(mục tiêu `25` phiên × `5` lượt tương tác/phiên)* (`1.4.1`) | `100–150` requests *(lấy `125`)* | `800` In + `700` Out = `1.500` | `100.000` | `87.500` | **`187.500`** | 3 kịch bản hành vi (tự lực ít prompt, phản biện vừa, phụ thuộc nhiều). |
| **3. Kiểm thử tích hợp & hồi quy 30 Test Cases** (`1.4.2`) | `50–100` requests *(lấy `75`)* | `800` In + `700` Out = `1.500` | `60.000` | `52.500` | **`112.500`** | Phần lớn test hồi quy chạy bằng Replay Log để tiết kiệm quota. |
| **Tổng cộng dải `20–30` phiên (Kế hoạch thử nghiệm Live API)** | **`250–400` requests** *(mốc `325`)* | **`1.500` tokens/req** | **`260.000`** | **`227.500`** | **`487.500` tokens** | **$< 0{,}5\text{–}1{,}0$ triệu tokens** toàn dự án; nằm trong hạn mức Gemini Free Tier. |
| **Tổng cộng chế độ Baseline (Replay Log)** | **`0` live requests** | **0** | **0** | **0** | **`0` paid tokens** | Đảm bảo **0 VNĐ** tuyệt đối theo `01_co_cau_va_nang_luc_nguon_luc.md`. |

---

### 2.3. Dữ liệu nghiên cứu khoa học (Dataset)

| Loại dữ liệu & Mã WBS | Nguồn gốc & Thành phần | Quy mô & Dung lượng (`MB / GB`) | Công sức chuẩn bị / gán nhãn | Cam kết bảo mật & ẩn danh dữ liệu |
| :--- | :--- | :--- | :--- | :--- |
| **Tài liệu học thuật tham khảo** (`1.1.2`) | Tải hợp pháp các bài báo Open Access hoặc qua quyền truy cập học thuật từ Google Scholar, IEEE Xplore, ACM Digital Library, Springer về *Learning Analytics*, *Process-oriented Assessment* và *GenAI in Education*. | `10–15` bài báo khoa học *(kế hoạch `12–15` bài)*; dung lượng PDF + BibTeX + ghi chú: **`~50–100 MB`** (`< 0,1 GB`). | Nằm trong `33,00` giờ của gói `1.1.2` (~`24,00` giờ tìm lọc, đọc sâu & trích xuất). | Chỉ lưu trích dẫn hợp lệ phục vụ NCKH; không chia sẻ trái phép tài liệu có bản quyền thương mại lên repository công khai. |
| **Bộ dữ liệu dấu vết học tập thử nghiệm** (`1.4.1`, `1.4.3`) | Dữ liệu **tổng hợp & mô phỏng có kiểm soát** từ bài tập mẫu học phần, chia 3 kịch bản hành vi (tự lực hoàn toàn, dùng AI hỗ trợ phản biện, phụ thuộc AI): gồm chuỗi bản nháp (`5–15` *revisions*/phiên), lịch sử *diff* và nhật ký tương tác AI (`0–10` lượt/phiên). | **`20–30` phiên làm việc** *(kế hoạch **`25` phiên** = `5` tài khoản giả lập × `5` phiên)*; định dạng JSON/CSV/SQL; dung lượng ước tính **`2–10 MB`** (**`< 0,1 GB`** cả file seed và export). | **`14,00` person-hours** gán nhãn, làm sạch, chuẩn hóa định dạng JSON/SQL và gắn nhãn 3 nhóm hành vi + 4 nhóm *prompt* *(đã tính trong gói `1.4.1` ở tệp `02`)*. | **Cam kết bắt buộc:**<br>1. **Ẩn danh 100%:** Dùng mã giả lập (`SV_01`–`SV_05`), tuyệt đối không chứa họ tên thật, MSV thật, email hay dữ liệu cá nhân.<br>2. **Bảo mật GitHub:** Tuyệt đối không commit `.env`, API key, token bí mật hay log nhạy cảm lên nhánh `nhom09-66httt2` (cấu hình `.gitignore`, chỉ giữ `.env.example`).<br>3. **An toàn API:** Không gửi thông tin định danh cá nhân (PII) lên bất kỳ API LLM bên ngoài nào. |

---

## 3. RBS 4 — Dự Toán Ngân Sách & Quỹ Dự Phòng Rủi Ro (Đơn vị: VNĐ)

### 3.1. Phần A — Chi phí trực tiếp (Out-of-pocket Cost)

Bảng dưới đây đối chiếu hai phương án để chứng minh dự án **tuân thủ tuyệt đối ràng buộc chi phí = `0 VNĐ` hoặc tối thiểu** trong `02_tuyen_bo_pham_vi.md`:

| STT | Khoản mục chi phí trực tiếp | Cơ sở ước lượng & Diễn giải | Phương án Tối ưu chi phí *(Baseline Free-tier)* | Phương án Dự phòng có phí nhẹ *(Nếu phát sinh)* |
| :-: | :--- | :--- | ---: | ---: |
| 1 | **Laptop cá nhân (05 máy)** | Tận dụng 100% máy tính cá nhân hiện có của 05 thành viên (`460,00` giờ máy cơ sở); không mua mới/nâng cấp. | **0 VNĐ** | **0 VNĐ** |
| 2 | **Internet & điện sinh hoạt** | Thực hiện tại nhà/ký túc xá/thư viện trường; không thuê văn phòng hay lắp đường truyền riêng cho đề tài *(chi phí sinh hoạt chung, không phát sinh tăng thêm cho dự án)*. | **0 VNĐ** | **0 VNĐ** |
| 3 | **Phần mềm, IDE, GitHub & Thư viện** | 100% sử dụng mã nguồn mở (VS Code, Git, Python, Node.js, React/FastAPI, SQLite/PostgreSQL) và gói miễn phí (GitHub Free, Draw.io, Figma Free). | **0 VNĐ** | **0 VNĐ** |
| 4 | **Cloud Hosting / Database / Colab** | Chạy prototype và DB trên `localhost`; nếu dùng Colab/Kaggle chỉ dùng gói Free-tier (`0` tháng thuê VPS/Cloud). | **0 VNĐ** | **0 VNĐ** |
| 5 | **API AI tạo sinh (LLM API)** | • *Tối ưu:* Dùng Gemini Free Tier trong hạn mức miễn phí hoặc chế độ Replay Log (`0` token trả phí).<br>• *Dự phòng có phí nhẹ:* Nếu Free Tier gián đoạn và nhóm quyết định nạp gói credit tối thiểu `$5` (tỷ giá tham khảo `25.000 VNĐ/USD`) để test ~`487.500` tokens (~`325` requests). | **0 VNĐ** | **125.000 VNĐ** |
| 6 | **Khảo sát & Tài liệu tham khảo** | Khảo sát qua biểu mẫu trực tuyến miễn phí (`1.2.1`); tài liệu Open Access / thư viện trường (`1.1.2`). | **0 VNĐ** | **0 VNĐ** |
| 7 | **In ấn báo cáo `baocao_doan.pdf`** | • *Tối ưu:* Nộp bản mềm PDF qua GitHub và hệ thống học phần (`1.5.3`).<br>• *Dự phòng có phí nhẹ:* Nếu bộ môn yêu cầu nộp 01–02 cuốn bản cứng (~50 trang/cuốn, in & đóng quyển). | **0 VNĐ** | **75.000 VNĐ** |
| **Tổng A** | **Tổng chi phí trực tiếp trước dự phòng** | **Chi phí tiền mặt thực chi dự kiến** | **0 VNĐ** | **200.000 VNĐ** |

*(Ghi chú: Phương án Dự phòng có phí nhẹ chỉ kích hoạt khi có đề xuất và được PM cùng cả nhóm thống nhất phê duyệt theo quy trình kiểm soát thay đổi.)*

---

### 3.2. Phần B — Chi phí nhân công quy đổi giả định (Imputed Labor Cost)

> [!NOTE]
> **Ý nghĩa quản lý:** Đây là **giá trị quy đổi kinh tế giả định** để thực hành lập dự toán ngân sách dự án CNTT (tính giá thành nguồn lực theo công sức), **không phải khoản tiền mặt thực chi hay thù lao phải thanh toán** cho sinh viên.  
> **Cập nhật liên kết từ tệp `01` sang tệp `02`:** Ở `01_co_cau_va_nang_luc_nguon_luc.md`, khi chưa có bảng PERT chi tiết, nhóm tạm quy đổi trên quỹ `Available Hours` (`693,00` giờ × `50.000 VNĐ/giờ` = `34.650.000 VNĐ`). Tại tệp `05` này, chi phí nhân công quy đổi được tính chính xác theo **giờ công kỳ vọng $E = 460{,}00$ giờ** từ `02_bang_uoc_luong_pert_wbs.md` và phân tầng đơn giá theo vai trò.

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

---

### 3.3. Phần C — Quỹ dự phòng rủi ro (`15%`) & Tổng dự toán ngân sách dự án

Áp dụng thống nhất tỷ lệ dự phòng rủi ro **`15%`** (khớp `69,00` giờ dự phòng trên `460,00` giờ cơ sở trong `02_bang_uoc_luong_pert_wbs.md`), tách riêng dòng dự phòng cho **Chi phí trực tiếp** và **Chi phí nhân công quy đổi**:

| Thành phần dự toán ngân sách | Công thức / Cơ sở tính | Phương án Tối ưu chi phí *(Baseline — 0 VNĐ tiền mặt)* | Phương án Dự phòng có phí nhẹ *(Nếu phát sinh)* | Bản chất khoản mục |
| :--- | :--- | ---: | ---: | :--- |
| **1. Chi phí trực tiếp cơ sở (Phần A)** | Tổng mục 1–7 tại Bảng 3.1 | **0 VNĐ** | **200.000 VNĐ** | Tiền mặt thực chi dự kiến |
| **2. Dự phòng rủi ro Chi phí trực tiếp (15%)** | $15\% \times \text{Phần A}$ | **0 VNĐ** | **30.000 VNĐ** | Tiền mặt dự phòng phát sinh API/in ấn |
| **Cộng nhóm I — Tổng Chi phí trực tiếp (gồm dự phòng)** | **$(1) + (2)$** | **0 VNĐ** | **230.000 VNĐ** | **Ngân sách tiền mặt tối đa** *(~46.000 VNĐ/TV)* |
| **3. Chi phí nhân công quy đổi cơ sở (Phần B)** | $\sum (E_i \times \text{Đơn giá}_i)$ (`460,00` giờ) | **23.420.000 VNĐ** | **23.420.000 VNĐ** | Giá trị quy đổi giả định *(phi tiền mặt)* |
| **4. Dự phòng rủi ro Nhân công quy đổi (15%)** | $15\% \times 23.420.000$ *(tương ứng `69,00` giờ)* | **3.513.000 VNĐ** | **3.513.000 VNĐ** | Dự phòng công sức cho $\sigma$ cao & tuần thi |
| **Cộng nhóm II — Tổng Nhân công quy đổi (gồm dự phòng)** | **$(3) + (4)$** | **26.933.000 VNĐ** | **26.933.000 VNĐ** | **Giá trị kinh tế quy đổi *(phi tiền mặt)*** |
| **TỔNG DỰ TOÁN NGÂN SÁCH DỰ ÁN** | **Nhóm I + Nhóm II** | **26.933.000 VNĐ** | **27.163.000 VNĐ** | **Gồm 0 VNĐ (Baseline) hoặc tối đa 230.000 VNĐ tiền mặt** |

---

## 4. Phương Án Thay Thế Miễn Phí, Kiểm Soát Rủi Ro & Đối Chiếu Phạm Vi

### 4.1. Bảng phương án dự phòng khi thiếu tài nguyên hoặc hết hạn mức miễn phí

| Tình huống rủi ro tài nguyên / chi phí | Dấu hiệu nhận biết & Mức độ ảnh hưởng | Phương án thay thế miễn phí (0 VNĐ) | Gói WBS áp dụng |
| :--- | :--- | :--- | :---: |
| **Hết quota LLM API miễn phí** *(vượt RPM/RPD Gemini Free Tier hoặc đổi chính sách)* | API trả lỗi `429 Too Many Requests` / yêu cầu gắn thẻ thanh toán ở `1.3.2`, `1.3.3`, `1.4.2`. | 1. **Ưu tiên 1 — Replay Log / Mock Response:** Chuyển cờ cấu hình `.env` sang `AI_MODE=replay` để hệ thống đọc bộ kịch bản *prompt–response* JSON chuẩn hóa đã lưu cục bộ (`0` gọi API ngoài).<br>2. **Ưu tiên 2 — Local LLM nhẹ:** Nếu cần sinh câu trả lời động trên máy có $\ge 16$ GB RAM, cài **Ollama** chạy model nhỏ (3B–4B tham số lượng tử hóa) hoàn toàn offline (`0 VNĐ`). | `1.3.2`, `1.3.3`, `1.4.1`, `1.4.2` |
| **Thiếu RAM / Năng lực máy cá nhân** *(máy 8 GB RAM bị giật khi chạy Docker + FE + BE)* | CPU/RAM chạm ngưỡng $> 90\%$ khi chạy đồng thời nhiều container ở `M3`–`M4`. | 1. Chuyển từ PostgreSQL trong Docker sang **SQLite** file cục bộ (`< 100 MB RAM`).<br>2. Chạy Backend và Frontend dạng tiến trình gốc (*native process*) thay cho Docker Desktop.<br>3. Đẩy các script phân tích dữ liệu nặng *(nếu có)* sang **Google Colab / Kaggle Free-tier**. | `1.3.1`–`1.4.3` |
| **Giới hạn bản Figma Free / GitHub Projects** | Không tạo thêm được file trên team miễn phí hoặc thiếu quyền board nâng cao. | Chuyển sang **Draw.io (diagrams.net)** không giới hạn sơ đồ và dùng **Markdown Issue/Checklist** trong repo `nhom09-66httt2` để thay thế board. | `1.1.1`, `1.2.2`, `1.2.3` |
| **Phát sinh chi phí ngoài dự kiến (> 0 VNĐ)** | Thành viên đề xuất mua domain, thuê hosting, hoặc nạp credit API trả phí. | Áp dụng quy trình **Change Request (`05_kiem_soat_thay_doi_pham_vi.md`)**: chỉ được chi khi chứng minh phương án miễn phí không khả thi và được PM + cả nhóm phê duyệt trước khi thực hiện. | Toàn dự án |

### 4.2. Kiểm tra chéo loại trừ chi phí các hạng mục Out-of-Scope (`02_tuyen_bo_pham_vi.md`)

| STT | Hạng mục Out-of-Scope (`02_tuyen_bo_pham_vi.md`) | Trạng thái trong Dự toán chi phí | Ngân sách phân bổ | Giải trình kiểm soát chi phí |
| :-: | :--- | :---: | ---: | :--- |
| 1 | Xây dựng LMS hoàn chỉnh (học phí, thời khóa biểu, điểm danh, quản trị trường) | **Đã loại trừ** | **0 VNĐ** | Không mua/tích hợp module LMS thương mại; chỉ làm bài tập & phiên nháp mẫu. |
| 2 | Tự động chấm điểm thay thế hoàn toàn giảng viên | **Đã loại trừ** | **0 VNĐ** | Không dùng mô hình AI chấm điểm thương mại hay dịch vụ thẩm định tự động bên thứ ba. |
| 3 | Tự huấn luyện / fine-tune mô hình LLM riêng | **Đã loại trừ** | **0 VNĐ** | **0 VNĐ** thuê GPU cloud (A100/H100), **0 VNĐ** lưu trữ corpus huấn luyện lớn. |
| 4 | Ứng dụng di động Native (iOS/Android) hoặc plugin đa IDE | **Đã loại trừ** | **0 VNĐ** | Không đăng ký Apple Developer ($99/năm) hay Google Play ($25); chỉ làm 01 Web App. |
| 5 | Triển khai vận hành quy mô toàn trường (*Production scale*) | **Đã loại trừ** | **0 VNĐ** | Không thuê server production, Load Balancer, CDN hay Managed Database dài hạn. |

---

## 5. Tự Kiểm Tra Chất Lượng & Nhất Quán Số Học

- [x] **Khớp tệp `01_co_cau_va_nang_luc_nguon_luc.md`:** Cấu hình baseline của 05 máy tính cá nhân đã được đối soát đạt ngưỡng tối thiểu trong `01` (Bảng 4.1) và `05` (Bảng 1.1); dùng đúng danh mục công cụ/CSDL mở, mục tiêu 25 phiên dữ liệu `< 0,1 GB`, và mốc chi phí tiền mặt Baseline = `0 VNĐ`.
- [x] **Khớp 100% tệp `02_bang_uoc_luong_pert_wbs.md`:**
  - Tổng giờ công từng thành viên: $\text{ST}=55{,}50$; $\text{MA}=115{,}50$; $\text{TT}=97{,}00$; $\text{ĐA}=86{,}50$; $\text{TK}=105{,}50 \rightarrow \text{Tổng } E = \mathbf{460{,}00\text{ giờ}}$.
  - Tổng giờ công theo Milestone: $\text{M1}=86{,}00$; $\text{M2}=82{,}00$; $\text{M3}=155{,}00$; $\text{M4}=75{,}00$; $\text{M5}=62{,}00 \rightarrow \text{Tổng } E = \mathbf{460{,}00\text{ giờ}}$.
  - Giờ làm sạch/gán nhãn dữ liệu ở `1.4.1`: **`14,00` giờ** (khớp công việc ẩn dòng 2 tệp `02`).
  - Quỹ dự phòng: **`15%`** (`69,00` giờ $\leftrightarrow$ `3.513.000 VNĐ` nhân công quy đổi; `0 VNĐ` trực tiếp ở Baseline hoặc `30.000 VNĐ` ở Phương án dự phòng có phí nhẹ).
- [x] **Kiểm tra chéo phép nhân và phép cộng VNĐ:**
  - Theo thành viên: $3.052.500 + 6.930.000 + 4.365.000 + 4.325.000 + 4.747.500 = \mathbf{23.420.000\text{ VNĐ}}$; cộng 15% ($3.513.000$) = $\mathbf{26.933.000\text{ VNĐ}}$.
  - Theo Milestone: $4.422.500 + 4.272.500 + 7.830.000 + 3.705.000 + 3.190.000 = \mathbf{23.420.000\text{ VNĐ}}$; cộng 15% ($3.513.000$) = $\mathbf{26.933.000\text{ VNĐ}}$.
  - Khớp ngang = khớp dọc tuyệt đối đến từng đồng VNĐ.
- [x] **Tuân thủ phạm vi:** Không đưa chi phí train LLM, vận hành toàn trường hay các hạng mục Out-of-Scope vào dự toán.
