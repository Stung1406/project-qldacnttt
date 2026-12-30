# 02. Bảng Ước Lượng PERT Và Phân Bổ Công Việc WBS

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Thị Minh Anh - MSV `2451160744` (Tech Lead/Dev, GitHub: `minhanh137`, viết tắt: `MA`)  
> **Tài liệu đối chiếu:** `danhsachnhom.md`, bộ hồ sơ phạm vi (`01_tong_quan_va_muc_tieu.md` – `05_kiem_soat_thay_doi_pham_vi.md`), `02-github-projects/02_bang_anh_xa_wbs_issues.md`, `01_co_cau_va_nang_luc_nguon_luc.md`, `03_danh_gia_va_can_bang_nguon_luc.md`, `04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md`.

---

## Phần 1 — Quy Ước Tính Toán PERT Và Ngưỡng Cảnh Báo Rủi Ro

### 1.1. Sáu công thức chuẩn PERT & Thống kê Bottom-Up
Mỗi gói công việc WBS Cấp 3 (`1.1.1` đến `1.5.3`) được ước lượng theo đơn vị **person-hours** (giờ-người) dựa trên ba điểm kịch bản độc lập (tuyệt đối không gán đối xứng $\pm 20\%$):

1. **Ràng buộc cận & tính lệch phải:**
   $$0 < O_i \le M_i \le P_i$$
   Trong thực tế phát triển phần mềm NCKH, rủi ro kéo dài luôn lớn hơn khả năng rút ngắn nên $100\%$ các gói công việc của nhóm có phân phối lệch phải: $M_i - O_i < P_i - M_i \implies E_i > M_i$. Tỷ số biên độ $P_i/O_i \in [1{,}67\text{ ; }2{,}55]$ trên toàn bộ 16 gói phản ánh đúng lý thuyết ***The Cone of Uncertainty*** (*Construx / Steve McConnell*, biên độ sai số giai đoạn đầu `0,25x–4,0x` trước khi đóng băng SRS, ERD và API Contract), làm căn cứ khoa học cho ước lượng lệch phải và quỹ dự phòng `15%`.
2. **Giá trị kỳ vọng ($E_i$):**
   $$E_i = \frac{O_i + 4M_i + P_i}{6}$$
3. **Độ lệch chuẩn gói ($\sigma_i$):**
   $$\sigma_i = \frac{P_i - O_i}{6}$$
4. **Phương sai gói ($V_i$):**
   $$V_i = \sigma_i^2 = \left(\frac{P_i - O_i}{6}\right)^2$$
5. **Hợp nhất Bottom-Up theo Milestone & Toàn dự án:**
   $$E_{\text{tổng}} = \sum_{i} E_i, \qquad \sigma_{\text{tổng}} = \sqrt{\sum_{i} V_i}$$
   *(Quy tắc thống kê bắt buộc: **Tuyệt đối không cộng tuyến tính** $\sum_{i=1}^{16} \sigma_i = 58{,}67$ giờ; bắt buộc cộng phương sai $V_i$ trước rồi mới khai căn để ra $\sigma_{\text{nhóm}}$ và $\sigma_{\text{tổng}} = \mathbf{15{,}27}$ giờ.)*
6. **Khoảng tin cậy tổng nỗ lực dự án (phân phối chuẩn hóa từ định lý giới hạn trung tâm):**
   - Mức tin cậy **68,26%**: $E_{\text{tổng}} \pm 1\,\sigma_{\text{tổng}}$
   - Mức tin cậy **95,45%**: $E_{\text{tổng}} \pm 2\,\sigma_{\text{tổng}}$
   - Mức tin cậy **99,73%**: $E_{\text{tổng}} \pm 3\,\sigma_{\text{tổng}}$

### 1.2. Quy tắc làm tròn, đồng bộ GitHub Projects & nguyên tắc phân bổ
- **Quy tắc làm tròn:** Tính $V_i = (P_i - O_i)^2 / 36$, $\sum V_i$ và $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$ từ **giá trị chính xác chưa làm tròn trung gian**, sau đó mới làm tròn hiển thị **2 chữ số thập phân** (*half-up*). Chênh lệch làm tròn hiển thị $\pm 0{,}03$ giữa tổng các ô đã làm tròn ($233{,}08$) và giá trị cộng chính xác ($2098/9 = 233{,}11$) không ảnh hưởng đến $\sigma_{\text{tổng}} = \sqrt{2098/9} = 15{,}2680 \approx \mathbf{15{,}27}$ giờ và các khoảng tin cậy.
- **Quy tắc đồng bộ lên GitHub Projects (`Estimate`):** Do bộ số $(O_i, M_i, P_i)$ được xây dựng sao cho $O_i + 4M_i + P_i$ chia hết cho $6$, mọi giá trị $E_i$ đều là số nguyên chẵn (`.00`), nên trường `Estimate` trên [GitHub Project #13](https://github.com/users/Stung1406/projects/13) (`#9`–`#24`) nhận đúng số nguyên giờ $E_i$ của từng gói mà không phát sinh sai số làm tròn.
- **Phân bổ giờ theo RACI (`04_raci_va_kiem_soat_pham_vi.md`):** Chỉ phân bổ giờ thực hiện trực tiếp cho vai trò **`A`** và **`R`**; vai trò **`C`** chỉ nhận giờ rà soát/tham vấn nhỏ và họp định kỳ tuần; vai trò **`I`** có giờ bằng **`0,00`**.
- **Công việc ẩn (Tiêu chí C02):** Các đầu việc ẩn (họp nhóm 14 tuần, tạo và làm sạch 25 phiên dữ liệu mẫu, tích hợp hệ thống và E2E, kiểm thử và *bug fixing*, viết báo cáo NCKH, chuẩn bị slide và video demo dự phòng) đã được **tính gộp trực tiếp** vào $O_i, M_i, P_i$ (chi tiết tại Phần 6.1), **không cộng trùng**.

### 1.3. Bảng quy ước ngưỡng cảnh báo rủi ro 3 mức định lượng
Để khắc phục hoàn toàn sự thiếu nhất quán trước đây giữa `1.3.4` (`5,00`h từng xếp dưới mức Cao) và `1.4.2` (`4,33`h xếp mức Cao), nhóm áp dụng **thang đo 3 mức định lượng cố định** dựa trên $\sigma_i$ và biên độ $P_i - O_i$:

| Mức cảnh báo rủi ro | Ngưỡng định lượng $\sigma_i$ | Biên độ $P_i - O_i$ | Số gói | Danh sách mã WBS thuộc mức |
| :---: | :---: | :---: | :-: | :--- |
| **Thấp** | $\sigma_i < 3{,}50$ giờ | $P_i - O_i < 21$ giờ | 8 | `1.1.3`, `1.2.2`, `1.3.1`, `1.4.1`, `1.4.3`, `1.5.1`, `1.5.2`, `1.5.3` |
| **Trung bình** *(Theo dõi)* | $3{,}50 \le \sigma_i < 4{,}00$ giờ | $21 \le P_i - O_i < 24$ giờ | 4 | `1.1.1`, `1.1.2`, `1.2.1`, `1.2.3` |
| **Cao** *(Cảnh báo rủi ro lớn)* | $\sigma_i \ge 4{,}00$ giờ | $P_i - O_i \ge 24$ giờ | **4** | **`1.3.2`**, **`1.3.3`**, **`1.3.4`**, **`1.4.2`** |

> **Lý do chọn ngưỡng $\sigma_i \ge 4{,}00$ giờ (thay cho ngưỡng minh họa $2{,}00$ giờ cho gói nhỏ):** Cây WBS của nhóm gồm 16 gói Cấp 3 quy mô trung bình $28{,}75$ giờ/gói (đã bao gồm công việc ẩn và họp định kỳ). Ngưỡng $\ge 4{,}00$ giờ (tương ứng độ rộng kịch bản $P_i - O_i \ge 24$ giờ) cô lập chính xác **nhóm 25% gói có độ bất định lớn nhất** (`1.3.2`, `1.3.3`, `1.3.4`, `1.4.2`), vốn đóng góp tới **`48,00%` tổng phương sai toàn dự án** ($111{,}89 / 233{,}11$).

---

## Phần 2 — Bảng PERT Chi Tiết Cho 100% 16 Gói WBS Cấp 3 (Khớp 1-1 GitHub Issues `#9`–`#24`)

### 2.1. Bảng ước lượng PERT 3 điểm, phương sai & cơ sở ước lượng

| Mã WBS | #Issue (Task 02) | Tên gói công việc | Milestone | Phụ trách (`R` - GitHub) & `A` | O (h) | M (h) | P (h) | E (h) | $\sigma$ (h) | $V = \sigma^2$ | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates — Stack chuẩn duy nhất & WBS Cấp 4) |
| :-: | :-: | :--- | :-: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :-: | :--- |
| `1.1.1` | [#11](https://github.com/Stung1406/project-qldacnttt/issues/11) | Xác định mục tiêu, phạm vi & lập kế hoạch quản lý dự án | `M1` | `Wayto1303` *(A: `Stung1406`)* | 21 | 29 | 43 | **30,00** | 3,67 | 13,44 | Trung bình | **Cấp 4:** `1.1.1.1` soạn 05 tệp phạm vi, WBS, RACI, CR (`15h`); `1.1.1.2` **ẩn:** họp kickoff & tuần 1–3, 3 buổi × 1h × 5 TV (`15h`). |
| `1.1.2` | [#24](https://github.com/Stung1406/project-qldacnttt/issues/24) | Nghiên cứu tổng quan tài liệu về Learning Analytics & đánh giá quá trình | `M1` | `Wayto1303`, `kienbest` | 24 | 32 | 46 | **33,00** | 3,67 | 13,44 | Trung bình | **Cấp 4:** `1.1.2.1` tìm lọc & đọc sâu 12–15 bài báo khoa học (`18h`); `1.1.2.2` bảng so sánh & trích dẫn (`6h`); `1.1.2.3` viết Literature Review ~12 trang (`9h`). |
| `1.1.3` | [#12](https://github.com/Stung1406/project-qldacnttt/issues/12) | Xây dựng bộ tiêu chí & chỉ số đánh giá năng lực qua dấu vết học tập và AI | `M1` | `minhanh137`, `Wayto1303` *(A: `Stung1406`)* | 16 | 22 | 34 | **23,00** | 3,00 | 9,00 | Thấp | Định nghĩa 6–8 chỉ số định lượng (edit delta, revision velocity, tỷ lệ prompt 4 nhóm), công thức toán học (`14h`), thang đo 3 nhóm hành vi & 1 vòng phản biện GVHD (`9h`). |
| `1.2.1` | [#13](https://github.com/Stung1406/project-qldacnttt/issues/13) | Khảo sát nhu cầu giảng viên/sinh viên & đặc tả yêu cầu (SRS) | `M2` | `Wayto1303` | 22 | 30 | 44 | **31,00** | 3,67 | 13,44 | Trung bình | **Cấp 4:** `1.2.1.1` khảo sát 10–15 phiếu GV/SV & đặc tả 10–12 Use Cases (`10h`); `1.2.1.2` viết SRS ~20 trang (`9h`); `1.2.1.3` **ẩn:** họp tuần 4–6 cho ST, MA, TT, ĐA (`12h`). |
| `1.2.2` | [#15](https://github.com/Stung1406/project-qldacnttt/issues/15) | Thiết kế kiến trúc hệ thống & luồng thu thập dấu vết học tập/AI | `M2` | `minhanh137` | 16 | 23 | 36 | **24,00** | 3,33 | 11,11 | Thấp | Thiết kế kiến trúc `React 18 + TypeScript + Vite` – `Python 3.11 + FastAPI + pydantic` – `SQLite 3 (src/database/app.db)` – `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON (AI_MODE=replay)`, vẽ 04 sơ đồ trên `Draw.io`, chốt ~12 API contracts (`21h`) + **ẩn:** họp tuần 4–6 phần của `TK` (`3h`). |
| `1.2.3` | [#19](https://github.com/Stung1406/project-qldacnttt/issues/19) | Thiết kế cơ sở dữ liệu (ERD) & nguyên mẫu giao diện (UI/UX Dashboard) | `M2` | `thuyst45-pixel` *(A: `minhanh137`)* | 18 | 26 | 40 | **27,00** | 3,67 | 13,44 | Trung bình | **Cấp 4:** `1.2.3.1` thiết kế ERD 06 bảng (`Users`, `Assignments`, `Submissions`, `Revisions`, `AIInteractions`, `Metrics`) & viết script DDL `SQLite 3 (src/database/app.db)` (`11h`); `1.2.3.2` thiết kế 06 màn hình wireframe trên `Figma Free` (`16h`). |
| `1.3.1` | [#16](https://github.com/Stung1406/project-qldacnttt/issues/16) | Thiết lập môi trường phát triển, khung Backend/Frontend & CSDL | `M3` | `minhanh137`, `kienbest` | 14 | 19 | 30 | **20,00** | 2,67 | 7,11 | Thấp | Khởi tạo `src/frontend` (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` trên `Node.js 20.x LTS`), `src/backend` (`Python 3.11 + FastAPI + pydantic + pandas + difflib`), `src/database` (`SQLite 3` tại `src/database/app.db`), DDL + seed, auth 2 vai trò & `.env.example` mặc định `AI_MODE=replay` (`20h`). |
| `1.3.2` | [#17](https://github.com/Stung1406/project-qldacnttt/issues/17) | Phát triển module ghi nhận lịch sử chỉnh sửa, bản nháp & tương tác AI | `M3` | `minhanh137`, `thuyst45-pixel`, `kienbest` | 28 | 40 | 64 | **42,00** | **6,00** | **36,00** | **Cao** | **Cấp 4:** `1.3.2.1` xây 4–5 API `Python 3.11 + FastAPI + pydantic + difflib` lưu snapshot/diff vào `SQLite 3 (src/database/app.db)` & kết nối `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON (AI_MODE=replay)` (`16h`); `1.3.2.2` xây UI Editor & Diff bằng `React 18 + TypeScript + Vite + Tailwind CSS + react-diff-viewer-continued` (`18h`); `1.3.2.3` **ẩn:** tích hợp luồng autosave, diff & AI logger (`8h`). |
| `1.3.3` | [#18](https://github.com/Stung1406/project-qldacnttt/issues/18) | Phát triển module tính toán chỉ số quá trình & phân loại tương tác AI | `M3` | `minhanh137`, `kienbest` | 22 | 33 | 56 | **35,00** | **5,67** | **32,11** | **Cao** | **Cấp 4:** `1.3.3.1` cài đặt 6–8 công thức chỉ số từ `1.1.3` bằng `Python 3.11 + pandas + difflib` (`15h`); `1.3.3.2` cài đặt **pipeline phân loại 4 nhóm prompt 2 lớp cố định** — Lớp 1 `Rule-based Keyword & Regex Classifier` cục bộ cùng Lớp 2 `Google Gemini API (gemini-2.5-flash, Free Tier)` với fallback về Lớp 1 + `Replay Log JSON` và API metrics (`14h`); `1.3.3.3` **ẩn:** tích hợp pipeline đọc/ghi `SQLite 3 (src/database/app.db)` (`6h`). |
| `1.3.4` | [#20](https://github.com/Stung1406/project-qldacnttt/issues/20) | Phát triển Dashboard trực quan hóa dấu vết quá trình cho giảng viên | `M3` | `thuyst45-pixel`, `minhanh137`, `kienbest` | 45 | 57 | 75 | **58,00** | **5,00** | **25,00** | **Cao** | **Cấp 4:** `1.3.4.1` view bảng tổng hợp & Learning Process Timeline bằng `React 18 + TypeScript + Vite + Tailwind CSS` (`16h`); `1.3.4.2` view so sánh diff side-by-side (`react-diff-viewer-continued`) & biểu đồ tương tác AI (`Chart.js`) (`16h`); `1.3.4.3` **ẩn:** tích hợp E2E với `FastAPI` + `SQLite 3 (src/database/app.db)` (`6h`); `1.3.4.4` **ẩn:** họp tuần 7–8 (`10h`); `1.3.4.5` **ẩn:** họp tuần 9–10 (`10h`). |
| `1.4.1` | [#23](https://github.com/Stung1406/project-qldacnttt/issues/23) | Xây dựng bộ dữ liệu dấu vết học tập mẫu & kịch bản kiểm thử | `M4` | `thuyst45-pixel`, `kienbest` | 22 | 29 | 42 | **30,00** | 3,33 | 11,11 | Thấp | **Cấp 4:** `1.4.1.1` **ẩn:** sinh, chuẩn hóa & làm sạch 25 phiên mẫu ẩn danh (`SV_01`–`SV_05`) dạng seed `SQLite 3 (src/database/app.db)` và `Replay Log JSON` (`14h`); `1.4.1.2` soạn Test Plan & 30 Test Cases cho `Pytest`, `Vitest`, `Postman` ở chế độ `AI_MODE=replay` (`6h`); `1.4.1.3` **ẩn:** họp tuần 11–12 (`10h`). |
| `1.4.2` | [#21](https://github.com/Stung1406/project-qldacnttt/issues/21) | Kiểm thử chức năng, đo lường chỉ số & hiệu chỉnh thuật toán/giao diện | `M4` | `thuyst45-pixel`, `minhanh137`, `kienbest` | 18 | 25 | 44 | **27,00** | **4,33** | **18,78** | **Cao** | **Cấp 4:** `1.4.2.1` chạy 30 Test Cases tích hợp bằng `Pytest` (Backend), `Vitest` (Frontend) & `Postman` (API) trên seed `SQLite 3` + `Replay Log JSON`, tinh chỉnh trọng số và biểu đồ (`13h`); `1.4.2.2` **ẩn:** lập bug log, vá 10–15 lỗi & kiểm thử hồi quy ở chế độ `AI_MODE=replay` (`14h`). |
| `1.4.3` | [#22](https://github.com/Stung1406/project-qldacnttt/issues/22) | Phân tích kết quả thực nghiệm & đánh giá hiệu quả hỗ trợ chấm điểm | `M4` | `thuyst45-pixel`, `Wayto1303` *(A: `Stung1406`)* | 12 | 17 | 28 | **18,00** | 2,67 | 7,11 | Thấp | Tổng hợp số liệu chạy trên 25 phiên bằng `Python 3.11 + pandas`, lập bảng đối chiếu 3 nhóm kịch bản & 3–4 biểu đồ so sánh đánh giá truyền thống với đánh giá quá trình, viết báo cáo thực nghiệm ~10–12 trang (`18h`). |
| `1.5.1` | [#14](https://github.com/Stung1406/project-qldacnttt/issues/14) | Viết báo cáo tổng kết đề tài NCKH (`baocao_doan.pdf`) | `M5` | `Wayto1303`, `kienbest` *(A: `Stung1406`)* | 20 | 27 | 40 | **28,00** | 3,33 | 11,11 | Thấp | **Cấp 4:** `1.5.1.1` **ẩn/chính:** viết Chương 1–3 & chuẩn hóa sơ đồ `Draw.io` (`14h`); `1.5.1.2` viết Chương 4–5, phụ lục, trích dẫn & xuất `docs/baocao_doan.pdf` bằng `Markdown-to-PDF` (`14h`). |
| `1.5.2` | [#9](https://github.com/Stung1406/project-qldacnttt/issues/9) | Chuẩn bị slide thuyết trình & kịch bản chạy demo hệ thống | `M5` | `Stung1406`, `minhanh137`, `Wayto1303` | 13 | 17 | 27 | **18,00** | 2,33 | 5,44 | Thấp | **Ẩn trọn gói (`C02`, `18h`):** Thiết kế 18–22 slide trên `PowerPoint` & kịch bản demo 3 bước (`10h`) + quay 01 video demo dự phòng (5–7 phút) bằng `OBS Studio`, chụp ảnh fallback & 02 buổi diễn tập *dry-run* (`8h`). |
| `1.5.3` | [#10](https://github.com/Stung1406/project-qldacnttt/issues/10) | Rà soát nghiệm thu nội bộ, kiểm tra chuẩn GitHub & nộp bài | `M5` | `Stung1406` | 11 | 15 | 25 | **16,00** | 2,33 | 5,44 | Thấp | Phần lõi rà soát & nghiệm thu nội bộ (`6,00h` do duy nhất `ST` chủ trì tuần tự: `ST` tổng duyệt & nộp PR `2,50h` + kiểm tra chéo cùng `MA 1,50h`, `TT 1,00h`, `ĐA 0,50h`, `TK 0,50h` trên `Visual Studio Code` & `GitHub Projects #13`) + **ẩn:** họp 2 buổi cuối kỳ (`2 × 1h × 5 TV = 10,00h`). |
| **Tổng** | **16 Issues** | **Toàn bộ WBS Cấp 3 (Baseline trước dự phòng)** | **M1–M5** | **5 thành viên** | **322** | **441** | **674** | **460,00** | **15,27** | **233,11** | **4 Cao / 4 TB / 8 Thấp** | **Khớp 100% 16 gói WBS Cấp 3 & 28 đầu việc Cấp 4 ($\le 18$h) trong `03_wbs_phan_ra_cong_viec.md`.** |

---

## Phần 3 — Bảng Tổng Hợp Bottom-Up Theo Milestone (WBS Cấp 2) Và Dự Phòng

| Mã WBS Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng $O$ | Tổng $M$ | Tổng $P$ | Tổng $E$ (h) | Tổng phương sai $\sum V_i$ | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ | Nhận xét rủi ro |
| :-: | :--- | :-: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `1.1` | `M1` — Khởi tạo & Nghiên cứu cơ sở lý thuyết | 3 | 61 | 83 | 123 | **86,00** | 35,89 | 5,99 | Trung bình; chủ yếu từ phạm vi đọc 12–15 bài báo (`1.1.2`). |
| `1.2` | `M2` — Phân tích yêu cầu & Thiết kế hệ thống | 3 | 56 | 79 | 120 | **82,00** | 38,00 | 6,16 | Trung bình; cần khóa sớm SRS (`1.2.1`) & ERD/wireframe (`1.2.3`). |
| `1.3` | `M3` — Xây dựng & Tích hợp hệ thống prototype | 4 | 109 | 149 | 225 | **155,00** | **100,22** | **10,01** | **Cao nhất dự án** (`42,99%` tổng phương sai); hội tụ 3/4 gói rủi ro cao (`1.3.2`, `1.3.3`, `1.3.4`). |
| `1.4` | `M4` — Thử nghiệm, Kiểm thử & Đánh giá kết quả | 3 | 52 | 71 | 114 | **75,00** | 37,00 | 6,08 | Nhạy cảm tuần thi; `1.4.2` ($\sigma=4{,}33$) quyết định tỷ lệ pass $\ge 85\%$. |
| `1.5` | `M5` — Tổng kết, Hoàn thiện hồ sơ & Bàn giao | 3 | 44 | 59 | 92 | **62,00** | 22,00 | 4,69 | Thấp nhất; rủi ro chính là lịch thi cuối kỳ (đã san tải sớm `1.5.1`). |
| **1.0** | **Tổng cơ sở — Baseline Effort (`100% In-Scope`)** | **16** | **322** | **441** | **674** | **460,00** | **233,11** | **15,27** | Không cộng tuyến tính $\sum \sigma_i = 58{,}67$; dùng $\sqrt{233{,}11} = 15{,}27$. |
| — | **Dự phòng — Contingency Reserve (`15%`)** | — | — | — | — | **69,00** | — | — | Chọn `15%` (giữa khung `10%–20%`, tương đương $4{,}52\,\sigma_{\text{tổng}}$) do 4 gói $\sigma \ge 4{,}00$h chiếm `48,00%` phương sai và tuần thi M4–M5 công suất giảm còn `4,50–6,00 h/tuần`. |
| — | **Tổng kế hoạch — Baseline + Dự phòng** | **16** | — | — | — | **529,00** | — | — | Chiếm **`91,60%`** tổng quỹ khả dụng `Available Hours = 577,50h` (dư đệm `48,50h`). |

---

## Phần 4 — Phân Tích Khoảng Tin Cậy (`68,26% / 95,45% / 99,73%`) Và Xác Suất Hoàn Thành ($Z$-Score)

### 4.1. Bảng khoảng tin cậy tổng nỗ lực toàn dự án ($E_{\text{tổng}} = 460{,}00$h, $\sigma_{\text{tổng}} = \sqrt{2098/9} \approx 15{,}2680$h)

| Mức độ tin cậy | Công thức | Khoảng tin cậy nỗ lực (giờ) | Đối chiếu quỹ khả dụng (`577,50h`) & Kế hoạch (`529,00h`) | Đánh giá khả thi |
| :---: | :---: | :---: | :--- | :--- |
| **`68,26%`** | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | **`[444,73 ; 475,27]` giờ** | Cận trên `475,27h` thấp hơn `577,50h` (dư `102,23h`) và thấp hơn `529,00h` | **Đạt (Khả thi cao)** |
| **`95,45%`** | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | **`[429,46 ; 490,54]` giờ** | Cận trên `490,54h` thấp hơn `577,50h` (dư `86,96h`) và thấp hơn `529,00h` | **Đạt (Khả thi cao)** |
| **`99,73%`** | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | **`[414,20 ; 505,80]` giờ** | Cận trên `505,80h` thấp hơn `577,50h` (dư `71,70h`); quỹ dự phòng `15% = 69,00h` (`529,00h`) bao phủ vượt cả ngưỡng $3\sigma_{\text{tổng}}$ | **Đạt toàn cục** *(vẫn bắt buộc cân bằng tải cục bộ ở M3–M5 theo tệp `03` do quỹ tuần thi M4–M5 hẹp)* |

### 4.2. Phân tích xác suất hoàn thành ($Z$-score)
1. **Theo quỹ nỗ lực toàn dự án (Effort Capacity):**
   - So với tổng quỹ khả dụng $T_{\text{avail}} = 577{,}50$ giờ:
     $$Z_{\text{avail}} = \frac{577{,}50 - 460{,}00}{15{,}2680} = \mathbf{7{,}70} \implies P(E \le 577{,}50) > \mathbf{99{,}99\%}$$
   - So với tổng nỗ lực kế hoạch gồm 15% dự phòng $T_{\text{kế hoạch}} = 529{,}00$ giờ:
     $$Z_{\text{kế hoạch}} = \frac{529{,}00 - 460{,}00}{15{,}2680} = \mathbf{4{,}52} \implies P(E \le 529{,}00) > \mathbf{99{,}99\%}$$
2. **Mở rộng theo Đường găng PERT/CPM (đồng bộ 1-1 với `04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md`):**
   - Chuỗi 11 gói găng (`1.1.1 -> 1.1.2 -> 1.1.3 -> 1.2.1 -> 1.3.1 -> 1.3.2 -> 1.3.4 -> 1.4.2 -> 1.4.3 -> 1.5.2 -> 1.5.3`) có tổng thời lượng đường găng $D_{CP} = \mathbf{91}$ **ngày lịch** (`2026-11-02 → 2027-01-31`), tổng phương sai thời lượng trên đường găng (tính chính xác không làm tròn trung gian theo cận trên bảo thủ 11 nút $TF=0$) là $\sum_{i \in CP} \sigma_{D,i}^2 = \mathbf{19{,}18\text{ ngày}^2}$, độ lệch chuẩn đường găng $\sigma_{CP} = \sqrt{19{,}1822} = \mathbf{4{,}38}$ **ngày** *(ghi chú chuyên sâu PDM: nếu loại trừ `1.1.1` do cạnh găng `1.1.1 -> 1.1.2` là `SS+2`, 10 gói Duration-Critical có $\sum \sigma_{D,i}^2 = 17{,}15\text{ ngày}^2 \implies \sigma_{CP} = 4{,}14\text{ ngày}$)*.
   - Tại mốc mục tiêu $T_{\text{mục tiêu}} = 91$ ngày:
     $$Z_{CP} = \frac{91 - 91}{4{,}38} = \mathbf{0{,}00} \implies P(X \le 91) = \mathbf{50{,}00\%}$$
   - **Ý nghĩa điều hành:** Dù quỹ tổng giờ-người toàn dự án rất an toàn ($> 99{,}99\%$), trên trục lịch 91 ngày thì xác suất hoàn thành đúng hạn cơ sở mới đạt **$50{,}00\%$** (chưa đạt ngưỡng an toàn $85\%$ yêu cầu $Z \ge 1{,}04$). Do đó, Task 04 phải triển khai kịch bản nén tiến độ (*Fast Tracking* kết hợp *Crashing* có kiểm soát) tạo vùng đệm $5\text{–}6$ ngày trước hạn `Day 91`.

---

## Phần 5 — Danh Sách Gói Rủi Ro Cao ($\sigma \ge 4{,}00$h) Và Biện Pháp Giảm Thiểu

Bốn gói trọng điểm dưới đây chiếm **48,00% tổng phương sai toàn dự án** ($111{,}89 / 233{,}11$) và cần được Tech Lead (`MA`), QA (`TT`) cùng PM (`ST`) theo dõi sát hằng tuần:

| Mã WBS | #Issue | Tên gói công việc | $P - O$ (h) | $\sigma$ (h) | $V = \sigma^2$ | Tỷ trọng phương sai | Nguyên nhân bất định chính | Biện pháp kiểm soát & giảm thiểu cụ thể |
| :-: | :-: | :--- | ---: | ---: | ---: | ---: | :--- | :--- |
| **`1.3.2`** | `#17` | Phát triển module thu thập dấu vết bài làm & AI | 36 | **6,00** | **36,00** | **15,44%** | Cơ chế autosave dễ tạo bản nháp rác khi gõ nhanh; thuật toán diff `difflib`; giới hạn `10 RPM` của `Google Gemini API (gemini-2.5-flash, Free Tier)`. | Spike kỹ thuật sớm cuối M2; áp dụng Pair Work `MA–TK`; vận hành mặc định `AI_MODE=replay` (`Replay Log JSON`); đóng băng API contract ở Day 41 để không nghẽn `1.3.3`. |
| **`1.3.3`** | `#18` | Phát triển module phân tích & tính toán chỉ số | 34 | **5,67** | **32,11** | **13,78%** | Ranh giới 4 nhóm mục đích prompt AI dễ nhập nhằng; cần tinh chỉnh trọng số 6–8 chỉ số để tách bạch 3 kịch bản hành vi sinh viên. | Khóa **pipeline 2 lớp cố định** (Lớp 1 `Rule-based Keyword & Regex Classifier` cục bộ cùng Lớp 2 `Gemini API` có fallback về Lớp 1 + `Replay Log JSON`); `ST/ĐA` duyệt bộ test vàng trước khi tích hợp. |
| **`1.3.4`** | `#20` | Phát triển Dashboard trực quan hóa dấu vết cho giảng viên | 30 | **5,00** | **25,00** | **10,72%** | Điểm hội tụ tích hợp E2E giữa `1.3.2`, `1.3.3` với nhiều biểu đồ `Chart.js` và `react-diff-viewer-continued`; dễ phát sinh lệch API contract. | Khóa wireframe `Figma Free` & Mock Data sớm; chia nhỏ component giữa `TT–MA–TK` (`MA` backup FE); ưu tiên hoàn thành trước view Timeline và Bảng tổng hợp. |
| **`1.4.2`** | `#21` | Kiểm thử chức năng, đo lường chỉ số & hiệu chỉnh hệ thống | 26 | **4,33** | **18,78** | **8,06%** | Thực hiện trong tuần thi M4 (công suất giảm còn `5,25 h/tuần/người`); dễ phát sinh chuỗi bug hồi quy trên 25 phiên dữ liệu mẫu. | San tải 5h viết test case từ tuần 10; nhận sẵn bộ 25 phiên từ `1.4.1` trước 2 ngày (`TF=2`); chạy hồi quy offline hoàn toàn bằng `AI_MODE=replay` trên `Pytest`, `Vitest`, `Postman`. |
| **Tổng** | **4 Issues** | **Nhóm 25% gói rủi ro cao ($\sigma \ge 4{,}00$h)** | — | — | **111,89** | **48,00%** | — | **Quỹ dự phòng `69,00h` (15%) ưu tiên giải ngân kiểm soát trước hết cho 4 gói này.** |

---

## Phần 6 — Các Bảng Liên Kết Chi Tiết (Công Việc Ẩn, RACI, Duration Task 04 & Nguồn Lực Phi Nhân Sự)

### 6.1. Chi tiết công việc ẩn đã lồng ghép (`164,00`h) & Đối chiếu loại trừ 5 Out-of-Scope (`02_tuyen_bo_pham_vi.md`)

| STT | Nhóm công việc ẩn (Tiêu chí C02) | Mô tả định lượng cụ thể | Mã WBS gắn kết | Số giờ ẩn nằm trong $E$ |
| :-: | :--- | :--- | :-: | ---: |
| 1 | **Họp nhóm định kỳ (14 buổi — 14 đơn vị tuần năng lực)** | 14 buổi họp đồng bộ tiến độ, review chéo & xử lý vướng mắc (1 giờ/buổi × 5 thành viên = 5,00h/buổi; ánh xạ vào 13 tuần lịch PDM Task 04 trong đó tuần cuối M5 gồm 1 buổi rà soát trước nghiệm thu + 1 buổi tổng duyệt bàn giao):<br>• `M1` (3 buổi): 15,00h → gắn `1.1.1`<br>• `M2` (3 buổi): 15,00h → `1.2.1` (12,00h cho ST/MA/TT/ĐA) + `1.2.2` (3,00h cho TK)<br>• `M3` (4 buổi): 20,00h → gắn `1.3.4` (`1.3.4.4`: 10h, `1.3.4.5`: 10h)<br>• `M4` (2 buổi): 10,00h → gắn `1.4.1`<br>• `M5` (2 buổi): 10,00h → gắn `1.5.3` | `1.1.1`, `1.2.1`, `1.2.2`, `1.3.4`, `1.4.1`, `1.5.3` | **70,00** |
| 2 | **Thu thập, tạo & làm sạch dữ liệu mẫu (`25` phiên)** | Sinh, chuẩn hóa và ẩn danh **25 phiên học tập giả lập** (`SV_01`–`SV_05` × 5 phiên × nhiều bản nháp và log AI thuộc 3 kịch bản hành vi) thành dữ liệu seed `SQLite 3 (src/database/app.db)` và `Replay Log JSON` sạch | `1.4.1` | **14,00** |
| 3 | **Tích hợp hệ thống (Integration & E2E)** | Nối luồng *autosave*/diff/AI logger (`1.3.2`: 8,00h), tích hợp pipeline tính chỉ số (`1.3.3`: 6,00h) và kết nối E2E Dashboard–Backend–DB (`1.3.4`: 6,00h) | `1.3.2`, `1.3.3`, `1.3.4` | **20,00** |
| 4 | **Kiểm thử & sửa lỗi (*Bug Fixing* + *Regression Test*)** | Lập bug log từ 30 Test Cases, tái hiện và vá ~10–15 lỗi logic chỉ số/API/UI, chạy kiểm thử hồi quy ở chế độ `AI_MODE=replay` đảm bảo $\ge 85\%$ pass rate | `1.4.2` | **14,00** |
| 5 | **Viết & biên tập báo cáo NCKH** | Soạn thảo 45–55 trang báo cáo `docs/baocao_doan.pdf` bằng `Markdown-to-PDF`, chuẩn hóa bảng số liệu, sơ đồ `Draw.io`, trích dẫn tài liệu `1.1.2` và phụ lục | `1.5.1` | **28,00** |
| 6 | **Chuẩn bị slide bảo vệ & video/ảnh demo dự phòng** | Trọn gói `1.5.2`: thiết kế 18–22 slide trên `PowerPoint` & soạn kịch bản demo (`10,00h`), quay 01 video demo dự phòng (5–7 phút) bằng `OBS Studio`, chụp ảnh fallback & chạy 02 buổi *dry-run* (`8,00h`) | `1.5.2` | **18,00** |
| **Tổng** | **Tổng khối lượng công việc ẩn đã lồng ghép** | **Đã bao gồm 100% trong $E = 460{,}00$ giờ (không cộng thêm)** | **11 gói WBS** | **164,00** |

**Đối chiếu loại trừ 5 hạng mục Out-of-Scope (`02_tuyen_bo_pham_vi.md`) & `#25 [CR-01]`:**

| STT | Hạng mục Out-of-Scope (`02_tuyen_bo_pham_vi.md`) | Trạng thái trong PERT | Số giờ ước lượng | Lý do kiểm soát phạm vi |
| :-: | :--- | :--- | ---: | :--- |
| 1 | Xây dựng hệ thống quản lý đào tạo (LMS) hoàn chỉnh (học phí, thời khóa biểu, điểm danh, quản trị toàn trường) | **Đã loại trừ** | **0,00** | Chỉ làm quản lý bài tập/phiên nộp mẫu phục vụ prototype đánh giá dấu vết (`1.3.1`–`1.3.4`). |
| 2 | Tự động chấm điểm thay thế hoàn toàn giảng viên | **Đã loại trừ** | **0,00** | Hệ thống chỉ xuất chỉ số và dòng thời gian hỗ trợ ra quyết định (Decision Support) trên Dashboard (`1.3.4`). |
| 3 | Tự huấn luyện mô hình ngôn ngữ lớn (LLM) riêng | **Đã loại trừ** | **0,00** | Vận hành mặc định bằng `Replay Log JSON (AI_MODE=replay)` và kiểm chứng trực tuyến bằng `Google Gemini API (gemini-2.5-flash, Free Tier)`, không có gói train/fine-tune LLM. |
| 4 | Ứng dụng di động (Mobile App Native) và plugin IDE chuyên sâu | **Đã loại trừ** | **0,00** | Chỉ phát triển 01 Web App thử nghiệm chuẩn (`React 18`) đáp ứng luồng cốt lõi (`1.2.3`, `1.3.2`, `1.3.4`). |
| 5 | Triển khai vận hành quy mô toàn trường (*Production scale*) | **Đã loại trừ** | **0,00** | Chạy trên môi trường cục bộ (*localhost*) và tập dữ liệu kiểm thử 25 phiên (`1.4.1`–`1.4.2`). |

### 6.2. Ma trận phân bổ giờ công kỳ vọng ($E$) theo 5 thành viên & Đối chiếu `Available Hours`

| Milestone | Mã WBS | Tên gói công việc | ST (PM) | MA (Tech Lead) | TT (Dev/QA) | ĐA (BA) | TK (Dev/QA) | Tổng $E$ (giờ) |
| :-: | :-: | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `M1` | `1.1.1` | Xác định mục tiêu, phạm vi & lập kế hoạch quản lý dự án | 10,00 *(A)* | 4,00 *(C)* | 4,00 *(C)* | 8,00 *(R)* | 4,00 *(C)* | **30,00** |
| `M1` | `1.1.2` | Nghiên cứu tổng quan tài liệu Learning Analytics & quá trình | 2,50 *(C)* | 2,50 *(C)* | 0,00 *(I)* | 15,00 *(A/R)* | 13,00 *(R)* | **33,00** |
| `M1` | `1.1.3` | Xây dựng bộ tiêu chí & chỉ số đánh giá năng lực | 6,00 *(A)* | 8,00 *(R)* | 2,00 *(C)* | 7,00 *(R)* | 0,00 *(I)* | **23,00** |
| — | **Cộng M1** | **Giai đoạn 1.1 (Tuần 1–3)** | **18,50** | **14,50** | **6,00** | **30,00** | **17,00** | **86,00** |
| `M2` | `1.2.1` | Khảo sát nhu cầu GV/SV & đặc tả yêu cầu (SRS) | 4,50 *(C)* | 5,00 *(C)* | 4,50 *(C)* | 17,00 *(A/R)* | 0,00 *(I)* | **31,00** |
| `M2` | `1.2.2` | Thiết kế kiến trúc hệ thống & luồng thu thập dấu vết | 1,50 *(C)* | 14,50 *(A/R)* | 0,00 *(I)* | 2,50 *(C)* | 5,50 *(C)* | **24,00** |
| `M2` | `1.2.3` | Thiết kế CSDL (ERD) & nguyên mẫu UI/UX Dashboard | 0,00 *(I)* | 8,00 *(A)* | 13,00 *(R)* | 2,50 *(C)* | 3,50 *(C)* | **27,00** |
| — | **Cộng M2** | **Giai đoạn 1.2 (Tuần 4–6)** | **6,00** | **27,50** | **17,50** | **22,00** | **9,00** | **82,00** |
| `M3` | `1.3.1` | Thiết lập môi trường phát triển, khung BE/FE & CSDL | 0,00 *(I)* | 10,00 *(A/R)* | 2,00 *(C)* | 0,00 *(I)* | 8,00 *(R)* | **20,00** |
| `M3` | `1.3.2` | Phát triển module ghi nhận chỉnh sửa, bản nháp & tương tác AI | 0,00 *(I)* | 16,00 *(A/R)* | 14,00 *(R)* | 0,00 *(I)* | 12,00 *(R)* | **42,00** |
| `M3` | `1.3.3` | Phát triển module tính toán chỉ số & phân loại tương tác AI | 2,00 *(C)* | 16,00 *(A/R)* | 0,00 *(I)* | 2,00 *(C)* | 15,00 *(R)* | **35,00** |
| `M3` | `1.3.4` | Phát triển Dashboard trực quan hóa dấu vết cho giảng viên | 5,00 *(C)* | 8,00 *(R)* | 27,00 *(A/R)* | 5,00 *(C)* | 13,00 *(R)* | **58,00** |
| — | **Cộng M3** | **Giai đoạn 1.3 (Tuần 7–10)** | **7,00** | **50,00** | **43,00** | **7,00** | **48,00** | **155,00** |
| `M4` | `1.4.1` | Xây dựng bộ dữ liệu mẫu (25 phiên) & kịch bản kiểm thử | 3,00 *(C)* | 3,00 *(C)* | 8,50 *(A/R)* | 5,00 *(C)* | 10,50 *(R)* | **30,00** |
| `M4` | `1.4.2` | Kiểm thử chức năng, đo lường chỉ số & hiệu chỉnh hệ thống | 0,00 *(I)* | 8,00 *(R)* | 10,00 *(A/R)* | 0,00 *(I)* | 9,00 *(R)* | **27,00** |
| `M4` | `1.4.3` | Phân tích kết quả thực nghiệm & đánh giá hiệu quả | 5,00 *(A)* | 2,00 *(C)* | 5,00 *(R)* | 6,00 *(R)* | 0,00 *(I)* | **18,00** |
| — | **Cộng M4** | **Giai đoạn 1.4 (Tuần 11–12)** | **8,00** | **13,00** | **23,50** | **11,00** | **19,50** | **75,00** |
| `M5` | `1.5.1` | Viết báo cáo tổng kết đề tài NCKH (`baocao_doan.pdf`) | 6,00 *(A)* | 2,50 *(C)* | 2,50 *(C)* | 9,00 *(R)* | 8,00 *(R)* | **28,00** |
| `M5` | `1.5.2` | Chuẩn bị slide thuyết trình & kịch bản chạy demo | 5,50 *(A/R)* | 4,50 *(R)* | 1,50 *(C)* | 5,00 *(R)* | 1,50 *(C)* | **18,00** |
| `M5` | `1.5.3` | Rà soát nghiệm thu nội bộ, kiểm tra chuẩn GitHub & nộp bài | 4,50 *(A/R)* | 3,50 *(C)* | 3,00 *(C)* | 2,50 *(C)* | 2,50 *(C)* | **16,00** |
| — | **Cộng M5** | **Giai đoạn 1.5 (Tuần 13–14)** | **16,00** | **10,50** | **7,00** | **16,50** | **12,00** | **62,00** |
| **Tổng** | **16 gói** | **Tổng giờ công $E$ toàn dự án (Baseline)** | **55,50** | **115,50** | **97,00** | **86,50** | **105,50** | **460,00** |

**Tổng hợp Nhu cầu (`Demand` trước cân bằng) vs `Available Hours` (`01_co_cau_va_nang_luc_nguon_luc.md` Bảng 3.3):**

| Thành viên | M1: Demand / Avail | M2: Demand / Avail | M3: Demand / Avail | M4: Demand / Avail | M5: Demand / Avail | Tổng 14 tuần: Demand / Avail | Tỷ lệ sử dụng TB (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | ---: |
| **ST** (PM) | 18,50 / 27,00 | 6,00 / 27,00 | 7,00 / 36,00 | 8,00 / 10,50 | **16,00** / 10,50 | 55,50 / 111,00 | 50,00% |
| **MA** (Tech Lead) | 14,50 / 29,25 | 27,50 / 29,25 | **50,00** / 39,00 | **13,00** / 10,50 | 10,50 / 10,50 | 115,50 / 118,50 | 97,47% |
| **TT** (Dev/QA) | 6,00 / 29,25 | 17,50 / 29,25 | **43,00** / 39,00 | **23,50** / 10,50 | 7,00 / 10,50 | 97,00 / 118,50 | 81,86% |
| **ĐA** (BA) | **30,00** / 27,00 | 22,00 / 27,00 | 7,00 / 36,00 | **11,00** / 10,50 | **16,50** / 10,50 | 86,50 / 111,00 | 77,93% |
| **TK** (Dev/QA) | 17,00 / 29,25 | 9,00 / 29,25 | **48,00** / 39,00 | **19,50** / 10,50 | **12,00** / 10,50 | 105,50 / 118,50 | 89,03% |
| **Tổng nhóm** | **86,00 / 141,75** | **82,00 / 141,75** | **155,00 / 189,00** | **75,00 / 52,50** | **62,00 / 52,50** | **460,00 / 577,50** | **79,65%** |

*(Các điểm quá tải cục bộ trước cân bằng ở `M1`, `M3`, `M4`, `M5` đã được xử lý triệt để bằng Resource Leveling & Smoothing trong `03_danh_gia_va_can_bang_nguon_luc.md`, đưa tỷ lệ toàn dự án của cả 5 thành viên về vùng tối ưu `76,79%–82,88%` với đỉnh milestone cao nhất `97,44%`.)*

### 6.3. Quy đổi Nỗ lực ($E$) sang Thời lượng (`Duration`) làm đầu vào cho Task 04 (CPM/PDM)

$$\text{Duration (tuần)} = \frac{E_{\text{gói}}}{\sum \text{Giờ khả dụng/tuần của các TV } (A/R)}, \qquad \text{Duration (ngày)} = \lceil \text{Duration (tuần)} \times 7 \rceil$$

| Mã WBS | Issue | Milestone | $E$ (giờ) | Thành viên thực hiện (`A`/`R`) | $\sum$ Giờ khả dụng/tuần | Duration (tuần) | Duration (ngày lịch) | Ghi chú giãn lịch / tuần thi (đầu vào Task 04) |
| :-: | :-: | :-: | ---: | :--- | ---: | ---: | ---: | :--- |
| `1.1.1` | `#11` | `M1` | 30,00 | ST (9,00) + ĐA (9,00) | 18,00 | 1,67 | **12** | Đã hoàn tất sớm trong đợt khởi tạo |
| `1.1.2` | `#24` | `M1` | 33,00 | ĐA (9,00) + TK (9,75) | 18,75 | 1,76 | **13** | Chạy song song/nối tiếp sau `1.1.1` |
| `1.1.3` | `#12` | `M1` | 23,00 | ST (9,00) + MA (9,75) + ĐA (9,00) | 27,75 | 0,83 | **6** | Phản biện chỉ số sau `1.1.2` |
| `1.2.1` | `#13` | `M2` | 31,00 | ĐA (9,00) | 9,00 | 3,44 | **25** | 1 người `A/R`; phần lõi của ĐA (17h) = **14 ngày** |
| `1.2.2` | `#15` | `M2` | 24,00 | MA (9,75) | 9,75 | 2,46 | **18** | Áp dụng Pair `MA+TK` (19,50h/T) chốt Duration = **9 ngày** |
| `1.2.3` | `#19` | `M2` | 27,00 | MA (9,75) + TT (9,75) | 19,50 | 1,38 | **10** | Thiết kế ERD (`SQLite 3`) & wireframe (`Figma Free`) |
| `1.3.1` | `#16` | `M3` | 20,00 | MA (9,75) + TK (9,75) | 19,50 | 1,03 | **8** | Khởi tạo khung `React 18 + FastAPI + SQLite 3` |
| `1.3.2` | `#17` | `M3` | 42,00 | MA (9,75) + TT (9,75) + TK (9,75) | 29,25 | 1,44 | **11** | Gói $\sigma = 6,00$ cao nhất, cần theo dõi sát |
| `1.3.3` | `#18` | `M3` | 35,00 | MA (9,75) + TK (9,75) | 19,50 | 1,79 | **13** | Gói $\sigma = 5,67$, chạy song song một phần với `1.3.2` |
| `1.3.4` | `#20` | `M3` | 58,00 | TT (9,75) + MA (9,75) + TK (9,75) | 29,25 | 1,98 | **14** | Hội tụ tích hợp E2E Dashboard |
| `1.4.1` | `#23` | `M4` *(thi)* | 30,00 | TT (5,25) + TK (5,25) | 10,50 | 2,86 | **20** | San tải 25h M3 + 5h M4 (15,00h/T) chốt Duration = **13 ngày** |
| `1.4.2` | `#21` | `M4` *(thi)* | 27,00 | TT (5,25) + MA (5,25) + TK (5,25) | 15,75 | 1,71 | **12** | Tuần thi cao điểm giãn lên 14 ngày; đã kéo sớm 5h sang M3 |
| `1.4.3` | `#22` | `M4` *(thi)* | 18,00 | ST (5,25) + TT (5,25) + ĐA (5,25) | 15,75 | 1,14 | **8** | Tuần thi cao điểm giãn lên 10 ngày |
| `1.5.1` | `#14` | `M5` *(thi)* | 28,00 | ST (5,25) + ĐA (5,25) + TK (5,25) | 15,75 | 1,78 | **13** | Tuần thi cao điểm giãn lên 15 ngày; đã kéo sớm 17h sang M2–M3 |
| `1.5.2` | `#9` | `M5` *(thi)* | 18,00 | ST (5,25) + MA (5,25) + ĐA (5,25) | 15,75 | 1,14 | **8** | Tuần thi cao điểm giãn lên 10 ngày |
| `1.5.3` | `#10` | `M5` *(thi)* | 16,00 | ST (5,25) | 5,25 | 3,05 | **22** | Gồm 10h họp (`2h×5`); phần lõi nghiệm thu & kiểm tra chéo (`6,00h`: `ST` 2,5h + rà soát chéo tuần tự 3,5h) do duy nhất `ST` chủ trì = **8 ngày** |

### 6.4. Tóm tắt ước lượng nguồn lực phi nhân sự gắn với từng gói WBS (liên kết sang tệp `05`)

| Nhóm / Mã WBS | Công cụ, hạ tầng & dữ liệu phi nhân sự sử dụng | Mục đích & định lượng tham chiếu | Ràng buộc chi phí & bảo mật (liên kết tệp `05`) |
| :--- | :--- | :--- | :--- |
| `1.1.1` – `1.1.3` | Laptop cá nhân (05 máy), `Git + GitHub`, `Visual Studio Code`, Google Scholar / IEEE / ACM / Springer (truy cập học thuật miễn phí) | Quản lý hồ sơ phạm vi, tìm đọc 12–15 bài báo, tính toán bảng chỉ số | `0 VNĐ`; mọi tài liệu quản lý lưu chuẩn hóa trong `nhom09-66httt2/`. |
| `1.2.1` – `1.2.3` | **`Draw.io`**, **`Figma Free`**, công cụ biểu mẫu khảo sát miễn phí | Vẽ 04 sơ đồ kiến trúc và Sequence Diagram trên `Draw.io`, thiết kế ERD 06 bảng `SQLite 3`, vẽ 06 wireframe Dashboard trên `Figma Free` | `0 VNĐ`; không lưu dữ liệu định danh sinh viên lên công cụ vẽ ngoài. |
| `1.3.1` – `1.3.4` | **`Visual Studio Code`**, **`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`** (`Node.js 20.x LTS`), **`Python 3.11 + FastAPI + pydantic + pandas + difflib`**, **`SQLite 3` (`src/database/app.db`)**, **`Google Gemini API (gemini-2.5-flash, Free Tier)`** và **`Replay Log JSON (AI_MODE=replay)`** | Phát triển prototype trên *localhost*, 01 DB `SQLite 3` cục bộ; mặc định `AI_MODE=replay` (**0 VNĐ**, 0 API token trả phí bắt buộc) | `0 VNĐ`; tuyệt đối không commit `.env` và API key lên GitHub. |
| `1.4.1` – `1.4.3` | **Bộ dữ liệu dấu vết tổng hợp 25 phiên** (seed `SQLite 3` và `Replay Log JSON`, dung lượng $< 0{,}1$ GB), **`Pytest + Vitest + Postman`**, **`Python 3.11 + pandas`** | Chạy 30 Test Cases (`Pytest`, `Vitest`, `Postman`) trên 25 phiên ẩn danh (`SV_01`–`SV_05` × 5 phiên), tổng hợp biểu đồ thực nghiệm | `0 VNĐ`; dữ liệu hoàn toàn tổng hợp và ẩn danh, không dùng hồ sơ sinh viên thật. |
| `1.5.1` – `1.5.3` | **`Markdown-to-PDF`**, **`PowerPoint`**, **`OBS Studio`** | Xuất `docs/baocao_doan.pdf` bằng `Markdown-to-PDF` (45–55 trang), 18–22 slide `PowerPoint` và 01 video demo dự phòng 5–7 phút quay bằng `OBS Studio` | `0 VNĐ`; kiểm tra sạch nhánh `nhom09-66httt2` trước khi tạo Pull Request. |

---

## Phần 7 — Checklist Tự Kiểm Tra Báo Cáo PERT Chuẩn (`P01`–`P10`)

- [x] **P01 — Độ bao phủ 100% WBS & GitHub Issues:** Đủ 16/16 gói WBS Cấp 3 (`1.1.1`–`1.5.3`) khớp `03_wbs_phan_ra_cong_viec.md` và liên kết 1-1 với 16 Issues `#9`–`#24` trên Project `#13`; loại trừ hoàn toàn 5 hạng mục Out-of-Scope và `#25 [CR-01]`.
- [x] **P02 — Tính hợp lệ cận & phân phối lệch phải:** Toàn bộ 16/16 dòng thỏa $0 < O_i \le M_i \le P_i$ và phân phối lệch phải ($M_i - O_i < P_i - M_i$, $E_i > M_i$), không gán đối xứng $\pm 20\%$.
- [x] **P03 — Chính xác công thức PERT & Phương sai:** Toàn bộ 16/16 dòng tính đúng $E_i = (O_i + 4M_i + P_i)/6$, $\sigma_i = (P_i - O_i)/6$ và $V_i = (P_i - O_i)^2/36$ (`Tổng O = 322`, `M = 441`, `P = 674`, `E = 460,00h`, `Tổng V = 233,11`).
- [x] **P04 — Hợp nhất Bottom-Up đúng phương sai:** Tính $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ theo 5 Milestone (`M1=5,99`, `M2=6,16`, `M3=10,01`, `M4=6,08`, `M5=4,69`) và toàn dự án $\sigma_{\text{tổng}} = \sqrt{233{,}11} = \mathbf{15{,}27}$ giờ (không cộng tuyến tính $\sum \sigma_i = 58{,}67$h).
- [x] **P05 — Ngưỡng cảnh báo rủi ro 3 mức nhất quán:** Đã chuẩn hóa 3 mức ($\sigma < 3{,}50$: 8 gói Thấp; $3{,}50 \le \sigma < 4{,}00$: 4 gói Trung bình; $\sigma \ge 4{,}00$: 4 gói Cao `1.3.2`, `1.3.3`, `1.3.4`, `1.4.2`) và hiệu chỉnh nhãn `1.3.4` (`5,00`h) lên đúng mức **Cao**.
- [x] **P06 — Khoảng tin cậy & Xác suất $Z$-score:** Đã tính đủ khoảng tin cậy `68,26%` (`[444,73 ; 475,27]`), `95,45%` (`[429,46 ; 490,54]`), `99,73%` (`[414,20 ; 505,80]`), $Z_{\text{avail}} = 7{,}70$ ($>99{,}99\%$) và liên kết $Z_{CP} = 0{,}00 \implies 50{,}00\%$ trên Đường găng `91` ngày từ Task 04.
- [x] **P07 — Công việc ẩn, Basis of Estimates, Cấp 4 & Stack duy nhất:** Đã lồng ghép `164,00` giờ công việc ẩn vào 11 gói WBS, cập nhật phân rã `28` đầu việc con Cấp 4 (100% $\le 18$h) cho 10 gói $> 25$h và thống nhất 100% Tech Stack duy nhất (loại bỏ hoàn toàn lựa chọn mở).
- [x] **P08 — Quỹ dự phòng tách riêng hợp lý:** Tách riêng Quỹ dự phòng `15%` = `69,00` giờ (trong khung `10%–20%`, tương đương $4{,}52\,\sigma_{\text{tổng}}$), đưa tổng kế hoạch lên `529,00` giờ (`91,60%` quỹ khả dụng `577,50` giờ).
- [x] **P09 — Phân bổ RACI khớp ngang/dọc & đồng bộ Project `#13`:** Toàn bộ vai trò `I = 0,00h`, tổng ngang 5 thành viên bằng đúng $E_i$ từng gói (`ST=55,50`, `MA=115,50`, `TT=97,00`, `ĐA=86,50`, `TK=105,50`, tổng `460,00h`) và khớp `Estimate` trên Project `#13`.
- [x] **P10 — Liên kết Task 04, tệp `05` & kiểm soát rủi ro cao:** Đầy đủ bảng biện pháp giảm thiểu 4 gói rủi ro cao ($\sigma \ge 4{,}00$h chiếm `48,00%` phương sai), bảng quy đổi Effort $\to$ Duration cho Task 04 và bảng nguồn lực phi nhân sự `0 VNĐ` liên kết sang tệp `05`.
