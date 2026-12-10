# 01. Cơ Cấu Và Năng Lực Nguồn Lực

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Phạm Đức Anh - MSV: 2451160746  
> **Trạng thái số liệu:** Bản lập kế hoạch; lịch, cấu hình thiết bị, kỹ năng và hạn mức dịch vụ cần thành viên xác nhận trước khi chốt.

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
│   ├── 2.2 Máy phát triển và CSDL cục bộ
│   └── 2.3 Cloud free-tier tùy hạn mức nhà cung cấp
├── 3.0 Phần mềm, công cụ & dữ liệu (Software, APIs & Data)
│   ├── 3.1 IDE, quản lý mã nguồn và thiết kế
│   ├── 3.2 Thư viện mã nguồn mở
│   ├── 3.3 API AI miễn phí nếu có hạn mức; ưu tiên log mô phỏng
│   └── 3.4 Bộ dữ liệu dấu vết tổng hợp/ẩn danh
└── 4.0 Ngân sách & dự phòng (Budget & Contingency)
    ├── 4.1 Chi phí tiền mặt trực tiếp: mục tiêu 0 VNĐ
    ├── 4.2 Nhân công quy đổi giả định, không phải khoản chi tiền mặt
    └── 4.3 Dự phòng kế hoạch 15%
```

| Nhóm RBS | Nguồn lực và mục đích | Đơn vị theo dõi | Cơ sở lập kế hoạch / trạng thái |
|---|---|---|---|
| Nhân lực | 05 thành viên theo vai trò PM, Tech Lead/Dev, Dev/QA và BA; thực hiện WBS 1.1–1.5 | person-hours; Focus Factor | Thành viên, mã SV và vai trò theo `danhsachnhom.md`; giờ rảnh và kỹ năng dưới đây là ước tính cần xác nhận. Focus Factor dùng 0,75, nằm trong khoảng 0,70–0,80. |
| Hạ tầng tính toán & thiết bị | Laptop cá nhân; chạy prototype, CSDL cục bộ; Colab/Kaggle free-tier nếu cần thử nghiệm tính toán | CPU, GB RAM, GPU; GPU-hours; GB RAM; tháng thuê | Cấu hình thật chưa được cung cấp. Ưu tiên chạy cục bộ; GPU-hours miễn phí không được cam kết trước vì tùy hạn mức/chính sách nhà cung cấp. Tháng thuê trả phí dự kiến: 0. |
| Phần mềm, công cụ & dữ liệu | VS Code, Git/GitHub, GitHub Projects nếu được cấp quyền; Draw.io/Figma; thư viện mở; log AI mô phỏng và dataset thử nghiệm | tài khoản, API token, GB | Dùng bản miễn phí/mã nguồn mở; không đưa API key lên GitHub. Kế hoạch dữ liệu là 25 phiên tổng hợp, không chứa dữ liệu định danh thật. |
| Ngân sách & dự phòng | Chi phí tiền mặt trực tiếp, giá trị nhân công quy đổi tham khảo và khoản dự phòng | VNĐ | Mục tiêu tiền mặt 0 VNĐ. Đơn giá nhân công 50.000 VNĐ/person-hour chỉ là giả định để quy đổi kinh tế, không phải thù lao hoặc khoản phải thanh toán. Dự phòng 15% trên giá trị quy đổi cũng không phải tiền mặt được duyệt chi. |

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

Điểm dưới đây là **đánh giá sơ bộ theo vai trò được phân công**, không phải kết quả kiểm tra năng lực hay tự đánh giá đã được thành viên duyệt. Cần xác nhận với từng thành viên trước khi dùng để phân công cuối cùng.

| Kỹ năng cốt lõi | ST | MA | TT | ĐA | TK |
|---|---:|---:|---:|---:|---:|
| Nghiên cứu tài liệu khoa học & Learning Analytics | 4 | 3 | 3 | 4 | 3 |
| Phân tích yêu cầu (SRS, Use Case) & quản lý phạm vi | 3 | 3 | 2 | 5 | 3 |
| Thiết kế kiến trúc hệ thống & CSDL (ERD/SQL) | 3 | 5 | 3 | 3 | 3 |
| Lập trình Backend & xử lý dữ liệu dấu vết / log AI | 2 | 5 | 3 | 2 | 4 |
| Lập trình Frontend & trực quan hóa Dashboard | 2 | 4 | 4 | 3 | 3 |
| Kiểm thử phần mềm (QA/Test) & đánh giá thực nghiệm | 3 | 3 | 5 | 3 | 4 |
| Viết báo cáo NCKH & thuyết trình / quản lý dự án (Git/GitHub) | 4 | 3 | 3 | 4 | 3 |

| Điểm | Mô tả mức độ có thể thực hiện |
|---:|---|
| 1 | Chưa có kinh nghiệm; cần hướng dẫn từng bước |
| 2 | Biết kiến thức/công cụ cơ bản; cần hỗ trợ thường xuyên |
| 3 | Có thể hoàn thành phần việc tiêu chuẩn với rà soát định kỳ |
| 4 | Có thể tự chủ phần việc phức tạp vừa phải và hỗ trợ thành viên khác |
| 5 | Có thể dẫn dắt, thiết kế cách làm và hướng dẫn/duyệt đầu ra của nhóm |

**Nhận xét sơ bộ cần xác nhận:** ST có phân công PM nên được dự kiến mạnh về điều phối và báo cáo; MA có vai trò Tech Lead/Dev nên được dự kiến mạnh về kiến trúc và phát triển; TT và TK có vai trò Dev/QA nên ưu tiên kiểm thử, phát triển và đánh giá; ĐA là BA nên ưu tiên yêu cầu, phạm vi và tài liệu. Các điểm mạnh này là giả thuyết theo vai trò, không thay thế việc từng người xác nhận kỹ năng thực tế. Những mảng có điểm 2–3 cần rà soát chéo, đặc biệt năng lực lập trình của PM/BA và mức độ sẵn sàng dẫn dắt kỹ thuật/QA.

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

Để có phép tính kiểm tra được khi lịch cá nhân chưa được cung cấp, bảng dùng **24 giờ/tuần làm quỹ dự án dự kiến trước đối soát** cho mỗi người. Đây không phải lịch học thật hay lời xác nhận rằng thành viên có sẵn 24 giờ rảnh. Các khoản C (lịch học trùng khung giờ có thể làm dự án), E (thi/ôn thi) và P (bận cá nhân) bên dưới là số liệu mẫu theo người/tuần; thành viên phải thay bằng lịch thực tế. Các khoản khấu trừ được giả định không trùng nhau để tránh trừ hai lần. Nếu lịch thực tế thay đổi, cập nhật C/E/P rồi tính lại.

- C: giờ xung đột với lịch học chính khóa trong quỹ 24 giờ dự kiến.
- E: giờ thi/ôn thi cần dành riêng, không dùng cho dự án.
- P: giờ bận cá nhân khác.
- Focus Factor cố định 0,75 cho phép tính mẫu; không dùng hệ số 1,00.
- Mốc theo yêu cầu: M1 tuần 1–3; M2 tuần 4–6; M3 tuần 7–10; M4 tuần 11–12; M5 tuần 13–14.

### 3.2. Bảng đối soát theo tuần

Mỗi ô ghi `C/E/P → rảnh trước hệ số → Available Hours`, đơn vị giờ. Ví dụ `4/0/4 → 16 → 12` nghĩa là `24 - 4 - 0 - 4 = 16`, rồi `16 × 0,75 = 12`. Các số lịch học, thi và bận cá nhân dưới đây đều là **mẫu dự kiến chưa được xác nhận**.

| Tuần | Milestone | ST: C/E/P → rảnh → khả dụng | MA: C/E/P → rảnh → khả dụng | TT: C/E/P → rảnh → khả dụng | ĐA: C/E/P → rảnh → khả dụng | TK: C/E/P → rảnh → khả dụng |
|---:|---|---|---|---|---|---|
| 1 | M1 | 4/0/4 → 16 → 12,00 | 6/0/3 → 15 → 11,25 | 4/0/5 → 15 → 11,25 | 6/0/4 → 14 → 10,50 | 4/0/4 → 16 → 12,00 |
| 2 | M1 | 4/0/4 → 16 → 12,00 | 6/0/3 → 15 → 11,25 | 4/0/5 → 15 → 11,25 | 6/0/4 → 14 → 10,50 | 4/0/4 → 16 → 12,00 |
| 3 | M1 | 4/0/4 → 16 → 12,00 | 6/0/3 → 15 → 11,25 | 4/0/5 → 15 → 11,25 | 6/0/4 → 14 → 10,50 | 4/0/4 → 16 → 12,00 |
| 4 | M2 | 4/0/4 → 16 → 12,00 | 6/0/3 → 15 → 11,25 | 4/0/5 → 15 → 11,25 | 6/0/4 → 14 → 10,50 | 4/0/4 → 16 → 12,00 |
| 5 | M2 | 4/0/4 → 16 → 12,00 | 6/0/3 → 15 → 11,25 | 4/0/5 → 15 → 11,25 | 6/0/4 → 14 → 10,50 | 4/0/4 → 16 → 12,00 |
| 6 | M2 | 4/0/4 → 16 → 12,00 | 6/0/3 → 15 → 11,25 | 4/0/5 → 15 → 11,25 | 6/0/4 → 14 → 10,50 | 4/0/4 → 16 → 12,00 |
| 7 | M3 | 4/0/4 → 16 → 12,00 | 6/0/3 → 15 → 11,25 | 4/0/5 → 15 → 11,25 | 6/0/4 → 14 → 10,50 | 4/0/4 → 16 → 12,00 |
| 8 | M3 | 4/0/4 → 16 → 12,00 | 6/0/3 → 15 → 11,25 | 4/0/5 → 15 → 11,25 | 6/0/4 → 14 → 10,50 | 4/0/4 → 16 → 12,00 |
| 9 | M3 | 4/0/4 → 16 → 12,00 | 6/0/3 → 15 → 11,25 | 4/0/5 → 15 → 11,25 | 6/0/4 → 14 → 10,50 | 4/0/4 → 16 → 12,00 |
| 10 | M3 | 4/0/4 → 16 → 12,00 | 6/0/3 → 15 → 11,25 | 4/0/5 → 15 → 11,25 | 6/0/4 → 14 → 10,50 | 4/0/4 → 16 → 12,00 |
| 11 | M4 | 4/6/4 → 10 → 7,50 | 6/8/3 → 7 → 5,25 | 4/6/5 → 9 → 6,75 | 6/8/4 → 6 → 4,50 | 4/6/4 → 10 → 7,50 |
| 12 | M4 | 4/8/4 → 8 → 6,00 | 6/6/3 → 9 → 6,75 | 4/8/5 → 7 → 5,25 | 6/6/4 → 8 → 6,00 | 4/8/4 → 8 → 6,00 |
| 13 | M5 | 4/6/4 → 10 → 7,50 | 6/8/3 → 7 → 5,25 | 4/6/5 → 9 → 6,75 | 6/8/4 → 6 → 4,50 | 4/6/4 → 10 → 7,50 |
| 14 | M5 | 4/8/4 → 8 → 6,00 | 6/6/3 → 9 → 6,75 | 4/8/5 → 7 → 5,25 | 6/6/4 → 8 → 6,00 | 4/8/4 → 8 → 6,00 |

### 3.3. Tổng hợp Available Hours theo Milestone và toàn dự án

| Thành viên | M1 (3 tuần) | M2 (3 tuần) | M3 (4 tuần) | M4 (2 tuần) | M5 (2 tuần) | Tổng 14 tuần |
|---|---:|---:|---:|---:|---:|---:|
| ST | 36,00 | 36,00 | 48,00 | 13,50 | 13,50 | **147,00** |
| MA | 33,75 | 33,75 | 45,00 | 12,00 | 12,00 | **136,50** |
| TT | 33,75 | 33,75 | 45,00 | 12,00 | 12,00 | **136,50** |
| ĐA | 31,50 | 31,50 | 42,00 | 10,50 | 10,50 | **126,00** |
| TK | 36,00 | 36,00 | 48,00 | 13,50 | 13,50 | **147,00** |
| **Tổng nhóm** | **171,00** | **171,00** | **228,00** | **61,50** | **61,50** | **693,00** |

Các số trong bảng là giờ-người, đã nhân Focus Factor 0,75. Tổng M1–M5 của từng thành viên bằng tổng 14 tuần; tổng nhóm là tổng 5 thành viên. Bảng này có thể dùng làm mẫu số khi tính `Utilization % = Assigned Work Hours / Available Hours × 100%` trong tài liệu cân bằng nguồn lực, nhưng chỉ sau khi lịch dự kiến được từng thành viên xác nhận và đồng bộ với giờ công việc được giao.

---

## 4. Hiện Trạng Hạ Tầng, Phần Mềm Và Dữ Liệu

### 4.1. Cấu hình thiết bị cá nhân cần xác nhận

Không có cấu hình máy của thành viên trong các tài liệu đầu vào đã đọc. Không tự gán cấu hình mẫu thành cấu hình thật; cập nhật từng ô sau khi thành viên kiểm tra trên máy.

| Mã | CPU / số lõi | RAM (GB) | GPU / VRAM | Ổ đĩa trống (GB) | Hệ điều hành | Trạng thái xác nhận |
|---|---|---:|---|---:|---|---|
| ST | Chưa cung cấp | Chưa xác nhận | Chưa xác nhận / không rõ | Chưa xác nhận | Chưa xác nhận | ST xác nhận và điền |
| MA | Chưa cung cấp | Chưa xác nhận | Chưa xác nhận / không rõ | Chưa xác nhận | Chưa xác nhận | MA xác nhận và điền |
| TT | Chưa cung cấp | Chưa xác nhận | Chưa xác nhận / không rõ | Chưa xác nhận | Chưa xác nhận | TT xác nhận và điền |
| ĐA | Chưa cung cấp | Chưa xác nhận | Chưa xác nhận / không rõ | Chưa xác nhận | Chưa xác nhận | ĐA xác nhận và điền |
| TK | Chưa cung cấp | Chưa xác nhận | Chưa xác nhận / không rõ | Chưa xác nhận | Chưa xác nhận | TK xác nhận và điền |

### 4.2. Hạ tầng tính toán dự kiến

| Tài nguyên | Kế hoạch sử dụng | Định lượng để lập kế hoạch | Chi phí / lưu ý |
|---|---|---|---|
| Laptop cá nhân | Phát triển, chạy web prototype và CSDL cục bộ | 05 máy; CPU/RAM/GPU theo bảng cần xác nhận | Chi phí tăng thêm dự kiến 0 VNĐ; phụ thuộc máy hiện có |
| CSDL và hosting cục bộ | Chạy DB trên máy phát triển, demo trên localhost | 0 tháng thuê hosting/DB trả phí | Không triển khai production toàn trường |
| Google Colab free-tier | Chỉ dùng nếu cần notebook thử nghiệm nhỏ | 0 GPU-hours được bảo đảm trong baseline; hạn mức thực tế cần kiểm tra lúc dùng | Gói miễn phí có thể giới hạn/quy đổi theo chính sách; không phụ thuộc dịch vụ này để hoàn thành prototype |
| Kaggle free-tier | Phương án notebook/dataset phụ trợ nếu tài khoản và điều khoản cho phép | 0 GPU-hours được bảo đảm trong baseline | Hạn mức thay đổi; không giả định luôn có GPU hoặc thời lượng cố định |
| Tổng tài nguyên thuê trả phí | Không dự kiến thuê cloud, GPU hoặc database | 0 tháng thuê; 0 GB RAM cloud cam kết; 0 GPU-hours cam kết | Nếu gói miễn phí không đáp ứng, ưu tiên giảm quy mô và chạy cục bộ, không tự phát sinh chi phí |

### 4.3. Phần mềm, công cụ và dữ liệu

| Hạng mục | Lựa chọn dự kiến | Định lượng / trạng thái | Nguyên tắc chi phí và bảo mật |
|---|---|---|---|
| IDE | Visual Studio Code | 05 môi trường cài đặt dự kiến; từng máy cần xác nhận | Miễn phí; extension chỉ cài từ nguồn tin cậy |
| Quản lý mã nguồn | Git và GitHub repository của nhóm | 01 repository nhóm; quyền truy cập cần xác nhận | Công cụ cơ bản miễn phí; không commit secret hoặc dữ liệu định danh |
| Quản lý tiến độ | GitHub Projects nếu repository được cấp tính năng/quyền; bảng Markdown dự phòng | 01 board dự kiến | Không phát sinh phí dự kiến; milestone phải khớp WBS |
| Vẽ sơ đồ | Draw.io/diagrams.net; Figma chỉ dùng gói miễn phí nếu cần wireframe | 01 bộ sơ đồ | Ưu tiên công cụ miễn phí; không lưu dữ liệu nhạy cảm trên dịch vụ ngoài |
| CSDL | SQLite hoặc PostgreSQL chạy cục bộ, chốt theo thiết kế kỹ thuật | 01 DB thử nghiệm cục bộ | Mã nguồn mở, không thuê DB managed |
| Backend / xử lý dữ liệu | Chọn stack mã nguồn mở phù hợp sau khi chốt thiết kế; ví dụ Python/FastAPI hoặc Node.js/Express, pandas khi cần phân tích | Không khóa stack trước khi Tech Lead xác nhận | Không phát sinh license; ghi phiên bản vào hồ sơ triển khai khi chốt |
| Frontend / biểu đồ | Framework web mã nguồn mở và thư viện biểu đồ phù hợp thiết kế; ví dụ React và Chart.js | Chưa khóa phiên bản | Không dùng tính năng trả phí làm phụ thuộc bắt buộc |
| AI tạo sinh | Ưu tiên dữ liệu log/prompt mô phỏng; API Gemini/OpenAI chỉ thử nghiệm nếu có free-tier còn hiệu lực và được nhóm duyệt | Baseline: 0 API token bắt buộc; nếu không có hạn mức miễn phí thì dùng log mô phỏng | Không tự train LLM; không lưu khóa API trong repository; không đưa dữ liệu cá nhân lên API |
| Dataset nghiên cứu | 25 phiên học tập mô phỏng/tổng hợp, tối thiểu nằm trong yêu cầu 20–30 phiên; dự kiến 5 tài khoản giả lập × 5 phiên | 5 tài khoản giả lập; 0 API token bắt buộc; dung lượng ước tính dưới 0,1 GB (JSON/CSV) | Tạo dữ liệu tổng hợp/ẩn danh, không dùng hồ sơ sinh viên nhận diện được; dung lượng là ước tính, kiểm tra lại sau khi sinh dữ liệu |

Tên thư viện và dịch vụ nêu trên là phương án tham khảo, chưa xác nhận đã cài đặt hoặc đã được cấp quyền. Nhóm chốt stack trước khi phát triển; nếu phiên bản gói miễn phí hoặc API thay đổi, dùng dữ liệu mô phỏng và công cụ cục bộ để giữ chi phí tiền mặt bằng 0.

### 4.4. Ngân sách và dự phòng

| Khoản mục | Cách tính / giả định | Giá trị kế hoạch |
|---|---|---:|
| Chi phí tiền mặt trực tiếp | Phần mềm mã nguồn mở, thiết bị sẵn có, DB/hosting cục bộ, không gọi API trả phí | **0 VNĐ** |
| Nhân công quy đổi tham khảo | 693 person-hours × 50.000 VNĐ/person-hour (đơn giá giả định để so sánh, không phải chi phí thực trả) | 34.650.000 VNĐ |
| Dự phòng kế hoạch | 15% × 34.650.000 VNĐ; khoản dự phòng kinh tế quy đổi, không phải ngân sách tiền mặt được duyệt | 5.197.500 VNĐ |
| Tổng giá trị kinh tế tham khảo | Nhân công quy đổi + dự phòng; không gồm khoản chi tiền mặt | 39.847.500 VNĐ |
| Ngân sách tiền mặt được đề xuất | Chi trực tiếp 0 VNĐ; nếu phát sinh dịch vụ trả phí phải xin duyệt và cập nhật kế hoạch | **0 VNĐ** |

Không cộng giá trị nhân công quy đổi hoặc dự phòng phi tiền mặt vào chi phí tiền mặt của đề tài. Mọi dịch vụ trả phí, kể cả API/hosting, cần được nhóm thống nhất trước; phương án mặc định là không phát sinh chi phí.

---

## 5. Tự Kiểm Tra Chất Lượng Tệp

| Mục tự kiểm | Kết quả / việc cần làm |
|---|---|
| Phép tính Available Hours | Đã kiểm tra theo công thức `24 - C - E - P`, sau đó nhân `0,75`; bảng tổng từng milestone và toàn dự án cộng khớp 14 tuần. Tổng nhóm 693,00 person-hours. |
| Focus Factor | Mọi thành viên dùng 0,75, nằm trong dải bắt buộc 0,70–0,80; không dùng 1,00. |
| Cấu trúc milestone | M1: 3 tuần; M2: 3 tuần; M3: 4 tuần; M4: 2 tuần; M5: 2 tuần; tổng 14 tuần, khớp cây WBS 1.1–1.5. |
| Phạm vi | Không đưa LMS hoàn chỉnh, tự động chấm điểm thay giảng viên, tự huấn luyện LLM, ứng dụng mobile/plugin IDE, hay triển khai production toàn trường vào danh mục công việc. API AI là tùy chọn; baseline sử dụng log mô phỏng. |
| Chi phí | Baseline tiền mặt 0 VNĐ; cloud/API trả phí không phải phụ thuộc bắt buộc. Nhân công quy đổi và dự phòng được tách riêng, ghi rõ là giá trị giả định phi tiền mặt. |
| Thiết bị | Cần ST, MA, TT, ĐA, TK xác nhận các ô CPU, RAM, GPU/VRAM, dung lượng trống và hệ điều hành trong bảng 4.1. Hiện chưa có máy nào được xác nhận. |
| Lịch học, thi và bận cá nhân | Tất cả ô C/E/P ở bảng 3.2 là mẫu tham khảo, chưa phải thời khóa biểu/lịch thi thực. Mỗi thành viên cần xác nhận riêng các tuần 1–14, đặc biệt tuần 11–14; thay số liệu và tính lại tổng trước khi dùng tính Utilization. |
| Skill Matrix | Điểm kỹ năng suy ra sơ bộ từ vai trò trong hồ sơ nhóm, chưa được từng thành viên xác nhận; cần rà soát cả điểm mạnh và kỹ năng cần hỗ trợ. |
| Dataset/API/cloud | Mục tiêu 25 phiên, 5 tài khoản giả lập, dưới 0,1 GB và không cần token API là ước tính thiết kế; kiểm tra dung lượng sau khi tạo. Hạn mức Colab/Kaggle/free-tier không được bảo đảm và cần kiểm tra tại thời điểm sử dụng. |
| Tiêu chí C04, C08, C09, C11 | Đã tự rà các nội dung số học, phạm vi, giả định và khả năng truy vết theo yêu cầu Task 03. Hồ sơ đầu vào không có nguyên văn định nghĩa các mã C04/C08/C09/C11; cần đối chiếu rubric chính thức nếu các mã này có tiêu chí chi tiết riêng. |

**Kết luận tự kiểm:** Phép tính trong baseline nhất quán về số học, nhưng đây chưa phải số liệu khả dụng đã được xác nhận. Phạm vi và chi phí bám Task 01; trước khi dùng làm cơ sở phân công hoặc tính `Utilization %`, cần cập nhật lịch học/thi/bận cá nhân của cả 5 thành viên, cấu hình thiết bị và xác nhận Skill Matrix.
