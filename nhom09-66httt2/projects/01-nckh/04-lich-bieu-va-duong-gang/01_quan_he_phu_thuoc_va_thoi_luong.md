# 01. Quan Hệ Phụ Thuộc Và Thời Lượng (PDM)

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)
> **Nhóm:** `nhom09-66httt2`
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường
> **Người lập:** Phạm Đức Anh - MSV `2451160746` - BA (`ĐA`, GitHub `Wayto1303`)
> **Cơ sở:** WBS, RACI, bảng ánh xạ Issues, baseline nguồn lực, PERT và phương án cân bằng nguồn lực đã chốt của nhóm.

---

## 1. Quy Ước Lịch Làm Việc Và Quy Đổi Effort → Duration

### 1.1. Khung thời gian và đơn vị

- Khung dự án là **3 tháng, 13 tuần, 91 ngày lịch**, từ `2026-11-02` đến `2027-01-31`.
- `Day 0 = 2026-11-02`; ngày kết thúc khung dự án là Day 90 nếu đếm từ Day 0. Khoảng thời gian giữa hai mốc là 91 ngày.
- Không quy ước tuần làm việc 5 ngày hoặc ngày làm việc 8 giờ để đổi effort thành duration. Duration được biểu diễn bằng **ngày lịch**; cuối tuần và ngày nghỉ vẫn nằm trong lịch.
- **Effort (E)** là tổng khối lượng lao động, đơn vị person-hours (giờ-người). **Duration (D)** là khoảng thời gian lịch từ lúc bắt đầu đến lúc hoàn thành một gói. Effort không phải thời gian trôi qua: nhiều thành viên A/R có thể cùng thực hiện, làm thay đổi tốc độ hoàn tất nhưng không làm giảm tổng E.

### 1.2. Công thức chuẩn TH4

Với `Available Hours/tuần` là công suất khả dụng của các thành viên trực tiếp thực hiện vai trò A/R:

```text
Duration (tuần) = E / sum(Available Hours/tuần của TV thực hiện A/R)
Duration (ngày) = ceil(Duration (tuần) * 7)
```

**Không chia E cho 8 giờ/ngày.** Ví dụ, nếu E = 30 giờ và nhóm A/R có 18 giờ/tuần khả dụng thì thời lượng quy đổi là `ceil((30 / 18) * 7) = 12` ngày lịch.

### 1.3. Baseline công suất

| Thành viên | Mã | Tuần thường M1–M3 (h/tuần) | Trung bình tuần ôn/thi M4–M5 (h/tuần/người) |
|---|---|---:|---:|
| Nguyễn Sơn Tùng | ST | 9,00 | 5,25 |
| Nguyễn Thị Minh Anh | MA | 9,75 | 5,25 |
| Nguyễn Thanh Thúy | TT | 9,75 | 5,25 |
| Phạm Đức Anh | ĐA | 9,00 | 5,25 |
| Nguyễn Trung Kiên | TK | 9,75 | 5,25 |

Mức `5,25 h/tuần/người` ở M4–M5 là trung bình lập lịch của tuần ôn thi `6,00h` và tuần thi cao điểm `4,50h`. Khi quy đổi gói có lịch trải qua các giai đoạn khác nhau, nhóm đã áp dụng cân bằng nguồn lực và cách xử lý riêng dưới đây, không lấy công suất tuần thường áp cho toàn bộ dự án.

### 1.4. Các hiệu chỉnh Duration đã chốt từ Task 03

Các hiệu chỉnh giữ nguyên tổng E của gói và tách giờ họp/phần việc được san tải khỏi thời lượng thực hiện lõi; đây là các giá trị đã thống nhất, không thay bằng phép chia cơ học khác:

1. **`1.2.1`:** Gói có `E=31h`, trong đó phần lõi của ĐA là `17h`. Với công suất `9,00 h/tuần`, phần lõi tương ứng `ceil((17/9)*7) = 14 ngày`. `14h` họp/tham vấn còn lại được phân tán theo tuần, không xếp nối tiếp thành một khối làm tăng D.
2. **`1.2.2`:** Dùng Pair `MA+TK`, tổng công suất `19,50 h/tuần`; `E=24h` cho `ceil((24/19,50)*7) = 9 ngày`.
3. **`1.4.1`:** Dùng lịch san tải `25h` ở M3 và `5h` ở M4 với quỹ khả dụng/tuần ghi trong bảng là `15,00 h/w`; D đã chốt là `13 ngày`. Đây là duration lịch sau san tải của nhóm; phép quy đổi cơ học toàn bộ `30/15*7` sẽ cho `14 ngày`, nên không được nhầm D=13 đã chốt với kết quả tính thô chưa san tải. Phần việc được bố trí qua ranh giới M3–M4 thay vì xem toàn bộ 30h như một khối không đổi trong một milestone.
4. **`1.5.3`:** `E=16,00h` gồm `10,00h` họp định kỳ cuối kỳ (`2h × 5 TV`) và **`6,00h` tổng công tác lõi nghiệm thu & kiểm tra chéo** (`ST` tổng duyệt/nộp PR `2,50h` + kiểm tra chéo tuần tự cùng `MA 1,50h`, `TT 1,00h`, `ĐA 0,50h`, `TK 0,50h` — khớp 100% `02_bang_uoc_luong_pert_wbs.md` Phần 6.2: `ST=4,50`, `MA=3,50`, `TT=3,00`, `ĐA=2,50`, `TK=2,50`). Do duy nhất `ST` (`A/R`) chủ trì tuần tự từng bước với công suất tuần thi `5,25 h/tuần`, thời lượng lõi chốt là `ceil((6,00/5,25)*7) = 8 ngày`; `10,00h` họp được rải trong lịch tổng kết, không cộng nối tiếp vào D.

Các gói còn lại dùng trực tiếp E và tổng công suất A/R theo công thức chuẩn, với số D giữ đúng baseline Task 04. Lags trong bảng là **ngày lịch**: dấu `+` là độ trễ (lag), dấu `-` là dẫn trước (lead). Quan hệ vẫn nối predecessor tới successor; lead không đảo chiều mũi tên.

---

## 2. Bảng Ánh Xạ 16 Gói WBS Cấp 3 Và Quan Hệ PDM

Tên gói khớp WBS Cấp 3. Tên người phụ trách trong cột GitHub là username; E, công suất, D và quan hệ predecessor dùng đúng baseline đã chốt.

| Mã WBS | Issue | Tên gói công việc | Phụ trách (R - GitHub) | Effort E (h) | Quỹ khả dụng/tuần (h/w) | Duration D (ngày) | Predecessors & Loại (FS/SS/FF, Lead/Lag) | Lý do phụ thuộc kỹ thuật |
|---|---:|---|---|---:|---:|---:|---|---|
| `1.1.1` | `#11` | Xác định mục tiêu, phạm vi & lập kế hoạch dự án | `Wayto1303` | 30,00 | 18,00 | 12 | — (Khởi đầu dự án) | Gói khởi động để thống nhất mục tiêu, phạm vi, WBS và cách quản trị; không cần đầu ra kỹ thuật từ gói trước. |
| `1.1.2` | `#24` | Nghiên cứu tổng quan tài liệu về Learning Analytics & đánh giá quá trình | `Wayto1303`, `kienbest` | 33,00 | 18,75 | 13 | `1.1.1 (SS + 2d)` | Có thể tìm kiếm và đọc tài liệu khi kế hoạch đã bắt đầu; chờ 2 ngày để chốt câu hỏi nghiên cứu và phạm vi từ khâu khởi tạo. |
| `1.1.3` | `#12` | Xây dựng bộ tiêu chí & chỉ số đánh giá năng lực qua dấu vết học tập và AI | `minhanh137`, `Wayto1303` | 23,00 | 27,75 | 6 | `1.1.1 (FS)`, `1.1.2 (FS - 2d)` | Cần phạm vi được chốt trước khi định nghĩa chỉ số; có thể bắt đầu hoàn thiện chỉ số trước khi tổng quan tài liệu kết thúc 2 ngày, dựa trên phần kết quả nghiên cứu đã tổng hợp. |
| `1.2.1` | `#13` | Khảo sát nhu cầu & đặc tả yêu cầu (SRS) | `Wayto1303` | 31,00 *(lõi 17h)* | 9,00 | 14 | `1.1.1 (FS)`, `1.1.3 (FS - 2d)` | SRS cần ranh giới phạm vi đã thống nhất và các chỉ số/khái niệm đánh giá; có thể soạn yêu cầu trước khi bộ chỉ số được chốt hoàn toàn 2 ngày. |
| `1.2.2` | `#15` | Thiết kế kiến trúc & luồng dữ liệu dấu vết | `minhanh137` | 24,00 | 19,50 *(Pair MA+TK)* | 9 | `1.1.3 (SS + 4d)` | Sau 4 ngày xây dựng chỉ số đã có đủ nội dung sơ bộ để thiết kế luồng dữ liệu và phân rã thành phần; không cần chờ toàn bộ gói chỉ số kết thúc. |
| `1.2.3` | `#19` | Thiết kế CSDL (ERD) & UI/UX Dashboard | `thuyst45-pixel` | 27,00 | 19,50 | 10 | `1.2.2 (SS + 3d)` | ERD và wireframe cần hợp đồng kiến trúc/luồng dữ liệu ban đầu; bắt đầu sau 3 ngày để dùng được mô hình sơ bộ, đồng thời tránh chờ toàn bộ tài liệu kiến trúc hoàn tất. |
| `1.3.1` | `#16` | Thiết lập môi trường & khung dự án | `minhanh137`, `kienbest` | 20,00 | 19,50 | 8 | `1.2.1 (FS)`, `1.2.2 (FS)`, `1.2.3 (FS)` | Khởi tạo khung cần yêu cầu, kiến trúc và schema/UI đã bàn giao để chọn cấu trúc repo, API, CSDL và các thành phần nền nhất quán. |
| `1.3.2` | `#17` | Phát triển module thu thập dấu vết bài làm & AI | `minhanh137`, `thuyst45-pixel`, `kienbest` | 42,00 | 29,25 | 11 | `1.3.1 (FS)` | Cần môi trường, backend/frontend và CSDL tối thiểu hoạt động trước khi xây module lưu bản nháp, diff và log AI. |
| `1.3.3` | `#18` | Phát triển module phân tích & tính toán chỉ số | `minhanh137`, `kienbest` | 35,00 | 19,50 | 13 | `1.3.1 (FS)`, `1.3.2 (SS + 2d)` | Cần khung dịch vụ và schema; chờ 2 ngày phát triển dữ liệu dấu vết để có cấu trúc log/snapshot sơ bộ cho pipeline phân tích, không cần đợi module thu thập hoàn tất. |
| `1.3.4` | `#20` | Phát triển Dashboard cho giảng viên | `thuyst45-pixel`, `minhanh137`, `kienbest` | 58,00 | 29,25 | 14 | `1.3.2 (FS)`, `1.3.3 (FS - 5d)` | Dashboard phải nhận được luồng dấu vết đã triển khai; có thể tích hợp phần chỉ số sẵn sàng trước khi module phân tích kết thúc 5 ngày để phát triển giao diện song song. |
| `1.4.1` | `#23` | Xây dựng dữ liệu mẫu & kịch bản kiểm thử | `thuyst45-pixel`, `kienbest` | 30,00 | 15,00 *(san tải M3+M4)* | 13 | `1.2.3 (FS)`, `1.3.2 (FS - 1d)` | Dataset và test cases cần schema/thiết kế dữ liệu; dữ liệu mẫu có thể được tạo khi module thu thập đã ổn định phần lõi, trước khi hoàn tất toàn bộ 1 ngày. |
| `1.4.2` | `#21` | Kiểm thử, đo lường & hiệu chỉnh hệ thống | `thuyst45-pixel`, `minhanh137`, `kienbest` | 27,00 | 15,75 *(thi)* | 12 | `1.3.4 (FS)`, `1.4.1 (FS)` | Kiểm thử tích hợp cần Dashboard và dataset/test plan đã sẵn sàng để chạy cùng luồng trên dữ liệu đại diện, ghi lỗi và hồi quy. |
| `1.4.3` | `#22` | Phân tích kết quả thực nghiệm | `thuyst45-pixel`, `Wayto1303` | 18,00 | 15,75 *(thi)* | 8 | `1.4.2 (FS - 4d)` | Phân tích có thể bắt đầu khi đã có 4 ngày đầu của kết quả kiểm thử/đo lường; dùng số liệu đã xác nhận sơ bộ trong khi phần hiệu chỉnh cuối tiếp tục. |
| `1.5.1` | `#14` | Viết báo cáo tổng kết đề tài NCKH | `Wayto1303`, `kienbest` | 28,00 | 15,75 *(thi)* | 13 | `1.1.2 (FS)`, `1.4.1 (FS)`, `1.4.2 (SS + 4d)`, `1.4.3 (FF + 1d)` | Báo cáo cần tài liệu nền và dataset; có thể soạn khung sau 4 ngày kiểm thử, nhưng hoàn tất báo cáo phải muộn hơn kết thúc phân tích thực nghiệm ít nhất 1 ngày để đưa kết quả cuối vào. |
| `1.5.2` | `#9` | Chuẩn bị slide & kịch bản demo | `Stung1406`, `minhanh137`, `Wayto1303` | 18,00 | 15,75 *(thi)* | 8 | `1.3.4 (FS)`, `1.4.3 (FS - 5d)` | Slide/demo cần Dashboard hoàn chỉnh; nội dung kết quả và kịch bản có thể bắt đầu từ kết quả thực nghiệm sơ bộ trước khi phân tích kết thúc 5 ngày. |
| `1.5.3` | `#10` | Nghiệm thu nội bộ & nộp bài đúng quy chuẩn | `Stung1406` | 16,00 *(lõi nghiệm thu 6h)* | 5,25 *(thi)* | 8 | `1.5.1 (FS)`, `1.5.2 (FS)` | Nghiệm thu cuối cần cả báo cáo và bộ slide/demo hoàn tất để kiểm tra tính đầy đủ, nhất quán và sẵn sàng bàn giao. |

### 2.1. Kiểm soát phạm vi và loại trừ

Baseline 16 gói trên **loại trừ 100%** các hạng mục Out-of-Scope trong tuyên bố phạm vi: LMS hoàn chỉnh; tự động chấm điểm thay giảng viên; tự huấn luyện LLM riêng; ứng dụng mobile/plugin IDE chuyên sâu; triển khai production quy mô toàn trường. Mỗi hạng mục có `0,00h` trong E và không được đưa vào mạng PDM. **Issue `#25 [CR-01]` cũng bị loại trừ 100%** khỏi WBS, effort, duration, predecessor/successor và lịch cơ sở; chỉ xem xét nếu Change Request được phê duyệt riêng.

---

## 3. Kiểm Tra Cấu Trúc Mạng Và Lịch Biểu Cá Nhân Của BA (`ĐA`)

### 3.1. Mạng PDM là DAG và không có nút mồ côi

Các mũi tên quan hệ đều đi từ predecessor tới successor; SS/FF và lead/lag chỉ quy định điểm bắt đầu/kết thúc tương đối, không đảo hướng phụ thuộc. Một thứ tự topo hợp lệ của 16 nút là:

```text
1.1.1
→ 1.1.2
→ 1.1.3
→ 1.2.1, 1.2.2
→ 1.2.3
→ 1.3.1
→ 1.3.2
→ 1.3.3
→ 1.3.4, 1.4.1
→ 1.4.2
→ 1.4.3
→ 1.5.1, 1.5.2
→ 1.5.3
```

Thứ tự này tôn trọng mọi cạnh trong bảng, kể cả các quan hệ có lead/lag; do tồn tại thứ tự topo bao phủ toàn bộ nút nên mạng **không có chu trình (DAG)**. Đối chiếu danh sách predecessor/successor cho thấy:

- `1.1.1` là nút duy nhất không có predecessor (điểm khởi đầu).
- Mọi nút còn lại đều có ít nhất một predecessor.
- `1.5.3` là nút duy nhất không có successor (điểm kết thúc).
- Mọi nút còn lại đều có ít nhất một successor.

Vì vậy không có nút mồ côi hoặc nhánh công việc bị tách khỏi điểm khởi đầu/kết thúc.

### 3.2. Tự rà soát phần lịch biểu cá nhân của BA (`ĐA`)

ĐA tham gia các gói trọng tâm `1.1.1`, `1.1.2`, `1.2.1`, `1.4.3`, `1.5.1`; effort ở bảng PERT là effort **toàn gói**, không phải toàn bộ số giờ cá nhân của ĐA. Kiểm tra khả thi cá nhân dựa trên Demand sau cân bằng nguồn lực của Task 03 và sức chứa theo milestone:

| Giai đoạn | Gói trọng tâm của ĐA | Demand ĐA sau cân bằng (mọi gói trong giai đoạn) | Quỹ khả dụng ĐA | Đánh giá |
|---|---|---:|---:|---|
| M1 - tuần thường | `1.1.1`, `1.1.2` | 22,00h / 3 tuần | 27,00h (9,00h/tuần) | Khả thi; phần việc nghiên cứu có thể nối tiếp/đan xen theo quan hệ SS/FS. |
| M2 - tuần thường | `1.2.1` | 20,00h / 3 tuần | 27,00h (9,00h/tuần) | Khả thi; phần lõi `17h` của SRS tương ứng `14d`, phần họp/tham vấn rải theo tuần. |
| M3 - tuần thường | Hỗ trợ rà soát yêu cầu/chỉ số và tài liệu liên quan | 33,00h / 4 tuần | 36,00h (9,00h/tuần) | Khả thi; sử dụng lịch san tải và không vượt quỹ tuần thường. |
| M4 - tuần ôn/thi | `1.4.3` | 8,00h / 2 tuần | 10,50h (5,25h/tuần trung bình) | Khả thi; phân tích bắt đầu theo `FS - 4d` sau khi có kết quả kiểm thử sơ bộ. |
| M5 - tuần ôn/thi | `1.5.1` | 9,00h / 2 tuần | 10,50h (5,25h/tuần trung bình) | Khả thi; phần chuẩn bị báo cáo đã được san tải sớm, phần cuối tập trung tích hợp kết quả và hoàn thiện. |

Tổng Demand sau cân bằng của ĐA là `92,00h / 111,00h` khả dụng trong 14 tuần; không milestone nào vượt 100%. Với các gói được rà soát trực tiếp, phân bổ cá nhân trong bảng PERT là `23,00h` cho `1.1.1` + `1.1.2` (M1), `17,00h` cho `1.2.1` (M2), `6,00h` cho `1.4.3` (M4) và `9,00h` cho `1.5.1` (M5); từng nhóm gói đều nhỏ hơn capacity tương ứng `27,00h`, `27,00h`, `10,50h` và `10,50h`. Các gói ở M4–M5 sử dụng công suất ôn/thi trung bình `5,25 h/tuần`, thay vì giả định 9 giờ/tuần.

**Xác nhận đối soát M1 đã khóa:** Chênh lệch giữa Demand M1 trước cân bằng của `ĐA` (`30,00h` theo PERT gốc: `1.1.1 = 8h`, `1.1.2 = 15h`, `1.1.3 = 7h`) với Demand M1 sau cân bằng (`22,00h`) đã được chốt dứt điểm tại `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 5.2): `ĐA` chuyển đúng **`8,00h`** công tác trích xuất phiếu bài báo (`1.1.2`) & chuẩn hóa biểu mẫu chỉ số (`1.1.3`) sang `TT` (`+8,00h`, đưa tải M1 của `ĐA` về `22,00 / 27,00h = 81,48%` và `TT` lên `14,00 / 29,25h = 47,86%`). Mọi giá trị nguồn của bảng sau cân bằng đều khớp tuyệt đối; nếu lịch học/thi thay đổi sẽ cập nhật capacity qua quy trình Change Request.
