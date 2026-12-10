# 04. Checklist Tự Kiểm Tra Ước Lượng Nguồn Lực (15 Tiêu Chí)

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Sơn Tùng - MSV : 2451160848 (Nhóm trưởng / PM, viết tắt: `ST`)  
> **Tài liệu đối chiếu:** `danhsachnhom.md`, bộ hồ sơ Task 01 (`01_tong_quan_va_muc_tieu.md` – `05_kiem_soat_thay_doi_pham_vi.md`) và 4 tệp Task 03 (`01`, `02`, `03`, `05` trong `03-uoc-luong-nguon-luc/`).

---

## 1. Kết Quả Kiểm Tra Chéo Nhất Quán Toàn Bộ 4 Tệp (`01`, `02`, `03`, `05`)

### 1.1. Các hạng mục đã khớp số học 100%
1. **`Available Hours` ở tệp `01` vs Mẫu số tính `Utilization %` ở tệp `03`:**
   - **Khớp tuyệt đối:** Cả `01_co_cau_va_nang_luc_nguon_luc.md` (Bảng 3.3) và `03_danh_gia_va_can_bang_nguon_luc.md` (Bảng 2.1, Mục 5.2, Mục 6) đều sử dụng thống nhất `Focus Factor = 0,75` và quỹ giờ khả dụng toàn dự án = **`693,00` giờ** (`M1 = 171,00`; `M2 = 171,00`; `M3 = 228,00`; `M4 = 61,50`; `M5 = 61,50`; từng thành viên: `ST = 147,00`, `MA = 136,50`, `TT = 136,50`, `ĐA = 126,00`, `TK = 147,00`).
2. **Tổng `E` 16 gói WBS ở tệp `02` vs `Demand` trước cân bằng ở tệp `03` và Dự toán ở tệp `05`:**
   - **Khớp tuyệt đối (Baseline trước cân bằng):** Tổng giờ công kỳ vọng ở `02_bang_uoc_luong_pert_wbs.md` (Bảng 2.1, 4.1, 5.1) = **`460,00` giờ** (`M1 = 86,00`; `M2 = 82,00`; `M3 = 155,00`; `M4 = 75,00`; `M5 = 62,00`; theo thành viên: `ST = 55,50`, `MA = 115,50`, `TT = 97,00`, `ĐA = 86,50`, `TK = 105,50`), khớp 100% với `Demand` trước cân bằng tại `03` (Bảng 2.2) và bảng nhân công quy đổi tại `05_du_toan_chi_phi_va_ha_tang.md` (Bảng 3.2.2 & 3.2.3: **`23.420.000 VNĐ`** cơ sở + `15%` dự phòng **`3.513.000 VNĐ`** = **`26.933.000 VNĐ`**).
   - Quỹ dự phòng rủi ro **`15%`** (`69,00` giờ trên `460,00` giờ → tổng nỗ lực dự kiến **`529,00` giờ**) khớp nhất quán giữa `02` (Mục 5.2) và `05` (Bảng 1.1 & Mục 3.3).
3. **Ngưỡng `Utilization %` và độ lệch tải sau cân bằng ở tệp `03`:**
   - **Đạt ngưỡng:** Sau cân bằng tải (`03` Mục 5.2), không có thành viên nào `> 100%` (cao nhất theo Milestone là `TT` tại `M3 = 100,00%` và `MA` tại `M3 = 97,78%`). Tỷ lệ toàn dự án của cả 5 thành viên nằm trong vùng tối ưu `60%–85%` (`63,27%` đến `68,86%`), chênh lệch Max–Min = **`5,60` điểm phần trăm** (`<= 20%`).

### 1.2. Các sai lệch và dữ liệu chưa hoàn tất cần PM xử lý trước khi nghiệm thu cuối
1. **Lệch đồng bộ giữa phân bổ `Demand` sau Smoothing (`03`) với tệp `02`, `05` và RACI gốc (`04_raci...`):**
   - Tệp `03` (Mục 5.2) điều chuyển phân bổ giờ toàn dự án từ `(ST: 55,50 / MA: 115,50 / TT: 97,00 / ĐA: 86,50 / TK: 105,50)` sang `(ST: 93,00 / MA: 94,00 / TT: 94,00 / ĐA: 86,00 / TK: 93,00)` và kéo `47,00h` (`25h` của `1.4.1`, `5h` của `1.4.2`, `17h` của `1.5.1`) lên `M3`.
   - Tuy nhiên, bảng phân bổ 16 gói × 5 người trong `02` (Mục 4.1) và chi phí nhân công quy đổi trong `05` (Bảng 3.2.2) vẫn giữ bộ số trước cân bằng. *(Lưu ý: nếu nhân đơn giá vai trò của `05` với bộ giờ sau cân bằng của `03`, chi phí nhân công quy đổi cơ sở là `23.470.000 VNĐ`, tăng `50.000 VNĐ` so với `23.420.000 VNĐ`; cộng 15% dự phòng thành `26.990.500 VNĐ`.)*
2. **Thông số cá nhân trong tệp `01` (và bảng thiết bị tệp `05`) mới là mẫu chưa xác nhận:**
   - Bảng 4.1 của `01` (cấu hình CPU/RAM/GPU/SSD/HĐH của 5 thành viên) vẫn ghi `"Chưa cung cấp"` / `"Chưa xác nhận"`; lịch `C/E/P` (Bảng 3.2) và `Skill Matrix` (Mục 2) được ghi rõ là giả định mẫu cần 5 thành viên xác nhận.
3. **Lệch 1 tuần giữa Task 01 và Task 03 ở ranh giới `M3`–`M4`:**
   - `01_tong_quan_va_muc_tieu.md` (Mục 3.2) ghi Giai đoạn 3–4 là *tuần 7–11*, Giai đoạn 4–5 là *tuần 12–14*; trong khi `01`, `02`, `03` của Task 03 chia `M3` = *tuần 7–10*, `M4` = *tuần 11–12*, `M5` = *tuần 13–14*.
4. **Thiếu `02-github-projects/` & sai lệch kỷ luật Git / dữ liệu hành chính:**
   - Chưa có thư mục `02-github-projects/`; tệp `02` và `03` đang dùng mã giữ chỗ `[#Issue-01]`–`[#Issue-16]`.
   - 3 commit tạo tệp Task 03 của `ĐA` (`f5648ac`), `MA` (`4b5a668`), `TT` (`618601e`) **thiếu mã `[task03]`** trong commit message *(riêng `TK` đã đồng bộ `f7bfcb0` có `[task03]` về nhánh cục bộ)*.
   - Email của `TT` trong `danhsachnhom.md` dòng 18 ghi `24511608435@e.tlu.edu.vn` (dư 1 số `4` so với MSV `2451160835`).

---

## 2. Bảng Checklist Tự Kiểm Tra 15 Tiêu Chí (`C01`–`C15`)

> **Nguyên tắc ghi nhận:** Chỉ đánh dấu `[x]` đối với tiêu chí đã có đầy đủ bằng chứng hoàn chỉnh. Các tiêu chí còn thiếu dữ liệu xác nhận thật, thiếu đồng bộ GitHub Projects hoặc thiếu commit `[task03]` của đủ 5 thành viên được giữ ở trạng thái `[ ]` để PM xử lý trước khi nghiệm thu cuối.

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng
- [ ] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (Mục 2.1) đã ước lượng **đủ 16/16 gói WBS Cấp 3 (`1.1.1`–`1.5.3`)** khớp 100% `03_wbs_phan_ra_cong_viec.md`. **Lý do chưa đánh `[x]`:** chưa có thư mục `02-github-projects/`, cột `#Issue` trong `02` & `03` vẫn là placeholder `[#Issue-01]`–`[#Issue-16]`, chưa khớp 1-1 với Issue thật của 16 gói WBS (hiện Project `#11` trên GitHub đang quản lý 8 Issue cấp TH2/Task 03 `#1`–`#8`).
- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - *Minh chứng / Vị trí đối chiếu:* `02_bang_uoc_luong_pert_wbs.md` (Mục 3.1, Bảng 3.1) đã định lượng và lồng ghép **`163,00` giờ** công việc ẩn vào `460,00` giờ `E` của 11 gói WBS: họp nhóm 14 tuần (`70,00h`), tạo/làm sạch 25 phiên dữ liệu (`14,00h` ở `1.4.1`), tích hợp (`20,00h` ở `1.3.2`–`1.3.4`), bug fixing & regression test (`14,00h` ở `1.4.2`), viết `baocao_doan.pdf` (`28,00h` ở `1.5.1`), slide & video demo dự phòng (`17,00h` ở `1.5.2`).
- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - *Minh chứng / Vị trí đối chiếu:* `02_tuyen_bo_pham_vi.md` (Mục 2.2) quy định 5 hạng mục Out-of-Scope; được kiểm tra loại trừ rõ với `0,00` giờ tại `02_bang_uoc_luong_pert_wbs.md` (Mục 3.2) và `0 VNĐ` tại `05_du_toan_chi_phi_va_ha_tang.md` (Mục 4.2).
- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - *Minh chứng / Vị trí đối chiếu:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1) phân rã đủ 4 nhóm RBS; `02` ước lượng nhân lực theo `person-hours`; `05_du_toan_chi_phi_va_ha_tang.md` (Mục 1–3) ước lượng RBS 2 (`Giờ máy / GB RAM`), RBS 3 (`Tài khoản / Giấy phép`, `Request / Token`, `MB/GB`), RBS 4 (`VNĐ`).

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
- [ ] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - *Minh chứng / Vị trí đối chiếu:* `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3.1 & Bảng 3.2) đã thiết lập công thức `24 - C - E - P` và trừ cụ thể `C/E/P` cho cả 14 tuần (tăng `E` thi ở tuần 11–14). **Lý do chưa đánh `[x]`:** tệp `01` (dòng 99, 109, 207) ghi rõ toàn bộ số liệu `C/E/P` hiện là *mẫu dự kiến chưa được 5 thành viên xác nhận bằng lịch học/thi thực tế*.
- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - *Minh chứng / Vị trí đối chiếu:* `03_danh_gia_va_can_bang_nguon_luc.md` (commit `f7bfcb0`, Mục 5.2 & Mục 6) xử lý hết các điểm quá tải `>100%` ở `M3`–`M5`; sau điều chỉnh, đỉnh cao nhất theo Milestone là `100,00%` (`TT` ở `M3`), toàn dự án cả 5 người đạt `63,27%–68,86%`, chênh lệch **`5,60` điểm phần trăm (`<= 20%`)**. *(Lưu ý cần tính lại nếu lịch `C/E/P` ở `C09` thay đổi sau xác nhận.)*
- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - *Minh chứng / Vị trí đối chiếu:* `01` (Mục 2) có Skill Matrix 7 kỹ năng × 5 thành viên (thang 1–5); `03` (Mục 3.1 & 3.2) phân tích rõ Skill Gap cho 16 gói WBS, chỉ ra 4 SPOF (`1.2.2`, `1.3.2`, `1.3.3`, `1.3.4`), bố trí Pair Work/Backup và trích `10` giờ tự học/chuyển giao kiến thức trong tuần 7–8. *(Khuyến nghị 5 thành viên xác nhận lại điểm tự đánh giá trong `01`.)*
- [ ] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - *Minh chứng / Vị trí đối chiếu:* `03` (Mục 4) và `05` (Mục 1–4) đã đánh giá đầy đủ dataset 25 phiên ẩn danh (`<0,1 GB`), Colab/Kaggle, `localhost` (`2–4 GB RAM`), chi phí `0 VNĐ` và phương án dự phòng (`Replay Log`, `SQLite`, `Ollama`). **Lý do chưa đánh `[x]`:** bảng cấu hình laptop thực tế của 5 thành viên trong `01` (Bảng 4.1) và `05` (Bảng 1.1) hiện vẫn để `"Chưa cung cấp"` / `"Chưa xác nhận"`.

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git
- [ ] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - *Minh chứng / Vị trí đối chiếu:* Trên GitHub Project `#11` (`https://github.com/users/Stung1406/projects/11`), hiện đã có 8 Issues (`#1`–`#8`) cho phạm vi TH2 & Task 03 nhưng trường `Estimate`, `Start Date`, `Deadline` đều đang trống (`UNDETERMINED`); chưa có `02-github-projects/` trong repo. **Cần PM chốt ngày dương lịch và đồng bộ giá trị lên Project `#11`.**
- [ ] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - *Minh chứng / Vị trí đối chiếu:* Kiểm tra `git log` trên `origin/nhom09-66httt2` cho thấy mới chỉ có **1/5 thành viên** (`TK` / `kienbest`, `f7bfcb0`) có commit chứa mã `[task03]`; 3 bạn (`ĐA`/`Wayto1303`, `MA`/`minhanh137`, `TT`/`thuyst45-pixel`) đã commit tệp nhưng **thiếu mã `[task03]`**; `ST` (`Stung1406`) sẽ hoàn tất commit `[task03]` khi đẩy tệp `04` này.
- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - *Minh chứng / Vị trí đối chiếu:* `git diff --name-only c295a41..origin/nhom09-66httt2` xác nhận 100% tệp thay đổi nằm trong `nhom09-66httt2/`, không chạm nhánh `main`, không sửa 3 tệp gốc, không có tệp rác.

---

## 3. Bảng Hướng Dẫn PM Đồng Bộ GitHub Projects (`C13`) & Kiểm Tra Kỷ Luật Git (`C14–C15`)

### 3.1. Bảng ánh xạ 16 gói WBS (`1.1.1`–`1.5.3`) để PM đối chiếu khi cập nhật GitHub Projects

> **Lưu ý quan trọng trước khi cập nhật:**
> - Ngày dương lịch (`YYYY-MM-DD`) hiện chưa chốt trong repo nên ghi theo tuần tương đối (`Tuần 1–14`); PM thay bằng ngày thật của HK1 2026–2027.
> - Cần chọn nhất quán dùng **RACI gốc Task 01** (`04_raci...`) hay **phương án cân bằng tải** (`03` Mục 5.2–5.3) cho `Assignees` và `Start Date`.
> - Trên Project `#11` hiện đang quản lý 8 Issue cấp TH2/Task 03 (`#1`–`#8`); nếu bổ sung thêm 16 gói WBS hoặc đồng bộ Task 02, sử dụng bảng dưới đây.

| Mã WBS | `#Issue` quy ước (tệp `02`/`03`) | `Estimate (E)` (giờ) | `Assignees` (RACI gốc `04_raci...`) | Điều chỉnh đề xuất từ cân bằng tải (`03` Mục 5.3) | `Start Date` (gốc → sau Leveling) | `Target Date` (tương đối) |
| :-: | :-: | ---: | :--- | :--- | :--- | :--- |
| `1.1.1` | `[#Issue-01]` | `30,00` | `ST` *(A)*, `ĐA` *(R)* | Giữ nguyên | Tuần 1 → Tuần 1 | Tuần 3 |
| `1.1.2` | `[#Issue-02]` | `33,00` | `ĐA` *(A/R)*, `TK` *(R)* | Thêm `ST` rà tổng hợp; giảm tải đọc giao `TK` | Tuần 1 → Tuần 1 | Tuần 3 |
| `1.1.3` | `[#Issue-03]` | `23,00` | `ST` *(A)*, `MA` *(R)*, `ĐA` *(R)* | Giữ nguyên | Tuần 1 → Tuần 1 | Tuần 3 |
| `1.2.1` | `[#Issue-04]` | `31,00` | `ĐA` *(A/R)* | Giữ nguyên | Tuần 4 → Tuần 4 | Tuần 6 |
| `1.2.2` | `[#Issue-05]` | `24,00` | `MA` *(A/R)* | Thêm `TK` làm Pair/Backup luồng API/log; `ĐA` rà | Tuần 4 → Tuần 4 | Tuần 6 |
| `1.2.3` | `[#Issue-06]` | `27,00` | `MA` *(A)*, `TT` *(R)* | Giữ nguyên | Tuần 4 → Tuần 4 | Tuần 6 |
| `1.3.1` | `[#Issue-07]` | `20,00` | `MA` *(A/R)*, `TK` *(R)* | Giữ nguyên | Tuần 7 → Tuần 7 | Tuần 10 |
| `1.3.2` | `[#Issue-08]` | `42,00` | `MA` *(A/R)*, `TT` *(R)*, `TK` *(R)* | `TK` pair logger/diff; `TT` UI/QA/autosave | Tuần 7 → Tuần 7 | Tuần 10 |
| `1.3.3` | `[#Issue-09]` | `35,00` | `MA` *(A/R)*, `TK` *(R)* | `ST` + `ĐA` đồng rà chỉ số; `TT` backup hồi quy | Tuần 7 → Tuần 7 | Tuần 10 |
| `1.3.4` | `[#Issue-10]` | `58,00` | `TT` *(A/R)*, `MA` *(R)*, `TK` *(R)* | `MA` backup FE; `ST`/`ĐA` review biểu đồ | Tuần 7 → Tuần 7 | Tuần 10 |
| `1.4.1` | `[#Issue-11]` | `30,00` | `TT` *(A/R)*, `TK` *(R)* | Hỗ trợ nhãn/kịch bản từ `ST`/`ĐA`; kéo **25h lên M3** | Tuần 11 → **Tuần 9** *(sớm hơn)* | Tuần 11–12 |
| `1.4.2` | `[#Issue-12]` | `27,00` | `TT` *(A/R)*, `MA` *(R)*, `TK` *(R)* | Kéo **5h chuẩn bị test lên M3** (còn 22h tại M4) | Tuần 11 → **Tuần 10** *(sớm hơn)* | Tuần 11–12 |
| `1.4.3` | `[#Issue-13]` | `18,00` | `ST` *(A)*, `TT` *(R)*, `ĐA` *(R)* | Giữ nguyên | Tuần 11 → Tuần 11 | Tuần 12 |
| `1.5.1` | `[#Issue-14]` | `28,00` | `ST` *(A)*, `ĐA` *(R)*, `TK` *(R)* | Lập khung sớm **17h tại M3** (còn 11h tại M5) | Tuần 13 → **Tuần 9** *(sớm hơn)* | Tuần 13–14 |
| `1.5.2` | `[#Issue-15]` | `18,00` | `ST` *(A/R)*, `MA` *(R)*, `ĐA` *(R)* | `MA` tập trung demo kỹ thuật | Tuần 13 → Tuần 13 | Tuần 14 |
| `1.5.3` | `[#Issue-16]` | `16,00` | `ST` *(A/R)* | Giữ nguyên | Tuần 13 → Tuần 13 | Tuần 14 |

### 3.2. Bảng theo dõi tình trạng commit `[task03]` của 5 thành viên (`C14`)

*(Kiểm chứng từ `git log origin/nhom09-66httt2` tính đến thời điểm tạo tệp `04`.)*

| STT | Thành viên (`Mã` — MSV) | GitHub Login | Tệp Task 03 phụ trách | Commit hiện có | Có mã `[task03]`? | Hành động khắc phục cần làm |
| :-: | :--- | :--- | :--- | :---: | :---: | :--- |
| 1 | **Nguyễn Sơn Tùng** (`ST` — `2451160848`) | `Stung1406` | `04_checklist_kiem_tra_uoc_luong.md` | *Đang tạo* | *(Sẽ có khi push tệp `04`)* | Chạy bộ lệnh Git chuẩn của PM với `[task03]`. |
| 2 | **Phạm Đức Anh** (`ĐA` — `2451160746`) | `Wayto1303` | `01_co_cau_va_nang_luc_nguon_luc.md` | `f5648ac` | **Chưa** | Cập nhật cấu hình máy + xác nhận lịch/kỹ năng 5 TV và commit mới gắn `[task03]`. |
| 3 | **Nguyễn Thị Minh Anh** (`MA` — `2451160744`) | `minhanh137` | `02_bang_uoc_luong_pert_wbs.md` | `4b5a668` | **Chưa** | Cập nhật đối soát Issue/ghi chú và commit mới gắn `[task03]`. |
| 4 | **Nguyễn Thanh Thúy** (`TT` — `2451160835`) | `thuyst45-pixel` | `05_du_toan_chi_phi_va_ha_tang.md` | `618601e` | **Chưa** | Đối soát lại cấu hình máy/số liệu với `01`/`03` và commit mới gắn `[task03]`. |
| 5 | **Nguyễn Trung Kiên** (`TK` — `2451160800`) | `kienbest` | `03_danh_gia_va_can_bang_nguon_luc.md` | `f7bfcb0` | **Đạt** | Đã đúng chuẩn `docs(nhom09-66httt2): [task03] ...`. |
