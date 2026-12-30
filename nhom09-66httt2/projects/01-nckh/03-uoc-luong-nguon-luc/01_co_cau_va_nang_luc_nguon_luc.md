# 01. Cơ Cấu Và Năng Lực Nguồn Lực

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Phạm Đức Anh - MSV: 2451160746  
> **Trạng thái số liệu:** Đã được PM và 5 thành viên rà soát, thống nhất chốt làm baseline lập kế hoạch chính thức của nhóm (cập nhật `2026-12-23` theo chuẩn công suất `6–10 giờ/tuần/người` và quy đổi Effort → Duration của Task 04); mọi điều chỉnh thực tế phát sinh sau này thực hiện qua quy trình Change Request.

---

## 1. Cấu Trúc Phân Rã Nguồn Lực (RBS)

```text
0.0 Nguồn lực dự án NCKH
├── 1.0 Nhân lực (Human Resources)
│   ├── 1.1 PM / điều phối / quản lý tiến độ
│   ├── 1.2 BA / yêu cầu / phạm vi / hồ sơ
│   ├── 1.3 Tech Lead / kiến trúc / phát triển
│   └── 1.4 Dev / QA / dữ liệu / kiểm thử
├── 2.0 Hạ tầng tính toán & thiết bị (Hardware / Compute)
│   ├── 2.1 Laptop cá nhân
│   ├── 2.2 SQLite 3 cục bộ và ứng dụng chạy trên localhost
│   └── 2.3 Không thuê Cloud/VPS (0 tháng)
├── 3.0 Phần mềm, công cụ & dữ liệu (Software, APIs & Data)
│   ├── 3.1 Visual Studio Code, Git/GitHub, GitHub Projects #13
│   ├── 3.2 Draw.io, Figma Free, SQLite 3, Python 3.11, Node.js 20.x LTS
│   ├── 3.3 React 18, TypeScript, Vite, Tailwind CSS, Chart.js, FastAPI, pydantic, pandas, difflib, react-diff-viewer-continued
│   ├── 3.4 Google Gemini API (gemini-2.5-flash, Free Tier) và Replay Log JSON (AI_MODE=replay mặc định)
│   └── 3.5 Bộ dữ liệu dấu vết tổng hợp/ẩn danh
└── 4.0 Ngân sách & dự phòng (Budget & Contingency)
    ├── 4.1 Chi phí tiền mặt trực tiếp: mục tiêu 0 VNĐ
    ├── 4.2 Nhân công quy đổi giả định, không phải khoản chi tiền mặt
    └── 4.3 Dự phòng kế hoạch 15%
```

| Nhóm RBS | Nguồn lực và mục đích | Đơn vị theo dõi | Cơ sở lập kế hoạch / trạng thái |
|---|---|---|---|
| Nhân lực | 05 thành viên theo vai trò PM, Tech Lead/Dev, Dev/QA và BA; thực hiện WBS 1.1–1.5 | person-hours; Focus Factor | Thành viên, mã SV và vai trò theo `danhsachnhom.md`; quỹ giờ rảnh và Skill Matrix đã được PM và 5 thành viên thống nhất chốt làm baseline lập kế hoạch. Focus Factor dùng 0,75, nằm trong khoảng 0,70–0,80. |
| Hạ tầng tính toán & thiết bị | 05 laptop cá nhân; SQLite 3 cục bộ; ứng dụng chạy trên localhost; không sử dụng Cloud/VPS | CPU, GB RAM, GPU; GB RAM; tháng thuê | Cấu hình baseline của 05 máy cá nhân đã được đối soát đạt ngưỡng tối thiểu (`≥ 8–16 GB RAM`, SSD trống `≥ 30–50 GB`). Prototype, cơ sở dữ liệu và demo chạy cục bộ. Cloud/VPS thuê: 0 tháng. Không sử dụng Google Colab/Kaggle trong stack chính. |
| Phần mềm, công cụ & dữ liệu | Visual Studio Code, Git/GitHub, GitHub Projects ([Project #13](https://github.com/users/Stung1406/projects/13)), Draw.io, Figma Free, SQLite 3; Python 3.11 + FastAPI + pydantic + pandas + difflib; Node.js 20.x LTS + React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued; Google Gemini API (gemini-2.5-flash, Free Tier) + Replay Log JSON | tài khoản, API token, GB | `AI_MODE=replay` là mặc định; không đưa API key lên GitHub. Kế hoạch dữ liệu là 25 phiên tổng hợp, không chứa dữ liệu định danh thật. |
| Ngân sách & dự phòng | Chi phí tiền mặt trực tiếp, giá trị nhân công quy đổi tham khảo và khoản dự phòng | VNĐ | Mục tiêu tiền mặt 0 VNĐ. Đơn giá nhân công 50.000 VNĐ/person-hour chỉ là giả định để quy đổi kinh tế, không phải thù lao và không phải khoản phải thanh toán. Dự phòng 15% trên giá trị quy đổi cũng không phải tiền mặt được duyệt chi. |

### 1.1. Nhân lực dự án

| Mã | Thành viên | Vai trò theo hồ sơ nhóm | Focus Factor dùng tính toán | Trách nhiệm nguồn lực chính |
|---|---|---|---:|---|
| ST | Nguyễn Sơn Tùng (2451160848) | Nhóm trưởng (PM) | 0,75 | Điều phối, tiến độ, WBS, phê duyệt nội bộ và tổng kết |
| MA | Nguyễn Thị Minh Anh (2451160744) | Tech Lead/Dev | 0,75 | Kiến trúc, phát triển, tích hợp |
| TT | Nguyễn Thanh Thúy (2451160835) | Dev/QA | 0,75 | Ước lượng chi phí, rủi ro, kiểm thử và demo |
| ĐA | Phạm Đức Anh (2451160746) | BA | 0,75 | Yêu cầu, phạm vi, đặc tả và tài liệu nguồn lực |
| TK | Nguyễn Trung Kiên (2451160800) | Dev/QA | 0,75 | Phát triển chức năng, kiểm thử và tài liệu |

Đơn vị giờ nhân lực trong tài liệu là **person-hours** (giờ-người). Các vai trò lấy từ danh sách nhóm; Focus Factor 0,75 là hệ số lập kế hoạch, không phải đánh giá năng suất thực tế của cá nhân.

---

## 2. Ma Trận Kỹ Năng (Skill Matrix)

Điểm dưới đây đã được **rà soát và thống nhất theo vai trò phân công** làm cơ sở đánh giá năng lực/khoảng trống kỹ năng trong baseline của nhóm (cập nhật `2026-12-16`); nếu năng lực thực tế thay đổi trong quá trình triển khai sẽ cập nhật lại và điều chỉnh phân công theo Change Request.

| Kỹ năng cốt lõi | ST | MA | TT | ĐA | TK |
|---|---:|---:|---:|---:|---:|
| Nghiên cứu tài liệu khoa học & Learning Analytics | 4 | 3 | 3 | 4 | 3 |
| Phân tích yêu cầu (SRS, Use Case) & quản lý phạm vi | 3 | 3 | 2 | 5 | 3 |
| Thiết kế kiến trúc hệ thống & CSDL (ERD/SQL) | 3 | 5 | 3 | 3 | 3 |
| Lập trình Backend & xử lý dữ liệu dấu vết / log AI | 2 | 5 | 3 | 2 | 4 |
| Lập trình Frontend & trực quan hóa Dashboard | 2 | 4 | 4 | 3 | 3 |
| Kiểm thử phần mềm (QA/Test) & đánh giá thực nghiệm | 3 | 3 | 5 | 3 | 4 |
| Viết báo cáo NCKH & thuyết trình / quản lý dự án (Git/GitHub) | 4 | 3 | 3 | 4 | 3 |

| Điểm | Mô tả mức độ năng lực (Thang chuẩn Skill Matrix 1–5) |
|---:|---|
| 1 | Chưa biết hoặc cần hướng dẫn nhiều |
| 2 | Hiểu cơ bản, chưa tự làm trọn vẹn |
| 3 | Làm được công việc cơ bản độc lập |
| 4 | Thành thạo, xử lý được vấn đề phức tạp |
| 5 | Chuyên gia, có thể hỗ trợ người khác |

**Nhận xét baseline đã thống nhất:** ST giữ vai trò PM mạnh về điều phối và báo cáo; MA giữ vai trò Tech Lead/Dev mạnh về kiến trúc và phát triển; TT và TK giữ vai trò Dev/QA phụ trách kiểm thử, phát triển và đánh giá; ĐA giữ vai trò BA phụ trách yêu cầu, phạm vi và tài liệu. Những mảng có điểm 2–3 (lập trình của PM/BA, kiến thức Learning Analytics của nhóm kỹ thuật) đã được xử lý trong `03_danh_gia_va_can_bang_nguon_luc.md` bằng cơ chế review chéo và Pair Work.

---

## 3. Quỹ Thời Gian Khả Dụng (Available Hours)

### 3.1. Công thức và giả định

```text
Giờ rảnh trước Focus Factor (mỗi tuần)
  = 24 giờ quỹ dự án dự kiến - giờ trùng lịch học - giờ thi/ôn thi - giờ bận cá nhân

Available Hours (mỗi tuần)
  = Giờ rảnh trước Focus Factor × Focus_Factor

Available Hours (một Milestone)
  = Tổng Available Hours của các tuần thuộc Milestone đó
```

Bảng dưới đây lấy **24 giờ/tuần làm quỹ dự án tối đa trước đối soát** cho mỗi thành viên, sau đó trừ rõ 3 nhóm thời gian không khả dụng gồm C (trùng lịch học chính khóa), E (lịch thi giữa kỳ/cuối kỳ và ôn thi) và P (lịch bận cá nhân) cho toàn bộ **14 đơn vị tuần năng lực học kỳ** (`M1: 3`, `M2: 3`, `M3: 4`, `M4: 2`, `M5: 2` → tổng `577,50` giờ khả dụng). Khi lập lịch thực thi PDM/CPM tại Task 04 trên khung `91` ngày lịch (`13` tuần, `2026-11-02` → `2027-01-31` trên GitHub Project `#13`), các Milestone chạy gối đầu có kiểm soát qua quan hệ `SS`/`FS-` (`M1∩M2` gối `2` ngày, `M3∩M4` gối `14` ngày qua gói `1.4.1`, `M4∩M5` gối `12` ngày qua `1.5.1`/`1.5.2`) nên tổng thời gian lịch rút từ `98` ngày nối tiếp xuống `91` ngày lịch mà vẫn giữ đúng trần công suất tuần của từng thành viên (`9,00–9,75 h/tuần` tuần thường, `4,50–6,00 h/tuần` tuần thi). Bộ số liệu `C/E/P` này đã được 5 thành viên và PM chốt làm baseline lập kế hoạch chính thức; các khoản khấu trừ không trùng nhau để tránh trừ hai lần. Nếu lịch học/thi thực tế phát sinh thay đổi, cập nhật `C/E/P` rồi tính lại `Available Hours` và `Utilization %`.

- C: giờ xung đột với lịch học chính khóa trong quỹ 24 giờ dự kiến.
- E: giờ thi/ôn thi cần dành riêng, không dùng cho dự án.
- P: giờ bận cá nhân khác.
- Focus Factor cố định 0,75 cho phép tính mẫu; không dùng hệ số 1,00.
- Mốc theo yêu cầu: M1 tuần 1–3; M2 tuần 4–6; M3 tuần 7–10; M4 tuần 11–12; M5 tuần 13–14.

### 3.2. Bảng đối soát theo tuần

Mỗi ô ghi `C/E/P → rảnh trước hệ số → Available Hours`, đơn vị giờ. Minh họa phép tính `6/0/6 → 12 → 9,00`: `24 - 6 - 0 - 6 = 12`, rồi `12 × 0,75 = 9,00`. Bộ số liệu lịch học, thi và bận cá nhân dưới đây là **baseline kế hoạch đã thống nhất của nhóm**, bám sát công suất thực tế của sinh viên (`9,00–9,75 h/tuần` ở tuần bình thường thuộc ngưỡng chuẩn `6–10 h/tuần/người`; giảm còn `6,00 h/tuần` ở tuần ôn thi và `4,50 h/tuần` ở tuần thi cao điểm `M4`–`M5`).

| Tuần | Milestone | ST: C/E/P → rảnh → khả dụng | MA: C/E/P → rảnh → khả dụng | TT: C/E/P → rảnh → khả dụng | ĐA: C/E/P → rảnh → khả dụng | TK: C/E/P → rảnh → khả dụng |
|---:|---|---|---|---|---|---|
| 1 | M1 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 | 6/0/5 → 13 → 9,75 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 |
| 2 | M1 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 | 6/0/5 → 13 → 9,75 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 |
| 3 | M1 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 | 6/0/5 → 13 → 9,75 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 |
| 4 | M2 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 | 6/0/5 → 13 → 9,75 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 |
| 5 | M2 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 | 6/0/5 → 13 → 9,75 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 |
| 6 | M2 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 | 6/0/5 → 13 → 9,75 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 |
| 7 | M3 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 | 6/0/5 → 13 → 9,75 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 |
| 8 | M3 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 | 6/0/5 → 13 → 9,75 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 |
| 9 | M3 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 | 6/0/5 → 13 → 9,75 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 |
| 10 | M3 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 | 6/0/5 → 13 → 9,75 | 6/0/6 → 12 → 9,00 | 6/0/5 → 13 → 9,75 |
| 11 | M4 | 6/4/6 → 8 → 6,00 | 6/5/5 → 8 → 6,00 | 6/5/5 → 8 → 6,00 | 6/4/6 → 8 → 6,00 | 6/5/5 → 8 → 6,00 |
| 12 | M4 | 6/6/6 → 6 → 4,50 | 6/7/5 → 6 → 4,50 | 6/7/5 → 6 → 4,50 | 6/6/6 → 6 → 4,50 | 6/7/5 → 6 → 4,50 |
| 13 | M5 | 6/4/6 → 8 → 6,00 | 6/5/5 → 8 → 6,00 | 6/5/5 → 8 → 6,00 | 6/4/6 → 8 → 6,00 | 6/5/5 → 8 → 6,00 |
| 14 | M5 | 6/6/6 → 6 → 4,50 | 6/7/5 → 6 → 4,50 | 6/7/5 → 6 → 4,50 | 6/6/6 → 6 → 4,50 | 6/7/5 → 6 → 4,50 |

### 3.3. Tổng hợp Available Hours theo Milestone và toàn dự án

| Thành viên | M1 (3 tuần) | M2 (3 tuần) | M3 (4 tuần) | M4 (2 tuần) | M5 (2 tuần) | Tổng 14 tuần |
|---|---:|---:|---:|---:|---:|---:|
| ST | 27,00 | 27,00 | 36,00 | 10,50 | 10,50 | **111,00** |
| MA | 29,25 | 29,25 | 39,00 | 10,50 | 10,50 | **118,50** |
| TT | 29,25 | 29,25 | 39,00 | 10,50 | 10,50 | **118,50** |
| ĐA | 27,00 | 27,00 | 36,00 | 10,50 | 10,50 | **111,00** |
| TK | 29,25 | 29,25 | 39,00 | 10,50 | 10,50 | **118,50** |
| **Tổng nhóm** | **141,75** | **141,75** | **189,00** | **52,50** | **52,50** | **577,50** |

Các số trong bảng là giờ-người, đã nhân Focus Factor 0,75. Tổng M1–M5 của từng thành viên bằng tổng 14 tuần; tổng nhóm là tổng 5 thành viên (`577,50` giờ). Bảng này là mẫu số chính thức dùng để tính `Utilization % = Assigned Work Hours / Available Hours × 100%` trong tài liệu cân bằng nguồn lực `03_danh_gia_va_can_bang_nguon_luc.md` và làm công suất đầu vào quy đổi **Effort → Duration** sang Task 04.

Đối chiếu với báo cáo PERT chuẩn hóa `02_bang_uoc_luong_pert_wbs.md`: quỹ khả dụng toàn nhóm `577,50` giờ đáp ứng tổng nỗ lực cơ sở $E_{\text{tổng}} = 460{,}00$ giờ (`79,65%`); cận trên khoảng tin cậy `99,73%` là $E_{\text{tổng}} + 3\sigma_{\text{tổng}} = 505{,}80$ giờ với $\sigma_{\text{tổng}} = 15{,}27$ giờ. Tổng nỗ lực kế hoạch gồm dự phòng `15%` là `529,00` giờ (`91,60%` quỹ khả dụng), còn dư đệm `48,50` giờ.

---

## 4. Hiện Trạng Hạ Tầng, Phần Mềm Và Dữ Liệu

### 4.1. Cấu hình thiết bị cá nhân đã xác nhận đạt ngưỡng baseline

Các máy tính cá nhân của 05 thành viên đã được đối soát với ngưỡng yêu cầu tối thiểu của dự án (văn phòng/tài liệu `≥ 8 GB RAM`; phát triển prototype cục bộ `8–16 GB RAM`, SSD trống `≥ 30–50 GB`, dùng GPU tích hợp):

| Mã | CPU / số lõi | RAM (GB) | GPU / VRAM | Ổ đĩa trống (GB) | Hệ điều hành | Trạng thái xác nhận |
|---|---|---:|---|---:|---|---|
| ST | ≥ 4 nhân / 8 luồng (Intel Core i5 / tương đương) | ≥ 8 GB | GPU tích hợp | ≥ 40 GB | Windows 11 | Đã xác nhận đạt chuẩn baseline (PM/báo cáo) |
| MA | ≥ 4 nhân / 8 luồng (Intel Core i5/i7 / Ryzen 5/7) | 16 GB | GPU tích hợp | ≥ 50 GB | Windows 11 | Đã xác nhận đạt chuẩn baseline (máy phát triển chính) |
| TT | ≥ 4 nhân / 8 luồng | 8–16 GB | GPU tích hợp | ≥ 40 GB | Windows 11 | Đã xác nhận đạt chuẩn baseline (FE/QA & quay demo) |
| ĐA | ≥ 4 nhân | ≥ 8 GB | GPU tích hợp | ≥ 30 GB | Windows 10/11 | Đã xác nhận đạt chuẩn baseline (tài liệu/thiết kế) |
| TK | ≥ 4 nhân / 8 luồng | 8–16 GB | GPU tích hợp | ≥ 40 GB | Windows 10/11 | Đã xác nhận đạt chuẩn baseline (BE/QA & dataset) |

### 4.2. Hạ tầng tính toán đã chốt

| Tài nguyên | Kế hoạch sử dụng | Định lượng để lập kế hoạch | Chi phí / lưu ý |
|---|---|---|---|
| Laptop cá nhân | Phát triển, chạy prototype và dịch vụ trên localhost | 05 máy đã xác nhận đạt ngưỡng baseline (Bảng 4.1) | Chi phí tăng thêm 0 VNĐ; tận dụng máy hiện có |
| CSDL cục bộ | SQLite 3 trên máy phát triển; prototype và demo chạy trên localhost | 01 CSDL cục bộ; 0 tháng thuê hosting/DB | Không triển khai production toàn trường |
| Cloud/VPS | Không sử dụng trong stack chính | 0 tháng thuê Cloud/VPS; 0 GB RAM cloud; 0 GPU-hours | Không sử dụng Google Colab/Kaggle; không thuê máy chủ, GPU hay database managed |
| Tổng tài nguyên thuê trả phí | Không thuê Cloud/VPS, GPU, hosting hay database managed | 0 tháng thuê; 0 GB RAM cloud; 0 GPU-hours | Hạ tầng thực thi cố định là 05 laptop cá nhân, SQLite 3 cục bộ và localhost |

### 4.3. Phần mềm, công cụ và dữ liệu

| Hạng mục | Lựa chọn đã chốt | Định lượng / trạng thái | Nguyên tắc chi phí và bảo mật |
|---|---|---|---|
| IDE | Visual Studio Code | 05 môi trường phát triển | Miễn phí; extension chỉ cài từ nguồn tin cậy |
| Quản lý mã nguồn | Git/GitHub | 01 repository nhóm | Công cụ cơ bản miễn phí; không commit secret và dữ liệu định danh |
| Quản lý tiến độ | GitHub Projects [#13](https://github.com/users/Stung1406/projects/13) và hồ sơ `02-github-projects/` | 01 board công khai đã liên kết kho Fork | Không phát sinh phí; 16 Issues `#9`–`#24` đã khớp WBS và Milestone |
| Kiến trúc, ERD và wireframe | Draw.io cho kiến trúc/ERD; Figma Free cho wireframe | 01 bộ sơ đồ và wireframe | Công cụ miễn phí; không lưu dữ liệu nhạy cảm trên dịch vụ ngoài |
| CSDL | SQLite 3 cục bộ | 01 CSDL thử nghiệm cục bộ | Mã nguồn mở; không thuê DB managed |
| Backend / xử lý dữ liệu | Python 3.11 + FastAPI + pydantic + pandas + difflib | Runtime và thư viện cố định | Không phát sinh license; chạy trên localhost |
| Frontend / biểu đồ | Node.js 20.x LTS + React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued | Runtime và thư viện cố định | Không phát sinh license; chạy trên localhost |
| AI tạo sinh | Google Gemini API (gemini-2.5-flash, Free Tier) và Replay Log JSON | `AI_MODE=replay` mặc định; Gemini API dùng Free Tier | Không tự train LLM; không lưu khóa API trong repository; không đưa dữ liệu cá nhân lên API |
| Phân loại prompt AI | Pipeline phân loại 4 nhóm prompt 2 lớp cố định: `Rule-based Keyword & Regex Classifier` cục bộ; `Google Gemini API (gemini-2.5-flash, Free Tier)` xác minh bổ sung, fallback về bộ phân loại cục bộ và `Replay Log JSON` | Lớp 1 chạy mặc định cục bộ; lớp 2 bổ sung khi bật API | Giữ `AI_MODE=replay` làm mặc định; không bắt buộc dùng API để chạy/kiểm thử |
| Kiểm thử, tài liệu và demo | `Pytest`, `Vitest`, `Postman`, `OBS Studio`, `PowerPoint`, `Markdown-to-PDF` | Kiểm thử Backend/Frontend/API; lập báo cáo và chuẩn bị demo | Dùng các công cụ đã chốt trong WBS; không phát sinh phí bắt buộc |
| Dataset nghiên cứu | 25 phiên học tập mô phỏng/tổng hợp, tối thiểu nằm trong yêu cầu 20–30 phiên; dự kiến 5 tài khoản giả lập × 5 phiên | 5 tài khoản giả lập; 0 API token bắt buộc; dung lượng ước tính dưới 0,1 GB (JSON/CSV) | Tạo dữ liệu tổng hợp/ẩn danh, không dùng hồ sơ sinh viên nhận diện được; dung lượng là ước tính, kiểm tra lại sau khi sinh dữ liệu |

Các công cụ, runtime và phiên bản trong bảng là Tech Stack chuẩn của nhóm. Hệ thống phát triển và demo chạy cục bộ; Replay Log JSON với `AI_MODE=replay` là chế độ mặc định. Tích hợp Gemini sử dụng `gemini-2.5-flash` trên Free Tier; không phát sinh phí API bắt buộc để hoàn thành prototype.

### 4.4. Ngân sách và dự phòng

| Khoản mục | Cách tính / giả định | Giá trị kế hoạch |
|---|---|---:|
| Chi phí tiền mặt trực tiếp | Phần mềm mã nguồn mở, thiết bị sẵn có, DB/hosting cục bộ, không gọi API trả phí | **0 VNĐ** |
| Nhân công quy đổi tham khảo | 577,50 person-hours × 50.000 VNĐ/person-hour (đơn giá giả định để so sánh, không phải chi phí thực trả) | 28.875.000 VNĐ |
| Dự phòng kế hoạch | 15% × 28.875.000 VNĐ; khoản dự phòng kinh tế quy đổi, không phải ngân sách tiền mặt được duyệt | 4.331.250 VNĐ |
| Tổng giá trị kinh tế tham khảo | Nhân công quy đổi + dự phòng; không gồm khoản chi tiền mặt | 33.206.250 VNĐ |
| Ngân sách tiền mặt được đề xuất | Chi trực tiếp 0 VNĐ; nếu phát sinh dịch vụ trả phí phải xin duyệt và cập nhật kế hoạch | **0 VNĐ** |

Mức `28.875.000 VNĐ` trong bảng là quy đổi sơ bộ trước khi có PERT, tính trên toàn bộ quỹ khả dụng (`577,50h × 50.000 VNĐ/h`), không phải dự toán nhân công chính thức. Dự toán chính thức theo $E = 460{,}00$ giờ và đơn giá phân tầng vai trò (`45.000–60.000 VNĐ/h`) được lập tại `05_du_toan_chi_phi_va_ha_tang.md`: `23.420.000 VNĐ` cơ sở + `15%` dự phòng `3.513.000 VNĐ` = `26.933.000 VNĐ`.

Không cộng giá trị nhân công quy đổi và dự phòng phi tiền mặt vào chi phí tiền mặt của đề tài. Mọi dịch vụ trả phí (API/hosting) cần được nhóm thống nhất trước; phương án mặc định là không phát sinh chi phí.

---

## 5. Tự Kiểm Tra Chất Lượng Tệp

| Mục tự kiểm | Kết quả / việc cần làm |
|---|---|
| Phép tính Available Hours | Đã kiểm tra theo công thức `24 - C - E - P`, sau đó nhân `0,75`; công suất tuần bình thường `9,00–9,75 h/tuần` nằm đúng dải `6–10 h/tuần/người`, tuần thi giảm còn `4,50–6,00 h/tuần`. Tổng nhóm 577,50 person-hours. |
| Focus Factor | Mọi thành viên dùng 0,75, nằm trong dải bắt buộc 0,70–0,80; không dùng 1,00. |
| Cấu trúc milestone | M1: 3 tuần; M2: 3 tuần; M3: 4 tuần; M4: 2 tuần; M5: 2 tuần; tổng 14 tuần, khớp cây WBS 1.1–1.5. |
| Phạm vi | Không đưa LMS hoàn chỉnh, tự động chấm điểm thay giảng viên, tự huấn luyện LLM, ứng dụng mobile/plugin IDE, hay triển khai production toàn trường vào danh mục công việc. Tích hợp Google Gemini API (`gemini-2.5-flash`, Free Tier); Replay Log JSON với `AI_MODE=replay` là mặc định. |
| Chi phí | Baseline tiền mặt 0 VNĐ; không sử dụng dịch vụ Cloud/VPS hay API trả phí. Nhân công quy đổi và dự phòng được tách riêng, ghi rõ là giá trị giả định phi tiền mặt. |
| Thiết bị | Đã đối soát 05 máy cá nhân của ST, MA, TT, ĐA, TK trong Bảng 4.1 đạt ngưỡng tối thiểu (`≥ 8–16 GB RAM`, SSD trống `≥ 30–50 GB`). |
| Lịch học, thi và bận cá nhân | Bộ số liệu `C/E/P` cho 14 tuần (đặc biệt tuần 11–14) đã được chốt làm baseline chính thức (`577,50` giờ khả dụng) để tính `Utilization %` ở tệp `03` và quy đổi Duration ở Task 04. |
| Skill Matrix | Bảng 7 kỹ năng × 5 thành viên đã được thống nhất theo vai trò; các khoảng trống kỹ năng đã có biện pháp Pair Work/review chéo trong tệp `03`. |
| Dataset/API/cloud | Mục tiêu 25 phiên tổng hợp, 5 tài khoản giả lập, dưới 0,1 GB; Replay Log JSON và `AI_MODE=replay` là mặc định, không cần token API để nghiệm thu. Gemini API `gemini-2.5-flash` dùng Free Tier; không sử dụng Colab/Kaggle và không thuê Cloud/VPS. |
| Tiêu chí C04, C08, C09, C11, C12 | Đã rà soát đầy đủ số học, RBS 1–4, Focus Factor, C/E/P, Skill Matrix và cấu hình thiết bị theo `04_checklist_kiem_tra_uoc_luong.md`. |

**Kết luận tự kiểm:** Baseline nguồn lực trong tệp nhất quán về số học (`577,50` giờ khả dụng, công suất `9,00–9,75 h/tuần` tuần thường và `4,50–6,00 h/tuần` tuần thi), phù hợp phạm vi Task 01, chi phí tiền mặt `0 VNĐ` và đã đồng bộ hoàn chỉnh sang các tệp `02`, `03`, `04`, `05` cũng như làm đầu vào trực tiếp cho Task 04.
