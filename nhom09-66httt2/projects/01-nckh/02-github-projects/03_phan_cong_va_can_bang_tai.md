# Phân công và cân bằng tải nguồn lực

> **Dự án:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh
> **Nhóm:** `nhom09-66httt2` · **Học phần:** QLDACNTT (66HTTT2)
> **Project:** [GitHub Project #13](https://github.com/users/Stung1406/projects/13) · **Repository:** [Stung1406/project-qldacnttt](https://github.com/Stung1406/project-qldacnttt)
> **Cơ sở:** WBS, RACI Task 01, PERT và phương án leveling/smoothing trong thư mục `03-uoc-luong-nguon-luc/`.

## 1. Mục tiêu và quy ước

Tài liệu này nối phân công WBS với Issue thật trên GitHub, đối chiếu ước lượng công việc với khả năng dự kiến của từng thành viên, và nêu cách san tải mà không đổi tổng effort.

- **R (Responsible):** trực tiếp thực hiện.
- **A (Accountable):** chịu trách nhiệm và nghiệm thu đầu ra. Mỗi gói chỉ có một A.
- **C (Consulted):** tham vấn hoặc review.
- **I (Informed):** được cập nhật, không tính giờ thực hiện trong bảng PERT.
- Estimate là **giờ-người (person-hours)**. Khi có nhiều người cùng thực hiện, đây là tổng giờ của cả gói, không phải giờ cho từng người.
- GitHub Assignees là người đang được gán Issue; bảng không thay thế RACI chi tiết. Các phương án hỗ trợ/backup được nêu riêng để tránh nhầm với phân công đã lưu trên Project.

## 2. Thành viên và năng lực theo vai trò

| Mã | Thành viên | Vai trò | Trọng tâm phân công |
|---|---|---|---|
| ST | Nguyễn Sơn Tùng (`Stung1406`, 2451160848) | Nhóm trưởng / PM | Điều phối, tiến độ, nghiệm thu, kiểm soát thay đổi, demo và bàn giao |
| MA | Nguyễn Thị Minh Anh (`minhanh137`, 2451160744) | Tech Lead / Dev | Kiến trúc, phát triển lõi, tích hợp kỹ thuật |
| TT | Nguyễn Thanh Thúy (`thuyst45-pixel`, 2451160835) | Dev / QA | UI, kiểm thử, dữ liệu thử nghiệm, demo |
| ĐA | Phạm Đức Anh (`Wayto1303`, 2451160746) | BA | Yêu cầu, phạm vi, nghiên cứu, tài liệu và báo cáo |
| TK | Nguyễn Trung Kiên (`kienbest`, 2451160800) | Dev / QA | Phát triển chức năng, kiểm thử, kiểm tra dữ liệu và tài liệu |

Skill Matrix và quỹ giờ khả dụng (`577,50` giờ, `Focus Factor = 0,75`, công suất chuẩn `9,00–9,75 h/tuần` tuần thường và `4,50–6,00 h/tuần` tuần thi M4–M5) đã được PM và 5 thành viên rà soát, chốt làm baseline lập kế hoạch chính thức của nhóm (cập nhật `2026-12-16`), đồng bộ 100% với `03-uoc-luong-nguon-luc/01` và `03`; mọi thay đổi phát sinh thực tế sau này sẽ cập nhật theo quy trình Change Request.

## 3. Phân công WBS, GitHub Issues và Estimate

Mã Issue, người được gán, mốc ngày và trạng thái dưới đây lấy từ bảng ánh xạ WBS–Issues. Vai trò RACI lấy từ `01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md`; giờ lấy từ bảng PERT. Ngày thể hiện lịch hiện tại trên GitHub Project.

| WBS | Issue | Gói công việc | Estimate (giờ) | Assignees trên GitHub | RACI chính |
|---|---:|---|---:|---|---|
| 1.1.1 | [#11](https://github.com/Stung1406/project-qldacnttt/issues/11) | Mục tiêu, phạm vi và kế hoạch dự án | 30 | ĐA | ST: A; ĐA: R |
| 1.1.2 | [#24](https://github.com/Stung1406/project-qldacnttt/issues/24) | Tổng quan Learning Analytics và đánh giá quá trình | 33 | ĐA, TK | ĐA: A/R; TK: R |
| 1.1.3 | [#12](https://github.com/Stung1406/project-qldacnttt/issues/12) | Bộ chỉ số đánh giá quá trình | 23 | MA, ĐA | ST: A; MA, ĐA: R |
| 1.2.1 | [#13](https://github.com/Stung1406/project-qldacnttt/issues/13) | Khảo sát nhu cầu và đặc tả SRS | 31 | ĐA | ĐA: A/R |
| 1.2.2 | [#15](https://github.com/Stung1406/project-qldacnttt/issues/15) | Kiến trúc và luồng thu thập dấu vết | 24 | MA | MA: A/R |
| 1.2.3 | [#19](https://github.com/Stung1406/project-qldacnttt/issues/19) | ERD và nguyên mẫu UI/UX Dashboard | 27 | TT | MA: A; TT: R |
| 1.3.1 | [#16](https://github.com/Stung1406/project-qldacnttt/issues/16) | Thiết lập môi trường React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued (`Node.js 20.x LTS`), Python 3.11 + FastAPI + pydantic + pandas + difflib, SQLite 3 (`src/database/app.db`) và chỗ tích hợp Google Gemini API (gemini-2.5-flash, Free Tier) kèm Replay Log JSON (`AI_MODE=replay`); kiểm thử Pytest + Vitest + Postman | 20 | MA, TK | MA: A/R; TK: R |
| 1.3.2 | [#17](https://github.com/Stung1406/project-qldacnttt/issues/17) | Logger React 18 + TypeScript + Vite + Tailwind CSS + react-diff-viewer-continued/FastAPI + pydantic lưu lịch sử chỉnh sửa, bản nháp và tương tác AI bằng SQLite 3 (`src/database/app.db`) + JSON, hỗ trợ Google Gemini API (gemini-2.5-flash, Free Tier) kèm Replay Log JSON (`AI_MODE=replay`) | 42 | MA, TT, TK | MA: A/R; TT, TK: R |
| 1.3.3 | [#18](https://github.com/Stung1406/project-qldacnttt/issues/18) | Tính chỉ số quá trình bằng Python 3.11 + FastAPI + pydantic + pandas + difflib, lưu kết quả SQLite 3 (`src/database/app.db`) và dùng pipeline phân loại prompt 2 lớp cố định (`Rule-based Keyword & Regex Classifier` + `Gemini API`) với `Gemini API` là Google Gemini API (gemini-2.5-flash, Free Tier), có fallback Replay Log JSON (`AI_MODE=replay`) | 35 | MA, TK | MA: A/R; TK: R |
| 1.3.4 | [#20](https://github.com/Stung1406/project-qldacnttt/issues/20) | Dashboard React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued (`Node.js 20.x LTS`), gọi dữ liệu FastAPI từ SQLite 3 (`src/database/app.db`) và hiển thị kết quả Google Gemini API (gemini-2.5-flash, Free Tier) kèm Replay Log JSON (`AI_MODE=replay`) | 58 | MA, TT, TK | TT: A/R; MA, TK: R |
| 1.4.1 | [#23](https://github.com/Stung1406/project-qldacnttt/issues/23) | Dataset 25 phiên mẫu SQLite 3 (`src/database/app.db`) + JSON và kịch bản kiểm thử Google Gemini API (gemini-2.5-flash, Free Tier) kèm Replay Log JSON (`AI_MODE=replay`) bằng Pytest + Vitest + Postman | 30 | TT, TK | TT: A/R; TK: R |
| 1.4.2 | [#21](https://github.com/Stung1406/project-qldacnttt/issues/21) | Kiểm thử tích hợp React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued/FastAPI + pydantic + pandas + difflib/SQLite 3 (`src/database/app.db`), Google Gemini API (gemini-2.5-flash, Free Tier) kèm Replay Log JSON (`AI_MODE=replay`); đo lường và hiệu chỉnh bằng Pytest + Vitest + Postman | 27 | MA, TT, TK | TT: A/R; MA, TK: R |
| 1.4.3 | [#22](https://github.com/Stung1406/project-qldacnttt/issues/22) | Phân tích kết quả thực nghiệm | 18 | TT, ĐA | ST: A; TT, ĐA: R |
| 1.5.1 | [#14](https://github.com/Stung1406/project-qldacnttt/issues/14) | Báo cáo tổng kết đề tài NCKH | 28 | ĐA, TK | ST: A; ĐA, TK: R |
| 1.5.2 | [#9](https://github.com/Stung1406/project-qldacnttt/issues/9) | Slide thuyết trình và kịch bản demo | 18 | ST, MA, ĐA | ST: A/R; MA, ĐA: R |
| 1.5.3 | [#10](https://github.com/Stung1406/project-qldacnttt/issues/10) | Rà soát nghiệm thu, chuẩn GitHub và nộp bài | 16 | ST | ST: A/R |

**Tổng Estimate:** 460 giờ cho 16 gói WBS. Trạng thái thực tế, phụ thuộc và ngày cụ thể được theo dõi tại [bảng ánh xạ WBS–Issues](02_bang_anh_xa_wbs_issues.md). Issue #11 đã Done; #24 vẫn In Review vì chưa đủ minh chứng cho tiêu chí tổng quan và tài liệu tham khảo.

## 4. Capacity và tải sau cân bằng

Available Hours dưới đây là số liệu từ baseline kế hoạch đã chốt của nhóm trong hồ sơ nguồn lực (`14` đơn vị tuần năng lực học kỳ với Focus Factor `0,75`, ánh xạ sang lịch biểu PDM/CPM có gối đầu `SS`/`FS-` kéo dài `91` ngày lịch / `13` tuần từ `2026-11-02` → `2027-01-31` trên GitHub Project `#13`).

| Thành viên | M1 khả dụng | M2 khả dụng | M3 khả dụng | M4 khả dụng | M5 khả dụng | Tổng khả dụng |
|---|---:|---:|---:|---:|---:|---:|
| ST | 27,00 | 27,00 | 36,00 | 10,50 | 10,50 | 111,00 |
| MA | 29,25 | 29,25 | 39,00 | 10,50 | 10,50 | 118,50 |
| TT | 29,25 | 29,25 | 39,00 | 10,50 | 10,50 | 118,50 |
| ĐA | 27,00 | 27,00 | 36,00 | 10,50 | 10,50 | 111,00 |
| TK | 29,25 | 29,25 | 39,00 | 10,50 | 10,50 | 118,50 |
| **Toàn nhóm** | **141,75** | **141,75** | **189,00** | **52,50** | **52,50** | **577,50** |

| Thành viên | Demand M1 | Demand M2 | Demand M3 | Demand M4 | Demand M5 | Tổng Demand | Utilization toàn kỳ |
|---|---:|---:|---:|---:|---:|---:|---:|
| ST | 18 | 20 | 35 | 8 | 9 | 90 | 81,08% |
| MA | 16 | 22 | 38 | 9 | 9 | 94 | 79,32% |
| TT | 14 | 20 | 38 | 10 | 9 | 91 | 76,79% |
| ĐA | 22 | 20 | 33 | 8 | 9 | 92 | 82,88% |
| TK | 16 | 20 | 38 | 10 | 9 | 93 | 78,48% |
| **Toàn nhóm** | **86** | **102** | **182** | **45** | **45** | **460** | **79,65%** |

Công thức: **Utilization = Demand ÷ Available Hours × 100%**. Sau phương án cân bằng, tải toàn kỳ từng người nằm trong vùng tối ưu **76,79%–82,88%** (chênh lệch **6,09** điểm phần trăm `<= 20%`), không cá nhân nào vượt `100%` ở bất kỳ milestone nào (cao nhất `97,44%` tại M3). Trên biểu đồ Roadmap của GitHub Project #13, 16 gói WBS được đồng bộ đúng Schedule Baseline PDM/CPM của Task 04 trong khung 3 tháng `2026-11-02` → `2027-01-31` (`#23`: `2026-12-21`→`2027-01-02`, `#21`: `2027-01-05`→`2027-01-16`, `#14`: `2027-01-09`→`2027-01-21`, 11 gói đường găng gắn nhãn `critical-path`); nếu lịch cá nhân phát sinh thay đổi sẽ tính lại qua quy trình Change Request.

## 5. Phương án san tải (Leveling / Smoothing)

Tổng giờ của các gói không đổi; chỉ đưa phần chuẩn bị độc lập lên sớm hơn để giảm đỉnh ở giai đoạn kiểm thử và tổng kết.

| WBS / Issue | Estimate giữ nguyên | Điều chỉnh thời điểm | Phân công hỗ trợ / kiểm soát |
|---|---:|---|---|
| 1.4.1 / #23 | 30 giờ | Chuyển 8 giờ thiết kế kịch bản sang cuối M2 (tuần 6) + 17 giờ sinh dữ liệu tổng hợp & nhãn sơ bộ sang M3 (tuần 9–10); giữ 5 giờ rà soát & chốt ở M4. | TT chịu trách nhiệm QA; TK kiểm tra dữ liệu; ST/ĐA góp kịch bản và tiêu chí; MA tham vấn. |
| 1.4.2 / #21 | 27 giờ | Chuyển 5 giờ soạn test case & môi trường sang M3 (tuần 10); giữ 22 giờ chạy test, sửa lỗi ở M4. | TT dẫn kiểm thử; TK chạy/đối chiếu; MA xử lý lỗi kỹ thuật. |
| 1.5.1 / #14 | 28 giờ | Chuyển 12 giờ dàn ý & viết Chương 1–2 sang cuối M2 (tuần 6) + 5 giờ viết Chương 3 sang M3 (tuần 9–10); giữ 11 giờ hoàn thiện số liệu & xuất PDF ở M5. | ĐA biên tập; ST viết/rà phần quản lý; TK cung cấp minh chứng kỹ thuật; MA/TT review. |

| Milestone | Demand trước | Thay đổi | Demand sau | Khả dụng nhóm | Utilization sau |
|---|---:|---:|---:|---:|---:|
| M1 | 86 | 0 | 86 | 141,75 | 60,67% |
| M2 | 82 | +20 | 102 | 141,75 | 71,96% |
| M3 | 155 | +27 | 182 | 189,00 | 96,30% |
| M4 | 75 | -30 | 45 | 52,50 | 85,71% |
| M5 | 62 | -17 | 45 | 52,50 | 85,71% |
| **Tổng** | **460** | **0** | **460** | **577,50** | **79,65%** |

Phương án san tải công việc chuẩn bị (`1.4.1`, `1.4.2`, `1.5.1`) được triển khai theo quỹ giờ rải nền ở cuối `M2` và `M3` (không vượt năng lực từng tuần), còn `Start Date`/`Target Date` của các Issue trên GitHub Project `#13` thể hiện **khung thực thi chính thức theo Schedule Baseline PDM/CPM Task 04** (`2026-11-02` → `2027-01-31`, `91` ngày, `11` gói đường găng gắn nhãn `critical-path`); bảng quy đổi chi tiết phân bổ giờ phi-lập-trình cho từng thành viên sau Smoothing được khóa cứng tại `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` (Mục 5.2).

## 6. Kiểm soát kỹ năng và người dự phòng

| Điểm phụ thuộc / WBS | Rủi ro | Người hỗ trợ / cách giảm phụ thuộc |
|---|---|---|
| 1.2.2 — kiến trúc và luồng dữ liệu | Kiến thức kiến trúc tập trung ở MA | Pair MA–TK; lưu sơ đồ luồng, hợp đồng API và quyết định kiến trúc; ĐA rà yêu cầu và quy tắc dữ liệu. |
| 1.3.2 — logger/diff | MA chịu trách nhiệm thiết kế kỹ thuật lõi | Pair MA–TK cho logger; TT nhận phần UI/QA/autosave; lưu mẫu log và hướng dẫn chạy để tiếp quản được. |
| 1.3.3 — chỉ số / phân loại | Công thức cần vừa đúng kỹ thuật vừa đúng nghiệp vụ | ST/ĐA duyệt công thức; MA–TK triển khai; tạo bộ test chuẩn trước tích hợp; TT chạy hồi quy. |
| 1.3.4 — Dashboard | TT dẫn UI; tích hợp phụ thuộc MA/TK | MA dự phòng frontend; TK phụ trách tích hợp/test; thống nhất wireframe và tiêu chí từ 1.2.3. |
| 1.4.1–1.4.2 — dataset và QA | Tải QA có thể tập trung vào TT/TK | Chia checklist kiểm tra giữa hai người; dùng dữ liệu tổng hợp/ẩn danh và lưu quy tắc sinh dữ liệu. |
| 1.5.1–1.5.3 — báo cáo, demo, bàn giao | Hạn cuối có nhiều đầu ra đồng thời | ĐA dẫn biên tập; ST điều phối/duyệt; MA phụ trách demo kỹ thuật; rehearsal và checklist bàn giao dùng chung. |

Dành hoạt động pair/knowledge transfer trong các giờ Estimate hiện có của 1.3.2/1.3.3; không cộng thêm vào baseline 460 giờ.

## 7. Theo dõi và cập nhật

1. Mỗi R cập nhật tiến độ, minh chứng, phụ thuộc và blocker trong Issue; PM kiểm tra tình trạng trên Project.
2. Khi lịch học/thi hoặc khả năng tham gia thay đổi, thành viên báo PM; cập nhật Available Hours rồi tính lại Utilization trước khi đổi lịch.
3. Không giảm Estimate của gói chỉ để làm đẹp tỷ lệ. Thay đổi phạm vi, đầu ra, estimate hoặc milestone phải được ghi nhận và phê duyệt theo quy trình Change Request.
4. Ghi giờ thực tế và ghi chú chênh lệch sau mỗi milestone để cập nhật cơ sở ước lượng.
5. Xem [bảng ánh xạ WBS–Issues](02_bang_anh_xa_wbs_issues.md), [PERT WBS](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md) và [đánh giá/cân bằng nguồn lực](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) cùng nhau. Bảng PERT và tải cân bằng là baseline kế hoạch; ngày/assignees GitHub thể hiện cấu hình hiện tại.
