# 03. Đánh Giá Và Cân Bằng Nguồn Lực

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh
> **Nhóm thực hiện:** `nhom09-66httt2`
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường
> **Người phụ trách tệp:** Nguyễn Trung Kiên - 2451160800 
> **Trạng thái:** Phương án cân bằng và baseline khả dụng (`693,00` giờ) đã được PM và 5 thành viên thống nhất chốt; lịch 14 tuần (`2026-12-21` → `2027-03-28`) và các Issue `#9`–`#24` đã đồng bộ trực tiếp lên GitHub Project #13.

---

## 1. Cơ Sở Và Quy Ước Tính

### 1.1. Tài liệu và giả định đầu vào

Phân tích này đối chiếu danh sách nhóm, tổng quan, phạm vi, WBS, RACI, bảng năng lực/khả dụng, bảng PERT, dự toán hạ tầng/chi phí và hồ sơ `02-github-projects/` ([GitHub Project #13](https://github.com/users/Stung1406/projects/13)):

- Mã Issue `#9`–`#24` là số Issue thật trên kho `Stung1406/project-qldacnttt` khớp 1-1 với 16 gói WBS trong `02-github-projects/02_bang_anh_xa_wbs_issues.md`.
- Lịch 14 tuần tuyệt đối đã được đồng bộ trên Project #13 từ `2026-12-21` đến `2027-03-28` (`M1` tuần 1–3 đến `2027-01-10`; `M2` tuần 4–6 đến `2027-01-31`; `M3` tuần 7–10 đến `2027-02-28`; `M4` tuần 11–12 đến `2027-03-14`; `M5` tuần 13–14 đến `2027-03-28`, riêng `1.1.1`/`#11` hoàn tất sớm `2026-12-07`–`2026-12-11`).
- Số giờ lịch `C/E/P` (`693,00` giờ khả dụng) và Skill Matrix trong tệp `01` đã được PM và 5 thành viên rà soát chốt làm baseline lập kế hoạch chính thức; mọi điều chỉnh thực tế phát sinh sau này áp dụng qua quy trình Change Request.
- Danh sách thành viên: ST = Nguyễn Sơn Tùng; MA = Nguyễn Thị Minh Anh; TT = Nguyễn Thanh Thúy; ĐA = Phạm Đức Anh; TK = Nguyễn Trung Kiên.

### 1.2. Công thức và phân loại

```text
Available Hours theo tuần = (24 giờ quỹ dự án dự kiến - C - E - P) × Focus_Factor
Available Hours theo Milestone = tổng Available Hours của các tuần thuộc Milestone
Utilization (%) = (Demand giờ E được giao / Available Hours) × 100%
```

Focus Factor của cả 5 thành viên là `0,75`, đúng tệp `01`; giờ khả dụng bên dưới dùng trực tiếp tổng theo M1–M5 ở bảng 3.3 của tệp đó. `Demand` trước điều chỉnh lấy trực tiếp từ bảng 4.2 của tệp `02`.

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
| ST | 36,00 | 36,00 | 48,00 | 13,50 | 13,50 | **147,00** |
| MA | 33,75 | 33,75 | 45,00 | 12,00 | 12,00 | **136,50** |
| TT | 33,75 | 33,75 | 45,00 | 12,00 | 12,00 | **136,50** |
| ĐA | 31,50 | 31,50 | 42,00 | 10,50 | 10,50 | **126,00** |
| TK | 36,00 | 36,00 | 48,00 | 13,50 | 13,50 | **147,00** |
| **Tổng khả dụng** | **171,00** | **171,00** | **228,00** | **61,50** | **61,50** | **693,00** |

### 2.2. Utilization trước cân bằng

Mỗi ô ghi `Demand / Available Hours = Utilization (phân loại)`.

| Thành viên | M1 | M2 | M3 | M4 | M5 | Toàn dự án |
|---|---|---|---|---|---|---|
| **ST** | 18,50 / 36 = **51,39%** (Dư tải) | 6,00 / 36 = **16,67%** (Dư tải) | 7,00 / 48 = **14,58%** (Dư tải) | 8,00 / 13,5 = **59,26%** (Dư tải) | 16,00 / 13,5 = **118,52%** (**Quá tải**) | 55,50 / 147 = **37,76%** (Dư tải) |
| **MA** | 14,50 / 33,75 = **42,96%** (Dư tải) | 27,50 / 33,75 = **81,48%** (Tối ưu) | 50,00 / 45 = **111,11%** (**Quá tải**) | 13,00 / 12 = **108,33%** (**Quá tải**) | 10,50 / 12 = **87,50%** (Cận biên) | 115,50 / 136,5 = **84,62%** (Tối ưu) |
| **TT** | 6,00 / 33,75 = **17,78%** (Dư tải) | 17,50 / 33,75 = **51,85%** (Dư tải) | 43,00 / 45 = **95,56%** (Cận biên) | 23,50 / 12 = **195,83%** (**Quá tải**) | 7,00 / 12 = **58,33%** (Dư tải) | 97,00 / 136,5 = **71,06%** (Tối ưu) |
| **ĐA** | 30,00 / 31,5 = **95,24%** (Cận biên) | 22,00 / 31,5 = **69,84%** (Tối ưu) | 7,00 / 42 = **16,67%** (Dư tải) | 11,00 / 10,5 = **104,76%** (**Quá tải**) | 16,50 / 10,5 = **157,14%** (**Quá tải**) | 86,50 / 126 = **68,65%** (Tối ưu) |
| **TK** | 17,00 / 36 = **47,22%** (Dư tải) | 9,00 / 36 = **25,00%** (Dư tải) | 48,00 / 48 = **100,00%** (Cận biên) | 19,50 / 13,5 = **144,44%** (**Quá tải**) | 12,00 / 13,5 = **88,89%** (Cận biên) | 105,50 / 147 = **71,77%** (Tối ưu) |
| **Tổng nhóm** | 86 / 171 = **50,29%** | 82 / 171 = **47,95%** | 155 / 228 = **67,98%** | 75 / 61,5 = **121,95%** | 62 / 61,5 = **100,81%** | 460 / 693 = **66,38%** |

**Điểm nghẽn cần xử lý:** quá tải ở M3 của MA; M4 của MA, TT, ĐA, TK; M5 của ST và ĐA. M3 của TT (95,56%) và M5 của MA/TK (87,50%/88,89%) cận biên; TK cũng chạm đúng 100% tại M3. Các tỷ lệ tổng dự án che khuất quá tải theo giai đoạn, do đó không thể dùng tỷ lệ tổng của riêng MA/TT/ĐA/TK để kết luận không cần cân bằng.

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

Không đổi tổng E của bất kỳ gói WBS nào. Chỉ đưa phần việc chuẩn bị có thể làm độc lập sớm hơn vào M3; đầu ra nghiệm thu cuối vẫn ở milestone ban đầu:

1. `1.4.1` — đưa **25/30 giờ** tạo cấu trúc dữ liệu, kịch bản, generator, dữ liệu tổng hợp và bộ nhãn sơ bộ sang tuần 9–10; giữ 5 giờ kiểm tra cuối và chốt dataset ở tuần 11 (M4).
2. `1.4.2` — đưa **5/27 giờ** thiết kế test case, chuẩn bị môi trường và checklist hồi quy sang tuần 10 (M3); giữ 22 giờ chạy test, sửa lỗi và xác nhận kết quả ở tuần 11–12 (M4).
3. `1.5.1` — đưa **17/28 giờ** lập dàn ý, khung báo cáo, mô tả phương pháp và khung bảng/biểu sang tuần 9–10 (M3); giữ 11 giờ hoàn tất số liệu, biên tập và kết xuất ở tuần 13–14 (M5).

Đây là Resource Leveling cho phần chuẩn bị không cần chờ nghiệm thu cuối; không chuyển kết quả thực nghiệm chưa có sang báo cáo cuối. Do chưa có lịch đường găng chi tiết, ST cần xác nhận các phần này không làm chậm phụ thuộc kiến trúc, code, dữ liệu và nghiệm thu.

| Milestone | Demand trước | Điều chuyển | Demand sau | Available toàn nhóm | Utilization nhóm sau |
|---|---:|---:|---:|---:|---:|
| M1 | 86,00 | 0,00 | **86,00** | 171,00 | 50,29% |
| M2 | 82,00 | 0,00 | **82,00** | 171,00 | 47,95% |
| M3 | 155,00 | +25,00 (`1.4.1`) + 5,00 (`1.4.2`) + 17,00 (`1.5.1`) | **202,00** | 228,00 | 88,60% |
| M4 | 75,00 | −25,00 (`1.4.1`) − 5,00 (`1.4.2`) | **45,00** | 61,50 | 73,17% |
| M5 | 62,00 | −17,00 (`1.5.1`) | **45,00** | 61,50 | 73,17% |
| **Tổng** | **460,00** | **0,00** | **460,00** | **693,00** | **66,38%** |

### 5.2. Resource Smoothing — phân bổ Demand mục tiêu theo thành viên

Điều chuyển công việc tài liệu, chuẩn bị dữ liệu/test, rà soát chỉ số và UI/test theo năng lực trong Skill Matrix. MA vẫn dẫn dắt quyết định kiến trúc và code lõi; TK/TT nhận cặp thực hiện và kiểm thử; ST/ĐA nhận thêm việc nghiên cứu, định nghĩa chỉ số, tài liệu và rà soát thay vì bị giao code ngoài kỹ năng. Các số sau là **mục tiêu phân bổ Demand**, cần cập nhật đồng bộ phân rã người/giờ của các Issue và RACI.

| Thành viên | M1 Demand / Avail / Utilization sau | M2 Demand / Avail / Utilization sau | M3 Demand / Avail / Utilization sau | M4 Demand / Avail / Utilization sau | M5 Demand / Avail / Utilization sau | Tổng Demand / Avail / Utilization sau |
|---|---|---|---|---|---|---|
| **ST** | 20 / 36 = **55,56%** (Dư tải) | 14 / 36 = **38,89%** (Dư tải) | 42 / 48 = **87,50%** (Cận biên) | 8 / 13,5 = **59,26%** (Dư tải) | 9 / 13,5 = **66,67%** (Tối ưu) | **93 / 147 = 63,27%** (Tối ưu) |
| **MA** | 15 / 33,75 = **44,44%** (Dư tải) | 18 / 33,75 = **53,33%** (Dư tải) | 44 / 45 = **97,78%** (Cận biên) | 8 / 12 = **66,67%** (Tối ưu) | 9 / 12 = **75,00%** (Tối ưu) | **94 / 136,5 = 68,86%** (Tối ưu) |
| **TT** | 12 / 33,75 = **35,56%** (Dư tải) | 18 / 33,75 = **53,33%** (Dư tải) | 45 / 45 = **100,00%** (Cận biên) | 10 / 12 = **83,33%** (Tối ưu) | 9 / 12 = **75,00%** (Tối ưu) | **94 / 136,5 = 68,86%** (Tối ưu) |
| **ĐA** | 23 / 31,5 = **73,02%** (Tối ưu) | 18 / 31,5 = **57,14%** (Dư tải) | 27 / 42 = **64,29%** (Tối ưu) | 9 / 10,5 = **85,71%** (Cận biên) | 9 / 10,5 = **85,71%** (Cận biên) | **86 / 126 = 68,25%** (Tối ưu) |
| **TK** | 16 / 36 = **44,44%** (Dư tải) | 14 / 36 = **38,89%** (Dư tải) | 44 / 48 = **91,67%** (Cận biên) | 10 / 13,5 = **74,07%** (Tối ưu) | 9 / 13,5 = **66,67%** (Tối ưu) | **93 / 147 = 63,27%** (Tối ưu) |
| **Tổng** | **86 / 171 = 50,29%** | **82 / 171 = 47,95%** | **202 / 228 = 88,60%** | **45 / 61,5 = 73,17%** | **45 / 61,5 = 73,17%** | **460 / 693 = 66,38%** |

**Kết quả kiểm tra bắt buộc sau cân bằng:**

- Không thành viên nào vượt 100% ở bất kỳ milestone nào hay toàn dự án. Điểm cao nhất là TT tại M3 đúng **100,00%**; MA tại M3 là **97,78%**.
- Utilization toàn dự án của cả 5 người nằm trong **63,27%–68,86%**, đều thuộc vùng 60%–85%.
- Chênh lệch toàn dự án: chênh lệch từ các tỷ lệ chưa làm tròn là **5,60 điểm phần trăm** (max 68,86%, min 63,27%), nhỏ hơn giới hạn **20 điểm phần trăm**. Sai khác 0,01 khi trừ hai ô đã làm tròn là do làm tròn độc lập.
- M1/M2 còn các tỷ lệ dưới 60% do tải công việc ở các milestone này thấp hơn khả dụng; không thể nâng các tỷ lệ đó bằng cách tạo thêm giờ hoặc loại bỏ công việc cốt lõi. Cân bằng ưu tiên tổng tải và loại bỏ quá tải M3–M5.

### 5.3. Bảng cập nhật đồng bộ GitHub Projects

Các mã `#9`–`#24` khớp 1-1 với Issue thật trên [GitHub Project #13](https://github.com/users/Stung1406/projects/13) và `02-github-projects/02_bang_anh_xa_wbs_issues.md`. **Estimate E của mọi WBS được giữ nguyên** (`460,00` giờ); điều chỉnh lịch trên Project #13 (khung 14 tuần `2026-12-21` → `2027-03-28`, riêng `1.1.1`/`#11` xong sớm) tách thời điểm khởi động phần chuẩn bị lên sớm hơn mà không giảm tổng effort.

| Issue thật / WBS | Estimate E sau | Assignees / RACI trên Project #13 & phương án hỗ trợ | Start Date (Project #13) | Target Date (Project #13) | Trường đã đồng bộ |
|---|---:|---|---|---|---|
| [#24](https://github.com/Stung1406/project-qldacnttt/issues/24) / `1.1.2` | 33 giờ (không đổi) | ĐA, TK; thêm ST rà tổng hợp/kết nối mục tiêu trong quá trình review | `2026-12-11` *(Tuần 1)* | `2027-01-04` *(M1)* | Estimate, Start/Target Date |
| [#15](https://github.com/Stung1406/project-qldacnttt/issues/15) / `1.2.2` | 24 giờ (không đổi) | MA (A/R); bổ sung TK làm Pair/Backup luồng API/log; ĐA rà yêu cầu/dữ liệu | `2027-01-17` *(Tuần 4–5)* | `2027-01-25` *(M2)* | Estimate, Start/Target Date, Backup RACI |
| [#17](https://github.com/Stung1406/project-qldacnttt/issues/17) / `1.3.2` | 42 giờ (không đổi) | MA (A/R); TK (R) pair logger/diff; TT (R) UI/QA/autosave | `2027-02-05` *(Tuần 7)* | `2027-02-18` *(M3)* | Estimate, Start/Target Date, Assignees |
| [#18](https://github.com/Stung1406/project-qldacnttt/issues/18) / `1.3.3` | 35 giờ (không đổi) | MA (A/R); TK (R) service; ST + ĐA đồng rà chỉ số; TT backup hồi quy | `2027-02-11` *(Tuần 8)* | `2027-02-23` *(M3)* | Estimate, Start/Target Date, Backup RACI |
| [#20](https://github.com/Stung1406/project-qldacnttt/issues/20) / `1.3.4` | 58 giờ (không đổi) | TT (A/R); MA (R) backup FE; TK (R) tích hợp/test; ST/ĐA review biểu đồ | `2027-02-15` *(Tuần 9)* | `2027-02-28` *(M3)* | Estimate, Start/Target Date, Assignees |
| [#23](https://github.com/Stung1406/project-qldacnttt/issues/23) / `1.4.1` | 30 giờ (không đổi) | TT (A/R); TK (R) kiểm tra dữ liệu; ST/ĐA góp kịch bản/nhãn; MA (C) | **`2027-02-15`** *(Tuần 9 — sớm hơn)* | `2027-03-06` *(M4, chốt dataset)* | Start Date đồng bộ **25h M3 + 5h M4** |
| [#21](https://github.com/Stung1406/project-qldacnttt/issues/21) / `1.4.2` | 27 giờ (không đổi) | TT (A/R); TK (R) chạy test; MA (R) sửa lỗi kỹ thuật; ST review test report | **`2027-02-22`** *(Tuần 10 — sớm hơn)* | `2027-03-12` *(M4, nghiệm thu test)* | Start Date đồng bộ **5h M3 + 22h M4** |
| [#14](https://github.com/Stung1406/project-qldacnttt/issues/14) / `1.5.1` | 28 giờ (không đổi) | ĐA (R) lead biên tập; ST (A) viết/rà quản lý & kết quả; TK (R) minh chứng | **`2027-02-15`** *(Tuần 9 — sớm hơn)* | `2027-03-22` *(M5, hoàn tất báo cáo)* | Start Date đồng bộ **17h M3 + 11h M5** |
| [#9](https://github.com/Stung1406/project-qldacnttt/issues/9) / `1.5.2` | 18 giờ (không đổi) | ST (A/R); ĐA (R) hỗ trợ nội dung; MA (R) demo kỹ thuật; TT/TK (C) review | `2027-03-20` *(Tuần 13)* | `2027-03-25` *(M5)* | Estimate, Start/Target Date, Assignees |

Các Issue còn lại (`#11`, `#12`, `#13`, `#19`, `#16`, `#22`, `#10`) giữ nguyên `Estimate (E)` và đồng bộ lịch tương ứng trên GitHub Project #13 (`2026-12-07` → `2027-03-28`).

---

## 6. Trục 5 — Kiểm Tra Chéo Nhất Quán Số Liệu

| Kiểm tra | Kết quả |
|---|---|
| Tổng E trước điều chỉnh | M1 86 + M2 82 + M3 155 + M4 75 + M5 62 = **460 giờ**. |
| Tổng E sau điều chỉnh lịch | M1 86 + M2 82 + M3 202 + M4 45 + M5 45 = **460 giờ**. |
| Điều chuyển giờ | `+47` giờ vào M3 (`25 + 5 + 17`); `−30` giờ khỏi M4; `−17` giờ khỏi M5; tổng thay đổi bằng **0 giờ**. |
| Tổng Demand sau theo thành viên | ST 93 + MA 94 + TT 94 + ĐA 86 + TK 93 = **460 giờ**. |
| So sánh baseline theo thành viên | Trước: 55,5 + 115,5 + 97 + 86,5 + 105,5 = **460 giờ**. Sau: **460 giờ**; không xóa giờ cốt lõi. |
| Available Hours | Tổng nhóm vẫn **693 giờ**, phân bố M1–M5 lần lượt 171, 171, 228, 61,5, 61,5 giờ; không thay đổi mẫu số. |
| Độ lệch Utilization toàn dự án sau | **5,60 điểm phần trăm** theo tỷ lệ chưa làm tròn; `≤ 20`. |
| Giới hạn quá tải sau | Cao nhất theo milestone là **100,00%**; không có tỷ lệ **> 100%**. |

**Kết luận:** Phương án đề xuất xử lý dứt điểm các điểm quá tải M3–M5 bằng điều chuyển thời điểm chuẩn bị và Resource Smoothing có kiểm soát. Tổng effort sản phẩm vẫn là `460` giờ; dự phòng `69` giờ trong tệp PERT được theo dõi riêng, không phân bổ thành Demand thường xuyên và không dùng để che quá tải baseline. Baseline khả dụng (`693,00` giờ), cấu hình phần cứng và lịch `2026-12-21` → `2027-03-28` đã được đồng bộ hoàn chỉnh lên [GitHub Project #13](https://github.com/users/Stung1406/projects/13) (`02-github-projects/`).
