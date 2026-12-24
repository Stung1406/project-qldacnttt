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

    section GĐ1 - 1.1 Khởi tạo & Nghiên cứu
    1.1.1 Xác định mục tiêu, phạm vi & lập KH :crit, w111, 2026-11-02, 12d
    1.1.2 Nghiên cứu tổng quan tài liệu :crit, w112, 2026-11-08, 13d
    1.1.3 Xây dựng bộ tiêu chí & chỉ số :crit, w113, 2026-11-15, 6d

    section GĐ2 - 1.2 Phân tích & Thiết kế
    1.2.1 Khảo sát nhu cầu & đặc tả SRS :crit, w121, 2026-11-19, 14d
    1.2.2 Thiết kế kiến trúc & luồng dữ liệu :w122, 2026-11-25, 9d
    1.2.3 Thiết kế CSDL (ERD) & UI/UX Dashboard :w123, 2026-11-30, 10d

    section GĐ3 - 1.3 Xây dựng Prototype
    1.3.1 Thiết lập môi trường & khung dự án :crit, w131, 2026-12-05, 8d
    1.3.2 Module thu thập dấu vết bài làm & AI :crit, w132, 2026-12-09, 11d
    1.3.3 Module phân tích & tính toán chỉ số :w133, 2026-12-17, 13d
    1.3.4 Dashboard cho giảng viên :crit, w134, 2026-12-24, 14d

    section GĐ4 - 1.4 Kiểm thử & Đánh giá
    1.4.1 Dữ liệu mẫu & kịch bản kiểm thử :w141, 2027-01-05, 13d
    1.4.2 Kiểm thử, đo lường & hiệu chỉnh :crit, w142, 2027-01-11, 12d
    1.4.3 Phân tích kết quả thực nghiệm :crit, w143, 2027-01-16, 8d

    section GĐ5 - 1.5 Tổng kết & Bàn giao
    1.5.1 Viết báo cáo tổng kết NCKH :w151, 2027-01-20, 13d
    1.5.2 Chuẩn bị slide & kịch bản demo :crit, w152, 2027-01-25, 8d
    1.5.3 Nghiệm thu nội bộ & nộp bài :crit, w153, 2027-01-29, 8d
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

#### Phương án 3 - Kết hợp Fast Tracking + Crashing có kiểm soát (Khuyến nghị)

- Fast Tracking `1.3.2 -> 1.3.4 (FS - 4d)` và `1.3.2 -> 1.4.1 (FS - 4d)` rút `-4 ngày`, dự án còn `94` ngày.
- Crashing đúng điểm hội tụ bằng quỹ dư tải M3:
  - `ĐA` hỗ trợ UI/copy ở `1.3.4`: rút từ `14` còn `11 ngày`, thêm `+6h`; Demand toàn dự án của `ĐA` là `92,5 / 111 = 83,33% < 100%`.
  - `ST` viết test script cuối M3 cho `1.4.1`: rút từ `13` còn `11 ngày`, thêm `+5h`; Demand toàn dự án của `ST` là `60,5 / 111 = 54,50% < 100%`.
- Tổng thời lượng được kéo từ `98` ngày về đúng **`91` ngày**, kết thúc **`2027-01-31`**.
- Xuất hiện **2 đường găng song song** qua `1.3.4` và `1.4.1`; chi phí tiền mặt vẫn **`0 VNĐ`**.
- Các mốc nén phải được kiểm soát bằng API Contract, Mock Data, JSON schema/seed đóng băng sớm và test script cuối.

### 2.3. Bảng so sánh 6 cột

| Phương án | Hành động chính | Thay đổi quan hệ/gói | Thời lượng sau nén | Chi phí | Rủi ro & điều kiện kiểm soát |
|---|---|---|---:|---:|---|
| Baseline có sự cố | `1.3.2` trễ `+7d` | `1.3.2`: `11 -> 18d` | `98d`; kết thúc `2027-02-07` | Không nêu chi phí | Vượt hạn chót `7d` |
| 1 - Fast Tracking | Lead FE/API & seed/dataset | `1.3.2 -> 1.3.4`: `FS - 4d`; `1.3.2 -> 1.4.1`: `FS - 4d` | `94d`; kết thúc `2027-01-28` | `0 VNĐ` | Rework UI/schema khi endpoint Logger đổi; chỉ lead `1.3.4` riêng còn `96d` |
| 2 - Crashing | Điều động nguồn lực M3 sang gói hội tụ | `1.3.4 -3d`; `1.4.2 -3d`; `1.5.2 -2d` | Tối đa `94d`; kết thúc `2027-01-28` | `0 VNĐ` | Nhánh `1.4.1`/`1.5.1` trở thành đường găng mới; kiểm tra Utilization `<=100%` M4–M5 |
| **3 - Fast Tracking + Crashing (khuyến nghị)** | Lead hai nhánh + crashing đúng điểm hội tụ | `1.3.4: 14 -> 11d`; `1.4.1: 13 -> 11d` | **`91d`; kết thúc `2027-01-31`** | **`0 VNĐ`** | ĐA `83,33%`, ST `54,50%`; có 2 đường găng song song qua `1.3.4` và `1.4.1` |

## 3. Mục 3 - Schedule Baseline chốt cuối

### 3.1. Bảng 16 gói WBS

| Mã WBS | Issue | Milestone | Estimate (h) | Duration (ngày) | Start Date | Target Date | Đường găng (TF=0) | Hạn Milestone |
|---|---:|---|---:|---:|---|---|:---:|---|
| `1.1.1` | `#11` | GĐ1 - 1.1 Khởi tạo & Nghiên cứu | 30,00 | 12 | 2026-11-02 | 2026-11-07 | Có | 2026-11-20 |
| `1.1.2` | `#24` | GĐ1 - 1.1 Khởi tạo & Nghiên cứu | 33,00 | 13 | 2026-11-08 | 2026-11-14 | Có | 2026-11-20 |
| `1.1.3` | `#12` | GĐ1 - 1.1 Khởi tạo & Nghiên cứu | 23,00 | 6 | 2026-11-15 | 2026-11-18 | Có | 2026-11-20 |
| `1.2.1` | `#13` | GĐ2 - 1.2 Phân tích & Thiết kế | 31,00 | 14 | 2026-11-19 | 2026-11-24 | Có | 2026-12-02 |
| `1.2.2` | `#15` | GĐ2 - 1.2 Phân tích & Thiết kế | 24,00 | 9 | 2026-11-25 | 2026-11-29 | Không (`TF=1`) | 2026-12-02 |
| `1.2.3` | `#19` | GĐ2 - 1.2 Phân tích & Thiết kế | 27,00 | 10 | 2026-11-30 | 2026-12-04 | Không (`TF=1`) | 2026-12-02 |
| `1.3.1` | `#16` | GĐ3 - 1.3 Xây dựng Prototype | 20,00 | 8 | 2026-12-05 | 2026-12-08 | Có | 2027-01-04 |
| `1.3.2` | `#17` | GĐ3 - 1.3 Xây dựng Prototype | 42,00 | 11 | 2026-12-09 | 2026-12-16 | Có | 2027-01-04 |
| `1.3.3` | `#18` | GĐ3 - 1.3 Xây dựng Prototype | 35,00 | 13 | 2026-12-17 | 2026-12-23 | Không (`TF=1`) | 2027-01-04 |
| `1.3.4` | `#20` | GĐ3 - 1.3 Xây dựng Prototype | 58,00 | 14 | 2026-12-24 | 2027-01-04 | Có | 2027-01-04 |
| `1.4.1` | `#23` | GĐ4 - 1.4 Kiểm thử & Đánh giá | 30,00 | 13 | 2027-01-05 | 2027-01-10 | Không (`TF=2`) | 2027-01-20 |
| `1.4.2` | `#21` | GĐ4 - 1.4 Kiểm thử & Đánh giá | 27,00 | 12 | 2027-01-11 | 2027-01-15 | Có | 2027-01-20 |
| `1.4.3` | `#22` | GĐ4 - 1.4 Kiểm thử & Đánh giá | 18,00 | 8 | 2027-01-16 | 2027-01-19 | Có | 2027-01-20 |
| `1.5.1` | `#14` | GĐ5 - 1.5 Tổng kết & Bàn giao | 28,00 | 13 | 2027-01-20 | 2027-01-24 | Không (`TF=2`) | 2027-01-31 |
| `1.5.2` | `#9` | GĐ5 - 1.5 Tổng kết & Bàn giao | 18,00 | 8 | 2027-01-25 | 2027-01-28 | Có | 2027-01-31 |
| `1.5.3` | `#10` | GĐ5 - 1.5 Tổng kết & Bàn giao | 16,00 | 8 | 2027-01-29 | 2027-01-31 | Có | 2027-01-31 |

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

> **Ghi chú:** `[Đang chờ ST chụp và nhúng ảnh sau khi đồng bộ Project #13 ở Nhịp 3]`

### 4.2. Tự rà soát phần lịch biểu của Dev/QA (`TK`)

| Mã WBS | Vai trò/Issue | Khung lịch | Nhóm CPM | Đối chiếu & điểm kiểm soát |
|---|---|---|---|---|
| `1.1.2` | R - `#24` | `2026-11-08` → `2026-11-14` | Găng (`TF=0`) | Cùng `ĐA` tổng hợp tài liệu; chốt câu hỏi nghiên cứu sau 2 ngày để `1.1.3` nhận đầu vào và không làm trượt nhánh găng. |
| `1.3.1` | R - `#16` | `2026-12-05` → `2026-12-08` | Găng (`TF=0`) | Pair với `MA`; setup khung `React 18 + FastAPI + SQLite 3` đúng checklist, không trễ cổng `2026-12-08` vì gói là predecessor trực tiếp của `1.3.2`. |
| `1.3.3` | R - `#18` | `2026-12-17` → `2026-12-23` | Cận găng (`TF=1`) | Pair `MA–TK` triển khai service; dùng schema giao cho `1.3.4` sớm 5 ngày; kiểm tra test case biên để không làm rơi TF còn `1` ngày. |
| `1.4.1` | R - `#23` | `2027-01-05` → `2027-01-10` | Không găng (`TF=2`) | Cùng `TT` quản lý dataset và kịch bản 25 phiên; duy trì lead `FS - 1d` với `1.3.2`, đồng thời kiểm tra seed JSON/SQLite trước khi `1.4.2` khởi động. |
| `1.5.1` | R - `#14` | `2027-01-20` → `2027-01-24` | Không găng (`TF=2`) | Cung cấp bằng chứng kỹ thuật, log test và kết quả đo lường cho `ĐA`; không tự kết luận phần học thuật; bảo đảm báo cáo hoàn tất trước `1.5.3` ngày `2027-01-31`. |

Kết luận rà soát: TK không có milestone nào vượt `100%` sau cân bằng nguồn lực; trong gói `1.3.3` cần giữ danh mục test và schema đồng bộ, tại `1.4.1` cần phối hợp chặt với TT, và tại `1.5.1` cung cấp bằng chứng kỹ thuật để tránh trễ hội tụ cuối.
