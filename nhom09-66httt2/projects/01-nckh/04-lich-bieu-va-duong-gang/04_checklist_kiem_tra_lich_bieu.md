# 04. Checklist Tự Kiểm Tra Lịch Biểu Dự Án (15 Tiêu Chí `S01`–`S15`)

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Sơn Tùng - MSV `2451160848` — Nhóm trưởng / PM (`ST`, GitHub: `Stung1406`)  
> **Tài liệu đối chiếu:** `danhsachnhom.md`, hồ sơ Task 01 (`01-pham-vi-du-an/02`–`04`), hồ sơ Task 02 (`02-github-projects/01`–`03` và [GitHub Project #13](https://github.com/users/Stung1406/projects/13)), hồ sơ Task 03 (`03-uoc-luong-nguon-luc/01`–`05`) và bộ hồ sơ Task 04 (`04-lich-bieu-va-duong-gang/01`–`03`, `images/roadmap_baseline.png`).

---

## 1. Kết Quả Kiểm Tra Chéo Nhất Quán Toàn Bộ Hồ Sơ Task 01 → Task 04

### 1.1. Bảng đối soát số học & kỹ thuật giữa các tệp (`01`, `02`, `03`) và GitHub Project #13

| Hạng mục đối soát | Giá trị chuẩn kiểm chứng | Tình trạng khớp giữa `01`, `02`, `03` & Project `#13` | Ghi chú xử lý / hiệu chỉnh |
| :--- | :--- | :---: | :--- |
| **Phạm vi WBS & Out-of-Scope** | Đủ **16/16 gói WBS Cấp 3** (`1.1.1`–`1.5.3`) ↔ `#9`–`#24`; loại trừ `100%` 5 mục Out-of-Scope & `#25 [CR-01]` | **Khớp 100%** | Kiểm tra tại `01` Mục 2, `02` Mục 1.1, `03` Mục 3.1 và Project `#13`. |
| **Khung thời gian & Công suất** | **91 ngày lịch** (`2026-11-02` → `2027-01-31`); tuần thường `9,00–9,75 h/w`, tuần thi `M4`–`M5` `5,25 h/w`, `Focus Factor = 0,75` | **Khớp 100%** | Kế thừa đúng `01_co_cau...` (Mục 3) & `02_bang_uoc_luong...` (Phần 6.3). |
| **Hiệu chỉnh Effort → Duration** | `1.2.1` (`14d` lõi `17h`), `1.2.2` (`9d` Pair `MA+TK`), `1.4.1` (`13d` san tải `M3+M4`), `1.5.3` (`8d` lõi nghiệm thu `6h` do `ST` chủ trì tuần tự) | **Khớp 100%** | Thống nhất xuyên suốt `01` Mục 1.4, `02` Mục 2.1 & `03` Mục 1 & 3; chênh lệch M1 của `ĐA` (`30h → 22h`) đã giải trình khớp `8h` chuyển sang `TT` tại `03_danh_gia...` Mục 5.2. |
| **Mạng PDM, CPM & Đường găng** | `28` cạnh DAG không vòng/không nút mồ côi; **11 gói găng** ($TF=0$); `1.2.2` có $FF=0 < TF=1$; $T = D_{CP} = 91\text{d}$ | **Khớp 100%** | Đã chuẩn hóa biểu thức cộng $D_{CP} = 2+11+4+14+8+11+14+8+3+8+8 = 91\text{d}$ tại `02` Mục 2.3 và khớp tuyệt đối ngày `Start Date`/`Target Date` trong `03`. |
| **PERT–CPM ($Z$-score) & Nén tiến độ** | $\sum \sigma_{D,i}^2 = 19{,}18$, $\sigma_{CP} = 4{,}38\text{d}$ (cận trên 11 nút $TF=0$; 10 nút Duration-Critical = `4,14d`), $Z = 0{,}00$ ($50{,}00\% < 85\%$); trễ `+7d` tại `1.3.2` (`98d` → `91d`, `0 VNĐ`, PA3 dời xuôi `M3 → M4/M5`); **`3/4` gói rủi ro Cao (`1.3.2`, `1.3.4`, `1.4.2`) nằm trên Đường găng (`TF=0`)**, `1.3.3` là **Cận găng (`TF=1`)** | **Khớp 100%** | Đã tính chính xác không làm tròn trung gian (`1.4.2: 1,93d`), đồng bộ 2 chiều giữa `02_bang_uoc_luong_pert_wbs.md` (Phần 4–5) với `02` (Mục 4) và `03` (Mục 2 & 5). |
| **GitHub Project #13, Milestones & Labels** | 16 Issues `#9`–`#24` khớp Schedule Baseline; 5 Milestones (`2026-11-20`, `12-02`, `01-04`, `01-20`, `01-31`); **11/11 nhãn `critical-path` (`#B60205`)** | **Khớp 100%** | Đã cập nhật trực tiếp qua `gh` CLI và đồng bộ lại `02-github-projects/01`–`03`, kèm ảnh `images/roadmap_baseline.png`. |

---

## 2. Bảng Checklist Tự Kiểm Tra 15 Tiêu Chí (`S01`–`S15`)

### Nhóm A — Quy đổi Duration và Mạng phụ thuộc
- [x] **S01.** 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi Effort $\rightarrow$ Duration và bảng CPM; không chứa Out-of-Scope.
  - *Minh chứng / Vị trí đối chiếu:* `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 2 & 2.1) và `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2.1) liệt kê đầy đủ **16/16 gói WBS Cấp 3 (`1.1.1`–`1.5.3`)** tương ứng 16 Issues `#9`–`#24`; loại trừ hoàn toàn 5 mục Out-of-Scope (`0 VNĐ`, `0,00h`) và Issue `#25 [CR-01]`.
- [x] **S02.** Công thức quy đổi Effort $E$ (Task 03) sang Duration sử dụng quỹ giờ khả dụng thực tế (không chia cho 8h/ngày toàn thời gian).
  - *Minh chứng / Vị trí đối chiếu:* `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.1–1.4) áp dụng công thức $D_{\text{tuần}} = E / \sum \text{Avail/tuần}$ và $D_{\text{ngày}} = \lceil D_{\text{tuần}} \times 7 \rceil$ dựa trên `Focus Factor = 0,75` (`9,00–9,75 h/tuần` tuần thường, `5,25 h/tuần` tuần thi), có giải trình nhất quán 4 gói hiệu chỉnh (`1.2.1`, `1.2.2`, `1.4.1`, `1.5.3`).
- [x] **S03.** Đã tính đến ảnh hưởng của lịch thi/tuần bận khi quy đổi Duration và xếp lịch.
  - *Minh chứng / Vị trí đối chiếu:* `01` (Mục 1.3–1.4 & Mục 3.2), `02` (Mục 4.1) và `03` (Mục 5.2) đều áp dụng công suất tuần ôn/thi `M4`–`M5` trung bình `5,25 h/tuần/người` cho 6 gói `1.4.1`–`1.5.3` (cụ thể `1.4.2`: `27h / 15,75 h/w = 12d`; `1.5.3`: lõi `6h / 5,25 h/w = 8d`).
- [x] **S04.** Mọi quan hệ phụ thuộc (FS/SS/FF/SF, Lead/Lag) đều có giải trình lý do kỹ thuật hợp lý; mạng là DAG (không có vòng lặp, không có nút mồ côi).
  - *Minh chứng / Vị trí đối chiếu:* `01` (Mục 2) giải trình chi tiết lý do kỹ thuật cho **28 quan hệ PDM** (`FS`, `SS+`, `FF+`, `FS-`) nối 16 gói; Mục 3.1 chỉ ra một thứ tự topo đầy đủ từ `1.1.1` (nút đầu duy nhất) đến `1.5.3` (nút cuối duy nhất), xác nhận mạng là DAG và không có nút mồ côi.

### Nhóm B — Độ chính xác của CPM và PERT–CPM
- [x] **S05.** Duyệt xuôi ($ES, EF$) tính đúng 100% cho toàn bộ các gói công việc.
  - *Minh chứng / Vị trí đối chiếu:* `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 1.2 & Bảng 2.1): tính đúng $\Delta_{ij}$ cho toàn bộ 28 cạnh (`FS`, `SS`, `FF`), cho $ES_{1.1.1}=0$ đến $EF_{1.5.3} = 91$ ngày ($T_{\text{dự án}} = 91$ ngày lịch).
- [x] **S06.** Duyệt ngược ($LS, LF$) tính đúng 100% cho toàn bộ các gói công việc.
  - *Minh chứng / Vị trí đối chiếu:* `02_mang_cong_viec_va_duong_gang_cpm.md` (Bảng 2.1): khởi tạo $LF_{1.5.3} = 91$ và duyệt ngược chuẩn xác về $LS_{1.1.1} = 0$ qua mọi nhánh rẽ (`1.2.1`–`1.2.3`, `1.3.2`–`1.3.4`, `1.4.1`–`1.5.2`).
- [x] **S07.** Tính đúng Total Float và Free Float ($FF_i \le TF_i$ ở mọi gói).
  - *Minh chứng / Vị trí đối chiếu:* `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2.1 & 2.2): toàn bộ 16/16 dòng thỏa $0 \le FF_i \le TF_i$, trong đó chứng minh rõ gói `1.2.2` có $TF = 1,\; FF = 0 < TF$ (nếu trễ 1 ngày sẽ đẩy ngay $ES$ của `1.2.3`), còn `1.2.3`, `1.3.3` có $TF=FF=1$ và `1.4.1`, `1.5.1` có $TF=FF=2$.
- [x] **S08.** Xác định đúng chuỗi Đường găng ($TF = 0$) liên tục từ đầu đến cuối dự án và tô nổi bật trên sơ đồ Mermaid PDM.
  - *Minh chứng / Vị trí đối chiếu:* `02` (Mục 2.3 & Mục 3): xác định chính xác chuỗi **11 gói găng** (`1.1.1 -> 1.1.2 -> 1.1.3 -> 1.2.1 -> 1.3.1 -> 1.3.2 -> 1.3.4 -> 1.4.2 -> 1.4.3 -> 1.5.2 -> 1.5.3`) với tổng thời lượng $D_{CP} = 91$ ngày và tô đỏ nổi bật bằng `classDef crit` + `linkStyle` trên biểu đồ Mermaid `flowchart LR`.
- [x] **S09.** Tính đúng $D_{CP}$, $\sigma_{CP} = \sqrt{\sum \sigma_{D,i}^2}$ và xác suất hoàn thành đúng hạn $P(X \le T)$ qua $Z$-score.
  - *Minh chứng / Vị trí đối chiếu:* `02` (Mục 4.1–4.3): quy đổi đầy đủ $\sigma_{D,i}$ sang ngày lịch cho 11 gói găng (không làm tròn trung gian, `1.4.2 = 1,93d`), tính $\sum \sigma_{D,i}^2 = 19{,}18 \implies \sigma_{CP} = 4{,}38\text{ ngày}$ (cận trên bảo thủ 11 nút $TF=0$; 10 nút Duration-Critical = `4,14d`); với $T_{\text{mục tiêu}} = 91\text{ ngày}$ được $Z = 0{,}00 \implies P(X \le 91) = 50{,}00\% < 85\%$, chỉ rõ nhu cầu nén tiến độ và điểm nóng `1.3.2` ($\sigma_E = 6{,}00$h).

### Nhóm C — Biểu đồ Gantt và Nén tiến độ
- [x] **S10.** Biểu đồ Gantt (Mermaid) khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM.
  - *Minh chứng / Vị trí đối chiếu:* `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 1): biểu đồ Mermaid `gantt` chia đủ 5 `section` Milestone, khớp 100% ngày bắt đầu `2026-11-02` → `2027-01-24`, thời lượng (`12d, 13d, 6d...`) và đánh dấu `crit` đúng 11 gói găng từ bảng CPM ở `02`.
- [x] **S11.** Phương án nén tiến độ (Fast Tracking & Crashing) tác động đúng vào gói trên đường găng, có phân tích rủi ro rework, tải nguồn lực và kiểm tra đường găng mới.
  - *Minh chứng / Vị trí đối chiếu:* `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 2.1–2.3 & Mục 5.1): mô phỏng `1.3.2` ($\sigma_E = 6{,}00$h) trễ `+7d` (`98d`), phân tích 3 phương án (Fast Tracking `94d`, Crashing `94d`, Kết hợp PA3 chốt khuyến nghị `91d` với `0 VNĐ`, trích `11,00h` quỹ dự phòng `69,00h`), kiểm tra xuất hiện đường găng mới (`1.4.1`, `1.5.1`) và kiểm chứng `Utilization <= 100%` tại mọi milestone trên duy nhất Baseline sau cân bằng (`ĐA = 88,29%`, `ST = 85,59%`, dời xuôi `M3 → M4/M5`).
- [x] **S12.** Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp với các mốc Milestone.
  - *Minh chứng / Vị trí đối chiếu:* `03` (Mục 3.1–3.2): toàn bộ Schedule Baseline gói gọn trong **3 tháng (`2026-11-02` → `2027-01-31`, 91 ngày)**; 5 `Milestone Due Date` (`2026-11-20`, `2026-12-02`, `2027-01-04`, `2027-01-20`, `2027-01-31`) khớp chính xác $EF$ gói cuối mỗi giai đoạn.

### Nhóm D — Đồng bộ GitHub Projects và Kỷ luật Git
- [x] **S13.** 100% Issues trên GitHub Projects khớp `Start Date`, `Target Date` với Schedule Baseline; các gói găng đã gắn label `critical-path`; có ảnh `images/roadmap_baseline.png`.
  - *Minh chứng / Vị trí đối chiếu:* Đã đồng bộ trực tiếp lên [GitHub Project #13](https://github.com/users/Stung1406/projects/13) (`gh project item-list 13` xác nhận đủ 16/16 Issues `#9`–`#24` khớp `Start Date`/`Target Date` trong `03` Mục 3.1 và thứ tự `1.1.1` → `1.5.3`), 5 Milestones khớp `Due Date`, đúng 11/11 Issues đường găng mang nhãn `critical-path` (`#B60205`), và ảnh thật `images/roadmap_baseline.png` (`220.789` bytes, chế độ Quarter thấy đủ `1.1.1`–`1.5.3` từ `2026-11-02` đến `2027-01-31`) đã được nhúng vào `03` Mục 4.1.
- [x] **S14.** 100% thành viên tự tham gia xây dựng/rá soát phần lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]` từ tài khoản GitHub cá nhân.
  - *Minh chứng / Vị trí đối chiếu:* Mục 3.1 bên dưới tổng hợp minh chứng rà soát cá nhân và **5/5 commit `[task04]`** từ tài khoản cá nhân trên `refs/heads/nhom09-66httt2` (`Wayto1303`, `minhanh137`, `kienbest`, `thuyst45-pixel`, `Stung1406`).
- [x] **S15.** Không commit vào `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác.
  - *Minh chứng / Vị trí đối chiếu:* Kiểm tra `git status --short` và `git diff --name-only` trước khi push xác nhận 100% thay đổi nằm trong `nhom09-66httt2/`, không commit lên `main`, không chỉnh sửa `README.md`, `.gitignore`, `_template_nhom/`, và không có tệp rác hay secret.

---

## 3. Kiểm Tra Kỷ Luật Git (`S14`–`S15`) & Tự Rà Soát Lịch Biểu PM (`ST`)

### 3.1. Bảng tổng hợp commit `[task04]` của 5/5 thành viên (`git log refs/heads/nhom09-66httt2`)

| STT | Thành viên (`Mã` — MSV) | GitHub Login | Phần việc & rà soát lịch biểu | Commit `[task04]` xác thực | Trạng thái (`S14`) |
| :-: | :--- | :--- | :--- | :---: | :---: |
| 1 | **Phạm Đức Anh** (`ĐA` — `2451160746`) | `Wayto1303` | Lập `01_quan_he_phu_thuoc_va_thoi_luong.md` & rà soát lịch BA (`01` Mục 3.2) | `98c3e61` | **Đạt** |
| 2 | **Nguyễn Thị Minh Anh** (`MA` — `2451160744`) | `minhanh137` | Lập `02_mang_cong_viec_va_duong_gang_cpm.md`, rà soát lịch Tech Lead (`02` Mục 5) & đồng bộ cảnh báo 4 gói rủi ro Cao PERT–CPM | `0e7987c`, `99a9956` | **Đạt** |
| 3 | **Nguyễn Trung Kiên** (`TK` — `2451160800`) | `kienbest` | Lập `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 1–4) & rà soát lịch Dev/QA (`03` Mục 4.2) | `e54596b` | **Đạt** |
| 4 | **Nguyễn Thanh Thúy** (`TT` — `2451160835`) | `thuyst45-pixel` | Bổ sung `03` (Mục 5–6), rà soát chi phí/QA tuần thi, gắn nhãn `critical-path` trên 11 Issues & đồng bộ mức cảnh báo PERT cho `1.3.4`, `1.4.2` | `5c2639d`, `8cc4359` | **Đạt** |
| 5 | **Nguyễn Sơn Tùng** (`ST` — `2451160848`) | `Stung1406` | Đồng bộ Project `#13` + 5 Milestones, chụp `images/roadmap_baseline.png`, hiệu chỉnh nhất quán `03` & `02-github-projects/`, lập `04_checklist_kiem_tra_lich_bieu.md` & rà soát lịch PM | `9936853`, `a99b4a8`, `e5db2c3` | **Đạt** |

### 3.2. Tự rà soát phần lịch biểu cá nhân của Nhóm trưởng / PM (`ST`)

| Mã WBS | Issue / Vai trò | Nhóm CPM | Khung lịch Baseline | Công suất & kiểm soát của `ST` |
| :-: | :---: | :---: | :---: | :--- |
| `1.1.1` | `#11` (`A`) | **Găng (`TF=0`)** | `2026-11-02 → 2026-11-13` ($D=12\text{d}$) | Phê duyệt Scope Baseline và khởi tạo Project `#13` đúng hạn đầu dự án (`9,00 h/tuần`). |
| `1.1.3` | `#12` (`A`) | **Găng (`TF=0`)** | `2026-11-15 → 2026-11-20` ($D=6\text{d}$) | Nghiệm thu bộ tiêu chí/chỉ số quá trình cùng `MA` & `ĐA`, chốt đúng hạn Milestone `GĐ1` (`2026-11-20`). |
| `1.4.3` | `#22` (`A`) | **Găng (`TF=0`)** | `2027-01-13 → 2027-01-20` ($D=8\text{d}$) | Tuần thi `M4` (`5,25 h/tuần`): rà soát và duyệt kết quả thực nghiệm đúng hạn `GĐ4` (`2027-01-20`). |
| `1.5.1` | `#14` (`A`) | Ngoài găng (`TF=2`) | `2027-01-09 → 2027-01-21` ($D=13\text{d}$) | Tuần thi `M5`: giữ vai trò `A` biên tập/duyệt báo cáo `baocao_doan.pdf`, xong trước `1.5.3` ít nhất `2` ngày. |
| `1.5.2` | `#9` (`A/R`) | **Găng (`TF=0`)** | `2027-01-16 → 2027-01-23` ($D=8\text{d}$) | Chạy gối đầu `FS - 5d` từ `1.4.3`, chủ trì thiết kế slide `PowerPoint` & tổng duyệt kịch bản demo `OBS Studio`. |
| `1.5.3` | `#10` (`A/R`) | **Găng (`TF=0`)** | `2027-01-24 → 2027-01-31` ($D=8\text{d}$) | Phần lõi nghiệm thu & kiểm tra chéo `6,00h` (`ST` tổng duyệt `2,5h` + rà soát chéo tuần tự `3,5h`, công suất `5,25 h/w -> 8d`): kiểm tra kỷ luật Git & nộp bài đúng hạn `2027-01-31`. |

- **Kiểm tra Utilization của `ST` (khớp 100% `03_danh_gia_va_can_bang_nguon_luc.md` Mục 5.2):**
  - **Baseline sau cân bằng (`03` Mục 5.2):** tổng `90,00 / 111,00h = 81,08%` (`<= 100%` tại mọi milestone: `M1: 66,67% [18/27]`, `M2: 74,07% [20/27]`, `M3: 97,22% [35/36]`, `M4: 76,19% [8/10,5]`, `M5: 85,71% [9/10,5]`).
  - **Khả thi Crashing `+5,00h` cho `1.4.1` (Phương án 3 tại `03` Mục 2.2 & 5.1):** trích từ quỹ dự phòng `69,00h` kết hợp **dời xuôi thời gian `4,00h`** biên tập tài liệu/checklist không găng (`1.5.1`, `TF=2`) từ `M3` sang `M4 (+2,50h)` và `M5 (+1,50h)` (tuyệt đối không chuyển ngược về `M2` đã kết thúc), giữ đúng ngưỡng `<= 100%` tại mọi milestone (`M3: 36/36 = 100,00%`, `M4: 10,5/10,5 = 100,00%`, `M5: 10,5/10,5 = 100,00%`), tổng toàn kỳ **`95,00 / 111,00h = 85,59% <= 100%`**.
