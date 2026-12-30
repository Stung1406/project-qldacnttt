# 03. Đánh Giá Và Cân Bằng Nguồn Lực

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh
> **Nhóm thực hiện:** `nhom09-66httt2`
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường
> **Người phụ trách tệp:** Nguyễn Trung Kiên - 2451160800 
> **Trạng thái:** Phương án cân bằng và baseline khả dụng (`577,50` giờ, công suất `9,00–9,75 h/tuần` tuần thường và `4,50–6,00 h/tuần` tuần thi) đã được PM và 5 thành viên thống nhất chốt; lịch 3 tháng (`2026-11-02` → `2027-01-31`, 13 tuần) và các Issue `#9`–`#24` đã đồng bộ trực tiếp lên GitHub Project #13.

---

## 1. Cơ Sở Và Quy Ước Tính

### 1.1. Tài liệu và giả định đầu vào

Phân tích này đối chiếu danh sách nhóm, tổng quan, phạm vi, WBS, RACI, bảng năng lực/khả dụng, bảng PERT, dự toán hạ tầng/chi phí và hồ sơ `02-github-projects/` ([GitHub Project #13](https://github.com/users/Stung1406/projects/13)):

- Mã Issue `#9`–`#24` là số Issue thật trên kho `Stung1406/project-qldacnttt` khớp 1-1 với 16 gói WBS trong `02-github-projects/02_bang_anh_xa_wbs_issues.md`.
- Lịch 3 tháng (`13` tuần lịch / `91` ngày, ánh xạ từ `14` đơn vị tuần năng lực học kỳ nhờ các gói gối đầu `SS`/`FS-`) đã được đồng bộ 1-1 theo **Schedule Baseline PDM/CPM Task 04** trên Project `#13` từ `2026-11-02` đến `2027-01-31` (`M1` đến `2026-11-20`; `M2` đến `2026-12-02`; `M3` đến `2027-01-04`; `M4` đến `2027-01-20`; `M5` đến `2027-01-31`, gồm `11` gói đường găng gắn nhãn `critical-path`).
- Số giờ lịch `C/E/P` (`577,50` giờ khả dụng, bám chuẩn `6–10 h/tuần/người` ở tuần thường và `4,50–6,00 h/tuần` ở tuần thi) và Skill Matrix trong tệp `01` đã được PM và 5 thành viên rà soát chốt làm baseline lập kế hoạch chính thức; mọi điều chỉnh thực tế phát sinh sau này áp dụng qua quy trình Change Request.
- Danh sách thành viên: ST = Nguyễn Sơn Tùng; MA = Nguyễn Thị Minh Anh; TT = Nguyễn Thanh Thúy; ĐA = Phạm Đức Anh; TK = Nguyễn Trung Kiên.

### 1.2. Công thức và phân loại

```text
Available Hours theo tuần = (24 giờ quỹ dự án dự kiến - C - E - P) × Focus_Factor
Available Hours theo Milestone = tổng Available Hours của các tuần thuộc Milestone
Utilization (%) = (Demand giờ E được giao / Available Hours) × 100%
```

Focus Factor của cả 5 thành viên là `0,75`, đúng tệp `01`; giờ khả dụng bên dưới dùng trực tiếp tổng theo M1–M5 ở bảng 3.3 của tệp đó. `Demand` trước điều chỉnh lấy trực tiếp từ **Phần 6.2** của tệp `02`.

| Utilization | Phân loại |
|---:|---|
| `< 60%` | Dư tải (`Under-utilized`) |
| `60%–85%` | Tối ưu / An toàn (`Optimal`) |
| `86%–100%` | Cận biên (`High Risk`) |
| `> 100%` | Quá tải (`Over-allocated`) — bắt buộc điều chỉnh |

Tỷ lệ trong các bảng được tính từ số giờ chưa làm tròn và hiển thị đến hai chữ số thập phân. Do ngưỡng được quy định theo phần trăm nguyên, nhãn phân loại dựa trên tỷ lệ làm tròn đến phần trăm nguyên gần nhất; các điểm đúng `100%` không vượt khả dụng nhưng vẫn là cận biên.

---

## 2. Trục 1 — Capacity vs. Demand Trước Điều Chỉnh

### 2.1. Available Hours đối chiếu

| Thành viên | M1 | M2 | M3 | M4 | M5 | Toàn dự án |
|---|---:|---:|---:|---:|---:|---:|
| ST | 27,00 | 27,00 | 36,00 | 10,50 | 10,50 | **111,00** |
| MA | 29,25 | 29,25 | 39,00 | 10,50 | 10,50 | **118,50** |
| TT | 29,25 | 29,25 | 39,00 | 10,50 | 10,50 | **118,50** |
| ĐA | 27,00 | 27,00 | 36,00 | 10,50 | 10,50 | **111,00** |
| TK | 29,25 | 29,25 | 39,00 | 10,50 | 10,50 | **118,50** |
| **Tổng khả dụng** | **141,75** | **141,75** | **189,00** | **52,50** | **52,50** | **577,50** |

### 2.2. Utilization trước cân bằng

Mỗi ô ghi `Demand / Available Hours = Utilization (phân loại)`.

| Thành viên | M1 | M2 | M3 | M4 | M5 | Toàn dự án |
|---|---|---|---|---|---|---|
| **ST** | 18,50 / 27 = **68,52%** (Tối ưu) | 6,00 / 27 = **22,22%** (Dư tải) | 7,00 / 36 = **19,44%** (Dư tải) | 8,00 / 10,5 = **76,19%** (Tối ưu) | 16,00 / 10,5 = **152,38%** (**Quá tải**) | 55,50 / 111 = **50,00%** (Dư tải) |
| **MA** | 14,50 / 29,25 = **49,57%** (Dư tải) | 27,50 / 29,25 = **94,02%** (Cận biên) | 50,00 / 39 = **128,21%** (**Quá tải**) | 13,00 / 10,5 = **123,81%** (**Quá tải**) | 10,50 / 10,5 = **100,00%** (Cận biên) | 115,50 / 118,5 = **97,47%** (Cận biên) |
| **TT** | 6,00 / 29,25 = **20,51%** (Dư tải) | 17,50 / 29,25 = **59,83%** (Tối ưu) | 43,00 / 39 = **110,26%** (**Quá tải**) | 23,50 / 10,5 = **223,81%** (**Quá tải**) | 7,00 / 10,5 = **66,67%** (Tối ưu) | 97,00 / 118,5 = **81,86%** (Tối ưu) |
| **ĐA** | 30,00 / 27 = **111,11%** (**Quá tải**) | 22,00 / 27 = **81,48%** (Tối ưu) | 7,00 / 36 = **19,44%** (Dư tải) | 11,00 / 10,5 = **104,76%** (**Quá tải**) | 16,50 / 10,5 = **157,14%** (**Quá tải**) | 86,50 / 111 = **77,93%** (Tối ưu) |
| **TK** | 17,00 / 29,25 = **58,12%** (Dư tải) | 9,00 / 29,25 = **30,77%** (Dư tải) | 48,00 / 39 = **123,08%** (**Quá tải**) | 19,50 / 10,5 = **185,71%** (**Quá tải**) | 12,00 / 10,5 = **114,29%** (**Quá tải**) | 105,50 / 118,5 = **89,03%** (Cận biên) |
| **Tổng nhóm** | 86 / 141,75 = **60,67%** | 82 / 141,75 = **57,85%** | 155 / 189 = **82,01%** | 75 / 52,5 = **142,86%** | 62 / 52,5 = **118,10%** | 460 / 577,5 = **79,65%** |

**Điểm nghẽn cần xử lý:** quá tải ở M1 của ĐA; M3 của MA, TT, TK; M4 của MA, TT, ĐA, TK; M5 của ST, ĐA, TK. Do công suất thực tế sinh viên ở tuần bình thường chỉ `9,00–9,75 h/tuần` và giảm xuống `4,50–6,00 h/tuần` ở tuần thi, tổng tải nhóm M4 (`142,86%`) và M5 (`118,10%`) vượt ngưỡng nghiêm trọng, bắt buộc phải thực hiện Resource Leveling/Smoothing và giãn thời lượng hợp lý.

---

## 3. Trục 2 — Skill Gap Analysis Và SPOF

> [!NOTE]
> **Phân biệt 2 rủi ro nhân sự dễ nhầm lẫn:**
> - **Skill Gap:** Mức kỹ năng của người phụ trách **thấp hơn** mức WBS yêu cầu (ví dụ: gói yêu cầu mức 4–5 nhưng thành viên tham gia đang ở mức 2–3).
> - **SPOF (Single Point of Failure):** Gói công việc quan trọng **chỉ có duy nhất 1 người làm được**, không có người dự phòng (`Backup`), khiến dự án bị tắc nghẽn nếu người đó bận hoặc gián đoạn.

### 3.1. Các khoảng trống kỹ năng theo WBS

Skill Matrix trong tệp `01` là bộ chỉ số năng lực đã thống nhất theo vai trò làm baseline của nhóm. Mức yêu cầu 4–5 dưới đây là mục tiêu lập kế hoạch cho các gói có độ khó cao.

| WBS / năng lực cần có | Mức yêu cầu | Năng lực được giao theo Skill Matrix | Khoảng trống / xử lý |
|---|---:|---|---|
| `1.1.1` — lập kế hoạch, phạm vi và RACI | 4–5 về quản lý dự án/đặc tả | ST: 4 về báo cáo/PM; ĐA: 5 về yêu cầu/phạm vi | Không có gap trọng yếu; ST chịu trách nhiệm cuối, ĐA hỗ trợ phân tích. |
| `1.1.2` — tổng quan Learning Analytics | 4 về nghiên cứu học thuật | ĐA: 4; ST: 4; TK: 3; MA/TT: 3 | TK ở mức 3 khi tham gia nghiên cứu; ĐA/ST rà soát nguồn và kết luận, TK dùng template trích dẫn và nhận review. |
| `1.1.3` — xác định chỉ số Learning Analytics | 4–5 về nghiên cứu và diễn giải chỉ số | MA: 3 về Learning Analytics; ST/ĐA: 4 | MA thiết kế cùng ST/ĐA; ST/ĐA rà công thức, diễn giải và tiêu chí trước khi MA triển khai. |
| `1.2.1` — khảo sát, SRS và quản lý yêu cầu | 4–5 về phân tích yêu cầu | ĐA: 5; TT: 2; ST/MA/TK: 3 | ĐA giữ A/R; không chuyển TT thành người đặc tả độc lập. Nếu TT hỗ trợ khảo sát, dùng biểu mẫu và ĐA review. |
| `1.2.2` — kiến trúc và luồng log AI | 4–5 về kiến trúc/backend | MA: 5; TK: 3 về kiến trúc (4 về backend); TT: 3 về backend | MA là chuyên gia chính; TK shadow/pair trên luồng dữ liệu và viết tài liệu kiến trúc; TT kiểm tra log và hợp đồng API. |
| `1.2.3` — ERD kết hợp UI/UX | 4–5 về DB/kiến trúc và trực quan hóa | MA: 5 kiến trúc, 4 frontend; TT: 3 kiến trúc, 4 frontend; các thành viên còn lại: 3 kiến trúc | Gói ghép hai chuyên môn; MA duyệt ERD, TT phụ trách wireframe, TK dự phòng kiểm tra truy vấn/luồng dữ liệu. |
| `1.3.1` — môi trường, framework và CSDL | 4–5 về backend/DB | MA: 5 backend/kiến trúc; TK: 4 backend; TT: 3 | Không có gap nghiêm trọng nếu MA dẫn setup và TK làm theo checklist; TT chỉ review smoke test, không tự chọn kiến trúc. |
| `1.3.2` — revision/diff, autosave và AI log | 4–5 về backend và xử lý log | MA: 5 backend; TK: 4; TT: 3 | TT có khoảng trống nếu nhận phần backend độc lập; để TT phụ trách QA/luồng UI, TK pair phần logger/diff với MA. |
| `1.3.3` — tính chỉ số và phân loại prompt | 4–5 về backend **và** Learning Analytics | MA: 5 backend nhưng 3 Learning Analytics; TK: 4 backend nhưng 3 Learning Analytics | Đây là gap liên ngành: MA/TK triển khai dịch vụ; ST/ĐA (Learning Analytics mức 4) duyệt định nghĩa và kiểm tra kết quả mẫu; tạo test dữ liệu biên trước khi tích hợp. |
| `1.3.4` — Dashboard/timeline/diff visualization | 4–5 về frontend và trực quan hóa | TT/MA: 4 frontend; TK: 3; ST: 2 | TT dẫn dắt UI/timeline, MA backup kỹ thuật; TK nhận tích hợp và test với review; không giao TK thiết kế biểu đồ phức tạp độc lập. |
| `1.4.1` — dataset và test cases | 4–5 về QA/dữ liệu thử nghiệm | TT: 5 QA; TK: 4 QA; ST/MA/ĐA: 3 QA | Không có gap trọng yếu nếu TT/TK sở hữu kiểm tra dữ liệu; người hỗ trợ mức 3 dùng checklist ẩn danh/validation và được review. |
| `1.4.2` — kiểm thử tích hợp và đánh giá | 4–5 về QA | TT: 5; TK: 4; MA: 3 QA | TT dẫn kiểm thử, TK làm backup; MA xử lý lỗi kỹ thuật theo phân công thay vì là người kiểm thử duy nhất. |
| `1.4.3` — phân tích kết quả thực nghiệm | 4–5 về Learning Analytics/QA | ST: 4; ĐA: 4; TT: 5 QA; MA: 3 Learning Analytics | Không có gap trọng yếu ở nhóm chịu trách nhiệm; MA chỉ tham vấn kỹ thuật, không giao tự kết luận kết quả nghiên cứu. |
| `1.5.1` — tổng hợp báo cáo NCKH | 4–5 về báo cáo/kết quả nghiên cứu | ĐA: 4; ST: 4; TK: 3 | ĐA biên tập/kiểm chứng, ST viết phần quản lý/đánh giá; TK cung cấp bằng chứng kỹ thuật theo mẫu để tránh giao TK tự biên tập phần học thuật. |
| `1.5.2` — slide, demo và trình bày | 4 về báo cáo/thuyết trình và demo | ST: 4; ĐA: 4; MA: 3; TT/TK: 3 | ST/ĐA dẫn nội dung; MA chỉ phụ trách phần demo kỹ thuật theo checklist và rehearsal, không làm đầu mối duy nhất cho toàn bộ bài trình bày. |
| `1.5.3` — rà soát và bàn giao | 4 về quản lý/GitHub và kiểm tra đầu ra | ST: 4; MA/TT/ĐA/TK: 3 | ST A/R; checklist bàn giao và review chéo giúp giảm phụ thuộc vào kiến thức quy trình của một người. |

### 3.2. SPOF và biện pháp giảm rủi ro

| WBS | Điểm phụ thuộc đơn | Tác động nếu vắng mặt/chậm | Biện pháp, người dự phòng |
|---|---|---|---|
| `1.2.2` | MA là A/R duy nhất cho kiến trúc và luồng dữ liệu | Thiếu người có mức kiến trúc 5 để chốt luồng/tích hợp | Ghép cặp MA–TK; TK tạo sơ đồ luồng và checklist API; ĐA review yêu cầu/ẩn danh dữ liệu; MA bàn giao ghi chú quyết định kiến trúc. |
| `1.3.2` | MA là A/R; TT và TK là R nhưng chưa được xác định quyền tiếp quản | Rủi ro chậm module revision/AI log nếu MA bận | Chia module nhỏ, pair MA–TK cho logger/diff; TT backup kiểm thử/autosave; lưu mẫu log và hợp đồng API để người khác chạy được. |
| `1.3.3` | MA là A/R duy nhất; TK là R, nhưng kiến thức Learning Analytics chỉ ở mức 3 | Người duyệt kỹ thuật và hiểu nghiệp vụ chỉ số tập trung; sai công thức có thể lan sang Dashboard | ST/ĐA đồng duyệt công thức và bộ test vàng; pair MA–TK phần service; TT dự phòng kiểm thử hồi quy. |
| `1.3.4` | TT là A/R; MA và TK là R | Trễ Dashboard nếu TT không thể hoàn tất | MA backup frontend; TK nhận tích hợp/test; dùng wireframe và tiêu chí nghiệm thu cố định từ `1.2.3`. |

### 3.3. Áp dụng 5 biện pháp xử lý Skill Gap và SPOF trong dự án

| STT | Biện pháp chuẩn | Cách nhóm `nhom09-66httt2` áp dụng thực tế | Gói WBS áp dụng |
| :-: | :--- | :--- | :---: |
| 1 | **Ghép cặp (`Pair Work`)** | Người mức 4–5 kèm người mức 2–3 trong các gói cốt lõi: `MA` (mức 5 kiến trúc/BE) ghép cặp cùng `TK` (mức 3 kiến trúc / 4 BE); `ST` & `ĐA` (mức 4 Learning Analytics) đồng hành cùng `MA`/`TK` (mức 3) khi chốt công thức chỉ số. | `1.2.2`, `1.3.2`, `1.3.3` |
| 2 | **Đào tạo ngắn (`Upskilling`)** | Tổ chức các buổi hướng dẫn nội bộ ngắn đầu `M3` trước khi bước vào lập trình: chuẩn cấu trúc `FastAPI + difflib`, quy tắc phân loại 4 nhóm prompt AI, thư viện `Chart.js` + `react-diff-viewer-continued` và quy chuẩn test `Pytest`/`Vitest`. | `1.3.1`–`1.3.4`, `1.4.2` |
| 3 | **Bố trí người dự phòng (`Backup`)** | Mỗi gói trọng yếu đều có tối thiểu 1 người nắm được luồng xử lý, lưu API contract và tài liệu quyết định kiến trúc để loại bỏ SPOF (`TK` backup `1.2.2`/`1.3.2`, `TT` backup hồi quy `1.3.3`, `MA` backup Frontend `1.3.4`, `TK` backup QA `1.4.2`). | `1.2.2`, `1.3.2`, `1.3.3`, `1.3.4`, `1.4.2` |
| 4 | **Cộng giờ học vào PERT** | Tính sẵn **`10` person-hours** (`2h/người` ở tuần 7–8) thời gian tự học/nghiên cứu và chuyển giao kiến thức trực tiếp vào các kịch bản $M$ và $P$ của PERT (`1.3.2`, `1.3.3`), không bỏ qua và không cộng trùng ngoài baseline `460` giờ. | `1.3.2`, `1.3.3` |
| 5 | **Điều chuyển phân công** | Không giao việc ngoài thế mạnh kỹ năng: giữ `ST`/`ĐA` (Frontend/Backend mức 2, tài liệu/nghiên cứu mức 4–5) tập trung vào đặc tả, chỉ số, kịch bản dữ liệu và báo cáo; giao code lõi và QA cho `MA`, `TT`, `TK` (kết hợp *Resource Smoothing* tại Mục 5.2). | Toàn bộ `1.1`–`1.5` |

**Quỹ tự học/nghiên cứu:** dành 2 giờ của mỗi thành viên trong các tuần 7–8 (tổng 10 person-hours) làm hoạt động Pair Work/knowledge transfer, lấy từ giờ đã nằm trong Estimate ($M$ và $P$) của `1.3.2`/`1.3.3` và trong ma trận Demand M3 mục 5.2; không cộng thêm vào baseline 460 giờ. Chuyển phần chuẩn bị dữ liệu và bộ kiểm thử sang tuần 9–10 tạo thời gian đệm trước M4.

---

## 4. Trục 3 — Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

| Hạng mục | Số liệu đầu vào | Đánh giá và điều kiện khả thi |
|---|---|---|
| Dữ liệu nghiên cứu | Kế hoạch 25 phiên tổng hợp (5 tài khoản giả lập × 5 phiên), 2–10 MB; 14 giờ chuẩn bị/gán nhãn/làm sạch nằm trong `1.4.1` | Khả thi trong quỹ giờ nếu dùng generator/template và ba kịch bản đã định nghĩa; chuyển phần tạo schema/generator, sinh dữ liệu và nhãn sơ bộ vào M3, M4 dành cho rà soát và xác nhận. Không thu thập dữ liệu nhận diện cá nhân trong baseline. |
| Tính hợp pháp/đạo đức dữ liệu | Tệp `05` quy định dữ liệu tổng hợp, mã `SV_01`–`SV_05`, không PII và không gửi PII tới LLM | Phương án mô phỏng có rủi ro riêng tư thấp. Nếu thay bằng dữ liệu người học thật: xin chấp thuận/đồng thuận phù hợp và hướng dẫn GVHD/đơn vị quản lý trước thu thập; tối thiểu hóa, ẩn danh, giới hạn truy cập/lưu giữ; không mặc định rằng dữ liệu đã ẩn danh là được phép công bố. |
| Chạy ứng dụng cục bộ | Native process `Python 3.11 (FastAPI) + Node.js 20.x (React 18 + Vite) + SQLite 3`; bộ ứng dụng cục bộ dự kiến sử dụng `< 2 GB RAM` | Khả thi hoàn toàn. Chạy trực tiếp trên máy cá nhân, không dùng PostgreSQL hoặc Docker. Tệp `01` (Bảng 4.1) và `05` (Bảng 1.1) vẫn xác nhận các laptop cá nhân đáp ứng điều kiện chạy dự án; SQLite 3 là cơ sở dữ liệu chính thức của stack. |
| Colab/Kaggle | Không sử dụng trong stack chính thức; baseline cam kết 0 GPU-hours | Không phụ thuộc Colab/Kaggle hoặc GPU/cloud. Prototype, dữ liệu và phân tích 25 phiên được xử lý cục bộ bằng CPU, với `pandas` trong Python 3.11. |
| LLM API | `Google Gemini API (Free Tier)` + `Replay Log JSON`; thử nghiệm live tùy quota miễn phí | Chốt dùng Google Gemini API Free Tier cho live API. Không phụ thuộc API live để nghiệm thu: khi hết hoặc không có quota, sử dụng Replay Log JSON để phát lại phản hồi; không cam kết hạn mức cố định. |
| Ngân sách | Baseline trực tiếp 0 VNĐ; phương án có phí nhẹ tối đa 200.000 VNĐ trước dự phòng (API/in ấn) và 230.000 VNĐ gồm dự phòng | Khả thi với khả năng chi trả của sinh viên nếu giữ baseline free/local. Mọi khoản chi phải được nhóm/PM duyệt theo Change Request; không phát sinh tự động. |

---

## 5. Trục 4 — Resource Leveling/Smoothing Và So Sánh Trước–Sau

### 5.1. Phương án điều chỉnh tiến độ

Không đổi tổng E của bất kỳ gói WBS nào. Đưa phần việc chuẩn bị độc lập lên sớm hơn vào cuối M2 (tuần 6) và M3 (tuần 9–10); đầu ra nghiệm thu cuối vẫn ở milestone ban đầu:

1. `1.4.1` — đưa **8/30 giờ** thiết kế kịch bản 3 nhóm hành vi sang cuối M2 (tuần 6) và **17/30 giờ** sinh dữ liệu tổng hợp + bộ nhãn sơ bộ sang tuần 9–10 (M3); giữ 5 giờ kiểm tra cuối và chốt dataset ở tuần 11 (M4).
2. `1.4.2` — đưa **5/27 giờ** thiết kế test case, chuẩn bị môi trường và checklist hồi quy sang tuần 10 (M3); giữ 22 giờ chạy test, sửa lỗi và xác nhận kết quả ở tuần 11–12 (M4).
3. `1.5.1` — đưa **12/28 giờ** lập dàn ý, khung báo cáo và viết trước Chương 1–2 (sau khi xong `1.1.2`, `1.2.1`) sang cuối M2 (tuần 6), **5/28 giờ** viết Chương 3 sang tuần 9–10 (M3); giữ 11 giờ hoàn tất số liệu thực nghiệm, biên tập và xuất PDF ở tuần 13–14 (M5).

Đây là Resource Leveling cho phần công việc chuẩn bị rải nền không cần chờ nghiệm thu cuối (không đưa kết quả thực nghiệm chưa có vào báo cáo); trên [GitHub Project #13](https://github.com/users/Stung1406/projects/13) và Schedule Baseline Task 04, các thanh Issue `1.4.1` (`2026-12-21 → 2027-01-02`), `1.4.2` (`2027-01-05 → 2027-01-16`), `1.5.1` (`2027-01-09 → 2027-01-21`) biểu diễn **khung thực thi chính thức theo mạng phụ thuộc PDM**, còn các giờ chuẩn bị dàn ý/kịch bản/template chạy nền sớm hơn trong quỹ năng lực cuối `M2` và `M3` để không làm quá tải tuần thi `M4`–`M5`.

| Milestone | Demand trước | Điều chuyển | Demand sau | Available toàn nhóm | Utilization nhóm sau |
|---|---:|---:|---:|---:|---:|
| M1 | 86,00 | 0,00 | **86,00** | 141,75 | 60,67% |
| M2 | 82,00 | +8,00 (`1.4.1`) + 12,00 (`1.5.1`) | **102,00** | 141,75 | 71,96% |
| M3 | 155,00 | +17,00 (`1.4.1`) + 5,00 (`1.4.2`) + 5,00 (`1.5.1`) | **182,00** | 189,00 | 96,30% |
| M4 | 75,00 | −25,00 (`1.4.1`) − 5,00 (`1.4.2`) | **45,00** | 52,50 | 85,71% |
| M5 | 62,00 | −17,00 (`1.5.1`) | **45,00** | 52,50 | 85,71% |
| **Tổng** | **460,00** | **0,00** | **460,00** | **577,50** | **79,65%** |

### 5.2. Resource Smoothing — phân bổ Demand mục tiêu theo thành viên

Điều chuyển công việc tài liệu, chuẩn bị dữ liệu/test, rà soát chỉ số và UI/test theo năng lực trong Skill Matrix. MA vẫn dẫn dắt quyết định kiến trúc và code lõi; TK/TT nhận cặp thực hiện và kiểm thử; ST/ĐA nhận thêm việc nghiên cứu, định nghĩa chỉ số, tài liệu và rà soát thay vì bị giao code ngoài kỹ năng.

| Thành viên | M1 Demand / Avail / Utilization sau | M2 Demand / Avail / Utilization sau | M3 Demand / Avail / Utilization sau | M4 Demand / Avail / Utilization sau | M5 Demand / Avail / Utilization sau | Tổng Demand / Avail / Utilization sau |
|---|---|---|---|---|---|---|
| **ST** | 18 / 27 = **66,67%** (Tối ưu) | 20 / 27 = **74,07%** (Tối ưu) | 35 / 36 = **97,22%** (Cận biên) | 8 / 10,5 = **76,19%** (Tối ưu) | 9 / 10,5 = **85,71%** (Cận biên) | **90 / 111 = 81,08%** (Tối ưu) |
| **MA** | 16 / 29,25 = **54,70%** (Dư tải) | 22 / 29,25 = **75,21%** (Tối ưu) | 38 / 39 = **97,44%** (Cận biên) | 9 / 10,5 = **85,71%** (Cận biên) | 9 / 10,5 = **85,71%** (Cận biên) | **94 / 118,5 = 79,32%** (Tối ưu) |
| **TT** | 14 / 29,25 = **47,86%** (Dư tải) | 20 / 29,25 = **68,38%** (Tối ưu) | 38 / 39 = **97,44%** (Cận biên) | 10 / 10,5 = **95,24%** (Cận biên) | 9 / 10,5 = **85,71%** (Cận biên) | **91 / 118,5 = 76,79%** (Tối ưu) |
| **ĐA** | 22 / 27 = **81,48%** (Tối ưu) | 20 / 27 = **74,07%** (Tối ưu) | 33 / 36 = **91,67%** (Cận biên) | 8 / 10,5 = **76,19%** (Tối ưu) | 9 / 10,5 = **85,71%** (Cận biên) | **92 / 111 = 82,88%** (Tối ưu) |
| **TK** | 16 / 29,25 = **54,70%** (Dư tải) | 20 / 29,25 = **68,38%** (Tối ưu) | 38 / 39 = **97,44%** (Cận biên) | 10 / 10,5 = **95,24%** (Cận biên) | 9 / 10,5 = **85,71%** (Cận biên) | **93 / 118,5 = 78,48%** (Tối ưu) |
| **Tổng** | **86 / 141,75 = 60,67%** | **102 / 141,75 = 71,96%** | **182 / 189 = 96,30%** | **45 / 52,5 = 85,71%** | **45 / 52,5 = 85,71%** | **460 / 577,5 = 79,65%** |

**Kết quả kiểm tra bắt buộc sau cân bằng:**

- Không thành viên nào vượt 100% ở bất kỳ milestone nào hay toàn dự án. Điểm cao nhất theo milestone là **97,44%** (`MA`, `TT`, `TK` tại `M3`).
- Utilization toàn dự án của cả 5 người nằm trong **76,79%–82,88%**, đều thuộc vùng tối ưu `60%–85%`.
- Chênh lệch toàn dự án: **6,09 điểm phần trăm** (max `82,88%`, min `76,79%`), nhỏ hơn nhiều so với giới hạn **20 điểm phần trăm**.

**Giải trình chi tiết điều chuyển công việc theo đúng Skill Matrix (khớp từng giờ giữa Bảng 2.2 và Bảng 5.2 — 0 giờ lập trình giao ngoài kỹ năng cho `ST`/`ĐA`):**

| Giai đoạn | Biến động giờ (Trước → Sau) | Nội dung điều chuyển chi tiết khớp Skill Matrix |
| :-: | :--- | :--- |
| **`M1`** | `ĐA`: `30 → 22` (`−8,0h`), `TT`: `6 → 14` (`+8,0h`), `MA`: `14,5 → 16` (`+1,5h`), `ST`: `18,5 → 18` (`−0,5h`), `TK`: `17 → 16` (`−1,0h`) | `ĐA` chuyển `8,0h` trích xuất phiếu bài báo (`1.1.2`) & chuẩn hóa biểu mẫu chỉ số (`1.1.3`) sang `TT` (`+8,0h`, mức `3` Learning Analytics & tài liệu); `MA` nhận thêm `+1,5h` tinh chỉnh công thức định lượng (`1.1.3`) giải phóng `ST` (`−0,5h`) và `TK` (`−1,0h`). Giải quyết dứt điểm chênh lệch giữa tổng M1 của `ĐA` sau cân bằng (`22,0h`) với bảng PERT gốc (`30,0h`). |
| **`M2`** | `ST`: `6 → 20` (`+14,0h`), `TK`: `9 → 20` (`+11,0h`), `TT`: `17,5 → 20` (`+2,5h`), `MA`: `27,5 → 22` (`−5,5h`), `ĐA`: `22 → 20` (`−2,0h`) | Tiếp nhận `+20,0h` san tải từ M4–M5: `ST` (`+14,0h`) soạn dàn ý & Chương 1–2 (`1.5.1`, `+8,0h`) cùng thiết kế kịch bản hành vi (`1.4.1`, `+6,0h`); `TK` (`+11,0h`) pair kiến trúc/API docs (`1.2.2`, `+5,5h` giảm tải `MA −5,5h`), hỗ trợ DDL `SQLite 3` (`1.2.3`, `+3,5h`) và khung schema dữ liệu (`1.4.1`, `+2,0h`); `TT` (`+2,5h`) đồng bộ wireframe & rubric (`1.2.3`/`1.4.1`); `ĐA` (`−2,0h`) tập trung toàn lực lõi SRS (`1.2.1`). |
| **`M3`** | `ST`: `7 → 35` (`+28,0h`), `ĐA`: `7 → 33` (`+26,0h`), `MA`: `50 → 38` (`−12,0h`), `TT`: `43 → 38` (`−5,0h`), `TK`: `48 → 38` (`−10,0h`) | Tổng `+54,0h` giao thêm cho `ST`/`ĐA` là **100% công việc phi-lập-trình** đúng thế mạnh (`Learning Analytics = 4`, `SRS/Phạm vi = 3–5`, `PM/Tài liệu = 4`): **(a) `27,0h` san tải từ M4–M5:** tạo & gán nhãn bộ `25` phiên tổng hợp (`1.4.1`: `ST +8,0h`, `ĐA +9,0h`), soạn 30 Test Cases & checklist (`1.4.2`: `ST +3,0h`, `ĐA +2,0h`), viết Chương 3 đặc tả (`1.5.1`: `ST +2,0h`, `ĐA +3,0h`); **(b) `27,0h` công việc phi-lập-trình nội bộ M3 giải phóng trực tiếp cho `MA (−12h)`, `TT (−5h)`, `TK (−10h)`:** điều phối sprint, biên bản họp `1.3.4.4`–`1.3.4.5` & quản trị Issue (`12,0h`: `ST +8,0h`, `ĐA +4,0h`), duyệt bộ test vàng chỉ số & từ điển luật 4 nhóm prompt `1.3.3` (`8,0h`: `ST +4,0h`, `ĐA +4,0h`), biên tập copywriting tiếng Việt, bộ prompt mẫu & UAT `1.3.2`/`1.3.4` (`7,0h`: `ST +3,0h`, `ĐA +4,0h`). |
| **`M4`–`M5`** | `M4`: `75 → 45` (`−30,0h`); `M5`: `62 → 45` (`−17,0h`) | Đưa toàn bộ 5 thành viên về đúng trần tuần thi (`8–10h/người/milestone <= 10,50h`): `TT`/`TK` chạy hồi quy `Pytest`/`Vitest`/`Postman` (`1.4.2`), `MA` vá lỗi kỹ thuật & demo, `ĐA`/`ST` hoàn thiện thực nghiệm (`1.4.3`), báo cáo `baocao_doan.pdf` (`1.5.1`), slide (`1.5.2`) và nghiệm thu (`1.5.3`). |

### 5.3. Bảng cập nhật đồng bộ GitHub Projects

Các mã `#9`–`#24` khớp 1-1 với Issue thật trên [GitHub Project #13](https://github.com/users/Stung1406/projects/13) và `02-github-projects/02_bang_anh_xa_wbs_issues.md`. **Estimate E của mọi WBS được giữ nguyên** (`460,00` giờ); điều chỉnh lịch trên Project #13 (khung 3 tháng `2026-11-02` → `2027-01-31`, 13 tuần / 91 ngày) tách thời điểm khởi động phần chuẩn bị lên sớm hơn mà không giảm tổng effort.

| Issue thật / WBS | Estimate E sau | Assignees / RACI trên Project #13 & phương án hỗ trợ | Start Date (Project #13) | Target Date (Project #13) | Trường đã đồng bộ |
|---|---:|---|---|---|---|
| [#24](https://github.com/Stung1406/project-qldacnttt/issues/24) / `1.1.2` | 33 giờ (không đổi) | ĐA, TK; thêm ST rà tổng hợp/kết nối mục tiêu trong quá trình review | `2026-11-04` *(13d, M1, critical-path)* | `2026-11-16` *(M1, critical-path)* | Estimate, Start/Target Date |
| [#15](https://github.com/Stung1406/project-qldacnttt/issues/15) / `1.2.2` | 24 giờ (không đổi) | MA (A/R); bổ sung TK làm Pair/Backup luồng API/log; ĐA rà yêu cầu/dữ liệu | `2026-11-19` *(9d, M2)* | `2026-11-27` *(M2)* | Estimate, Start/Target Date, Backup RACI |
| [#17](https://github.com/Stung1406/project-qldacnttt/issues/17) / `1.3.2` | 42 giờ (không đổi) | MA (A/R); TK (R) pair logger/diff; TT (R) UI/QA/autosave | `2026-12-11` *(11d, M3, critical-path)* | `2026-12-21` *(M3, critical-path)* | Estimate, Start/Target Date, Assignees |
| [#18](https://github.com/Stung1406/project-qldacnttt/issues/18) / `1.3.3` | 35 giờ (không đổi) | MA (A/R); TK (R) service; ST + ĐA đồng rà chỉ số; TT backup hồi quy | `2026-12-13` *(13d, M3)* | `2026-12-25` *(M3)* | Estimate, Start/Target Date, Backup RACI |
| [#20](https://github.com/Stung1406/project-qldacnttt/issues/20) / `1.3.4` | 58 giờ (không đổi) | TT (A/R); MA (R) backup FE; TK (R) tích hợp/test; ST/ĐA review biểu đồ | `2026-12-22` *(14d, M3, critical-path)* | `2027-01-04` *(M3, critical-path)* | Estimate, Start/Target Date, Assignees |
| [#23](https://github.com/Stung1406/project-qldacnttt/issues/23) / `1.4.1` | 30 giờ (không đổi) | TT (A/R); TK (R) kiểm tra dữ liệu; ST/ĐA góp kịch bản/nhãn; MA (C) | `2026-12-21` *(13d, M4 — san tải sớm sang cuối M3)* | `2027-01-02` *(M4 — san tải sớm sang cuối M3)* | Estimate, Start/Target Date (PDM/CPM Baseline) |
| [#21](https://github.com/Stung1406/project-qldacnttt/issues/21) / `1.4.2` | 27 giờ (không đổi) | TT (A/R); TK (R) chạy test; MA (R) sửa lỗi kỹ thuật; ST review test report | `2027-01-05` *(12d, M4, critical-path)* | `2027-01-16` *(M4, critical-path)* | Estimate, Start/Target Date (PDM/CPM Baseline) |
| [#14](https://github.com/Stung1406/project-qldacnttt/issues/14) / `1.5.1` | 28 giờ (không đổi) | ĐA (R) lead biên tập; ST (A) viết/rà quản lý & kết quả; TK (R) minh chứng | `2027-01-09` *(13d, M5 — san tải sớm song song M4)* | `2027-01-21` *(M5 — san tải sớm song song M4)* | Estimate, Start/Target Date (PDM/CPM Baseline) |
| [#9](https://github.com/Stung1406/project-qldacnttt/issues/9) / `1.5.2` | 18 giờ (không đổi) | ST (A/R); ĐA (R) hỗ trợ nội dung; MA (R) demo kỹ thuật; TT/TK (C) review | `2027-01-16` *(8d, M5, critical-path)* | `2027-01-23` *(M5, critical-path)* | Estimate, Start/Target Date, Assignees |

Các Issue còn lại (`#11`, `#12`, `#13`, `#19`, `#16`, `#22`, `#10`) giữ nguyên `Estimate (E)` và đồng bộ lịch tương ứng trên GitHub Project #13 (`2026-11-02` → `2027-01-31`).

---

## 6. Trục 5 — Kiểm Tra Chéo Nhất Quán Số Liệu

| Kiểm tra | Kết quả |
|---|---|
| Tổng E trước điều chỉnh | M1 86 + M2 82 + M3 155 + M4 75 + M5 62 = **460 giờ**. |
| Tổng E sau điều chỉnh lịch | M1 86 + M2 102 + M3 182 + M4 45 + M5 45 = **460 giờ**. |
| Điều chuyển giờ | `+20` giờ vào M2 (`8 + 12`); `+27` giờ vào M3 (`17 + 5 + 5`); `−30` giờ khỏi M4; `−17` giờ khỏi M5; tổng thay đổi bằng **0 giờ**. |
| Tổng Demand sau theo thành viên | ST 90 + MA 94 + TT 91 + ĐA 92 + TK 93 = **460 giờ**. |
| So sánh baseline theo thành viên | Trước: 55,5 + 115,5 + 97 + 86,5 + 105,5 = **460 giờ**. Sau: **460 giờ**; không xóa giờ cốt lõi. |
| Available Hours | Tổng nhóm **577,50 giờ**, phân bố M1–M5 lần lượt 141,75, 141,75, 189,00, 52,50, 52,50 giờ (bám chuẩn 6–10 h/tuần tuần thường & 4,50–6,00 h/tuần tuần thi). |
| Độ lệch Utilization toàn dự án sau | **6,09 điểm phần trăm** (`82,88% − 76,79%`); `≤ 20`. |
| Giới hạn quá tải sau | Cao nhất theo milestone là **97,44%**; không có tỷ lệ **> 100%**. |
| Thống kê phương sai & độ lệch chuẩn hợp nhất | $\sum V_i = 233{,}11$, $\sigma_{\text{tổng}} = \sqrt{233{,}11} = \mathbf{15{,}27\text{ giờ}}$ (không cộng tuyến tính $\sigma_i$); riêng `M3` chiếm `100{,}22 / 233{,}11 = 42{,}99%` tổng phương sai ($\sigma_{M3} = 10{,}01$h). |
| Khoảng tin cậy `99,73%` vs `Available Hours` | $[414{,}20\text{ ; }505{,}80]$ giờ; cận trên `505,80h < 529,00h` (gồm dự phòng 15%) `< 577,50h` khả dụng toàn dự án. |
| Cảnh báo liên kết rủi ro tải tại `M3` & `M4` | `M3` sau cân bằng đạt `96,30%` (`182/189h`) lại đồng thời là nơi tập trung 3/4 gói rủi ro Cao ($\sigma \ge 4{,}00$h: `1.3.2`, `1.3.3`, `1.3.4`), còn `M4` (`85,71%`, tuần thi) chứa gói rủi ro Cao thứ 4 (`1.4.2`, $\sigma = 4{,}33$h). Bốn gói này chiếm **`48,00%` tổng phương sai toàn dự án** nên bắt buộc duy trì Pair Work `MA–TK`, `AI_MODE=replay` và theo dõi hằng tuần để không phát sinh vượt tải `> 100%`. |

**Kết luận:** Phương án đề xuất xử lý dứt điểm các điểm quá tải M1 & M3–M5 bằng điều chuyển thời điểm chuẩn bị và Resource Smoothing có kiểm soát (0 giờ lập trình giao ngoài kỹ năng). Tổng effort sản phẩm vẫn là `460` giờ; dự phòng `69` giờ trong tệp PERT được theo dõi riêng. Baseline khả dụng (`577,50` giờ) và bảng quy đổi Effort → Duration (`02` Phần 6.3) đã đồng bộ trực tiếp sang lịch biểu PDM/CPM của Task 04.
