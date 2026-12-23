# 02. Bảng Ước Lượng PERT Và Phân Bổ Công Việc WBS

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Thị Minh Anh - 2451160744
> **Tài liệu đối chiếu:** `danhsachnhom.md`, bộ hồ sơ phạm vi (`01_tong_quan_va_muc_tieu.md` – `04_raci_va_kiem_soat_pham_vi.md`), `02-github-projects/02_bang_anh_xa_wbs_issues.md` và `01_co_cau_va_nang_luc_nguon_luc.md`.

---

## 1. Quy Ước & Phương Pháp Ước Lượng PERT + Bottom-Up

### 1.1. Công thức ước lượng PERT 3 điểm (Three-Point Estimation)
Mỗi gói công việc WBS Cấp 3 (`1.1.1` đến `1.5.3`) được ước lượng theo đơn vị **person-hours** (giờ-người) dựa trên ba kịch bản thỏa điều kiện $O \le M \le P$:

- **$O$ (Optimistic — Lạc quan):** Thời gian hoàn thành tối thiểu khi điều kiện kỹ thuật, tài liệu và phối hợp nhóm thuận lợi nhất, không phát sinh lỗi nghiêm trọng.
- **$M$ (Most Likely — Khả dĩ nhất):** Thời gian dự kiến sát thực tế nhất dựa trên năng lực trung bình của nhóm sinh viên năm 3 `66HTTT2`, độ phức tạp chức năng và công việc ẩn đi kèm.
- **$P$ (Pessimistic — Bi quan):** Thời gian tối đa khi gặp trở ngại thực tế (chậm phản hồi khảo sát, thay đổi công thức chỉ số, lỗi tích hợp API/diff, tỷ lệ bug cao trong giai đoạn ôn thi).
- **Thời gian kỳ vọng ($E$):**
  $$E = \frac{O + 4M + P}{6}$$
- **Độ lệch chuẩn ($\sigma$):** Đo lường mức độ bất định và rủi ro tiến độ của gói công việc:
  $$\sigma = \frac{P - O}{6}$$
- **Độ lệch chuẩn tổng hợp toàn dự án ($\sigma_{\text{dự án}}$):**
  $$\sigma_{\text{dự án}} = \sqrt{\sum_{i=1}^{16} \sigma_i^2}$$

### 1.2. Quy tắc làm tròn và nhất quán dữ liệu
- **Quy tắc làm tròn:** Giá trị $E$ và $\sigma$ được chuẩn hóa đến **2 chữ số thập phân** (làm tròn chuẩn *half-up*). Để tránh sai số làm tròn tích lũy giữa các bảng, bộ số $(O, M, P)$ ở từng gói WBS được tổng hợp từ các đầu việc con sao cho $O + 4M + P$ chia hết cho $6$ (hoặc $3$), giúp $E$ là số chẵn đến $0{,}50$ giờ và khớp tuyệt đối khi cộng ngang theo 5 thành viên và cộng dọc Bottom-Up từ Cấp 3 lên Cấp 2.
- **Quy ước `#Issue (Task 02)`:** Đối chiếu 1-1 với 16 Issue thật (`#9`–`#24`) trong `02-github-projects/02_bang_anh_xa_wbs_issues.md` và [GitHub Project #13](https://github.com/users/Stung1406/projects/13) thuộc 5 Milestone (`M1` Tuần 1–3; `M2` Tuần 4–6; `M3` Tuần 7–10; `M4` Tuần 11–12; `M5` Tuần 13–14).
- **Nguyên tắc phân bổ giờ theo RACI (`04_raci_va_kiem_soat_pham_vi.md`):**
  - Chỉ phân bổ giờ thực hiện trực tiếp cho vai trò **`A`** (Accountable) và **`R`** (Responsible).
  - Vai trò **`C`** (Consulted) chỉ nhận giờ nhỏ (từ $1{,}00$ đến $2{,}50$ giờ review/góp ý chuyên môn hoặc giờ tham gia họp định kỳ tuần nếu áp dụng).
  - Vai trò **`I`** (Informed) có **giờ phân bổ bằng $0{,}00$ giờ**.
- **Nhóm công việc ẩn bắt buộc (Tiêu chí C02):** Các đầu việc thường bị bỏ sót (họp nhóm định kỳ 14 tuần, thu thập/làm sạch dữ liệu $\ge 20\text{–}30$ phiên, tích hợp module & E2E, kiểm thử & *bug fixing*, viết báo cáo NCKH và chuẩn bị slide/video demo dự phòng) đã được **tính gộp trực tiếp** vào $O, M, P$ của từng gói WBS tương ứng (chi tiết tại Mục 3), **không cộng trùng** ở bước tổng hợp.

---

## 2. Bảng Ước Lượng PERT 3 Điểm Cho 100% 16 Gói WBS Cấp 3

### 2.1. Bảng ước lượng chi tiết 16 gói công việc

| Mã WBS | #Issue (Task 02) | Tên gói công việc | Milestone | Người A/R (RACI) | O (giờ) | M (giờ) | P (giờ) | E (giờ) | $\sigma$ (giờ) | Cảnh báo rủi ro ($\sigma$) | Cơ sở ước lượng (Basis of Estimates) |
| :-: | :-: | :--- | :-: | :--- | ---: | ---: | ---: | ---: | ---: | :-: | :--- |
| `1.1.1` | [#11](https://github.com/Stung1406/project-qldacnttt/issues/11) | Xác định mục tiêu, phạm vi & lập kế hoạch quản lý dự án | `M1` | `A`: ST; `R`: ĐA *(C: MA, TT, TK)* | 21 | 29 | 43 | **30,00** | 3,67 | Trung bình | Soạn 05 tệp phạm vi (~15 trang), cây WBS 16 gói, ma trận RACI & quy trình CR (~15h) + **ẩn:** họp kickoff & định kỳ Tuần 1–3 (3 buổi × 1h × 5 người = 15,00h). |
| `1.1.2` | [#24](https://github.com/Stung1406/project-qldacnttt/issues/24) | Nghiên cứu tổng quan tài liệu về Learning Analytics & đánh giá quá trình | `M1` | `A/R`: ĐA; `R`: TK *(C: ST, MA)* | 24 | 32 | 46 | **33,00** | 3,67 | Trung bình | Tìm lọc & đọc sâu 12–15 bài báo khoa học (~1,8h/bài ≈ 24h), lập bảng so sánh hướng tiếp cận & viết Literature Review (~12 trang) + danh mục trích dẫn (~9h). |
| `1.1.3` | [#12](https://github.com/Stung1406/project-qldacnttt/issues/12) | Xây dựng bộ tiêu chí & chỉ số đánh giá năng lực qua dấu vết học tập và AI | `M1` | `A`: ST; `R`: MA, ĐA *(C: TT)* | 16 | 22 | 34 | **23,00** | 3,00 | Thấp | Định nghĩa 6–8 chỉ số định lượng (edit delta, revision velocity, tỷ lệ prompt 4 nhóm), viết công thức toán học (~14h), thang đo 3 nhóm hành vi & 1 vòng phản biện GVHD (~9h). |
| `1.2.1` | [#13](https://github.com/Stung1406/project-qldacnttt/issues/13) | Khảo sát nhu cầu giảng viên/sinh viên & đặc tả yêu cầu (SRS) | `M2` | `A/R`: ĐA *(C: ST, MA, TT)* | 22 | 30 | 44 | **31,00** | 3,67 | Trung bình | Khảo sát nhanh 10–15 phiếu GV/SV mẫu, đặc tả 10–12 Use Cases cho 2 tác nhân & viết SRS ~20 trang (~19h) + **ẩn:** họp tuần 4–6 cho ST/MA/TT/ĐA (3 × 1h × 4 = 12,00h). |
| `1.2.2` | [#15](https://github.com/Stung1406/project-qldacnttt/issues/15) | Thiết kế kiến trúc hệ thống & luồng thu thập dấu vết học tập/AI | `M2` | `A/R`: MA *(C: ST, ĐA, TK)* | 16 | 23 | 36 | **24,00** | 3,33 | Thấp | Thiết kế kiến trúc 3 tầng + Analyzer Service, vẽ 04 sơ đồ kiến trúc/Sequence Diagram, chốt ~12 API contracts (~21h) + **ẩn:** họp tuần 4–6 phần của TK (3 × 1h = 3,00h). |
| `1.2.3` | [#19](https://github.com/Stung1406/project-qldacnttt/issues/19) | Thiết kế cơ sở dữ liệu (ERD) & nguyên mẫu giao diện (UI/UX Dashboard) | `M2` | `A`: MA; `R`: TT *(C: ĐA, TK)* | 18 | 26 | 40 | **27,00** | 3,67 | Trung bình | Thiết kế ERD 06 bảng (`Users`, `Assignments`, `Submissions`, `Revisions`, `AIInteractions`, `Metrics`) + DDL `SQLite 3` (~11h); vẽ 06 màn hình wireframe trên `Figma Free` (~16h). |
| `1.3.1` | [#16](https://github.com/Stung1406/project-qldacnttt/issues/16) | Thiết lập môi trường phát triển, khung Backend/Frontend & CSDL | `M3` | `A/R`: MA; `R`: TK *(C: TT)* | 14 | 19 | 30 | **20,00** | 2,67 | Thấp | Khởi tạo `src/frontend` (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`), `src/backend` (`Python 3.11 + FastAPI + pandas + difflib`), `src/database` (`SQLite 3`), chạy DDL + seed, khung auth 2 vai trò & `.env.example` (~20h). |
| `1.3.2` | [#17](https://github.com/Stung1406/project-qldacnttt/issues/17) | Phát triển module ghi nhận lịch sử chỉnh sửa, bản nháp & tương tác AI | `M3` | `A/R`: MA; `R`: TT, TK | 28 | 40 | 64 | **42,00** | **6,00** | **Cao (Rủi ro lớn)** | 4–5 APIs `Python 3.11 + FastAPI + difflib` lưu snapshot/diff vào `SQLite 3` & `Google Gemini API (Free Tier) + Replay Log JSON` (~16h); giao diện Editor `React 18 + TypeScript + Vite + Tailwind CSS + react-diff-viewer-continued` (~18h) + **ẩn:** tích hợp luồng autosave/diff/AI logger (~8h). |
| `1.3.3` | [#18](https://github.com/Stung1406/project-qldacnttt/issues/18) | Phát triển module tính toán chỉ số quá trình & phân loại tương tác AI | `M3` | `A/R`: MA; `R`: TK *(C: ST, ĐA)* | 22 | 33 | 56 | **35,00** | **5,67** | **Cao (Rủi ro lớn)** | Cài đặt 6–8 công thức chỉ số từ `1.1.3` bằng `Python 3.11 + FastAPI + pandas + difflib` (~15h); bộ phân loại 4 nhóm mục đích prompt `Google Gemini API (Free Tier) + Replay Log JSON` + API metrics (~14h) + **ẩn:** tích hợp pipeline đọc/ghi `SQLite 3` (~6h). |
| `1.3.4` | [#20](https://github.com/Stung1406/project-qldacnttt/issues/20) | Phát triển Dashboard trực quan hóa dấu vết quá trình cho giảng viên | `M3` | `A/R`: TT; `R`: MA, TK *(C: ST, ĐA)* | 45 | 57 | 75 | **58,00** | **5,00** | **Trung bình-Cao** | 4 view Dashboard `React 18 + TypeScript + Tailwind CSS + Chart.js + react-diff-viewer-continued` (bảng tổng hợp, Timeline, diff side-by-side, biểu đồ AI) (~32h) + **ẩn:** tích hợp E2E với `FastAPI` + `SQLite 3` (~6h) + họp tuần 7–10 (4 × 1h × 5 = 20,00h). |
| `1.4.1` | [#23](https://github.com/Stung1406/project-qldacnttt/issues/23) | Xây dựng bộ dữ liệu dấu vết học tập mẫu & kịch bản kiểm thử | `M4` | `A/R`: TT; `R`: TK *(C: ST, MA, ĐA)* | 22 | 29 | 42 | **30,00** | 3,33 | Thấp | **Ẩn:** sinh & làm sạch **25 phiên mẫu** (5 tài khoản giả lập × 5 phiên thuộc 3 kịch bản hành vi) định dạng seed `SQLite 3` & `Replay Log JSON` (~14h); Test Plan & 30 Test Cases cho `Pytest + Vitest + Postman` (~6h) + họp tuần 11–12 (2 × 1h × 5 = 10,00h). |
| `1.4.2` | [#21](https://github.com/Stung1406/project-qldacnttt/issues/21) | Kiểm thử chức năng, đo lường chỉ số & hiệu chỉnh thuật toán/giao diện | `M4` | `A/R`: TT; `R`: MA, TK | 18 | 25 | 44 | **27,00** | **4,33** | **Cao (Rủi ro lớn)** | Chạy 30 Test Cases tích hợp (~8h); tinh chỉnh trọng số chỉ số & biểu đồ (~5h) + **ẩn:** ghi nhận bug log, *bug fixing* (~10–15 lỗi) và kiểm thử hồi quy (~14h). |
| `1.4.3` | [#22](https://github.com/Stung1406/project-qldacnttt/issues/22) | Phân tích kết quả thực nghiệm & đánh giá hiệu quả hỗ trợ chấm điểm | `M4` | `A`: ST; `R`: TT, ĐA *(C: MA)* | 12 | 17 | 28 | **18,00** | 2,67 | Thấp | Tổng hợp số liệu chạy trên 25 phiên, lập bảng đối chiếu 3 nhóm kịch bản & 3–4 biểu đồ so sánh đánh giá truyền thống vs quá trình, viết báo cáo thực nghiệm ~10–12 trang (~18h). |
| `1.5.1` | [#14](https://github.com/Stung1406/project-qldacnttt/issues/14) | Viết báo cáo tổng kết đề tài NCKH (`baocao_doan.pdf`) | `M5` | `A`: ST; `R`: ĐA, TK *(C: MA, TT)* | 20 | 27 | 40 | **28,00** | 3,33 | Thấp | **Ẩn/chính:** tổng hợp & biên tập báo cáo NCKH 45–55 trang (5 chương + phụ lục), chuẩn hóa trích dẫn, bảng biểu, sơ đồ `Draw.io` và xuất `docs/baocao_doan.pdf` bằng `Markdown-to-PDF` (~28h). |
| `1.5.2` | [#9](https://github.com/Stung1406/project-qldacnttt/issues/9) | Chuẩn bị slide thuyết trình & kịch bản chạy demo hệ thống | `M5` | `A/R`: ST; `R`: MA, ĐA *(C: TT, TK)* | 13 | 17 | 27 | **18,00** | 2,33 | Thấp | Thiết kế 18–22 slide trên `PowerPoint` & kịch bản demo 3 bước (~10h) + **ẩn:** quay 01 video demo dự phòng (5–7 phút) bằng `OBS Studio`, chụp ảnh fallback & 02 buổi diễn tập (*dry-run*) (~8h). |
| `1.5.3` | [#10](https://github.com/Stung1406/project-qldacnttt/issues/10) | Rà soát nghiệm thu nội bộ, kiểm tra chuẩn GitHub & nộp bài | `M5` | `A/R`: ST *(C: MA, TT, ĐA, TK)* | 11 | 15 | 25 | **16,00** | 2,33 | Thấp | Kiểm tra cấu trúc thư mục `nhom09-66httt2/`, rà soát không lộ secret/API key, dọn tệp rác, kiểm tra link & tạo PR nộp bài (~6h) + **ẩn:** họp tuần 13–14 (2 × 1h × 5 = 10,00h). |
| **Tổng** | **16 Issues** | **Toàn bộ WBS Cấp 3 (Baseline trước dự phòng)** | **M1–M5** | **Đầy đủ 5 thành viên** | **322** | **441** | **674** | **460,00** | $\sigma_{\text{DA}}=\mathbf{15{,}27}$ | — | Khớp 100% 16 gói WBS Cấp 3 từ `03_wbs_phan_ra_cong_viec.md`. |

### 2.2. Giải trình kỹ thuật các gói công việc có độ bất định ($\sigma$) cao
1. **`1.3.2` ($\sigma = 6{,}00$ giờ — Cao nhất dự án):** Phức tạp ở cơ chế *autosave* lưu bản nháp liên tục mà không tạo rác dữ liệu khi sinh viên gõ nhanh, thuật toán tính *diff* theo từng phiên bản, đồng thời phải đảm bảo khung ghi nhận *prompt/response* AI hỗ trợ cả chế độ nhập/log mô phỏng lẫn kết nối API free-tier (dễ gặp lỗi định dạng hoặc giới hạn *rate limit*).
2. **`1.3.3` ($\sigma = 5{,}67$ giờ — Cao):** Phân loại mục đích *prompt* AI (4 nhóm: gợi ý ý tưởng, giải thích khái niệm, sửa lỗi, sinh nội dung trực tiếp) bằng bộ quy tắc/*keyword* hoặc *prompt* trung gian dễ xảy ra nhập nhằng ranh giới; phải tinh chỉnh trọng số chỉ số để phân tách rõ 3 nhóm hành vi sinh viên.
3. **`1.3.4` ($\sigma = 5{,}00$ giờ — Trung bình-Cao):** Là điểm hội tụ tích hợp *End-to-End* giữa dữ liệu dấu vết (`1.3.2`), chỉ số phân tích (`1.3.3`) và nhiều biểu đồ tương tác (Timeline, Diff viewer, Chart.js) trên cùng giao diện giảng viên, dễ phát sinh bất tương thích API contract hoặc hiệu năng render khi nhiều phiên bản.
4. **`1.4.2` ($\sigma = 4{,}33$ giờ — Cao):** Diễn ra trong Tuần 11–12 trùng lịch ôn thi của nhóm (`Available Hours` giảm mạnh); số lượng lỗi tích hợp và sai số công thức chỉ số khi chạy trên 25 phiên dữ liệu mẫu có thể kéo dài vòng lặp *bug fixing* và *regression test*.

---

## 3. Chi Tiết Công Việc Ẩn Đã Lồng Ghép & Đối Chiếu Out-of-Scope

### 3.1. Bảng các công việc ẩn (Tiêu chí C02) đã đưa vào ước lượng $E$
Toàn bộ các công việc ẩn dưới đây đã được tính **nằm bên trong** giá trị $E$ của 16 gói WBS ở Mục 2 (tổng $163{,}00$ giờ trên tổng $460{,}00$ giờ, chiếm $35{,}43\%$ tổng nỗ lực $E$):

| STT | Nhóm công việc ẩn | Mô tả định lượng cụ thể | Mã WBS gắn kết | Số giờ ẩn nằm trong $E$ |
| :-: | :--- | :--- | :-: | ---: |
| 1 | **Họp nhóm định kỳ hàng tuần (14 tuần)** | 14 buổi họp đồng bộ tiến độ, review chéo & xử lý vướng mắc (1 giờ/tuần × 5 thành viên = 5,00h/tuần):<br>• `M1` (Tuần 1–3): 15,00h → gắn `1.1.1`<br>• `M2` (Tuần 4–6): 15,00h → `1.2.1` (12,00h cho ST/MA/TT/ĐA) + `1.2.2` (3,00h cho TK)<br>• `M3` (Tuần 7–10): 20,00h → gắn `1.3.4`<br>• `M4` (Tuần 11–12): 10,00h → gắn `1.4.1`<br>• `M5` (Tuần 13–14): 10,00h → gắn `1.5.3` | `1.1.1`, `1.2.1`, `1.2.2`, `1.3.4`, `1.4.1`, `1.5.3` | **70,00** |
| 2 | **Thu thập, tạo & làm sạch dữ liệu mẫu ($\ge 20\text{–}30$ phiên)** | Sinh, chuẩn hóa và ẩn danh **25 phiên học tập giả lập** (5 tài khoản giả lập × 5 phiên × nhiều bản nháp & log AI thuộc 3 kịch bản hành vi) thành dữ liệu seed `SQLite 3` & `Replay Log JSON` sạch | `1.4.1` | **14,00** |
| 3 | **Tích hợp hệ thống (Integration & E2E)** | Nối luồng *autosave*/diff/AI logger (`1.3.2`: 8,00h), tích hợp pipeline tính chỉ số (`1.3.3`: 6,00h) và kết nối E2E Dashboard–Backend–DB (`1.3.4`: 6,00h) | `1.3.2`, `1.3.3`, `1.3.4` | **20,00** |
| 4 | **Kiểm thử & sửa lỗi (*Bug Fixing* + *Regression Test*)** | Lập bug log từ 30 Test Cases, tái hiện và vá ~10–15 lỗi logic chỉ số/API/UI, chạy kiểm thử hồi quy đảm bảo $\ge 85\%$ pass rate | `1.4.2` | **14,00** |
| 5 | **Viết & biên tập báo cáo NCKH** | Soạn thảo 45–55 trang báo cáo `docs/baocao_doan.pdf`, chuẩn hóa bảng số liệu, sơ đồ, trích dẫn tài liệu `1.1.2` và phụ lục | `1.5.1` | **28,00** |
| 6 | **Chuẩn bị slide bảo vệ & video/ảnh demo dự phòng** | Thiết kế 18–22 slide, soạn kịch bản demo, quay 01 video demo dự phòng (5–7 phút) tránh sự cố localhost/mạng và chạy 02 buổi *dry-run* | `1.5.2` | **17,00** |
| **Tổng** | **Tổng khối lượng công việc ẩn đã lồng ghép** | **Đã bao gồm 100% trong $E = 460{,}00$ giờ (không cộng thêm)** | **11 gói WBS** | **163,00** |

### 3.2. Đối chiếu loại trừ 5 hạng mục Out-of-Scope (`02_tuyen_bo_pham_vi.md`)
Khẳng định bảng ước lượng PERT trên **loại trừ hoàn toàn 100%** các hạng mục ngoài phạm vi:

| STT | Hạng mục Out-of-Scope (`02_tuyen_bo_pham_vi.md`) | Trạng thái trong ước lượng PERT | Số giờ ước lượng | Lý do kiểm soát phạm vi |
| :-: | :--- | :--- | ---: | :--- |
| 1 | Xây dựng hệ thống quản lý đào tạo (LMS) hoàn chỉnh (học phí, thời khóa biểu, điểm danh, quản trị toàn trường) | **Đã loại trừ** | **0,00** | Chỉ làm quản lý bài tập/phiên nộp mẫu phục vụ prototype đánh giá dấu vết (`1.3.1`–`1.3.4`). |
| 2 | Tự động chấm điểm thay thế hoàn toàn giảng viên | **Đã loại trừ** | **0,00** | Hệ thống chỉ xuất chỉ số & dòng thời gian hỗ trợ ra quyết định (Decision Support) trên Dashboard (`1.3.4`). |
| 3 | Tự huấn luyện mô hình ngôn ngữ lớn (LLM) riêng | **Đã loại trừ** | **0,00** | Dùng dữ liệu log mô phỏng (ưu tiên baseline) hoặc API free-tier có sẵn, không có gói train/fine-tune LLM. |
| 4 | Ứng dụng di động (Mobile App Native) hoặc plugin IDE chuyên sâu | **Đã loại trừ** | **0,00** | Chỉ phát triển 01 Web App thử nghiệm chuẩn đáp ứng luồng cốt lõi (`1.2.3`, `1.3.2`, `1.3.4`). |
| 5 | Triển khai vận hành quy mô toàn trường (*Production scale*) | **Đã loại trừ** | **0,00** | Chạy trên môi trường cục bộ (*localhost*) và tập dữ liệu kiểm thử 25 phiên (`1.4.1`–`1.4.2`). |

---

## 4. Bảng Phân Bổ Giờ Công Kỳ Vọng ($E$) Theo Thành Viên & Milestone

### 4.1. Ma trận phân bổ $E$ cho 16 gói WBS × 5 thành viên (đơn vị: person-hours)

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

*(Kiểm tra RACI: Toàn bộ 16 dòng đều khớp chính xác vai trò `A`, `R`, `C`, `I` trong `04_raci_va_kiem_soat_pham_vi.md`; 100% ô có vai trò `I` đều bằng `0,00` giờ; tổng ngang 5 thành viên ở mỗi dòng bằng đúng cột `E`.)*

### 4.2. Tổng hợp Nhu cầu (`Demand`) theo Thành viên & Milestone — Đối chiếu Sơ bộ `Available Hours`

Số liệu `Available Hours` đối chiếu từ Bảng 3.3 của `01_co_cau_va_nang_luc_nguon_luc.md`:

| Thành viên | M1: Demand / Avail | M2: Demand / Avail | M3: Demand / Avail | M4: Demand / Avail | M5: Demand / Avail | Tổng 14 tuần: Demand / Avail | Tỷ lệ sử dụng TB (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | ---: |
| **ST** (PM) | 18,50 / 27,00 | 6,00 / 27,00 | 7,00 / 36,00 | 8,00 / 10,50 | **16,00** / 10,50 | 55,50 / 111,00 | 50,00% |
| **MA** (Tech Lead) | 14,50 / 29,25 | 27,50 / 29,25 | **50,00** / 39,00 | **13,00** / 10,50 | 10,50 / 10,50 | 115,50 / 118,50 | 97,47% |
| **TT** (Dev/QA) | 6,00 / 29,25 | 17,50 / 29,25 | **43,00** / 39,00 | **23,50** / 10,50 | 7,00 / 10,50 | 97,00 / 118,50 | 81,86% |
| **ĐA** (BA) | **30,00** / 27,00 | 22,00 / 27,00 | 7,00 / 36,00 | **11,00** / 10,50 | **16,50** / 10,50 | 86,50 / 111,00 | 77,93% |
| **TK** (Dev/QA) | 17,00 / 29,25 | 9,00 / 29,25 | **48,00** / 39,00 | **19,50** / 10,50 | **12,00** / 10,50 | 105,50 / 118,50 | 89,03% |
| **Tổng nhóm** | **86,00 / 141,75** | **82,00 / 141,75** | **155,00 / 189,00** | **75,00 / 52,50** | **62,00 / 52,50** | **460,00 / 577,50** | **79,65%** |

**Nhận xét đầu vào cho bước cân bằng nguồn lực (tệp `03`):**
- **Tổng thể 14 tuần:** Tổng nhu cầu $E = 460{,}00$ giờ (`79,65%`) và kể cả sau dự phòng $529{,}00$ giờ (`91,60%`) vẫn nằm trong tổng quỹ khả dụng $577{,}50$ giờ của nhóm.
- **Điểm nghẽn trước cân bằng tại `M1` & `M3`:** `ĐA` (`111,1%` ở M1) và bộ ba kỹ thuật ở `M3` (`MA: 128,2%`, `TK: 123,1%`, `TT: 110,3%`) vượt quỹ khả dụng tuần, trong khi `ST` (`19,4%`) và `ĐA` (`19,4%`) ở `M3` còn nhiều dư địa hỗ trợ.
- **Điểm nghẽn trước cân bằng tại `M4`–`M5` (Tuần 11–14):** Do lịch ôn thi/thi học kỳ làm `Available Hours` giảm còn $52{,}50$ giờ/milestone (`4,50–6,00 h/tuần/người`), `TT` (`223,8%` ở M4), `TK` (`185,7%` ở M4) và `ĐA` (`157,1%` ở M5) bị quá tải nghiêm trọng nếu không kéo sớm công việc chuẩn bị (`1.4.1`, `1.4.2`, `1.5.1`) sang `M2`–`M3`. Đây là cơ sở định lượng trực tiếp cho tệp `03`.

---

## 5. Tổng Hợp Bottom-Up & Quỹ Dự Phòng Rủi Ro (Contingency Reserve)

### 5.1. Tổng hợp từ WBS Cấp 3 lên WBS Cấp 2 và Toàn dự án

| Mã WBS Cấp 2 | Tên nhóm công việc (Giai đoạn / Milestone) | Các gói Cấp 3 cấu thành | Tổng $O$ (giờ) | Tổng $M$ (giờ) | Tổng $P$ (giờ) | Tổng $E$ (giờ) | Tỷ trọng $E$ (%) |
| :-: | :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| `1.1` | Khởi tạo & Nghiên cứu cơ sở lý thuyết (`M1`) | `1.1.1` (30,00) + `1.1.2` (33,00) + `1.1.3` (23,00) | 61 | 83 | 123 | **86,00** | 18,70% |
| `1.2` | Phân tích yêu cầu & Thiết kế hệ thống (`M2`) | `1.2.1` (31,00) + `1.2.2` (24,00) + `1.2.3` (27,00) | 56 | 79 | 120 | **82,00** | 17,83% |
| `1.3` | Xây dựng & Tích hợp hệ thống prototype (`M3`) | `1.3.1` (20,00) + `1.3.2` (42,00) + `1.3.3` (35,00) + `1.3.4` (58,00) | 109 | 149 | 225 | **155,00** | 33,70% |
| `1.4` | Thử nghiệm, Kiểm thử & Đánh giá kết quả (`M4`) | `1.4.1` (30,00) + `1.4.2` (27,00) + `1.4.3` (18,00) | 52 | 71 | 114 | **75,00** | 16,30% |
| `1.5` | Tổng kết, Hoàn thiện hồ sơ & Bàn giao (`M5`) | `1.5.1` (28,00) + `1.5.2` (18,00) + `1.5.3` (16,00) | 44 | 59 | 92 | **62,00** | 13,48% |
| **1.0** | **Tổng nỗ lực cơ sở Bottom-Up (Baseline $E$)** | **16 gói WBS Cấp 3 (`1.1.1` – `1.5.3`)** | **322** | **441** | **674** | **460,00** | **100,00%** |

### 5.2. Quỹ dự phòng rủi ro (Contingency Reserve) & Tổng nỗ lực dự kiến

| Thành phần ước lượng | Công thức / Cơ sở tính | Giá trị (person-hours) | Ghi chú quản lý |
| :--- | :--- | ---: | :--- |
| **Tổng nỗ lực cơ sở (Baseline $E$)** | Tổng cộng dồn từ 16 gói WBS Cấp 3 ($\sum E_i$) | **460,00** | Đã bao gồm 163,00 giờ công việc ẩn. |
| **Quỹ dự phòng rủi ro (15% tổng $E$)** | $15\% \times 460{,}00$ *(nằm trong khung chuẩn $10\%\text{–}20\%$, tương ứng $\approx 4{,}52\,\sigma_{\text{dự án}}$ với $\sigma_{\text{dự án}} = 15{,}27$ giờ)* | **69,00** | Dùng ứng phó rủi ro $\sigma$ cao ở `1.3.2`, `1.3.3`, `1.3.4`, `1.4.2` và áp lực tuần thi `M4`–`M5`; tách riêng, chỉ giải ngân khi có phát sinh thực tế qua PM phê duyệt. |
| **Tổng nỗ lực dự kiến toàn dự án** | **Tổng $E$ + Quỹ dự phòng rủi ro ($460{,}00 + 69{,}00$)** | **529,00** | Chiếm $91{,}60\%$ tổng quỹ khả dụng 14 tuần của 5 thành viên ($577{,}50$ giờ). |

### 5.3. Quy đổi Nỗ lực ($E$) sang Thời lượng (`Duration`) làm đầu vào cho Task 04 (CPM/PDM)

Áp dụng đúng công thức quy đổi sang lịch thực tế (không chia cảm tính cho 8 giờ/ngày):
$$\text{Duration (tuần)} = \frac{E_{\text{gói}}}{\sum \text{Giờ khả dụng/tuần của các TV } (A/R)}, \qquad \text{Duration (ngày)} = \lceil \text{Duration (tuần)} \times 7 \rceil$$

- **Công suất khả dụng/tuần theo tệp `01`:** Tuần thường (`M1`–`M3`): `ST = 9,00`, `MA = 9,75`, `TT = 9,75`, `ĐA = 9,00`, `TK = 9,75` giờ/tuần. Tuần thi (`M4`–`M5`): trung bình `5,25` giờ/tuần/người (ôn thi `6,00h`, cao điểm thi `4,50h`).

| Mã WBS | Issue | Milestone | $E$ (giờ) | Thành viên thực hiện (`A`/`R`) | $\sum$ Giờ khả dụng/tuần | Duration (tuần) | Duration (ngày lịch) | Ghi chú giãn lịch / tuần thi (đầu vào Task 04) |
| :-: | :-: | :-: | ---: | :--- | ---: | ---: | ---: | :--- |
| `1.1.1` | `#11` | `M1` | 30,00 | ST (9,00) + ĐA (9,00) | 18,00 | 1,67 | **12** | Đã hoàn tất sớm trong đợt khởi tạo |
| `1.1.2` | `#24` | `M1` | 33,00 | ĐA (9,00) + TK (9,75) | 18,75 | 1,76 | **13** | Chạy song song/nối tiếp sau `1.1.1` |
| `1.1.3` | `#12` | `M1` | 23,00 | ST (9,00) + MA (9,75) + ĐA (9,00) | 27,75 | 0,83 | **6** | Phản biện chỉ số sau `1.1.2` |
| `1.2.1` | `#13` | `M2` | 31,00 | ĐA (9,00) | 9,00 | 3,44 | **25** | 1 người `A/R`; phần lõi của ĐA (17h) ≈ 14 ngày |
| `1.2.2` | `#15` | `M2` | 24,00 | MA (9,75) | 9,75 | 2,46 | **18** | Nếu áp dụng Pair `MA+TK` (19,50h/T) rút còn 9 ngày |
| `1.2.3` | `#19` | `M2` | 27,00 | MA (9,75) + TT (9,75) | 19,50 | 1,38 | **10** | Thiết kế ERD (`SQLite 3`) & wireframe (`Figma`) |
| `1.3.1` | `#16` | `M3` | 20,00 | MA (9,75) + TK (9,75) | 19,50 | 1,03 | **8** | Khởi tạo khung `React + FastAPI + SQLite 3` |
| `1.3.2` | `#17` | `M3` | 42,00 | MA (9,75) + TT (9,75) + TK (9,75) | 29,25 | 1,44 | **11** | Gói $\sigma = 6,00$ cao nhất, cần theo dõi sát |
| `1.3.3` | `#18` | `M3` | 35,00 | MA (9,75) + TK (9,75) | 19,50 | 1,79 | **13** | Gói $\sigma = 5,67$, chạy song song một phần với `1.3.2` |
| `1.3.4` | `#20` | `M3` | 58,00 | TT (9,75) + MA (9,75) + TK (9,75) | 29,25 | 1,98 | **14** | Hội tụ tích hợp E2E Dashboard |
| `1.4.1` | `#23` | `M4` *(thi)* | 30,00 | TT (5,25) + TK (5,25) | 10,50 | 2,86 | **20** | Tuần thi cao điểm (`4,50h/người`) giãn lên **24 ngày**; đã kéo sớm 25h sang M2–M3 |
| `1.4.2` | `#21` | `M4` *(thi)* | 27,00 | TT (5,25) + MA (5,25) + TK (5,25) | 15,75 | 1,71 | **12** | Tuần thi cao điểm giãn lên **14 ngày**; đã kéo sớm 5h sang M3 |
| `1.4.3` | `#22` | `M4` *(thi)* | 18,00 | ST (5,25) + TT (5,25) + ĐA (5,25) | 15,75 | 1,14 | **8** | Tuần thi cao điểm giãn lên **10 ngày** |
| `1.5.1` | `#14` | `M5` *(thi)* | 28,00 | ST (5,25) + ĐA (5,25) + TK (5,25) | 15,75 | 1,78 | **13** | Tuần thi cao điểm giãn lên **15 ngày**; đã kéo sớm 17h sang M2–M3 |
| `1.5.2` | `#9` | `M5` *(thi)* | 18,00 | ST (5,25) + MA (5,25) + ĐA (5,25) | 15,75 | 1,14 | **8** | Tuần thi cao điểm giãn lên **10 ngày** |
| `1.5.3` | `#10` | `M5` *(thi)* | 16,00 | ST (5,25) | 5,25 | 3,05 | **22** | Gồm 10h họp 5 người; phần rà soát của riêng ST (6h) ≈ 8 ngày |

---

## 6. Tóm Tắt Ước Lượng Nguồn Lực Phi Nhân Sự Gắn Với Từng Gói WBS (Liên Kết Sang Tệp `05`)

Nhất quán với Mục 4 của `01_co_cau_va_nang_luc_nguon_luc.md`, toàn bộ nguồn lực phi nhân sự đi kèm các gói WBS dưới đây sử dụng phần mềm mã nguồn mở, hạ tầng cục bộ và gói miễn phí theo đúng stack đã chốt (**chi phí tiền mặt trực tiếp dự kiến = 0 VNĐ**):

| Nhóm / Mã WBS | Công cụ, hạ tầng & dữ liệu phi nhân sự sử dụng | Mục đích & định lượng tham chiếu | Ràng buộc chi phí & bảo mật (liên kết tệp `05`) |
| :--- | :--- | :--- | :--- |
| `1.1.1` – `1.1.3` | Laptop cá nhân (05 máy), Git/GitHub, Markdown/VS Code, Google Scholar / IEEE / ACM / Springer (quyền truy cập học thuật miễn phí) | Quản lý hồ sơ phạm vi, tìm đọc 12–15 bài báo, tính toán bảng chỉ số | 0 VNĐ; mọi tài liệu quản lý lưu chuẩn hóa trong `nhom09-66httt2/`. |
| `1.2.1` – `1.2.3` | **`Draw.io`**, **`Figma Free`**, công cụ biểu mẫu khảo sát miễn phí | Vẽ 04 sơ đồ kiến trúc/Sequence Diagram trên `Draw.io`, thiết kế ERD 06 bảng `SQLite 3`, vẽ 06 wireframe Dashboard trên `Figma Free` | 0 VNĐ; không lưu dữ liệu định danh sinh viên lên công cụ vẽ ngoài. |
| `1.3.1` – `1.3.4` | **VS Code**, **`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`**, **`Python 3.11 + FastAPI + pandas + difflib`**, **`SQLite 3`**, **`Google Gemini API (Free Tier) + Replay Log JSON`** | Phát triển prototype trên *localhost*, 01 DB `SQLite 3` cục bộ; dùng **0 API token trả phí bắt buộc** (sử dụng `Google Gemini API (Free Tier)` kết hợp `Replay Log JSON`) | 0 VNĐ; tuyệt đối không commit `.env` và API key lên GitHub. |
| `1.4.1` – `1.4.3` | **Bộ dữ liệu dấu vết tổng hợp 25 phiên** (seed `SQLite 3` & `Replay Log JSON`, dung lượng $< 0{,}1$ GB), **`Pytest + Vitest + Postman`**, **`Python 3.11 + pandas`** | Chạy 30 Test Cases (`Pytest + Vitest + Postman`) trên 25 phiên ẩn danh (5 tài khoản giả lập × 5 phiên), tổng hợp biểu đồ thực nghiệm | 0 VNĐ; dữ liệu hoàn toàn tổng hợp/ẩn danh, không dùng hồ sơ sinh viên thật. |
| `1.5.1` – `1.5.3` | **`Markdown-to-PDF`**, **`PowerPoint`**, **`OBS Studio`** | Xuất `docs/baocao_doan.pdf` bằng `Markdown-to-PDF` (45–55 trang), 18–22 slide `PowerPoint` & 01 video demo dự phòng 5–7 phút quay bằng `OBS Studio` | 0 VNĐ; kiểm tra sạch nhánh `nhom09-66httt2` trước khi tạo Pull Request. |

---

## 7. Tự Kiểm Tra Nhất Quán Số Học & Quy Chuẩn

- [x] **Đủ 16 gói WBS Cấp 3 (`1.1.1`–`1.5.3`):** Khớp 100% cây WBS trong `03_wbs_phan_ra_cong_viec.md`.
- [x] **Bất đẳng thức PERT:** Toàn bộ 16 dòng thỏa $O \le M \le P$.
- [x] **Công thức PERT:** Toàn bộ 16 dòng thỏa $E = (O + 4M + P)/6$ và $\sigma = (P - O)/6$.
- [x] **Khớp ngang 5 thành viên:** Tổng $\text{ST} + \text{MA} + \text{TT} + \text{ĐA} + \text{TK}$ ở từng gói WBS bằng chính xác $E$ của gói đó; toàn bộ vai trò `I` trong RACI đều nhận $0{,}00$ giờ.
- [x] **Khớp dọc Bottom-Up:** Tổng 5 nhóm Cấp 2 ($86{,}00 + 82{,}00 + 155{,}00 + 75{,}00 + 62{,}00$) = Tổng 5 thành viên ($55{,}50 + 115{,}50 + 97{,}00 + 86{,}50 + 105{,}50$) = **$460{,}00$ giờ**; Quỹ dự phòng $15\%$ = **$69{,}00$ giờ**; Tổng nỗ lực dự kiến = **$529{,}00$ giờ**.
- [x] **Loại trừ Out-of-Scope & bao gồm công việc ẩn:** Không chứa bất kỳ giờ công nào của 5 hạng mục Out-of-Scope; đã lồng ghép $163{,}00$ giờ công việc ẩn vào đúng 11 gói WBS tương ứng.
