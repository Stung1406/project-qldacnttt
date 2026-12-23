# 04. Checklist Tự Kiểm Tra Ước Lượng Nguồn Lực (15 Tiêu Chí)

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Sơn Tùng - MSV : 2451160848 (Nhóm trưởng / PM, viết tắt: `ST`)  
> **Tài liệu đối chiếu:** `danhsachnhom.md`, bộ hồ sơ Task 01 (`01_tong_quan_va_muc_tieu.md` – `05_kiem_soat_thay_doi_pham_vi.md`), bộ hồ sơ Task 02 (`02-github-projects/01`–`03` và [GitHub Project #13](https://github.com/users/Stung1406/projects/13)), và 4 tệp Task 03 (`01`, `02`, `03`, `05` trong `03-uoc-luong-nguon-luc/`).

---

## 1. Kết Quả Kiểm Tra Chéo Nhất Quán Toàn Bộ 4 Tệp (`01`, `02`, `03`, `05`)

### 1.1. Các hạng mục đã khớp số học 100%
1. **`Available Hours` ở tệp `01` vs Mẫu số tính `Utilization %` ở tệp `03`:**
   - **Khớp tuyệt đối:** Cả `01_co_cau_va_nang_luc_nguon_luc.md` (Bảng 3.3) và `03_danh_gia_va_can_bang_nguon_luc.md` (Bảng 2.1, Mục 5.2, Mục 6) đều sử dụng thống nhất `Focus Factor = 0,75` và quỹ giờ khả dụng toàn dự án = **`577,50` giờ** (công suất tuần thường `9,00–9,75 h/tuần` thuộc ngưỡng chuẩn `6–10 h/tuần/người`; tuần thi `4,50–6,00 h/tuần`; `M1 = 141,75`; `M2 = 141,75`; `M3 = 189,00`; `M4 = 52,50`; `M5 = 52,50`; từng thành viên: `ST = 111,00`, `MA = 118,50`, `TT = 118,50`, `ĐA = 111,00`, `TK = 118,50`).
2. **Tổng `E` 16 gói WBS ở tệp `02` vs `Demand` trước cân bằng ở tệp `03` và Dự toán ở tệp `05`:**
   - **Khớp tuyệt đối (Baseline trước cân bằng):** Tổng giờ công kỳ vọng ở `02_bang_uoc_luong_pert_wbs.md` (Bảng 2.1, 4.1, 5.1) = **`460,00` giờ** (`M1 = 86,00`; `M2 = 82,00`; `M3 = 155,00`; `M4 = 75,00`; `M5 = 62,00`; theo thành viên: `ST = 55,50`, `MA = 115,50`, `TT = 97,00`, `ĐA = 86,50`, `TK = 105,50`), khớp 100% với `Demand` trước cân bằng tại `03` (Bảng 2.2) và bảng nhân công quy đổi tại `05_du_toan_chi_phi_va_ha_tang.md` (Bảng 3.2.2 & 3.2.3: **`23.420.000 VNĐ`** cơ sở + `15%` dự phòng **`3.513.000 VNĐ`** = **`26.933.000 VNĐ`**).
   - Quỹ dự phòng rủi ro **`15%`** (`69,00` giờ trên `460,00` giờ → tổng nỗ lực dự kiến **`529,00` giờ**) khớp nhất quán giữa `02` (Mục 5.2) và `05` (Bảng 1.1 & Mục 3.3).
3. **Ngưỡng `Utilization %` và độ lệch tải sau cân bằng ở tệp `03`:**
   - **Đạt ngưỡng:** Sau cân bằng tải (`03` Mục 5.2), không có thành viên nào `> 100%` (cao nhất theo Milestone là **`97,44%`** của `MA`, `TT`, `TK` tại `M3`). Tỷ lệ toàn dự án của cả 5 thành viên nằm trong vùng tối ưu `60%–85%` (`76,79%` đến `82,88%`), chênh lệch Max–Min = **`6,09` điểm phần trăm** (`<= 20%`).
4. **Chuẩn bị quy đổi Effort → Duration cho Task 04 (`2026-12-23`):**
   - Bổ sung Mục `5.3` trong `02_bang_uoc_luong_pert_wbs.md` quy đổi đủ 16 gói WBS theo công thức $\text{Duration (tuần)} = E / \sum \text{Avail/tuần}$ và $\text{Duration (ngày)} = \lceil \text{Duration (tuần)} \times 7 \rceil$, có ghi rõ hệ số giãn tuần thi `M4`–`M5`.

### 1.2. Kết quả xử lý và đồng bộ các điểm rà soát (cập nhật 2026-12-16)
1. **Đồng bộ Task 02 (`02-github-projects/`) và GitHub Project #13:**
   - Thư mục `02-github-projects/` (`01_cau_hinh_github_project.md`, `02_bang_anh_xa_wbs_issues.md`, `03_phan_cong_va_can_bang_tai.md`) đã hoàn thiện và liên kết 1-1 với **16 Issues thật `#9`–`#24`** trên [GitHub Project #13](https://github.com/users/Stung1406/projects/13) (công khai). Toàn bộ mã giữ chỗ `[#Issue-01]`–`[#Issue-16]` trong `02`, `03`, `04` đã được thay bằng số Issue thật.
   - 5 Milestone (`#1`–`#5`) và các trường `Estimate`, `Start Date`, `Target Date` trên Project #13 đã được đồng bộ sang khung 14 tuần **`2026-12-21` → `2027-03-28`** (riêng `1.1.1`/`#11` hoàn tất sớm `2026-12-07`–`2026-12-11`), loại bỏ tình trạng quá hạn và phản ánh đúng lịch khởi động sớm sau Resource Leveling (`#23`: `2027-02-15`, `#21`: `2027-02-22`, `#14`: `2027-02-15`).
2. **Chốt baseline `Available Hours`, `Skill Matrix` và cấu hình thiết bị cá nhân trong `01` & `05`:**
   - Lịch `C/E/P` (`577,50` giờ khả dụng, `Focus Factor = 0,75`, công suất tuần thường `9,00–9,75 h/tuần`, tuần thi `4,50–6,00 h/tuần`), `Skill Matrix` và thông số phần cứng baseline của 5 laptop (`01` Bảng 4.1 & `05` Bảng 1.1: tối thiểu `≥ 8–16 GB RAM`, SSD trống `≥ 30–50 GB`) đã được rà soát và chốt làm baseline lập kế hoạch chính thức của nhóm.
3. **Chuẩn hóa hành chính & tham chiếu chi phí sau Smoothing:**
   - Đã sửa email thành viên số 3 (`TT` — Nguyễn Thanh Thúy) trong `danhsachnhom.md` dòng 18 thành `2451160835@e.tlu.edu.vn` và hoàn thiện Mục 4 (loại bỏ toàn bộ placeholder `[Ví dụ: ...]`).
   - Tệp `02` (Mục 4.1) và `05` (Bảng 3.2.2) giữ nguyên phân bổ RACI gốc Task 01 (`23.420.000 VNĐ` cơ sở + `3.513.000 VNĐ` dự phòng = `26.933.000 VNĐ`), đồng thời ghi nhận rõ mức tham chiếu nếu quy đổi theo giờ sau Smoothing của tệp `03` là `23.470.000 VNĐ` cơ sở (`+50.000 VNĐ`, gồm dự phòng 15% thành `26.990.500 VNĐ`).
   - Cả 5/5 thành viên đã có commit thuộc Task 03 từ tài khoản cá nhân trên `origin/nhom09-66httt2` (lịch sử cũ được giữ nguyên theo quy định không dùng `git push --force` tại mục 4.2 tài liệu Task 03).
4. **Chốt dứt điểm Tech Stack duy nhất xuyên suốt Task 01 → Task 02 → Task 03 (cập nhật 2026-12-17):**
   - Toàn nhóm đã hoàn tất đồng bộ 01 bộ Tech Stack duy nhất (loại bỏ hoàn toàn các cách viết `"hoặc"`, `"sẽ chọn sau"`, `"chưa khóa"`): **Frontend** `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (`Node.js 20.x LTS`); **Backend & Phân tích** `Python 3.11 + FastAPI + pydantic + pandas + difflib`; **CSDL** `SQLite 3` (`src/database/app.db`); **AI** `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON` (`AI_MODE=replay`); **Công cụ** `Visual Studio Code`, `Draw.io`, `Figma Free`, `Git/GitHub`, `GitHub Projects #13`, `Pytest`, `Vitest`, `Postman`, `OBS Studio`, `PowerPoint`, `Markdown-to-PDF`.
   - Kiểm tra chéo bằng `Select-String` trên toàn bộ `nhom09-66httt2/` xác nhận **0 trường hợp lửng lơ về stack còn sót** từ Task 01 (`03_wbs_phan_ra_cong_viec.md`), Task 02 (`02-github-projects/` & Issues `#9`–`#24`) đến Task 03 (`01`–`05`).

---

## 2. Bảng Checklist Tự Kiểm Tra 15 Tiêu Chí (`C01`–`C15`)

> **Nguyên tắc ghi nhận:** Mọi tiêu chí dưới đây đều được kiểm tra chéo trực tiếp trên tệp tài liệu trong `nhom09-66httt2/`, dữ liệu thực tế trên [GitHub Project #13](https://github.com/users/Stung1406/projects/13) và lịch sử Git nhánh `nhom09-66httt2`.

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng
- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2.1) ước lượng **đủ 16/16 gói WBS Cấp 3 (`1.1.1`–`1.5.3`)** khớp 100% `03_wbs_phan_ra_cong_viec.md` và liên kết 1-1 với **16 GitHub Issues thật `#9`–`#24`** trong `02-github-projects/02_bang_anh_xa_wbs_issues.md`, `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 5.3) và [GitHub Project #13](https://github.com/users/Stung1406/projects/13) (riêng `#25` `[CR-01]` đã đóng `Not planned`).
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (Mục 3.1, Bảng 3.1) đã định lượng và lồng ghép **`163,00` giờ** công việc ẩn vào `460,00` giờ `E` của 11 gói WBS: họp nhóm 14 tuần (`70,00h`), tạo/làm sạch 25 phiên dữ liệu (`14,00h` ở `1.4.1`), tích hợp (`20,00h` ở `1.3.2`–`1.3.4`), bug fixing & regression test (`14,00h` ở `1.4.2`), viết `baocao_doan.pdf` (`28,00h` ở `1.5.1`), slide & video demo dự phòng (`17,00h` ở `1.5.2`).
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - *Minh chứng / Vị trí đối chiếu:* `02_tuyen_bo_pham_vi.md` (Mục 2.2) quy định 5 hạng mục Out-of-Scope; được kiểm tra loại trừ rõ với `0,00` giờ tại `02_bang_uoc_luong_pert_wbs.md` (Mục 3.2) và `0 VNĐ` tại `05_du_toan_chi_phi_va_ha_tang.md` (Mục 4.2).
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - *Minh chứng / Vị trí đối chiếu:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1 & 4.3) phân rã đủ 4 nhóm RBS và chốt dứt điểm 01 Tech Stack duy nhất (`React 18 + TypeScript + Vite + Chart.js`, `Python 3.11 + FastAPI + pandas`, `SQLite 3`, `Google Gemini API Free Tier + Replay Log JSON`); `02` ước lượng nhân lực theo `person-hours` và đồng bộ stack ở Mục 6; `05_du_toan_chi_phi_va_ha_tang.md` (Mục 1–3) ước lượng RBS 2 (`Giờ máy / GB RAM`), RBS 3 (`Tài khoản / Giấy phép`, `Request / Token`, `MB/GB`), RBS 4 (`VNĐ`).

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu
- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (Bảng 2.1): cả 16 dòng `1.1.1`–`1.5.3` đều thỏa `O <= M <= P`, tổng `O = 322`, `M = 441`, `P = 674` → `E = (322 + 4×441 + 674)/6 = 460,00` giờ; từng dòng `E` và `sigma` tính chính xác đến 2 chữ số thập phân; $\sigma_{\text{DA}} = 15{,}27$ giờ.
- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (Bảng 2.1 cột *Cảnh báo rủi ro* & Mục 2.2) đánh dấu và giải trình kỹ thuật 4 gói rủi ro lớn/cao: `1.3.2` ($\sigma=6{,}00$), `1.3.3` ($\sigma=5{,}67$), `1.3.4` ($\sigma=5{,}00$), `1.4.2` ($\sigma=4{,}33$).
- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (cột *Cơ sở ước lượng* ở Bảng 2.1) nêu định lượng cụ thể cho từng gói (12–15 bài báo, 10–12 Use Cases, 6 bảng ERD, 6 wireframe, 30 Test Cases, 25 phiên dữ liệu, 45–55 trang báo cáo, 18–22 slide).
- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - *Minh chứng / Vị trí đối chiếu:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1.1 & 3.1) áp dụng `Focus Factor = 0,75`; `02` (Mục 5.2) tách riêng dòng dự phòng `15% = 69,00` giờ; `05` (Mục 3.3) tách riêng dòng dự phòng `15%` (`3.513.000 VNĐ` nhân công quy đổi; `0 VNĐ` hoặc `30.000 VNĐ` trực tiếp).

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực
- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - *Minh chứng / Vị trí đối chiếu:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3.1–3.3, Bảng 3.2 & 3.3) áp dụng công thức `(24 - C - E - P) × 0,75` cho cả 14 tuần (`M1`–`M5`, tuần thường `9,00–9,75 h/tuần` thuộc ngưỡng `6–10 h/tuần`, tuần thi giảm còn `4,50–6,00 h/tuần`), cho tổng **`577,50` giờ khả dụng** đã được PM và 5 thành viên chốt làm baseline lập kế hoạch chính thức.
- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - *Minh chứng / Vị trí đối chiếu:* `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 5.2 & Mục 6) xử lý hết các điểm quá tải `>100%` ở `M1` & `M3`–`M5`; sau điều chỉnh, đỉnh cao nhất theo Milestone là **`97,44%`** (`MA`/`TT`/`TK` ở `M3`), toàn dự án cả 5 người đạt `76,79%–82,88%`, chênh lệch **`6,09` điểm phần trăm (`<= 20%`)**.
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - *Minh chứng / Vị trí đối chiếu:* `01` (Mục 2) có Skill Matrix 7 kỹ năng × 5 thành viên (thang 1–5) đã chốt theo vai trò; `03` (Mục 3.1 & 3.2) phân tích rõ Skill Gap cho 16 gói WBS, chỉ ra 4 SPOF (`1.2.2`, `1.3.2`, `1.3.3`, `1.3.4`), bố trí Pair Work/Backup và trích `10` giờ tự học/chuyển giao kiến thức trong tuần 7–8.
- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - *Minh chứng / Vị trí đối chiếu:* `01` (Bảng 4.1 & 4.3), `03` (Mục 4) và `05` (Bảng 1.1 & Mục 1–4) đã xác nhận 05 laptop cá nhân đạt ngưỡng tối thiểu (`≥ 8–16 GB RAM`, SSD trống `≥ 30–50 GB`, GPU tích hợp), chốt chạy native `Python 3.11 (FastAPI) + Node.js 20.x (React 18 + Vite) + SQLite 3` (`< 2 GB RAM`), đánh giá dataset 25 phiên ẩn danh (`<0,1 GB`), chi phí trực tiếp `0 VNĐ` và phương án dự phòng `Replay Log JSON` (`AI_MODE=replay`) khi hết hạn mức `Gemini API Free Tier`.

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git
- [x] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - *Minh chứng / Vị trí đối chiếu:* Trên [GitHub Project #13](https://github.com/users/Stung1406/projects/13) (`Stung1406/project-qldacnttt`) và `02-github-projects/02_bang_anh_xa_wbs_issues.md`, đủ 16/16 Issues WBS (`#9`–`#24`) đều có `Estimate` khớp PERT (`Tổng = 460h`) và `Start Date`/`Target Date` đồng bộ theo lịch 14 tuần `2026-12-21` → `2027-03-28`, phản ánh các mốc khởi động sớm sau Resource Leveling (`#23`: `2027-02-15`, `#21`: `2027-02-22`, `#14`: `2027-02-15`) và 5 Milestone `#1`–`#5` không quá hạn.
- [x] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - *Minh chứng / Vị trí đối chiếu:* Kiểm tra `git log refs/heads/nhom09-66httt2` xác nhận **5/5 thành viên (100%)** đã trực tiếp tham gia hoàn thiện và push đầy đủ các commit chuẩn `[task03]` (bao gồm đợt chốt Tech Stack `2026-12-17`) từ tài khoản cá nhân: `ST`/`Stung1406` (`e80848c`, `92e6e51`, `5cf0b26` và commit nghiệm thu cuối), `ĐA`/`Wayto1303` (`6e689f9`, `985ebee`, `f5648ac`), `MA`/`minhanh137` (`e30821c`, `eae21f3`, `4b5a668`), `TT`/`thuyst45-pixel` (`14d8d4e`, `03440e2`, `618601e`), `TK`/`kienbest` (`0a125d4`, `f7bfcb0`, `2bbcc9f`). *(Ngoài ra cả 5/5 thành viên đều đã đồng bộ commit `[task01]` và `[task02]` cho đợt chốt stack.)*
- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - *Minh chứng / Vị trí đối chiếu:* Kiểm tra lịch sử nhánh `nhom09-66httt2` và `git diff --name-only c295a41..HEAD` xác nhận 100% thay đổi nằm trong thư mục `nhom09-66httt2/`, không commit vào `main`, không chỉnh sửa 3 tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không có tệp rác hay bí mật/API key.

---

## 3. Bảng Ánh Xạ Đồng Bộ GitHub Project #13 (`C13`) & Kiểm Tra Kỷ Luật Git (`C14–C15`)

### 3.1. Bảng ánh xạ 16 gói WBS (`1.1.1`–`1.5.3`) đã đồng bộ lên GitHub Project #13

| Mã WBS | Issue thật (`Project #13`) | `Estimate (E)` (giờ) | `Assignees` trên GitHub (`RACI`) | Điều chỉnh áp dụng từ cân bằng tải (`03` Mục 5.3) | `Start Date` (đã đồng bộ) | `Target Date` (đã đồng bộ) | Trạng thái |
| :-: | :-: | ---: | :--- | :--- | :---: | :---: | :---: |
| `1.1.1` | [#11](https://github.com/Stung1406/project-qldacnttt/issues/11) | `30` | `ĐA` (`Wayto1303`) · `A`: `ST` | Hoàn tất sớm baseline phạm vi | `2026-12-07` | `2026-12-11` | `Done` |
| `1.1.2` | [#24](https://github.com/Stung1406/project-qldacnttt/issues/24) | `33` | `ĐA` (`Wayto1303`), `TK` (`kienbest`) | Thêm `ST` rà tổng hợp; giữ tải cân bằng | `2026-12-11` | `2027-01-04` | `In Review` |
| `1.1.3` | [#12](https://github.com/Stung1406/project-qldacnttt/issues/12) | `23` | `MA` (`minhanh137`), `ĐA` (`Wayto1303`) · `A`: `ST` | Giữ nguyên | `2026-12-28` | `2027-01-10` | `Todo` |
| `1.2.1` | [#13](https://github.com/Stung1406/project-qldacnttt/issues/13) | `31` | `ĐA` (`Wayto1303`) | Giữ nguyên | `2027-01-11` | `2027-01-19` | `Todo` |
| `1.2.2` | [#15](https://github.com/Stung1406/project-qldacnttt/issues/15) | `24` | `MA` (`minhanh137`) | Thêm `TK` làm Pair/Backup luồng API/log; `ĐA` rà | `2027-01-17` | `2027-01-25` | `Todo` |
| `1.2.3` | [#19](https://github.com/Stung1406/project-qldacnttt/issues/19) | `27` | `TT` (`thuyst45-pixel`) · `A`: `MA` | Giữ nguyên | `2027-01-22` | `2027-01-31` | `Todo` |
| `1.3.1` | [#16](https://github.com/Stung1406/project-qldacnttt/issues/16) | `20` | `MA` (`minhanh137`), `TK` (`kienbest`) | Giữ nguyên | `2027-02-01` | `2027-02-07` | `Todo` |
| `1.3.2` | [#17](https://github.com/Stung1406/project-qldacnttt/issues/17) | `42` | `MA`, `TT`, `TK` | `TK` pair logger/diff; `TT` UI/QA/autosave | `2027-02-05` | `2027-02-18` | `Todo` |
| `1.3.3` | [#18](https://github.com/Stung1406/project-qldacnttt/issues/18) | `35` | `MA` (`minhanh137`), `TK` (`kienbest`) | `ST` + `ĐA` đồng rà chỉ số; `TT` backup hồi quy | `2027-02-11` | `2027-02-23` | `Todo` |
| `1.3.4` | [#20](https://github.com/Stung1406/project-qldacnttt/issues/20) | `58` | `TT`, `MA`, `TK` | `MA` backup FE; `ST`/`ĐA` review biểu đồ | `2027-02-15` | `2027-02-28` | `Todo` |
| `1.4.1` | [#23](https://github.com/Stung1406/project-qldacnttt/issues/23) | `30` | `TT` (`thuyst45-pixel`), `TK` (`kienbest`) | Hỗ trợ kịch bản từ `ST`/`ĐA`; kéo **25h lên M3 (Tuần 9)** | **`2027-02-15`** | `2027-03-06` | `Todo` |
| `1.4.2` | [#21](https://github.com/Stung1406/project-qldacnttt/issues/21) | `27` | `TT`, `MA`, `TK` | Kéo **5h chuẩn bị test lên M3 (Tuần 10)** | **`2027-02-22`** | `2027-03-12` | `Todo` |
| `1.4.3` | [#22](https://github.com/Stung1406/project-qldacnttt/issues/22) | `18` | `TT` (`thuyst45-pixel`), `ĐA` (`Wayto1303`) · `A`: `ST` | Giữ nguyên | `2027-03-09` | `2027-03-14` | `Todo` |
| `1.5.1` | [#14](https://github.com/Stung1406/project-qldacnttt/issues/14) | `28` | `ĐA` (`Wayto1303`), `TK` (`kienbest`) · `A`: `ST` | Lập khung sớm **17h tại M3 (Tuần 9)** | **`2027-02-15`** | `2027-03-22` | `Todo` |
| `1.5.2` | [#9](https://github.com/Stung1406/project-qldacnttt/issues/9) | `18` | `ST`, `MA`, `ĐA` | `MA` tập trung demo kỹ thuật | `2027-03-20` | `2027-03-25` | `Todo` |
| `1.5.3` | [#10](https://github.com/Stung1406/project-qldacnttt/issues/10) | `16` | `ST` (`Stung1406`) | Giữ nguyên | `2027-03-24` | `2027-03-28` | `Todo` |

### 3.2. Bảng theo dõi tình trạng commit Task 03 của 5 thành viên (`C14`)

*(Kiểm chứng trực tiếp từ `git log refs/heads/nhom09-66httt2`.)*

| STT | Thành viên (`Mã` — MSV) | GitHub Login | Tệp Task 03 phụ trách | Các commit thực tế | Tag ghi nhận | Trạng thái (`C14`) |
| :-: | :--- | :--- | :--- | :---: | :---: | :---: |
| 1 | **Nguyễn Sơn Tùng** (`ST` — `2451160848`) | `Stung1406` | `04_checklist_kiem_tra_uoc_luong.md` | `e80848c`, `92e6e51`, `5cf0b26` *(+ commit chốt stack)* | `[task03]` | **Đạt** |
| 2 | **Phạm Đức Anh** (`ĐA` — `2451160746`) | `Wayto1303` | `01_co_cau_va_nang_luc_nguon_luc.md` | `6e689f9`, `985ebee`, `f5648ac` | `[task03]` | **Đạt** |
| 3 | **Nguyễn Thị Minh Anh** (`MA` — `2451160744`) | `minhanh137` | `02_bang_uoc_luong_pert_wbs.md` | `e30821c`, `eae21f3`, `4b5a668` | `[task03]` | **Đạt** |
| 4 | **Nguyễn Thanh Thúy** (`TT` — `2451160835`) | `thuyst45-pixel` | `05_du_toan_chi_phi_va_ha_tang.md` | `14d8d4e`, `03440e2`, `618601e` | `[task03]` | **Đạt** |
| 5 | **Nguyễn Trung Kiên** (`TK` — `2451160800`) | `kienbest` | `03_danh_gia_va_can_bang_nguon_luc.md` | `0a125d4`, `f7bfcb0`, `2bbcc9f` | `[task03]` | **Đạt** |
