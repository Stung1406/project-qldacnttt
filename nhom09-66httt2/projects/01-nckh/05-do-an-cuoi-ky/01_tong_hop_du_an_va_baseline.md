# 01. Tổng Hợp Dự Án, Project Charter Rút Gọn Và Khóa 3 Baseline (Task 01–04)

> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392`), lớp `66HTTT2` — **Đồ Án Cuối Kỳ (60% điểm học phần)**  
> **Dự án:** Dự án 01 — Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Sơn Tùng — MSV `2451160848` — Nhóm trưởng / PM (`ST`, GitHub: `Stung1406`)  
> **Issue & Milestone liên kết:** [#26 `[FINAL-01]`](https://github.com/Stung1406/project-qldacnttt/issues/26) · Milestone `#6` (`M_FINAL Đồ án Cuối kỳ CSE392`, hạn khóa kho `2027-01-14` trước buổi bảo vệ `2027-01-15` 24 giờ) · [GitHub Project #13](https://github.com/users/Stung1406/projects/13)

---

## 1. Project Charter Rút Gọn (Tôn Chỉ Dự Án — 1 Trang)

### 1.1. Bối cảnh & Bài toán thực tiễn
- Sự phổ biến của các công cụ AI tạo sinh (ChatGPT, Gemini, Claude, GitHub Copilot) giúp sinh viên tăng tốc học tập nhưng làm mất tính phân định của phương pháp đánh giá truyền thống chỉ nhìn vào **sản phẩm nộp cuối cùng**. Các công cụ phát hiện văn bản AI hiện hành có tỷ lệ dương tính giả cao và thiếu bằng chứng về quá trình tư duy.
- **Mục tiêu cốt lõi:** Nghiên cứu mô hình đánh giá định hướng quá trình (*process-oriented assessment*) và xây dựng hệ thống phần mềm thử nghiệm (*prototype*) thu thập, phân tích **dấu vết quá trình học tập** (chuỗi bản nháp, lịch sử chỉnh sửa *diff* theo dòng thời gian và nhật ký tương tác/prompt AI) để hiển thị trên Dashboard hỗ trợ giảng viên đánh giá năng lực thực chất một cách minh bạch, có căn cứ dữ liệu.

### 1.2. Ba Mục Tiêu SMART Trọng Tâm
1. **Nghiên cứu & Đặc tả nền tảng (M1–M2, `2026-11-02 → 2026-12-02`):** Tổng hợp tối thiểu `10–15` bài báo khoa học uy tín về *Learning Analytics* & GenAI; xây dựng bộ `6–8` chỉ số đánh giá quá trình, tài liệu SRS (`10–12` Use Cases), sơ đồ kiến trúc (`Draw.io`), ERD `06` bảng `SQLite 3` và `06` wireframe (`Figma Free`).
2. **Xây dựng & Tích hợp hệ thống prototype (M3, `2026-12-03 → 2027-01-04`):** Triển khai ứng dụng web chạy cục bộ (`localhost`) đáp ứng đủ `03` luồng cốt lõi (nộp/chỉnh sửa nháp lưu *diff*, ghi nhận & phân loại `04` nhóm prompt AI theo pipeline 2 lớp, Dashboard giảng viên) trên đúng **01 bộ Tech Stack chuẩn duy nhất**.
3. **Thử nghiệm, Nghiệm thu & Bàn giao (M4–M5, `2026-12-21 → 2027-01-31`):** Chạy thực nghiệm trên bộ dữ liệu tổng hợp/ẩn danh **`25` phiên** (`SV_01`–`SV_05` × 5 phiên), đạt tỷ lệ vượt qua **$\ge 85\%$ trên `30` Test Cases** (`Pytest + Vitest + Postman`), hoàn thiện báo cáo `docs/baocao_doan.pdf`, slide bảo vệ và video demo dự phòng (`OBS Studio`).

### 1.3. Cơ Cấu Thành Viên & Vai Trò (`danhsachnhom.md`)

| STT | Họ và Tên (`Mã`) | MSV | GitHub Login | Vai trò chính | Phạm vi phụ trách cốt lõi |
| :-: | :--- | :-: | :--- | :--- | :--- |
| 1 | **Nguyễn Sơn Tùng** (`ST`) | `2451160848` | `Stung1406` | Nhóm trưởng (PM) | Project Charter, điều phối WBS/tiến độ, GitHub Project `#13`, kiểm soát thay đổi, nghiệm thu & tổng kết |
| 2 | **Nguyễn Thị Minh Anh** (`MA`) | `2451160744` | `minhanh137` | Tech Lead / Dev | Kiến trúc hệ thống, PERT & CPM, phát triển lõi Backend/AI logger, TOR/SLA & review kỹ thuật |
| 3 | **Nguyễn Thanh Thúy** (`TT`) | `2451160835` | `thuyst45-pixel` | Dev / QA | Dự toán chi phí/BAC/EVM, Risk Register, ERD/UI Dashboard, dataset `25` phiên & kiểm thử tích hợp |
| 4 | **Phạm Đức Anh** (`ĐA`) | `2451160746` | `Wayto1303` | Business Analyst (BA) | Khảo sát, SRS, quản lý phạm vi/RACI, quan hệ PDM, HSMT rút gọn & chấm thầu, biên tập báo cáo NCKH |
| 5 | **Nguyễn Trung Kiên** (`TK`) | `2451160800` | `kienbest` | Dev / QA | Phát triển tính năng/Pair Backend, cân bằng tải nguồn lực, biểu đồ Gantt/nén tiến độ, kế hoạch QA/QC & truyền thông |

### 1.4. Các Ràng Buộc Chính & Đường Cơ Sở Kỹ Thuật Đã Khóa
- **Tech Stack chuẩn duy nhất (khóa cứng từ Task 01, mọi thay đổi bắt buộc qua Change Request có chữ ký của cả `MA` và `ST`):**
  - *Frontend & Biểu đồ:* `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (trên `Node.js 20.x LTS`).
  - *Backend & Phân tích dữ liệu:* `Python 3.11 + FastAPI + pydantic + pandas + difflib` kèm **pipeline phân loại 4 nhóm prompt 2 lớp cố định** (Lớp 1 `Rule-based Keyword & Regex Classifier` cục bộ + Lớp 2 xác minh bổ sung qua `Gemini API`).
  - *Cơ sở dữ liệu:* `SQLite 3` (`src/database/app.db`).
  - *Tích hợp AI tạo sinh:* `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm chế độ vận hành mặc định và fallback cục bộ duy nhất `Replay Log JSON` (`AI_MODE=replay`, `0 VNĐ`).
  - *Kiểm thử & Công cụ:* `Pytest`, `Vitest`, `Postman`, `Visual Studio Code`, `Draw.io`, `Figma Free`, `Git + GitHub + GitHub Projects #13`, `OBS Studio`, `PowerPoint`, `Markdown-to-PDF`.
- **Ràng buộc chi phí, thời gian & đạo đức dữ liệu:**
  - *Chi phí & Cầu nối `BAC`:* Chi phí tiền mặt thực chi của nhóm sinh viên = **`0 VNĐ`** (chạy cục bộ trên 05 laptop cá nhân đạt chuẩn `≥ 8–16 GB RAM`, `0` tháng thuê Cloud/VPS). Khi chuyển hóa sang bài toán quản trị chi phí EVM & HSMT gói thầu CNTT (Tệp `02` & Tệp `04`), tổng nỗ lực **`460,00` giờ PERT theo phân bổ RACI gốc (`02_bang_uoc_luong_pert_wbs.md` Phần 6.2)** được quy đổi theo **đơn giá thương mại trọn gói (billing rate gồm chi phí chung & bảo hiểm) của nhân sự Junior/Fresher IT VN** trong khung `150k–250k VNĐ/h` của đề bài CSE392 (`MA = 240.000`, `ST = 220.000`, `ĐA = 200.000`, `TT & TK = 160.000 VNĐ/h` → cơ sở `89.630.000 VNĐ` + `0 VNĐ` hạ tầng + `10%` dự phòng `8.963.000 VNĐ` = **`BAC = 98.593.000 VNĐ`**, tách bạch rõ với đơn giá lương giờ thuần sinh viên `45k–60k/h` = `26.933.000 VNĐ` ở Task 03).
  - *Phân tách 02 mốc thời gian:* (1) **Khung lịch kế hoạch/mô phỏng của đề tài NCKH** là **`91` ngày lịch / `13` tuần PDM (`2026-11-02 → 2027-01-31`)**, ánh xạ từ quỹ `14` đơn vị tuần năng lực học kỳ (`577,50h`) nhờ các gói gối đầu `SS`/`FS-`, dùng làm Schedule Baseline cho EVM và HSMT; (2) **Hạn khóa kho hồ sơ quản trị Đồ án Cuối kỳ CSE392 (Milestone `#6 M_FINAL`)** là **`2027-01-14`** (trước buổi bảo vệ chính thức `2027-01-15` đúng 24 giờ).
  - *Đạo đức & bảo mật dữ liệu:* Dữ liệu thử nghiệm **ẩn danh 100%** (`SV_01`–`SV_05`), tuyệt đối không commit `.env` hay API key lên GitHub.

---

## 2. Tóm Tắt 03 Baseline Đã Khóa Kế Thừa Từ Task 01–04

Mọi số liệu dưới đây đã được kiểm toán chéo 100% giữa 4 thư mục (`01-pham-vi-du-an/`, `02-github-projects/`, `03-uoc-luong-nguon-luc/`, `04-lich-bieu-va-duong-gang/`) và dùng làm đầu vào duy nhất cho các tệp `02`–`05` của Đồ án Cuối kỳ.

### 2.1. Scope Baseline (Đường cơ sở Phạm vi — Task 01 & Task 02)

| Thông số Scope Baseline | Giá trị đã khóa | Tài liệu nguồn đối chiếu |
| :--- | :--- | :--- |
| **Số gói công việc WBS Cấp 3 (In-Scope)** | **`16` gói** (`1.1.1` → `1.5.3`) chia `5` giai đoạn (`M1`–`M5`), khớp **1-1 với `16` GitHub Issues `#9`–`#24`** | `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`, `02-github-projects/02_bang_anh_xa_wbs_issues.md` |
| **Phân rã chi tiết WBS Cấp 4** | **`28` đầu việc con** (100% $\le 18$ giờ/đầu việc; tách `1.3.4.4`/`1.3.4.5` mỗi phần `10h`) cho `10` gói có $E > 25$h (`341h`) + `6` gói $\le 25$h (`119h`) = `460,00h` | `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` (Mục 3) |
| **Sản phẩm bàn giao cốt lõi (`Deliverables`)** | **`05` sản phẩm (`D1`–`D5`):** Tổng quan & bộ chỉ số (`D1`), SRS/ERD/Wireframe (`D2`), Prototype Web App (`D3`), Dataset `25` phiên & Báo cáo thực nghiệm (`D4`), Hồ sơ QLDA & `baocao_doan.pdf` + Slide (`D5`) | `01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` (Mục 1) |
| **Hạng mục loại trừ (`Out-of-Scope`)** | **`05` hạng mục** (`0,00h`, `0 VNĐ`): (1) LMS hoàn chỉnh; (2) Tự động chấm điểm thay giảng viên; (3) Tự huấn luyện LLM riêng; (4) Mobile App Native / plugin đa IDE; (5) Triển khai production quy mô toàn trường. Issue `#25 [CR-01]` đã đóng **`Not planned`** và ghi nhận thực tế vào Change Log. | `01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` (Mục 2.2), `05_kiem_soat_thay_doi_pham_vi.md` (Mục 5) |
| **Hạng mục mở rộng cuối kỳ (`M_FINAL`)** | Milestone `#6` (`Due: 2027-01-14`) + **`07` Issues công việc (`#26`–`#32`)** + **`03` Issues rủi ro cao `risk:high` (`#33`–`#35`)** | [GitHub Project #13](https://github.com/users/Stung1406/projects/13) |

### 2.2. Resource & PERT Baseline (Đường cơ sở Nguồn lực — Task 03 & `[task03-pert]`)

| Thông số Resource / PERT Baseline | Giá trị đã khóa | Tài liệu nguồn đối chiếu |
| :--- | :--- | :--- |
| **Tổng nỗ lực kỳ vọng PERT ($E_{\text{tổng}}$)** | **`460,00` giờ-người** ($O = 322$, $M = 441$, $P = 674$; gồm `164,00`h công việc ẩn lồng ghép vào `11` gói WBS; `M1=86`, `M2=82`, `M3=155`, `M4=75`, `M5=62`) | `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (Phần 2–3, 6.1) |
| **Phương sai & Độ lệch chuẩn hợp nhất** | $\sum V_i = \mathbf{233{,}11}$, $\sigma_{\text{tổng}} = \sqrt{233{,}11} = \mathbf{15{,}27\text{ giờ}}$ (theo 5 Milestone: `M1=5,99`, `M2=6,16`, `M3=10,01`, `M4=6,08`, `M5=4,69`; không cộng tuyến tính $\sum \sigma_i = 58{,}67$h) | `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (Phần 1, 3) |
| **Khoảng tin cậy & Xác suất nỗ lực** | `68,26%` = `[444,73 ; 475,27]`h; `95,45%` = `[429,46 ; 490,54]`h; **`99,73%` = `[414,20 ; 505,80]`h** (`< 529,00h < 577,50h`; $Z_{\text{avail}} = 7{,}70 \implies P > 99{,}99\%$) | `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (Phần 4) |
| **4 gói rủi ro Cao ($\sigma_E \ge 4{,}00$h)** | **`1.3.2`** (`6,00`h), **`1.3.3`** (`5,67`h), **`1.3.4`** (`5,00`h), **`1.4.2`** (`4,33`h) — chiếm **`48,00%`** tổng phương sai (`111,89 / 233,11`) | `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (Phần 5) |
| **Quỹ khả dụng (`Available Hours`)** | **`577,50` giờ** (`14` đơn vị tuần năng lực học kỳ ánh xạ vào `91` ngày lịch PDM có gối đầu; `Focus Factor = 0,75`; tuần thường `9,00–9,75 h/tuần`, tuần thi `M4–M5` `4,50–6,00 h/tuần`; `ST=111`, `MA=118,5`, `TT=118,5`, `ĐA=111`, `TK=118,5`) | `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3.1 & Bảng 3.3) |
| **`Utilization %` sau cân bằng tải** | Toàn dự án cả 5 TV đạt **`76,79%–82,88%`** (`ST=81,08%`, `MA=79,32%`, `TT=76,79%`, `ĐA=82,88%`, `TK=78,48%`; trung bình `79,65%`), chênh lệch Max–Min = **`6,09` điểm %** ($\le 20\%$), đỉnh Milestone cao nhất **`97,44%`** ($\le 100\%$), **0 giờ lập trình giao ngoài kỹ năng cho `ST`/`ĐA`** | `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` (Mục 5.2 & 6) |
| **Cầu nối Chi phí Task 03 → `BAC` Task 05** | Task 03 (sinh viên): tiền mặt `0 VNĐ`; lương thuần `45k–60k/h` = `23.420.000` + `15%` = `26.933.000 VNĐ`. Task 05 (EVM & HSMT — giờ PERT RACI gốc `02` Phần 6.2 × đơn giá thương mại trọn gói `MA 240k`, `ST 220k`, `ĐA 200k`, `TT/TK 160k VNĐ/h`, `0 VNĐ` hạ tầng, `+10%` dự phòng `8.963.000`): **`BAC = 98.593.000 VNĐ`** *(đầu vào khóa cứng cho Tệp `02` & Tệp `04`)* | `03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md` (Mục 3.2.4) & `05-do-an-cuoi-ky/02_chi_phi_evm_va_rui_ro.md` *(sẽ triển khai ở `#27`)* |

### 2.3. Schedule Baseline (Đường cơ sở Lịch biểu — Task 04)

| Thông số Schedule Baseline | Giá trị đã khóa | Tài liệu nguồn đối chiếu |
| :--- | :--- | :--- |
| **Khung thời gian cơ sở & Tổng thời lượng** | **`2026-11-02` → `2027-01-31`** (`13` tuần / **`D_CP = 91` ngày lịch**), mạng PDM `28` cạnh DAG không vòng/không nút mồ côi | `04-lich-bieu-va-duong-gang/01`, `02`, `03` |
| **Chuỗi Đường găng (`TF = 0`, 11 gói `critical-path`)** | `1.1.1 → 1.1.2 → 1.1.3 → 1.2.1 → 1.3.1 → 1.3.2 → 1.3.4 → 1.4.2 → 1.4.3 → 1.5.2 → 1.5.3` (chứa **3/4 gói rủi ro Cao**: `1.3.2`, `1.3.4`, `1.4.2`; gói `1.3.3` là cận găng `TF=1`; `1.2.2` có `FF=0 < TF=1`) | `04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2–3) |
| **Hạn 5 Milestone (`#1`–`#5`) trên Project #13** | `M1: 2026-11-20` · `M2: 2026-12-02` · `M3: 2027-01-04` · `M4: 2027-01-20` · `M5: 2027-01-31` | `04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 3.2) |
| **Xác suất PERT–CPM ($Z$-score)** | $\sum \sigma_{D,i}^2 = \mathbf{19{,}18\text{ ngày}^2} \implies \sigma_{CP} = \mathbf{4{,}38\text{ ngày}}$ *(cận trên bảo thủ 11 nút $TF=0$, tính không làm tròn trung gian; đối chiếu 10 nút Duration-Critical bỏ `1.1.1` `SS+2` là `17,15` / `4,14` ngày)*; tại $T = 91$d có $Z_{CP} = \mathbf{0{,}00} \implies P(X \le 91) = \mathbf{50{,}00\%} < 85\%$ (không có vùng đệm cơ sở) | `04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 4) |
| **Kịch bản nén tiến độ chốt khuyến nghị (PA 3)** | Khi `1.3.2` trễ `+7d` (`98d`): kết hợp `Fast Tracking` (`1.3.2 -> 1.3.4` và `1.3.2 -> 1.4.1` đều `FS-4d`) + `Crashing` nội bộ trên duy nhất Baseline sau cân bằng (`ĐA +6h` vào `1.3.4`, `ST +5h` vào `1.4.1`, trích `11,00 / 69,00h` quỹ dự phòng, **dời xuôi thời gian** việc không găng `1.5.1` từ `M3 → M4/M5`: `ĐA 3h`, `ST 4h`) đưa về đúng **`91` ngày (`2027-01-31`)**, chi phí **`0 VNĐ`**, `ĐA = 88,29%`, `ST = 85,59%`, `100%` milestone `<= 100%` | `04-lich-bieu-va-duong-gang/03` (Mục 2 & 5) & `04_checklist_kiem_tra_lich_bieu.md` (Mục 3.2) |

---

## 3. Nhật Ký Sửa Lỗi Tồn Đọng Task 01–04 (Kèm Commit SHA Thực Tế)

Trước khi bước vào triển khai nội dung mở rộng của Đồ án Cuối kỳ, nhóm `nhom09-66httt2` đã thực hiện **02 đợt rà soát & kiểm toán chuẩn hóa toàn diện (`2026-12-29` và `2026-12-30`)**, khắc phục dứt điểm **100% lỗi phản biện, lỗi toán học và điểm lệch số liệu** ở Task 01–04:

| Đợt / Phạm vi | Lỗi tồn đọng / Phản biện đã phát hiện | Biện pháp khắc phục đã thực hiện | Người sửa | Commit SHA xác thực | Trạng thái |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **Task 01** (`01-pham-vi-du-an/`) | Còn diễn đạt lựa chọn công nghệ mở, thiếu phân rã chi tiết cho 10 gói WBS có $E > 25$h; thiếu đặc tả pipeline phân loại 4 nhóm prompt 2 lớp | Khóa dứt điểm 01 Tech Stack chuẩn duy nhất, bổ sung **27 đầu việc con WBS Cấp 4 ($\le 18$h)** cho 10 gói $> 25$h và khóa pipeline 2 lớp trong `03_wbs_phan_ra_cong_viec.md` | `MA` | `cb41b29` | **Đã khắc phục** |
| **Task 01** (`01-pham-vi-du-an/`) | Tuyên bố phạm vi, RACI và quy trình Change Request còn thiếu tên thư viện đầy đủ (`Node.js 20.x LTS`, `pydantic`, `difflib`, `AI_MODE=replay`) | Đồng bộ 100% tên Tech Stack và xóa sạch diễn đạt mơ hồ trong `02_tuyen_bo_pham_vi.md`, `04_raci_va_kiem_soat_pham_vi.md`, `05_kiem_soat_thay_doi_pham_vi.md` | `TT`, `ĐA`, `TK` | `4111330`, `e5f80ed`, `84333b3` | **Đã khắc phục** |
| **Task 01** (`README.md`, `01`) | `nhom09-66httt2/README.md` chưa liệt kê đủ 4 thư mục `projects/01-nckh/` và mục Tech Stack chuẩn; `01_tong_quan_va_muc_tieu.md` (SMART & Sản phẩm hàng 2) thiếu vài thành phần stack | Bổ sung cấu trúc `projects/01-nckh/` + link Project `#13` + Mục 4 Tech Stack chuẩn vào `nhom09-66httt2/README.md`; đồng bộ 100% stack trong `01_tong_quan_va_muc_tieu.md` | `ST` | `630c7c9` | **Đã khắc phục** |
| **Task 02** (`02-github-projects/`) | `02_bang_anh_xa_wbs_issues.md` và `03_phan_cong_va_can_bang_tai.md` chưa đồng bộ đầy đủ tên stack và còn sót số liệu khả dụng cũ trước khi cân bằng `577,50`h | Đồng bộ 100% Tech Stack, khóa quỹ khả dụng `577,50`h và tỷ lệ tải sau cân bằng `76,79%–82,88%` khớp Schedule Baseline Task 04 | `ĐA`, `TK` | `5e0455c`, `d0c428f` | **Đã khắc phục** |
| **Task 03 — PERT** (`02_bang_uoc_luong_pert_wbs.md`) | Thiếu cột phương sai $V = \sigma^2$, chưa có bảng tổng hợp Bottom-Up $\sigma = \sqrt{\sum V_i}$ theo 5 Milestone, thiếu khoảng tin cậy `68,26%/95,45%/99,73%` & $Z$-score; **lỗi logic xếp hạng rủi ro `1.3.4` ($\sigma = 5{,}00$h thấp hơn `1.4.2` $4{,}33$h)** | Bổ sung cột $V = \sigma^2$ ($\sum V_i = 233{,}11$, $\sigma_{\text{tổng}} = 15{,}27$h), bảng Bottom-Up 5 Milestone, khoảng tin cậy & $Z$-score, quy ước 3 mức định lượng đưa `1.3.4` lên đúng mức **Cao** (4 gói chiếm `48,00%` phương sai), bảng Phần 5 kèm $P-O$ & giảm thiểu, Checklist `P01–P10` | `MA` | `113e433` | **Đã khắc phục** |
| **Task 03 — PERT** (`01`, `03`, `05`) | Chưa liên kết đối chiếu `Available Hours` (`577,50`h) & quỹ dự phòng `15%` (`69h`) với khoảng tin cậy `99,73%` (`505,80`h); `03` còn lịch FS cũ; `05` chưa có đối chiếu mặt bằng thị trường IT Việt Nam | Đồng bộ lịch Schedule Baseline PDM/CPM Task 04, đối chiếu `505,80h < 529,00h < 577,50h`, bổ sung kiểm tra chéo phương sai & cảnh báo tải M3/M4, bổ sung đối chiếu thị trường IT VN (`05` Mục 3.2.4) | `ĐA`, `TK`, `TT` | `4030b4e`, `9498aa2`, `023959b` | **Đã khắc phục** |
| **Task 03 — PERT** (`04_checklist...`) | Chưa có bảng đối soát `P01–P10`, Mục 3.1 còn ngày FS cũ ngày `2026-12-23`, Mục 3.2 thiếu hash `[task03-pert]` | Bổ sung Mục 2.2 (`P01–P10`), cập nhật đủ 16 ngày Schedule Baseline PDM/CPM Task 04, ghi nhận đủ 5/5 hash `[task03-pert]`, kiểm toán toàn thư mục `0` lỗi | `ST` | `6158508` | **Đã khắc phục** |
| **Task 04** (`02`, `03`, `04`) | Thiếu liên kết ngược cảnh báo 4 gói rủi ro Cao PERT sang CPM/Gantt/QA; **lỗi lệch số liệu Utilization PM (`ST`)** tại Mục 3.2 của `04` và còn chữ giữ chỗ commit ở Mục 3.1 | Đồng bộ 2 chiều `3/4` gói rủi ro Cao nằm trên Đường găng (`1.3.2`, `1.3.4`, `1.4.2`) & `1.3.3` cận găng (`TF=1`); vá chuẩn số liệu Utilization `ST` (sau cân bằng `M1: 66,67%`, `M2: 74,07%`, `M3: 97,22%`, `M4: 76,19%`, `M5: 85,71%`, tổng `81,08%`) và thay mã hash thật `9936853`, `a99b4a8` | `MA`, `TT`, `ST` | `99a9956`, `8cc4359`, `e5db2c3` | **Đã khắc phục** |
| **Kiểm toán đợt 2 — Task 01** (`01-pham-vi-du-an/`, `README.md`, `danhsachnhom.md`) | `1.3.4.4` (`20h`) vượt ngưỡng $\le 18$h; Change Log `05` còn mẫu rỗng thiếu `#25 [CR-01]`; bảng SMART `01` còn 14 tuần; thiếu dấu/ngoặc vuông tên phụ trách; `danhsachnhom.md` & `README.md` chưa liệt kê đủ `04`, `05` | Tách `1.3.4.4` (`10h`) & `1.3.4.5` (`10h`) thành **`28` đầu việc con 100% $\le 18$h**; ghi nhận thực tế `#25 [CR-01]` vào Change Log; chốt SMART theo mốc lịch `2026-11-02 → 2027-01-31` & `25` phiên; chuẩn hóa tác giả & cấu trúc 5 khối thư mục | `ST` | `866872f` | **Đã khắc phục** |
| **Kiểm toán đợt 2 — Task 02** (`02-github-projects/01`, `03`) | `01_cau_hinh...` thiếu nhãn `critical-path` & bộ nhãn/Milestone `#6 M_FINAL`, Mục 7 còn ngày cũ `2026-12-16` | Bổ sung đủ nhãn `critical-path` (`#B60205`), Milestone `#6 M_FINAL` (`Due: 2027-01-14`) + nhãn cuối kỳ (`final-project`, `risk:high`, `quality-gate`), cập nhật ngày `2026-12-24`/`2026-12-29` và đồng bộ giải thích ánh xạ 14 đơn vị tuần → 91 ngày PDM | `ST` | `482c893` | **Đã khắc phục** |
| **Kiểm toán đợt 2 — Task 03** (`03-uoc-luong-nguon-luc/01`–`04`) | Lệch giờ ẩn `1.5.2` (`8h` vs `17h`), lệch diễn đạt lõi `1.5.3` (`6h` vs `ST=4,5h` bảng RACI), `03` còn chữ cũ *"nối tiếp bậc thang (Finish-to-Start)"*, `FS Roadmap`, dẫn sai mục `4.2`/`5.3`, thiếu bảng giải trình chuyển đổi phi-lập-trình M1–M3, `04` còn chữ giữ chỗ commit `ST` | Chốt trọn gói ẩn `1.5.2 = 18h` (tổng **`164,00h`**), làm rõ lõi nghiệm thu `1.5.3 = 6,00h` (`ST` 2,5h + rà soát chéo tuần tự 3,5h khớp `4,50h` RACI), bổ sung bảng giải trình Smoothing **0 giờ code cho `ST`/`ĐA`**, xóa sạch chữ FS cũ, sửa mục dẫn chiếu `Phần 6.2/6.3` và điền SHA thật `6158508` | `ST` | `612265c` | **Đã khắc phục** |
| **Kiểm toán đợt 2 — Task 04** (`04-lich-bieu-va-duong-gang/01`–`04`) | Sai 4 số hạng cuối công thức cộng $D_{CP}$ (`12+4+3+8`), làm tròn trung gian `1.4.2` (`1,92d`), chưa ghi chú `1.1.1` (`SS+2`), PA3 lẫn 2 mốc Demand và đề xuất dời ngược `M3 → M2` đã kết thúc, `04` còn chữ giữ chỗ commit | Sửa đúng $D_{CP} = 2+11+4+14+8+11+14+8+3+8+8 = 91\text{d}$; tính chính xác không làm tròn trung gian (`1.4.2 = 1,93d`, $\sum \sigma_{D,i}^2 = 19{,}18$, $\sigma_{CP} = 4{,}38$d kèm ghi chú 10 nút Duration-Critical `4,14`d); chốt dứt điểm **PA3 dời xuôi `M3 → M4/M5`** trên duy nhất Baseline sau cân bằng (`+11h` trích quỹ dự phòng `69h`, `ĐA = 88,29%`, `ST = 85,59%`, `100%` milestone $\le 100\%$) và điền SHA `e5db2c3` | `ST` | `28854b5` | **Đã khắc phục** |

> **Xác nhận kiểm toán trước khi triển khai Tệp `02`–`05` Đồ án Cuối kỳ (`F01`):** Kết quả kiểm toán toàn kho lưu trữ tại commit `28854b5` xác nhận **0 lỗi toán học, 0 chữ giữ chỗ/số liệu FS cũ, 0 mâu thuẫn logic nén tiến độ**, **100% thay đổi nằm trong `nhom09-66httt2/`** (`0` tệp chạm gốc ngoài thư mục nhóm), và toàn bộ đường cơ sở WBS (`16` gói Cấp 3 / `28` đầu việc Cấp 4 $\le 18\text{h}$) – PERT (`460,00`h, `164,00`h ẩn, $\sigma = 15{,}27$h) – CPM (`91` ngày, `11` gói găng, $\sigma_{CP} = 4{,}38$ ngày) – `BAC = 98.593.000 VNĐ` – Project `#13` đã khóa cứng làm nền tảng duy nhất cho Tệp `02`–`05` của `05-do-an-cuoi-ky/`.
