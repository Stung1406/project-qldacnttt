# 03. Biểu đồ Gantt và Tối ưu Tiến độ

> **Dự án:** Dự án 01 - Nghiên cứu khoa học (NCKH)  
> **Nhóm:** `nhom09-66httt2`  
> **Người lập:** Nguyễn Trung Kiên - MSV `2451160800` - Dev/QA (`TK`, GitHub `kienbest`)  
> **Baseline:** `2026-11-02` → `2027-01-31`, 91 ngày lịch

---

## 1. Mục 1 - Biểu đồ Gantt chuẩn hóa

Biểu đồ Gantt dưới đây chia theo 5 Milestone `GĐ1`–`GĐ5`. Các gói đánh dấu `crit` là 11 gói thuộc đường găng (`TF = 0`) đã chốt trong bảng CPM.

```mermaid
gantt
    title Schedule Baseline NCKH - 2026-11-02 đến 2027-01-31
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section GĐ1 - 1.1 Khởi tạo và Nghiên cứu
    1.1.1 Xác định mục tiêu - phạm vi và lập KH :crit, w111, 2026-11-02, 12d
    1.1.2 Nghiên cứu tổng quan tài liệu :crit, w112, 2026-11-04, 13d
    1.1.3 Xây dựng bộ tiêu chí và chỉ số :crit, w113, 2026-11-15, 6d

    section GĐ2 - 1.2 Phân tích và Thiết kế
    1.2.1 Khảo sát nhu cầu và đặc tả SRS :crit, w121, 2026-11-19, 14d
    1.2.2 Thiết kế kiến trúc và luồng dữ liệu :w122, 2026-11-19, 9d
    1.2.3 Thiết kế CSDL ERD và UI-UX Dashboard :w123, 2026-11-22, 10d

    section GĐ3 - 1.3 Xây dựng Prototype
    1.3.1 Thiết lập môi trường và khung dự án :crit, w131, 2026-12-03, 8d
    1.3.2 Module thu thập dấu vết bài làm và AI :crit, w132, 2026-12-11, 11d
    1.3.3 Module phân tích và tính toán chỉ số :w133, 2026-12-13, 13d
    1.3.4 Dashboard cho giảng viên :crit, w134, 2026-12-22, 14d

    section GĐ4 - 1.4 Kiểm thử và Đánh giá
    1.4.1 Dữ liệu mẫu và kịch bản kiểm thử :w141, 2026-12-21, 13d
    1.4.2 Kiểm thử - đo lường và hiệu chỉnh :crit, w142, 2027-01-05, 12d
    1.4.3 Phân tích kết quả thực nghiệm :crit, w143, 2027-01-13, 8d

    section GĐ5 - 1.5 Tổng kết và Bàn giao
    1.5.1 Viết báo cáo tổng kết NCKH :w151, 2027-01-09, 13d
    1.5.2 Chuẩn bị slide và kịch bản demo :crit, w152, 2027-01-16, 8d
    1.5.3 Nghiệm thu nội bộ và nộp bài :crit, w153, 2027-01-24, 8d
```

Danh sách gói găng được đánh dấu `crit`: `1.1.1`, `1.1.2`, `1.1.3`, `1.2.1`, `1.3.1`, `1.3.2`, `1.3.4`, `1.4.2`, `1.4.3`, `1.5.2`, `1.5.3`.

## 2. Mục 2 - Bài toán giả lập nén tiến độ (Schedule Compression Scenario)

### 2.1. Tình huống giả định

Gói kỹ thuật có $\sigma_E$ lớn nhất trên đường găng là **`1.3.2`**, $\sigma_E = 6{,}00\text{h}$, bị trễ `+7 ngày`: Duration thực tế tăng từ `11` lên `18` ngày. Khi đó tổng thời lượng dự án vọt từ `91` ngày lên **`98` ngày**, kết thúc vào **`2027-02-07`**, vượt hạn chót `2027-01-31` **7 ngày**.

### 2.2. Ba phương án nén tiến độ

#### Phương án 1 - Fast Tracking

- Thay đổi quan hệ `1.3.2 -> 1.3.4` thành `FS - 4d`: FE dựng giao diện theo API Contract/Mock Data.
- Thay đổi quan hệ `1.3.2 -> 1.4.1` thành `FS - 4d`: chốt JSON schema và seed sớm.
- Hai lead cùng lúc rút `-4 ngày`, đưa dự án từ `98` ngày về `94` ngày.
- Chi phí: `0 VNĐ`.
- Rủi ro: rework UI và/schema nếu endpoint Logger thay đổi.
- **Kiểm soát riêng:** nếu chỉ Fast Tracking `1.3.2 -> 1.3.4`, dự án chỉ giảm còn `96` ngày vì nhánh `1.4.1` lập tức trở thành đường găng mới, nên quan hệ `1.3.2 -> 1.4.1 (FS - 4d)` phải đi cùng để đạt `94` ngày.

#### Phương án 2 - Crashing

- Giữ nguyên quan hệ PDM cơ sở và tận dụng phần dư tải ở M3 trong Task 03.
- Điều động `ĐA` vào `1.3.4` để rút `-3d`.
- Điều động `ĐA`/`ST` hỗ trợ bug-log `1.4.2` để rút `-3d`.
- Điều động `TT`/`TK` hỗ trợ quay demo `1.5.2` để rút `-2d`.
- Do tối đa số nhánh bị tác động, chỉ rút tối đa `-4 ngày`: dự án giảm từ `98` ngày xuống `94` ngày, bởi nhánh song song `1.4.1` và `1.5.1` trở thành đường găng mới.
- Chi phí tiền mặt: `0 VNĐ`; cần kiểm tra chặt Utilization `<= 100%` trong các tuần thi M4–M5.

#### Phương án 3 - Kết hợp Fast Tracking + Crashing có kiểm soát (Chốt khuyến nghị duy nhất)

- **Bước 1 — Fast Tracking (`-4 ngày`, `98d → 94d`, `0 VNĐ`):** Áp dụng `1.3.2 -> 1.3.4 (FS - 4d)` và `1.3.2 -> 1.4.1 (FS - 4d)` dựa trên API Contract, Mock Data và JSON schema/seed đã đóng băng sớm.
- **Bước 2 — Crashing nội bộ đúng điểm hội tụ trên duy nhất Baseline sau cân bằng (`03_danh_gia_va_can_bang_nguon_luc.md` Mục 5.2, trích chính thức `11,00 / 69,00h` từ Quỹ dự phòng 15% Task 03, tổng nỗ lực triển khai `471,00h < 529,00h < 577,50h`, tuyệt đối không dời ngược thời gian về M2 đã kết thúc):**
  - **`ĐA` hỗ trợ UI copywriting/nhãn tiếng Việt/UAT ở `1.3.4` (`+6,00h`, nâng tốc độ `1.3.4` từ `29,25 → 38,25 h/tuần`, rút `14d → 11d`):** dời xuôi thời gian `3,00h` biên tập Chương 3 không găng (`1.5.1`, `TF=2`) từ `M3` sang `M4` (`+2,00h`) và `M5` (`+1,00h`) → tải `ĐA` đạt `M3: 36/36 = 100,00%`, `M4: 10/10,5 = 95,24%`, `M5: 10/10,5 = 95,24%`, toàn kỳ **`98,00 / 111,00 = 88,29% <= 100%`**.
  - **`ST` viết test script & xác thực dữ liệu ở `1.4.1` (`+5,00h`, nâng tốc độ hiệu dụng `1.4.1` từ `15,00 → 19,50 h/tuần`, rút `13d → 11d`):** dời xuôi thời gian `4,00h` biên tập tài liệu/checklist không găng (`1.5.1`, `TF=2`) từ `M3` sang `M4` (`+2,50h`) và `M5` (`+1,50h`) → tải `ST` đạt `M3: 36/36 = 100,00%`, `M4: 10,5/10,5 = 100,00%`, `M5: 10,5/10,5 = 100,00%`, toàn kỳ **`95,00 / 111,00 = 85,59% <= 100%`**.
- **Kết quả kiểm tra:** Tổng thời lượng kéo từ `98` ngày về đúng **`91` ngày** (`2027-01-31`); tải toàn nhóm đạt `M3: 186/189 (98,41%)`, `M4: 49,5/52,5 (94,29%)`, `M5: 47,5/52,5 (90,48%)`, toàn kỳ `471/577,5 (81,56%)` (**100% thành viên & 100% milestone `<= 100%`**).
- Xuất hiện **2 đường găng song song** qua `1.3.4` và `1.4.1`; chi phí tiền mặt vẫn **`0 VNĐ`**.
- Các mốc nén được kiểm soát bằng API Contract, Mock Data, JSON schema/seed đóng băng sớm và test script cuối.

### 2.3. Bảng so sánh 6 cột

| Phương án | Hành động chính | Thay đổi quan hệ/gói | Thời lượng sau nén | Chi phí | Rủi ro & điều kiện kiểm soát |
|---|---|---|---:|---:|---|
| Baseline có sự cố | `1.3.2` trễ `+7d` | `1.3.2`: `11 -> 18d` | `98d`; kết thúc `2027-02-07` | `0 VNĐ` *(trễ tiến độ)* | Vượt hạn chót `7d` |
| 1 - Fast Tracking | Lead FE/API & seed/dataset | `1.3.2 -> 1.3.4`: `FS - 4d`; `1.3.2 -> 1.4.1`: `FS - 4d` | `94d`; kết thúc `2027-02-03` | `0 VNĐ` | Rework UI/schema khi endpoint Logger đổi; chỉ lead `1.3.4` riêng còn `96d` |
| 2 - Crashing | Điều động nguồn lực M3 sang gói hội tụ | `1.3.4 -3d`; `1.4.2 -3d`; `1.5.2 -2d` | Tối đa `94d`; kết thúc `2027-02-03` | `0 VNĐ` | Nhánh `1.4.1`/`1.5.1` trở thành đường găng mới; áp lực Utilization M4–M5 |
| **3 - Fast Tracking + Crashing (chốt khuyến nghị)** | Lead hai nhánh + Crashing nội bộ (`+11h` trích quỹ dự phòng `69h`, dời xuôi `M3 → M4/M5`) | `1.3.4: 14 -> 11d`; `1.4.1: 13 -> 11d` | **`91d`; kết thúc `2027-01-31`** | **`0 VNĐ`** | Sau cân bằng: `ĐA = 88,29%`, `ST = 85,59%`, mọi milestone `<= 100%`; xuất hiện 2 đường găng song song qua `1.3.4` & `1.4.1` |

## 3. Mục 3 - Schedule Baseline chốt cuối

### 3.1. Bảng 16 gói WBS

| Mã WBS | Issue | Milestone | Estimate (h) | Duration (ngày) | Start Date | Target Date | Đường găng (TF=0) | Hạn Milestone |
|---|---:|---|---:|---:|---|---|:---:|---|
| `1.1.1` | `#11` | GĐ1 - 1.1 Khởi tạo & Nghiên cứu | 30,00 | 12 | 2026-11-02 | 2026-11-13 | Có | 2026-11-20 |
| `1.1.2` | `#24` | GĐ1 - 1.1 Khởi tạo & Nghiên cứu | 33,00 | 13 | 2026-11-04 | 2026-11-16 | Có | 2026-11-20 |
| `1.1.3` | `#12` | GĐ1 - 1.1 Khởi tạo & Nghiên cứu | 23,00 | 6 | 2026-11-15 | 2026-11-20 | Có | 2026-11-20 |
| `1.2.1` | `#13` | GĐ2 - 1.2 Phân tích & Thiết kế | 31,00 | 14 | 2026-11-19 | 2026-12-02 | Có | 2026-12-02 |
| `1.2.2` | `#15` | GĐ2 - 1.2 Phân tích & Thiết kế | 24,00 | 9 | 2026-11-19 | 2026-11-27 | Không (`TF=1, FF=0`) | 2026-12-02 |
| `1.2.3` | `#19` | GĐ2 - 1.2 Phân tích & Thiết kế | 27,00 | 10 | 2026-11-22 | 2026-12-01 | Không (`TF=1`) | 2026-12-02 |
| `1.3.1` | `#16` | GĐ3 - 1.3 Xây dựng Prototype | 20,00 | 8 | 2026-12-03 | 2026-12-10 | Có | 2027-01-04 |
| `1.3.2` | `#17` | GĐ3 - 1.3 Xây dựng Prototype | 42,00 | 11 | 2026-12-11 | 2026-12-21 | Có | 2027-01-04 |
| `1.3.3` | `#18` | GĐ3 - 1.3 Xây dựng Prototype | 35,00 | 13 | 2026-12-13 | 2026-12-25 | Không (`TF=1`) | 2027-01-04 |
| `1.3.4` | `#20` | GĐ3 - 1.3 Xây dựng Prototype | 58,00 | 14 | 2026-12-22 | 2027-01-04 | Có | 2027-01-04 |
| `1.4.1` | `#23` | GĐ4 - 1.4 Kiểm thử & Đánh giá | 30,00 | 13 | 2026-12-21 | 2027-01-02 | Không (`TF=2`) | 2027-01-20 |
| `1.4.2` | `#21` | GĐ4 - 1.4 Kiểm thử & Đánh giá | 27,00 | 12 | 2027-01-05 | 2027-01-16 | Có | 2027-01-20 |
| `1.4.3` | `#22` | GĐ4 - 1.4 Kiểm thử & Đánh giá | 18,00 | 8 | 2027-01-13 | 2027-01-20 | Có | 2027-01-20 |
| `1.5.1` | `#14` | GĐ5 - 1.5 Tổng kết & Bàn giao | 28,00 | 13 | 2027-01-09 | 2027-01-21 | Không (`TF=2`) | 2027-01-31 |
| `1.5.2` | `#9` | GĐ5 - 1.5 Tổng kết & Bàn giao | 18,00 | 8 | 2027-01-16 | 2027-01-23 | Có | 2027-01-31 |
| `1.5.3` | `#10` | GĐ5 - 1.5 Tổng kết & Bàn giao | 16,00 | 8 | 2027-01-24 | 2027-01-31 | Có | 2027-01-31 |

### 3.2. Due Date 5 Milestone

| Milestone | Due Date |
|---|---|
| GĐ1 - 1.1 Khởi tạo & Nghiên cứu | 2026-11-20 |
| GĐ2 - 1.2 Phân tích & Thiết kế | 2026-12-02 |
| GĐ3 - 1.3 Xây dựng Prototype | 2027-01-04 |
| GĐ4 - 1.4 Kiểm thử & Đánh giá | 2027-01-20 |
| GĐ5 - 1.5 Tổng kết & Bàn giao | 2027-01-31 |

## 4. Mục 4 - Đồng bộ Roadmap và Tự rà soát lịch Dev/QA (`TK`)

### 4.1. Ảnh minh họa Roadmap

![GitHub Projects Roadmap Baseline](images/roadmap_baseline.png)

> **Xác nhận đồng bộ (Nhịp 3 — `Stung1406`):** Đã đồng bộ đủ 16 gói WBS (`#9`–`#24`), 5 Milestones (`#1`–`#5`: `2026-11-20`, `2026-12-02`, `2027-01-04`, `2027-01-20`, `2027-01-31`) và gắn đủ 11/11 nhãn đỏ `critical-path` (`#B60205`) trên [GitHub Project #13 (Roadmap View — Quarter)](https://github.com/users/Stung1406/projects/13/views/3); ảnh chụp thực tế lưu tại `images/roadmap_baseline.png`.

### 4.2. Tự rà soát phần lịch biểu của Dev/QA (`TK`)

| Mã WBS | Vai trò/Issue | Khung lịch | Nhóm CPM | Đối chiếu & điểm kiểm soát |
|---|---|---|---|---|
| `1.1.2` | R - `#24` | `2026-11-04` → `2026-11-16` | Găng (`TF=0`) | Cùng `ĐA` tổng hợp tài liệu; chốt câu hỏi nghiên cứu sau 2 ngày để `1.1.3` nhận đầu vào và không làm trượt nhánh găng. |
| `1.3.1` | R - `#16` | `2026-12-03` → `2026-12-10` | Găng (`TF=0`) | Pair với `MA`; setup khung `React 18 + FastAPI + SQLite 3` đúng checklist, không trễ cổng `2026-12-10` vì gói là predecessor trực tiếp của `1.3.2`. |
| `1.3.3` | R - `#18` | `2026-12-13` → `2026-12-25` | Cận găng (`TF=1`) | Pair `MA–TK` triển khai service; dùng schema giao cho `1.3.4` sớm 5 ngày; kiểm tra test case biên để không làm rơi TF còn `1` ngày. |
| `1.4.1` | R - `#23` | `2026-12-21` → `2027-01-02` | Không găng (`TF=2`) | Cùng `TT` quản lý dataset và kịch bản 25 phiên; duy trì lead `FS - 1d` với `1.3.2`, đồng thời kiểm tra seed JSON/SQLite trước khi `1.4.2` khởi động (`2027-01-05`). |
| `1.5.1` | R - `#14` | `2027-01-09` → `2027-01-21` | Không găng (`TF=2`) | Cung cấp bằng chứng kỹ thuật, log test và kết quả đo lường cho `ĐA`; không tự kết luận phần học thuật; bảo đảm báo cáo hoàn tất trước `1.5.3` ngày `2027-01-31`. |

Kết luận rà soát: TK không có milestone nào vượt `100%` sau cân bằng nguồn lực; trong gói `1.3.3` cần giữ danh mục test và schema đồng bộ, tại `1.4.1` cần phối hợp chặt với TT, và tại `1.5.1` cung cấp bằng chứng kỹ thuật để tránh trễ hội tụ cuối.

---

## 5. Mục 5 - Rà Soát Tác Động Chi Phí, Rủi Ro QA & Lịch Tuần Thi Của `TT`

> **Người phụ trách rà soát:** Nguyễn Thanh Thúy — MSV `2451160835` — Dev/QA (`TT`, GitHub: `thuyst45-pixel`)

### 5.1. Đối chiếu tác động chi phí khi nén tiến độ với `05_du_toan_chi_phi_va_ha_tang.md`

- **Giữ nguyên chi phí tiền mặt trực tiếp `0 VNĐ`:** Theo `05_du_toan_chi_phi_va_ha_tang.md` (Mục 3.1), Phương án Tối ưu chi phí (Baseline) có tổng chi phí trực tiếp bằng **`0 VNĐ`** trên 05 laptop cá nhân (`460,00` giờ máy cơ sở / `529,00` giờ gồm `15%` dự phòng) và bộ công nghệ mã nguồn mở cố định (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`, `Python 3.11 + FastAPI + pydantic + pandas + difflib`, `SQLite 3`, `Pytest + Vitest + Postman`, `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON`).
- **Tác động của Phương án 3 (Fast Tracking + Crashing nội bộ):**
  - *Fast Tracking* (`1.3.2 -> 1.3.4` và `1.3.2 -> 1.4.1` đều dùng `FS - 4d`): Sử dụng Mock Data, API Contract và JSON schema/seed đóng băng sớm trên `localhost`, không phát sinh công cụ mới hay chi phí tiền mặt (`0 VNĐ`).
  - *Crashing nội bộ* (`ĐA` hỗ trợ `1.3.4` thêm `+6,00h`, `ST` hỗ trợ `1.4.1` thêm `+5,00h`, trích chính thức **`11,00 / 69,00h`** từ Quỹ dự phòng rủi ro 15% Task 03): Không thuê ngoài và không làm thay đổi dự toán tiền mặt (`0 VNĐ`; nhân công quy đổi vẫn tính trên đơn giá giả định phi tiền mặt). Kiểm chứng tính khả thi `Utilization <= 100%` trên **duy nhất Baseline sau cân bằng (`03_danh_gia_va_can_bang_nguon_luc.md` Mục 5.2)** bằng cách **dời xuôi thời gian** phần việc không găng (`1.5.1`, `TF=2`) từ `M3` sang `M4`/`M5` (không điều chuyển ngược về `M2` đã kết thúc):
    - **`ĐA`:** dời xuôi `3,00h` từ `M3` sang `M4 (+2,00h)` và `M5 (+1,00h)` → `M3 = 36/36 (100,00%)`, `M4 = 10/10,5 (95,24%)`, `M5 = 10/10,5 (95,24%)`, toàn kỳ **`98,00 / 111,00 = 88,29% <= 100%`**.
    - **`ST`:** dời xuôi `4,00h` từ `M3` sang `M4 (+2,50h)` và `M5 (+1,50h)` → `M3 = 36/36 (100,00%)`, `M4 = 10,5/10,5 (100,00%)`, `M5 = 10,5/10,5 (100,00%)`, toàn kỳ **`95,00 / 111,00 = 85,59% <= 100%`**.
  - *Kiểm soát quota AI khi chạy QA gấp:* Trong giai đoạn `1.4.1`–`1.4.2`, hệ thống đặt mặc định **`AI_MODE=replay`** (`Replay Log JSON`) để chạy hồi quy `Pytest`/`Vitest`/`Postman` không chạm ngưỡng `10` RPM / `250.000` TPM / `250–500` RPD của `Gemini API Free Tier` (chỉ gọi live khi xác minh các ca cuối), bảo đảm chi phí trực tiếp vẫn là **`0 VNĐ`**.

### 5.2. Rà soát 05 gói công việc trọng tâm của `TT` & kiểm soát lịch tuần thi (`M4`–`M5`)

| Mã WBS | Issue / Vai trò | $E$ (h) | $D$ (d) | Nhóm CPM | Khung lịch Baseline | Đánh giá rủi ro QA, tuần thi & biện pháp kiểm soát của `TT` |
| :-: | :---: | ---: | ---: | :---: | :---: | :--- |
| `1.2.3` | `#19` (`R`) | 27,00 | 10 | Cận găng (`TF=1, FF=1`) | `2026-11-22 → 2026-12-01` | Vẽ ERD `SQLite 3` (`Draw.io`) và wireframe Dashboard (`Figma Free`) từ `1.2.2` (`SS + 3d`); chỉ có `1` ngày đệm trước `1.3.1` (`FS`), phải khóa schema & wireframe trước `2026-12-01`. |
| `1.3.4` | `#20` (`A/R`) | **58,00** | **14** | **Đường găng (`TF=0`)** | `2026-12-22 → 2027-01-04` | Gói có Effort lớn nhất dự án (`58h`), nằm trên đường găng và thuộc **nhóm 4 gói rủi ro Cao ($\sigma_E = 5{,}00\text{h} \ge 4{,}00\text{h}$, $V = 25{,}00$, chiếm `10,72%` phương sai dự án)** theo báo cáo PERT chuẩn hóa (`[task03-pert]`); tải `TT` tại `M3` là `38 / 39h = 97,44%` (cận biên). Cần chốt Mock Data sớm từ `1.3.2`, chia component `Chart.js` & `react-diff-viewer-continued` với `MA` (backup FE) và `TK` (tích hợp) để giữ đúng mốc `2027-01-04`. |
| `1.4.1` | `#23` (`A/R`) | 30,00 | 13 | Ngoài găng (`TF=2, FF=2`) | `2026-12-21 → 2027-01-02` | Sinh & làm sạch bộ `25` phiên mẫu ẩn danh (`SV_01`–`SV_05`, `14h` gán nhãn) cùng `30` Test Cases (`Pytest`, `Vitest`, `Postman`). Nhờ san tải `25h` chuẩn bị sang `M2`–`M3` và giữ **`TF = 2` ngày đệm**, `1.4.1` hoàn tất bộ 25 phiên **trước `1.4.2` đúng `2 ngày`** (`EF = 62` so với `ES_{1.4.2} = 64` trong CPM). |
| `1.4.2` | `#21` (`A/R`) | **27,00** | **12** | **Đường găng (`TF=0`)** | `2027-01-05 → 2027-01-16` | **Điểm nóng tuần thi (`M4`):** Gói thuộc **nhóm 4 gói rủi ro Cao ($\sigma_E = 4{,}33\text{h} \ge 4{,}00\text{h}$, $V = 18{,}78$, chiếm `8,06%` phương sai dự án; $\sigma_D = 1{,}93\text{ ngày}$ lớn nhất đường găng)** do rơi vào tuần thi M4 có công suất giảm còn `5,25 h/tuần/người` (`TT` dùng `10 / 10,5h = 95,24%`). Kiểm soát bằng việc nhận sẵn 25 phiên + test scripts từ `1.4.1` trước `2` ngày, chạy hồi quy offline bằng `AI_MODE=replay`, `TK` chạy test đối chiếu và `MA` vá lỗi kỹ thuật ngay trong ngày. |
| `1.4.3` | `#22` (`R`) | 18,00 | 8 | **Đường găng (`TF=0`)** | `2027-01-13 → 2027-01-20` | Chạy trong tuần thi `M4` nhưng khởi động gối đầu `FS - 4d` trước khi `1.4.2` kết thúc 4 ngày; dùng script `pandas` dựng sẵn để xuất bảng so sánh 3 kịch bản hành vi ngay khi test chính hoàn tất, bàn giao kịp cho `1.5.2` (`FS - 5d`) và `1.5.1` (`FF + 1d`). |

- **Tổng hợp tải cá nhân của `TT`:** Tổng Demand sau cân bằng của `TT` là **`91,00 / 118,50h` (`76,79%` — vùng tối ưu)**, không có milestone nào vượt `100%` (`M1: 47,86%`, `M2: 68,38%`, `M3: 97,44%`, `M4: 95,24%`, `M5: 85,71%`). Điểm nhạy cảm nhất là cặp gói găng `1.3.4` (`58h`, `14d`) và `1.4.2` (`27h`, `12d`, tuần thi), được bảo vệ trực tiếp bởi `2` ngày đệm bàn giao dữ liệu từ `1.4.1` (`TF = 2`) và cơ chế `Replay Log JSON`.

---

## 6. Mục 6 - Giải Đáp 10 Câu Hỏi Tự Đánh Giá Nhanh (Mục 15 Đề Bài TH4)

1. **Vì sao khi quy đổi $E \to D$ (ví dụ `1.4.2` hay `1.5.3`) không chia cho `8 giờ/ngày`?**
   - Vì sinh viên học song song nhiều môn, không làm việc toàn thời gian `8h/ngày` cho đồ án; với `Focus Factor = 0,75`, quỹ khả dụng thực tế chỉ `9,00–9,75 h/tuần` ở tuần thường (`M1`–`M3`) và giảm xuống `5,25 h/tuần` trung bình ở tuần ôn/thi (`M4`–`M5`). Dùng công thức $D = \lceil (E / \sum \text{Available/tuần}) \times 7 \rceil$: gói `1.4.2` ($E=27{,}00\text{h}$, 3 người A/R tuần thi tổng `15,75 h/tuần`) cho $D = \lceil (27 / 15{,}75) \times 7 \rceil = \mathbf{12\text{ ngày lịch}}$ (chia cho `8h/ngày` sẽ sai thành `4` ngày); gói `1.5.3` (tổng lõi nghiệm thu & kiểm tra chéo `6,00h` do duy nhất `ST` chủ trì tuần tự ở tuần thi `5,25 h/tuần`) cho $D = \lceil (6 / 5{,}25) \times 7 \rceil = \mathbf{8\text{ ngày lịch}}$.

2. **Phân biệt `Total Float (TF)` và `Free Float (FF)` qua ví dụ cụ thể `1.2.2` (`TF = 1`, `FF = 0`)?**
   - **`TF` (`LS - ES`):** Khoảng thời gian tối đa gói có thể trễ mà **không làm trễ hạn chót toàn dự án** (`Day 91`). **`FF` ($\min (ES_j - \Delta_{ij}) - ES_i$):** Khoảng thời gian tối đa gói có thể trễ mà **không làm chậm `ES` của bất kỳ hậu nhiệm trực tiếp nào** (luôn có $0 \le FF \le TF$).
   - Tại `1.2.2` (`#15`): $ES=17, LS=18 \implies \mathbf{TF = 1\text{ ngày}}$, nhưng hậu nhiệm `1.2.3` nối qua `SS+3d` ($ES_{1.2.3}=20$) và `1.3.1` qua `FS` ($ES_{1.3.1}=31$) nên $FF = \min(20-3,\; 31-9) - 17 = \mathbf{0\text{ ngày}}$. Nghĩa là `1.2.2` trễ `1` ngày thì tổng dự án chưa trễ hạn chót `Day 91`, nhưng sẽ **đẩy lùi ngay $ES$ của `1.2.3`** từ `Day 20` sang `Day 21`.

3. **Nếu gói ngoài găng `1.4.1` (`TF = 2` ngày) bị trễ `7` ngày thì dự án có bị trễ không, và trễ bao nhiêu ngày?**
   - **Có**, dự án bị **trễ `7 - 2 = 5 ngày`** (tổng thời lượng tăng từ `91` lên **`96` ngày**).
   - Vì `1.4.1` có $ES=49, EF=62, LS=51, LF=64$ ($TF=2$); trễ `7` ngày đẩy $EF_{1.4.1}$ từ `62` lên `69`, làm hậu nhiệm găng `1.4.2` (`FS`) phải dời $ES_{1.4.2}$ từ `64` lên `69` (`+5` ngày), kéo theo chuỗi `1.4.2 -> 1.4.3 -> 1.5.2 -> 1.5.3` trễ `5` ngày và biến `1.4.1` thành đường găng mới.

4. **Vì sao khi cần nén tiến độ (`Crashing` / `Fast Tracking`) chỉ tập trung nén các gói nằm trên Đường găng?**
   - Vì tổng thời lượng dự án $T_{\text{dự án}}$ do chuỗi công việc dài nhất (Đường găng, $TF = 0$) quyết định. Các gói ngoài găng ($TF > 0$) chạy song song và còn dự trữ thời gian nên rút ngắn chúng **không làm giảm $T_{\text{dự án}}$** mà chỉ gây lãng phí công sức. Khi `1.3.2` trễ `+7d` (`T = 98d`), mọi biện pháp rút ngắn bắt buộc phải tác động vào chuỗi găng (`1.3.2 -> 1.3.4 -> 1.4.2 -> 1.4.3 -> 1.5.2 -> 1.5.3`) và chỉ mở rộng sang nhánh song song khi nhánh đó trở thành đường găng mới.

5. **Khi `Crashing` bằng cách điều động nhân sự nội bộ, phải kiểm tra ngưỡng `Utilization <= 100%` như thế nào?**
   - Phải cộng giờ tăng thêm (trích `11,00h` từ quỹ dự phòng `69,00h`) vào Demand trên **Baseline sau cân bằng (`03` Mục 5.2)** ở đúng Milestone triển khai và toàn dự án, bảo đảm `Utilization = Demand / Available Hours <= 100%` tại mọi milestone (đặc biệt `M4`–`M5` tuần thi chỉ có `5,25 h/tuần/người`). Trong Phương án 3, sau khi cộng `+6,00h` cho `ĐA` ở `1.3.4` (dời xuôi `3,00h` việc không găng `1.5.1` từ `M3` sang `M4`/`M5`) và `+5,00h` cho `ST` ở `1.4.1` (dời xuôi `4,00h` từ `M3` sang `M4`/`M5`), tải toàn kỳ của `ĐA` đạt `98,00 / 111 = 88,29% <= 100%` và `ST` đạt `95,00 / 111 = 85,59% <= 100%`, không cá nhân nào vượt `100%` ở bất kỳ milestone nào (`M3 = 100,00%`, `M4–M5 <= 100,00%`).

6. **Vì sao trong bài toán nén `1.3.4` và `1.4.1` lại xuất hiện hiện tượng 2 đường găng song song, và rủi ro quản lý là gì?**
   - Khi `1.3.2` trễ `+7d` (`T=98d`), nếu chỉ nén `1.3.2 -> 1.3.4 (FS - 4d)` thì `T` chỉ giảm về `96d` vì nhánh `1.4.1` lập tức chạm $TF=0$ và chặn `1.4.2`. Để kéo về `91d` ở Phương án 3, phải nén đồng thời cả `1.3.4` (`14 -> 11d`) và `1.4.1` (`13 -> 11d`), khiến **cả hai nhánh qua `1.3.4` và `1.4.1` cùng có $TF = 0$** trước khi hội tụ tại `1.4.2`. Rủi ro: xác suất trễ hạn tăng vì **chỉ cần 1 trong 2 nhánh** bị trễ thì toàn dự án sẽ trễ theo, đòi hỏi giám sát song song cả UI Dashboard (`1.3.4`) lẫn Dataset (`1.4.1`).

7. **Vì sao khi tính độ lệch chuẩn dự án $\sigma_{CP}$ chỉ cộng phương sai $\sigma_{D,i}^2$ của các gói trên Đường găng mà không cộng cả 16 gói?**
   - Vì đường găng là chuỗi công việc nối tiếp quyết định trực tiếp phân phối của tổng thời lượng $T_{\text{dự án}}$; các gói ngoài găng có $TF > 0$ không trực tiếp kéo dài $T_{\text{dự án}}$, nếu cộng toàn bộ 16 gói sẽ tính trùng phương sai các nhánh song song và thổi phồng bất định. Theo PERT–CPM (cận trên bảo thủ trên **11 gói găng $TF=0$**: `1.1.1`, `1.1.2`, `1.1.3`, `1.2.1`, `1.3.1`, `1.3.2`, `1.3.4`, `1.4.2`, `1.4.3`, `1.5.2`, `1.5.3`, tính chính xác không làm tròn trung gian): $\sum \sigma_{D,i}^2 = \mathbf{19{,}18\text{ ngày}^2} \implies \sigma_{CP} = \sqrt{19{,}1822} = \mathbf{4{,}38\text{ ngày}}$ *(nếu loại trừ `1.1.1` do cạnh `SS+2`, 10 gói Duration-Critical cho $\sum \sigma_{D,i}^2 = 17{,}15 \implies \sigma_{CP} = 4{,}14\text{ ngày}$)*.

8. **Vì sao nhóm ưu tiên chọn `Fast Tracking` trước khi đã chốt API Contract và trong điều kiện thiếu ngân sách?**
   - Vì ngân sách trực tiếp của dự án bị ràng buộc **`0 VNĐ`** (`05_du_toan_chi_phi_va_ha_tang.md`), nhóm không thể chi tiền thuê thêm nhân sự hay mua công cụ/API thương mại để Crashing từ bên ngoài. Đồng thời, khi API Contract, Mock Data và JSON Schema đã đóng băng sớm từ `1.3.2` (`Day 41` / `Day 49`), rủi ro phải làm lại (*rework*) do chạy song song giảm xuống mức thấp; nhờ đó `Fast Tracking` (`1.3.2 -> 1.3.4` và `1.3.2 -> 1.4.1` với `FS - 4d`) giúp rút ngay **`-4 ngày`** (`98d -> 94d`) với chi phí **`0 VNĐ`** trước khi dùng `Crashing` nội bộ rút tiếp `3` ngày về `91d`.

9. **Nguyên tắc đồng bộ `Start Date` / `Target Date` giữa Schedule Baseline và GitHub Project `#13` là gì?**
   - Mọi thay đổi về `Start Date`, `Target Date`, `Milestone Due Date` và liên kết `Depends on` trên `03_bieu_do_gantt_va_toi_uu_tien_do.md` phải được **cập nhật đồng bộ 1-1** lên các trường ngày trên **GitHub Project `#13`** và bảng ánh xạ `02_bang_anh_xa_wbs_issues.md` (giữ nguyên `Estimate E` = `460h`). Không để chênh lệch giữa tài liệu Gantt (`2026-11-02 → 2027-01-31`) và Roadmap View trên GitHub.

10. **Vì sao sau khi nén tiến độ bắt buộc phải tính lại Đường găng mới bằng Forward Pass và Backward Pass?**
    - Vì khi rút ngắn thời lượng các gói găng hoặc chèn *lead* (`FS - 4d`), dự trữ $TF$ của các nhánh song song/cận găng (`TF = 1` hoặc `TF = 2`) bị thu hẹp hoặc bằng `0`, làm đường găng dịch chuyển hoặc tách đôi. Minh chứng trực tiếp tại Mục 2.2: nếu không tính lại CPM khi nén `1.3.2 -> 1.3.4 (FS - 4d)`, ta dễ nhầm là giảm được `4` ngày (`94d`), nhưng sau khi duyệt xuôi/ngược lại thì nhánh `1.4.1` trở thành đường găng mới chặn ở **`96` ngày**; tương tự ở Phương án 2, nhánh `1.4.1`/`1.5.1` trở thành đường găng mới chặn ở **`94` ngày**; còn Phương án 3 xuất hiện **2 đường găng song song**.

