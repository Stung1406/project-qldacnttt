# 04. Ma Trận Trách Nhiệm RACI Và Kiểm Soát Phạm Vi

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Người phụ trách tệp:** [Họ và tên thành viên - Mã SV]

---

## 1. Quy Ước Ma Trận RACI

- **R (Responsible - Thực hiện):** Người trực tiếp làm gói công việc. *(Mỗi dòng có ít nhất một `R`.)*
- **A (Accountable - Chịu trách nhiệm chính):** Người phê duyệt cuối cùng và chịu trách nhiệm về kết quả đầu ra. *(Mỗi dòng chỉ có duy nhất một `A`.)*
- **C (Consulted - Tham vấn):** Người đóng góp ý kiến chuyên môn, phản biện hai chiều trước khi hoàn thiện.
- **I (Informed - Được thông báo):** Người được cập nhật tiến độ và kết quả sau khi hoàn thành.

### Danh sách nhân sự viết tắt trong bảng:
- **ST:** Nguyễn Sơn Tùng (Nhóm trưởng - PM)
- **MA:** Nguyễn Thị Minh Anh (BA)
- **TT:** Nguyễn Thanh Thúy (Dev/QA)
- **ĐA:** Phạm Đức Anh (Tech Lead/Dev)
- **TK:** Nguyễn Trung Kiên (Dev/QA)

---

## 2. Ma Trận Trách Nhiệm RACI Theo Gói Công Việc WBS

| Mã WBS | Tên gói công việc (khớp tệp `03_wbs_phan_ra_cong_viec.md`) | ST | MA | TT | ĐA | TK |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: |
| `1.1.1` | Xác định bài toán, mục tiêu & phạm vi | A | R | C | C | I |
| `1.1.2` | Nghiên cứu tổng quan tài liệu | C | R | I | C | R |
| `1.1.3` | Khảo sát hiện trạng & thu thập dữ liệu | I | A/R | C | I | R |
| `1.2.1` | Phân tích yêu cầu | C | A/R | C | C | I |
| `1.2.2` | Thiết kế kiến trúc / mô hình | C | C | I | A/R | C |
| `1.2.3` | Thiết kế dữ liệu / kịch bản thực nghiệm | I | C | R | A | C |
| `1.3.1` | Tiền xử lý dữ liệu / Dựng khung hệ thống | I | I | C | A/R | R |
| `1.3.2` | Cài đặt mô hình / Phát triển module | I | I | R | A/R | R |
| `1.3.3` | Tích hợp & chạy thực nghiệm | C | I | R | A | R |
| `1.4.1` | Lập kế hoạch kiểm thử / đánh giá | C | C | A/R | C | R |
| `1.4.2` | Kiểm thử, đo lường và hiệu chỉnh | I | I | A/R | R | R |
| `1.4.3` | Tổng hợp phân tích kết quả | A | R | R | C | I |
| `1.5.1` | Viết báo cáo tổng kết NCKH | A | R | C | C | R |
| `1.5.2` | Chuẩn bị slide và thuyết trình | A/R | R | C | C | C |
| `1.5.3` | Nghiệm thu và nộp bài | A/R | C | C | C | C |

*(Lưu ý: Kiểm tra lại để đảm bảo phân công trên ma trận RACI khớp với nhiệm vụ thực tế của 5 thành viên và mọi mã WBS đều đồng bộ với `03_wbs_phan_ra_cong_viec.md`.)*

---

## 3. Quy Trình Kiểm Soát Phạm Vi (Scope Control)

### 3.1. Nguyên tắc kiểm soát phạm vi
- Mọi thay đổi liên quan đến mục tiêu, sản phẩm bàn giao, ranh giới **In-Scope / Out-of-Scope** hoặc gói công việc WBS đều phải đi qua quy trình Yêu cầu thay đổi (**Change Request - CR**).
- Không tự ý thêm/bớt tính năng hoặc phạm vi nghiên cứu khi chưa được nhóm trưởng và thành viên liên quan đánh giá tác động.

### 3.2. Các bước xử lý Yêu cầu thay đổi (Change Request)
1. **Bước 1 - Đề xuất thay đổi:** Thành viên hoặc bên liên quan ghi nhận đề xuất thay đổi (mô tả nội dung, lý do thay đổi).
2. **Bước 2 - Tiếp nhận & phân tích tác động:** PM và thành viên phụ trách kỹ thuật đánh giá ảnh hưởng đến phạm vi (WBS), tiến độ, nhân lực và chất lượng sản phẩm.
3. **Bước 3 - Phê duyệt / Từ chối:**
   - Thay đổi nhỏ (không làm trễ mốc nộp): PM cùng nhóm họp thống nhất phê duyệt.
   - Thay đổi lớn (ảnh hưởng mục tiêu cốt lõi hoặc mốc nghiệm thu): Xin ý kiến Giảng viên hướng dẫn trước khi chốt.
4. **Bước 4 - Cập nhật tài liệu & thông báo:** Cập nhật lại các tệp `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md` và thông báo toàn nhóm.

*(Xem chi tiết biểu mẫu Change Request và nhật ký thay đổi tại [05_kiem_soat_thay_doi_pham_vi.md](./05_kiem_soat_thay_doi_pham_vi.md) nếu thành viên thứ 5 phụ trách tách riêng phần này.)*
