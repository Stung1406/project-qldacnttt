# 02. Mạng Công Việc PDM, Đường Găng CPM Và Xác Suất PERT–CPM

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Tên đề tài:** Nghiên cứu và xây dựng hệ thống đánh giá năng lực sinh viên dựa trên dấu vết quá trình học tập trong bối cảnh sử dụng AI tạo sinh  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT), lớp 66HTTT2  
> **Giảng viên hướng dẫn:** Đỗ Oanh Cường  
> **Người phụ trách tệp:** Nguyễn Thị Minh Anh - MSV `2451160744` - Tech Lead/Dev (`MA`, GitHub: `minhanh137`)  
> **Tài liệu đầu vào đối chiếu:** `01_quan_he_phu_thuoc_va_thoi_luong.md`, `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (Phần 2, Phần 4, Phần 5 & Mục 6.3), `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md`, `02-github-projects/02_bang_anh_xa_wbs_issues.md`.

---

## 1. Quy Ước Tính Toán Mạng PDM Và Thuật Toán CPM

### 1.1. Quy ước mốc thời gian
- **Mốc khởi đầu:** `Day 0` tương ứng ngày `2026-11-02` (thứ Hai đầu tháng 11).
- **Khung mục tiêu dự án:** $T_{\text{mục tiêu}} = \mathbf{91\text{ ngày lịch}}$ (tương ứng 13 tuần, kết thúc hết ngày `2027-01-31` — Day 90 nếu đếm chỉ số ngày bắt đầu từ 0, khoảng thời gian thực hiện từ `ES = 0` đến `EF = 91` là 91 ngày lịch).
- **Phạm vi nút mạng:** Bao phủ 100% đúng **16 gói công việc WBS Cấp 3** (`1.1.1`–`1.5.3`) với **28 cạnh phụ thuộc** từ `01_quan_he_phu_thuoc_va_thoi_luong.md`; loại trừ hoàn toàn 5 hạng mục Out-of-Scope và Issue `#25 [CR-01]`.

### 1.2. Công thức quy đổi ràng buộc PDM sang khoảng dịch chuyển $\Delta_{ij}$ và tính CPM
Với mỗi cạnh phụ thuộc có hướng từ công việc đứng trước $i$ (Predecessor) đến công việc đứng sau $j$ (Successor), khoảng dịch chuyển tối thiểu giữa thời điểm bắt đầu $ES_i$ và $ES_j$ (kí hiệu $\Delta_{ij}$) được xác định thống nhất theo 3 loại quan hệ PDM (với $Lag > 0$ là độ trễ, $Lag < 0$ là dẫn trước / *Lead*):

| Loại quan hệ PDM | Điều kiện ràng buộc gốc | Khoảng dịch chuyển tương đương $\Delta_{ij}$ ($S_j \ge S_i + \Delta_{ij}$) |
| :---: | :--- | :--- |
| **`FS` (Finish-to-Start)** | $S_j \ge F_i + Lag = S_i + D_i + Lag$ | $\Delta_{ij} = D_i + Lag$ |
| **`SS` (Start-to-Start)** | $S_j \ge S_i + Lag$ | $\Delta_{ij} = Lag$ |
| **`FF` (Finish-to-Finish)** | $F_j \ge F_i + Lag \iff S_j + D_j \ge S_i + D_i + Lag$ | $\Delta_{ij} = D_i + Lag - D_j$ |

Từ tập $\Delta_{ij}$ trên mạng có hướng không chu trình (DAG), thực hiện tính toán CPM qua 4 bước:

1. **Duyệt xuôi (*Forward Pass*):**
   - Nút khởi đầu (`1.1.1`): $ES_{1.1.1} = 0$.
   - Với mọi nút $j$ có tập tiền nhiệm $\text{Pred}(j)$:
     $$ES_j = \max_{i \in \text{Pred}(j)} \left(ES_i + \Delta_{ij}\right), \qquad EF_j = ES_j + D_j$$
   - Thời lượng tổng thể của dự án: $T_{\text{dự án}} = \max_{i} EF_i$.
2. **Duyệt ngược (*Backward Pass*):**
   - Nút kết thúc (`1.5.3`): $LF_{1.5.3} = T_{\text{dự án}} = 91$, $LS_{1.5.3} = LF_{1.5.3} - D_{1.5.3}$.
   - Với mọi nút $i$ có tập hậu nhiệm $\text{Succ}(i)$:
     $$LS_i = \min_{j \in \text{Succ}(i)} \left(LS_j - \Delta_{ij}\right), \qquad LF_i = LS_i + D_i$$
3. **Dự trữ toàn phần (*Total Float* — $TF_i$):** Khoảng thời gian tối đa gói $i$ có thể trễ mà không làm trễ hạn chót $T_{\text{dự án}}$:
   $$TF_i = LS_i - ES_i = LF_i - EF_i$$
   Các gói có $TF_i = 0$ là **Công việc găng (*Critical Activity*)**.
4. **Dự trữ tự do (*Free Float* — $FF_i$):** Khoảng thời gian tối đa gói $i$ có thể trễ mà không làm chậm thời điểm bắt đầu sớm $ES_j$ của bất kỳ hậu nhiệm $j \in \text{Succ}(i)$ nào:
   $$FF_i = \min_{j \in \text{Succ}(i)} \left(ES_j - \Delta_{ij}\right) - ES_i$$
   *(Với nút kết thúc `1.5.3` không có hậu nhiệm: $FF_{1.5.3} = T_{\text{dự án}} - EF_{1.5.3} = 0$.)*

---

## 2. Bảng Tính CPM Đầy Đủ 16 Gói WBS Cấp 3 (`1.1.1`–`1.5.3`)

### 2.1. Bảng kết quả tính toán $ES, EF, LS, LF, TF, FF$ (đơn vị: ngày lịch)

| Mã WBS | Issue | Tên gói công việc | $D_i$ | Predecessors & $\Delta_{ij}$ | $ES$ | $EF$ | $LS$ | $LF$ | $TF$ | $FF$ | $FF \le TF$ | Găng? |
| :-: | :-: | :--- | ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :-: | :-: |
| `1.1.1` | `#11` | Xác định mục tiêu, phạm vi & lập kế hoạch dự án | 12 | — *(Khởi đầu dự án)* | 0 | 12 | 0 | 12 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** |
| `1.1.2` | `#24` | Nghiên cứu tổng quan tài liệu Learning Analytics & quá trình | 13 | `1.1.1` (`SS+2`: $\Delta=2$) | 2 | 15 | 2 | 15 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** |
| `1.1.3` | `#12` | Xây dựng bộ tiêu chí & chỉ số đánh giá năng lực qua dấu vết & AI | 6 | `1.1.1` (`FS`: $\Delta=12$), `1.1.2` (`FS-2`: $\Delta=11$) | 13 | 19 | 13 | 19 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** |
| `1.2.1` | `#13` | Khảo sát nhu cầu giảng viên/sinh viên & đặc tả yêu cầu (SRS) | 14 | `1.1.1` (`FS`: $\Delta=12$), `1.1.3` (`FS-2`: $\Delta=4$) | 17 | 31 | 17 | 31 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** |
| `1.2.2` | `#15` | Thiết kế kiến trúc hệ thống & luồng thu thập dấu vết học tập/AI | 9 | `1.1.3` (`SS+4`: $\Delta=4$) | 17 | 26 | 18 | 27 | **1** | **0** | **Đúng ($0 < 1$)** | Không |
| `1.2.3` | `#19` | Thiết kế CSDL (ERD) & nguyên mẫu giao diện (UI/UX Dashboard) | 10 | `1.2.2` (`SS+3`: $\Delta=3$) | 20 | 30 | 21 | 31 | **1** | **1** | Đúng ($1 \le 1$) | Không |
| `1.3.1` | `#16` | Thiết lập môi trường phát triển, khung Backend/Frontend & CSDL | 8 | `1.2.1` (`FS`: $14$), `1.2.2` (`FS`: $9$), `1.2.3` (`FS`: $10$) | 31 | 39 | 31 | 39 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** |
| `1.3.2` | `#17` | Phát triển module ghi nhận chỉnh sửa, bản nháp & tương tác AI | 11 | `1.3.1` (`FS`: $\Delta=8$) | 39 | 50 | 39 | 50 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** *(rủi ro cao nhất)* |
| `1.3.3` | `#18` | Phát triển module tính toán chỉ số quá trình & phân loại tương tác AI | 13 | `1.3.1` (`FS`: $\Delta=8$), `1.3.2` (`SS+2`: $\Delta=2$) | 41 | 54 | 42 | 55 | **1** | **1** | Đúng ($1 \le 1$) | Không |
| `1.3.4` | `#20` | Phát triển Dashboard trực quan hóa dấu vết quá trình cho giảng viên | 14 | `1.3.2` (`FS`: $\Delta=11$), `1.3.3` (`FS-5`: $\Delta=8$) | 50 | 64 | 50 | 64 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** |
| `1.4.1` | `#23` | Xây dựng bộ dữ liệu dấu vết học tập mẫu & kịch bản kiểm thử | 13 | `1.2.3` (`FS`: $\Delta=10$), `1.3.2` (`FS-1`: $\Delta=10$) | 49 | 62 | 51 | 64 | **2** | **2** | Đúng ($2 \le 2$) | Không |
| `1.4.2` | `#21` | Kiểm thử chức năng, đo lường chỉ số & hiệu chỉnh thuật toán/giao diện | 12 | `1.3.4` (`FS`: $\Delta=14$), `1.4.1` (`FS`: $\Delta=13$) | 64 | 76 | 64 | 76 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** |
| `1.4.3` | `#22` | Phân tích kết quả thực nghiệm & đánh giá hiệu quả hỗ trợ chấm điểm | 8 | `1.4.2` (`FS-4`: $\Delta=8$) | 72 | 80 | 72 | 80 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** |
| `1.5.1` | `#14` | Viết báo cáo tổng kết đề tài NCKH (`baocao_doan.pdf`) | 13 | `1.1.2` (`FS`: $13$), `1.4.1` (`FS`: $13$), `1.4.2` (`SS+4`: $4$), `1.4.3` (`FF+1`: $-4$) | 68 | 81 | 70 | 83 | **2** | **2** | Đúng ($2 \le 2$) | Không |
| `1.5.2` | `#9` | Chuẩn bị slide thuyết trình & kịch bản chạy demo hệ thống | 8 | `1.3.4` (`FS`: $\Delta=14$), `1.4.3` (`FS-5`: $\Delta=3$) | 75 | 83 | 75 | 83 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** |
| `1.5.3` | `#10` | Rà soát nghiệm thu nội bộ, kiểm tra chuẩn GitHub & nộp bài | 8 | `1.5.1` (`FS`: $\Delta=13$), `1.5.2` (`FS`: $\Delta=8$) | 83 | 91 | 83 | 91 | **0** | **0** | Đúng ($0 \le 0$) | **Găng** |

### 2.2. Kiểm chứng bất đẳng thức $FF_i \le TF_i$ và phân tích điểm nổi bật tại `1.2.2`
- **Toàn mạng:** Tất cả 16/16 gói công việc đều thỏa tuyệt đối $0 \le FF_i \le TF_i$.
- **Giải thích trường hợp đặc biệt tại gói `1.2.2` ($TF = 1,\; FF = 0 < TF$):**
  - Gói `1.2.2` có $ES = 17,\; LS = 18 \implies TF_{1.2.2} = 18 - 17 = \mathbf{1}$ ngày (so với hạn chót Day 91 của toàn dự án).
  - Tuy nhiên `1.2.2` có hai hậu nhiệm là `1.2.3` (qua `SS+3d`, $\Delta = 3$) và `1.3.1` (qua `FS`, $\Delta = 9$):
    $$FF_{1.2.2} = \min\big(ES_{1.2.3} - 3,\; ES_{1.3.1} - 9\big) - ES_{1.2.2} = \min(20 - 3,\; 31 - 9) - 17 = \min(17, 22) - 17 = \mathbf{0}$$
  - **Ý nghĩa điều hành cho Tech Lead (`MA`):** Mặc dù tổng thể dự án còn 1 ngày dự trữ trên nhánh `1.2.2 -> 1.2.3 -> 1.3.1`, bất kỳ sự chậm trễ nào của `1.2.2` (dù chỉ 1 ngày) sẽ **đẩy lùi trực tiếp $ES$ của `1.2.3`** (từ Day 20 sang Day 21) do ràng buộc `SS+3d` phụ thuộc hợp đồng kiến trúc để thiết kế ERD và wireframe.

### 2.3. Chuỗi Đường Găng (Critical Path)
- **Số lượng công việc găng:** **11 gói** có $TF = 0$:
  $$\texttt{1.1.1} \xrightarrow{\text{SS+2}} \texttt{1.1.2} \xrightarrow{\text{FS-2}} \texttt{1.1.3} \xrightarrow{\text{FS-2}} \texttt{1.2.1} \xrightarrow{\text{FS}} \texttt{1.3.1} \xrightarrow{\text{FS}} \texttt{1.3.2} \xrightarrow{\text{FS}} \texttt{1.3.4} \xrightarrow{\text{FS}} \texttt{1.4.2} \xrightarrow{\text{FS-4}} \texttt{1.4.3} \xrightarrow{\text{FS-5}} \texttt{1.5.2} \xrightarrow{\text{FS}} \texttt{1.5.3}$$
- **Tổng thời lượng dự án theo đường găng (cộng chính xác theo từng bước chuyển cạnh $\Delta_{ij}$ và $D_{1.5.3}$):**
  $$T_{\text{dự án}} = D_{CP} = \underbrace{2}_{\text{SS+2}} + \underbrace{11}_{13-2} + \underbrace{4}_{6-2} + \underbrace{14}_{1.2.1} + \underbrace{8}_{1.3.1} + \underbrace{11}_{1.3.2} + \underbrace{14}_{1.3.4} + \underbrace{8}_{12-4} + \underbrace{3}_{8-5} + \underbrace{8}_{1.5.2} + \underbrace{8}_{1.5.3} = \mathbf{91\text{ ngày lịch}}$$
  *(Khớp ngày kết thúc `2027-01-31` của khung 3 tháng `2026-11-02` $\to$ `2027-01-31`.)*
- **Nhánh cận găng (*Near-Critical Paths*):**
  - Nhánh `1.2.2 -> 1.2.3 -> 1.3.1` có $TF = 1$ ngày.
  - Nhánh `1.3.2 -> 1.3.3 -> 1.3.4` có $TF = 1$ ngày (và gói `1.3.3` lại mang độ bất định $\sigma_E = 5{,}67$h cao thứ 2 dự án).

---

## 3. Sơ Đồ Mạng Công Việc PDM (Mermaid Flowchart)

> **Quy ước hiển thị:** Nút **viền/nền đỏ** là 11 công việc thuộc **Đường găng ($TF = 0$)**; các cạnh **màu đỏ đậm** là chuỗi phụ thuộc găng quyết định $T_{\text{dự án}} = 91$ ngày.

```mermaid
flowchart LR
    W111["1.1.1 Khởi tạo và lập KH<br/>D=12, 0-12, TF=0"]
    W112["1.1.2 Tổng quan tài liệu<br/>D=13, 2-15, TF=0"]
    W113["1.1.3 Bộ chỉ số đánh giá<br/>D=6, 13-19, TF=0"]
    W121["1.2.1 Khảo sát và SRS<br/>D=14, 17-31, TF=0"]
    W122["1.2.2 Kiến trúc và AI Log<br/>D=9, 17-26, TF=1, FF=0"]
    W123["1.2.3 ERD và UI-UX<br/>D=10, 20-30, TF=1"]
    W131["1.3.1 Thiết lập môi trường<br/>D=8, 31-39, TF=0"]
    W132["1.3.2 Module dấu vết và AI<br/>D=11, 39-50, TF=0"]
    W133["1.3.3 Module tính chỉ số<br/>D=13, 41-54, TF=1"]
    W134["1.3.4 Dashboard GV<br/>D=14, 50-64, TF=0"]
    W141["1.4.1 Dữ liệu mẫu và Test Plan<br/>D=13, 49-62, TF=2"]
    W142["1.4.2 Kiểm thử và sửa lỗi<br/>D=12, 64-76, TF=0"]
    W143["1.4.3 Phân tích thực nghiệm<br/>D=8, 72-80, TF=0"]
    W151["1.5.1 Báo cáo NCKH<br/>D=13, 68-81, TF=2"]
    W152["1.5.2 Slide và Demo<br/>D=8, 75-83, TF=0"]
    W153["1.5.3 Nghiệm thu và Nộp bài<br/>D=8, 83-91, TF=0"]

    W111 ==>|SS+2| W112
    W111 -->|FS| W113
    W112 ==>|FS-2| W113
    W111 -->|FS| W121
    W113 ==>|FS-2| W121
    W113 -->|SS+4| W122
    W122 -->|SS+3| W123
    W121 ==>|FS| W131
    W122 -->|FS| W131
    W123 -->|FS| W131
    W131 ==>|FS| W132
    W131 -->|FS| W133
    W132 -->|SS+2| W133
    W132 ==>|FS| W134
    W133 -->|FS-5| W134
    W123 -->|FS| W141
    W132 -->|FS-1| W141
    W134 ==>|FS| W142
    W141 -->|FS| W142
    W142 ==>|FS-4| W143
    W112 -->|FS| W151
    W141 -->|FS| W151
    W142 -->|SS+4| W151
    W143 -->|FF+1| W151
    W134 -->|FS| W152
    W143 ==>|FS-5| W152
    W151 -->|FS| W153
    W152 ==>|FS| W153

    classDef crit fill:#fde8e8,stroke:#B60205,stroke-width:2.5px,color:#7f1d1d
    classDef norm fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a
    class W111,W112,W113,W121,W131,W132,W134,W142,W143,W152,W153 crit
    class W122,W123,W133,W141,W151 norm

    linkStyle 0 stroke:#B60205,stroke-width:2.5px
    linkStyle 2 stroke:#B60205,stroke-width:2.5px
    linkStyle 4 stroke:#B60205,stroke-width:2.5px
    linkStyle 7 stroke:#B60205,stroke-width:2.5px
    linkStyle 10 stroke:#B60205,stroke-width:2.5px
    linkStyle 13 stroke:#B60205,stroke-width:2.5px
    linkStyle 17 stroke:#B60205,stroke-width:2.5px
    linkStyle 19 stroke:#B60205,stroke-width:2.5px
    linkStyle 25 stroke:#B60205,stroke-width:2.5px
    linkStyle 27 stroke:#B60205,stroke-width:2.5px
```

---

## 4. Phân Tích Xác Suất Hoàn Thành PERT–CPM ($Z$-Score) Trên Đường Găng

### 4.1. Quy đổi độ lệch chuẩn từ giờ công ($\sigma_{E,i}$) sang ngày lịch ($\sigma_{D,i}$)
Từ độ lệch chuẩn nỗ lực chính xác $\sigma_{E,i} = (P_i - O_i)/6$ (không làm tròn trung gian, đơn vị person-hours) tại `02_bang_uoc_luong_pert_wbs.md` (Bảng 2.1) và công suất thực hiện của từng gói găng tại **Phần 6.3** & `01_quan_he_phu_thuoc_va_thoi_luong.md`, độ lệch chuẩn thời lượng (đơn vị ngày lịch) được quy đổi theo công thức:
$$\sigma_{D,i} = \sigma_{E,i} \times \frac{7}{\text{Công suất quy đổi (h/tuần)}}$$
*(Riêng hai gói có hiệu chỉnh công việc lõi `1.2.1` và `1.5.3` quy đổi theo tỷ lệ thời lượng lịch thực tế $\sigma_{E,i} \times \frac{D_i}{E_i}$. Các giá trị $\sigma_{D,i}$ và $\sigma_{D,i}^2$ trong bảng tính từ giá trị chính xác chưa làm tròn trung gian, hiển thị làm tròn lần lượt 2 và 4 chữ số thập phân.)*

| STT | Mã WBS (Găng) | Tên gói công việc | $E_i$ (giờ) | $\sigma_{E,i}$ (giờ) | Công suất / Cơ sở quy đổi | $D_i$ (ngày) | $\sigma_{D,i}$ (ngày) | Phương sai $\sigma_{D,i}^2$ ($\text{ngày}^2$) |
| :-: | :-: | :--- | ---: | ---: | :--- | ---: | ---: | ---: |
| 1 | `1.1.1` | Xác định mục tiêu, phạm vi & lập kế hoạch dự án | 30,00 | 3,67 | $18{,}00$ h/tuần | 12 | **1,43** | 2,0333 |
| 2 | `1.1.2` | Nghiên cứu tổng quan tài liệu | 33,00 | 3,67 | $18{,}75$ h/tuần | 13 | **1,37** | 1,8739 |
| 3 | `1.1.3` | Xây dựng bộ tiêu chí & chỉ số đánh giá quá trình | 23,00 | 3,00 | $27{,}75$ h/tuần | 6 | **0,76** | 0,5727 |
| 4 | `1.2.1` | Khảo sát nhu cầu & đặc tả yêu cầu (SRS) | 31,00 | 3,67 | Lõi ĐA ($D/E = 14/31$) | 14 | **1,66** | 2,7421 |
| 5 | `1.3.1` | Thiết lập môi trường phát triển, khung BE/FE & CSDL | 20,00 | 2,67 | $19{,}50$ h/tuần | 8 | **0,96** | 0,9164 |
| 6 | `1.3.2` | Phát triển module thu thập dấu vết bài làm & AI | 42,00 | **6,00** | $29{,}25$ h/tuần | 11 | **1,44** | 2,0618 |
| 7 | `1.3.4` | Phát triển Dashboard cho giảng viên | 58,00 | 5,00 | $29{,}25$ h/tuần | 14 | **1,20** | 1,4318 |
| 8 | `1.4.2` | Kiểm thử, đo lường & hiệu chỉnh hệ thống | 27,00 | 4,33 | $15{,}75$ h/tuần *(thi)* | 12 | **1,93** | 3,7092 |
| 9 | `1.4.3` | Phân tích kết quả thực nghiệm | 18,00 | 2,67 | $15{,}75$ h/tuần *(thi)* | 8 | **1,19** | 1,4047 |
| 10 | `1.5.2` | Chuẩn bị slide & kịch bản demo | 18,00 | 2,33 | $15{,}75$ h/tuần *(thi)* | 8 | **1,04** | 1,0754 |
| 11 | `1.5.3` | Nghiệm thu nội bộ & nộp bài đúng quy chuẩn | 16,00 | 2,33 | Lõi nghiệm thu ($D/E = 8/16$) | 8 | **1,17** | 1,3611 |
| **Tổng** | **11 gói** | **Tổng hợp trên toàn Đường găng (Cận trên bảo thủ 11 nút $TF=0$)** | — | — | — | **$D_{CP} = 91$** | $\sigma_{CP} = \mathbf{4{,}38}$ | $\sum \sigma_{D,i}^2 = \mathbf{19{,}18}$ |

### 4.2. Tính $Z$-score và xác suất hoàn thành đúng hạn (`2027-01-31`)
- **Tổng phương sai trên đường găng (cộng chính xác chưa làm tròn trung gian cho 11 nút $TF=0$):**
  $$\sum_{i \in CP} \sigma_{D,i}^2 = 2{,}0333 + 1{,}8739 + 0{,}5727 + 2{,}7421 + 0{,}9164 + 2{,}0618 + 1{,}4318 + 3{,}7092 + 1{,}4047 + 1{,}0754 + 1{,}3611 = \mathbf{19{,}1822 \approx 19{,}18\text{ ngày}^2}$$
- **Độ lệch chuẩn tổng hợp của đường găng (cận trên bảo thủ chuẩn PERT–CPM):**
  $$\sigma_{CP} = \sqrt{19{,}1822} = \mathbf{4{,}38\text{ ngày}}$$
  *(Ghi chú chuẩn PDM về gói `1.1.1`: Trên đường găng, cạnh `1.1.1 -> 1.1.2` là `SS+2` nên `1.1.1` thuộc loại **Start-Critical** và $D_{1.1.1}$ không xuất hiện trực tiếp trong công thức $D_{CP}$. Nhóm chốt giữ đủ 11 nút $TF=0$ làm **cận trên bảo thủ** ($\sigma_{CP} = 4{,}38\text{ ngày}$) theo công thức chuẩn giáo trình PERT–CPM; giá trị đối chiếu trên 10 nút Duration-Critical loại trừ `1.1.1` là $\sum \sigma_{D,i}^2 = 17{,}15\text{ ngày}^2 \implies \sigma_{CP} = 4{,}14\text{ ngày}$, cho cùng $Z = 0{,}00$ và $P(X \le 91) = 50{,}00\%$.)*
- **Chỉ số chuẩn hóa $Z$-score tại hạn chót mục tiêu $T_{\text{mục tiêu}} = 91$ ngày (`2027-01-31`):**
  $$Z = \frac{T_{\text{mục tiêu}} - D_{CP}}{\sigma_{CP}} = \frac{91 - 91}{4{,}38} = \mathbf{0{,}00}$$
- **Xác suất hoàn thành đúng hạn theo phân phối chuẩn chuẩn hóa $\Phi(Z)$:**
  $$P(X \le 91) = \Phi(0{,}00) = \mathbf{50{,}00\%}$$

### 4.3. Nhận xét & Đánh giá rủi ro tiến độ (theo Mục 9.3)
- Vì **$P(X \le 91) = 50{,}00\% < 85\%$**, kế hoạch cơ sở hiện tại **không có vùng đệm thời gian an toàn** trên đường găng: chỉ cần chậm trễ nhẹ ở bất kỳ gói găng nào, ngày kết thúc thực tế sẽ vượt quá mốc `2027-01-31` (với mức tin cậy 85% cần $Z \approx 1{,}04$, tương ứng $T_{85\%} \approx 91 + 1{,}04 \times 4{,}38 \approx 95{,}5$ ngày nếu không tối ưu).
- **Đối chiếu với Phần 4 báo cáo PERT (`02_bang_uoc_luong_pert_wbs.md`):** Mặc dù theo tổng quỹ giờ công thì xác suất hoàn thành trong `577,50h` đạt **$> 99{,}99\%$** ($Z_{\text{avail}} = 7{,}70$), nhưng theo ràng buộc tuần tự đường găng lịch trình thì $P(X \le 91) = \mathbf{50{,}00\%}$ ($Z_{CP} = 0{,}00$). Điều này khẳng định rủi ro thực sự của dự án nằm ở **tính tuần tự các gói găng rủi ro cao**, không phải thiếu tổng quỹ giờ.
- **Điểm nóng 4 gói rủi ro Cao ($\sigma_E \ge 4{,}00$h, chiếm `48,00%` tổng phương sai toàn dự án theo Phần 5 báo cáo PERT):**
  - **3/4 gói rủi ro Cao nằm trực tiếp trên Đường găng ($TF = 0$):** `1.3.2` ($\sigma_E = 6{,}00$h, $\sigma_D = 1{,}44$d — lớn nhất theo giờ công), `1.3.4` ($\sigma_E = 5{,}00$h, $\sigma_D = 1{,}20$d) và `1.4.2` ($\sigma_E = 4{,}33$h, $\sigma_D = 1{,}93$d — lớn nhất theo ngày lịch do rơi vào tuần thi `M4`). Nếu thuật toán *diff* (`difflib`), cơ chế *autosave* trên `SQLite 3 (src/database/app.db)` hay kết nối `Google Gemini API (gemini-2.5-flash, Free Tier)` phát sinh lỗi kéo dài ở `1.3.2`, toàn bộ chuỗi `1.3.4 -> 1.4.2 -> 1.4.3 -> 1.5.2 -> 1.5.3` sẽ bị đẩy lùi tương ứng.
  - **1/4 gói rủi ro Cao nằm trên nhánh Cận găng ($TF = 1$):** `1.3.3` ($\sigma_E = 5{,}67$h), chỉ có 1 ngày đệm trước khi hội tụ vào `1.3.4` qua `FS-5d`.
- **Đầu vào chuyển tiếp cho Bước 3 (`03` — Tối ưu & Nén tiến độ):** Cần xây dựng kịch bản nén tiến độ (*Crashing* / *Fast-Tracking* có kiểm soát) để rút $D_{CP}$ xuống khoảng **85–86 ngày** (tạo đệm $5\text{–}6$ ngày trước hạn `Day 91`, nâng $Z \ge 1{,}04$ và $P(X \le 91) \ge 85\%$).

---

## 5. Tự Rà Soát Phần Lịch Biểu Cá Nhân Của Tech Lead (`MA`)

### 5.1. Đối chiếu các gói kỹ thuật trọng tâm của `MA` trong mạng CPM
| Mã WBS | Vai trò RACI | Nhóm mạng | Khung lịch CPM (`Day`) | Giờ `MA` sau cân bằng (Task 03) | Rà soát phụ thuộc & rủi ro kỹ thuật của `MA` |
| :-: | :-: | :---: | :---: | :---: | :--- |
| `1.1.3` | `R` | **Găng ($TF=0$)** | `13..19` ($D=6$) | Thuộc quỹ M1 (`16,00/29,25h`) | Phối hợp `ĐA` & `ST` khóa công thức chỉ số đúng Day 19; mở đường sớm cho `1.2.1` (`FS-2` từ Day 17) và `1.2.2` (`SS+4` từ Day 17). |
| `1.2.2` | `A/R` | **Không găng ($TF=1, FF=0$)** | `17..26` ($D=9$) | Thuộc quỹ M2 (`22,00/29,25h`) | **Cảnh báo $FF = 0$:** Dùng Pair `MA+TK` (`19,50` h/tuần); phải hoàn tất đặc tả kiến trúc sơ bộ & schema API sau 3 ngày đầu (`Day 20`) để không làm trễ $ES$ của `1.2.3`. |
| `1.3.1` | `A/R` | **Găng ($TF=0$)** | `31..39` ($D=8$) | Thuộc quỹ M3 (`38,00/39,00h`) | Điểm hội tụ 3 đường `1.2.1`, `1.2.2`, `1.2.3` (`FS`); khởi tạo khung `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`, `Python 3.11 + FastAPI + pydantic + pandas + difflib` và `SQLite 3 (src/database/app.db)` trong 8 ngày, không được trễ mốc Day 39. |
| `1.3.2` | `A/R` | **Găng ($TF=0$)** | `39..50` ($D=11$) | Thuộc quỹ M3 (`38,00/39,00h`) | **Trọng tâm $\sigma_E = 6{,}00$h cao nhất:** Pair cùng `TK` cho backend `Python 3.11 + FastAPI + pydantic + difflib` & logger AI; dùng `Replay Log JSON (AI_MODE=replay)` làm baseline chắc chắn khi `Google Gemini API (gemini-2.5-flash, Free Tier)` chạm giới hạn. |
| `1.3.3` | `A/R` | Cận găng ($TF=1, FF=1$) | `41..54` ($D=13$) | Thuộc quỹ M3 (`38,00/39,00h`) | Khởi động song song sau 2 ngày của `1.3.2` (`SS+2` tại Day 41); chỉ có 1 ngày đệm trước khi hội tụ vào `1.3.4` (`FS-5` tại Day 50). |

### 5.2. Xác nhận chuyển giao API contract từ `1.3.2` và kiểm soát tải cá nhân
- **Xác nhận lộ trình chuyển giao API contract từ `1.3.2`:**
  1. **Mốc `Day 41` (`SS+2d` từ `1.3.2 -> 1.3.3`):** Chốt và đóng băng đặc tả schema JSON của các bảng `Submissions`, `Revisions` (*diff*) và `AIInteractions` (*prompt*, *response*, *timestamp*, *mode*) trên `Python 3.11 + FastAPI + pydantic` kết nối `SQLite 3 (src/database/app.db)` để `1.3.3` triển khai song song *service* tính chỉ số bằng `Python 3.11 + FastAPI + pydantic + pandas + difflib` và pipeline phân loại 2 lớp (`Rule-based Keyword & Regex Classifier` cục bộ cùng `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON (AI_MODE=replay)`) mà không phải chờ `1.3.2` hoàn thiện toàn bộ UI.
  2. **Mốc `Day 49` (`FS-1d` từ `1.3.2 -> 1.4.1`):** Đóng băng toàn bộ API ghi nhận bản nháp và tương tác AI cùng định dạng *seed* `SQLite 3 (src/database/app.db)` và `Replay Log JSON (AI_MODE=replay)` trước khi `1.3.2` kết thúc 1 ngày để `TT` và `TK` khởi chạy sinh bộ dữ liệu 25 phiên mẫu đúng cấu trúc.
  3. **Mốc `Day 50` (`FS` từ `1.3.2 -> 1.3.4`):** Bàn giao hoàn chỉnh bộ endpoint `Python 3.11 + FastAPI + pydantic` đọc ghi `SQLite 3 (src/database/app.db)` ổn định trên *localhost* để `1.3.4` (`TT`, `MA`, `TK`) tích hợp trực tiếp vào Dashboard giảng viên (`React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued`).
- **Kiểm soát tải cá nhân của `MA`:** Tổng `Demand` sau cân bằng từ Task 03 của `MA` là `94,00h / 118,50h` (`79,32%`), không vượt `100%` ở bất kỳ milestone nào (cao nhất `M3: 38,00 / 39,00h = 97,44%`). Tuy nhiên vì `MA` nắm giữ 3 gói găng liên tiếp ở `M3`–`M4` (`1.3.1`, `1.3.2`, `1.3.4`, `1.4.2`) và gói `FF=0` (`1.2.2`), cần duy trì *Pair Work* chặt chẽ với `TK` và tách sẵn `Replay Log JSON (AI_MODE=replay)` để ngăn ngừa rủi ro trượt mốc `1.3.2`.
