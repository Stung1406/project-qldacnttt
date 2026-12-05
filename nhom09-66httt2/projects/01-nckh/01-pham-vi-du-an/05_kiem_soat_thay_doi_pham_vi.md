# 05. Kiểm Soát Thay Đổi Phạm Vi (Change Request & Change Log)

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Người phụ trách tệp:** [Họ và tên thành viên thứ 5 - Mã SV]

---

## 1. Mục Đích

Tệp tài liệu này cụ thể hóa quy trình quản lý yêu cầu thay đổi phạm vi (**Change Request - CR**), tiêu chí đánh giá tác động, biểu mẫu đề xuất và nhật ký theo dõi nhằm kiểm soát chặt chẽ hiện tượng trôi phạm vi (**Scope Creep**) trong quá trình thực hiện đề tài NCKH.

---

## 2. Quy Trình Xử Lý Yêu Cầu Thay Đổi (Change Control Workflow)

1. **Khởi tạo yêu cầu (Submit CR):** Người đề xuất điền thông tin vào Biểu mẫu CR (Mục 4).
2. **Kiểm tra sơ bộ (Screen):** Kiểm tra xem thay đổi có nằm trong khả năng thực hiện và có lý do chính đáng hay không.
3. **Đánh giá tác động (Impact Analysis):** Phân tích ảnh hưởng theo 4 chiều:
   - *Phạm vi (Scope):* Những mã WBS nào bị thêm/sửa/bỏ?
   - *Tiến độ (Schedule):* Có làm trễ mốc bàn giao không? Trễ bao nhiêu ngày?
   - *Nhân lực / Nỗ lực (Effort):* Ai thực hiện thêm, khối lượng giờ công tăng thêm là bao nhiêu?
   - *Chất lượng / Rủi ro (Quality & Risk):* Có phát sinh rủi ro kỹ thuật mới không?
4. **Quyết định phê duyệt (Approve / Reject / Defer):**
   - Mức độ nhẹ (không ảnh hưởng mốc chính): Nhóm trưởng (PM) và thành viên liên quan phê duyệt.
   - Mức độ trọng yếu (thay đổi mục tiêu SMART hoặc Deliverable chính): Trình Giảng viên hướng dẫn xem xét trước khi phê duyệt.
5. **Thực thi & cập nhật chuẩn cơ sở (Baseline Update):** Cập nhật đồng bộ các tệp phạm vi (`02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`) và ghi vào Nhật ký thay đổi (Mục 5).

---

## 3. Tiêu Chí Đánh Giá Mức Độ Tác Động

| Mức độ | Ảnh hưởng tiến độ | Ảnh hưởng khối lượng công việc | Thẩm quyền phê duyệt |
| :-: | :--- | :--- | :--- |
| **Thấp** | Không làm thay đổi mốc (Milestone) | Tối đa 1–2 ngày công, tự cân đối trong gói WBS | Nhóm trưởng (PM) |
| **Trung bình** | Điều chỉnh mốc nội bộ trong tuần | Ảnh hưởng nhiều thành viên hoặc phải thêm/sửa gói WBS cấp 3 | Họp cả nhóm biểu quyết & PM chốt |
| **Cao** | Có nguy cơ trễ mốc nộp bài / đổi mục tiêu | Thay đổi sản phẩm bàn giao chính (Deliverables) | Nhóm thống nhất + xin ý kiến GVHD |

---

## 4. Biểu Mẫu Yêu Cầu Thay Đổi (Change Request Form - Mẫu Chuẩn)

```markdown
### Mã yêu cầu: CR-001
- **Ngày đề xuất:** DD/MM/YYYY
- **Người đề xuất:** [Họ và tên]
- **Hạng mục / Mã WBS liên quan:** [Ví dụ: 1.3.2]
- **Mô tả thay đổi đề xuất:** [Mô tả cụ thể nội dung cần thêm/sửa/bỏ]
- **Lý do thay đổi:** [Nguyên nhân kỹ thuật / góp ý từ GVHD / dữ liệu thực tế]
- **Đánh giá tác động:**
  - Phạm vi: [...]
  - Tiến độ: [...]
  - Nhân lực: [...]
- **Quyết định:** [Chấp thuận / Từ chối / Hoãn]
- **Người phê duyệt & Ngày duyệt:** [...]
```

---

## 5. Nhật Ký Theo Dõi Thay Đổi Phạm Vi (Change Log)

| Mã CR | Ngày đề xuất | Người đề xuất | Nội dung thay đổi tóm tắt | Mã WBS ảnh hưởng | Mức tác động | Trạng thái | Ngày cập nhật tài liệu |
| :-: | :-: | :--- | :--- | :-: | :-: | :-: | :-: |
| `CR-001` | [DD/MM/YYYY] | [Họ và tên] | [Ví dụ mẫu: Bổ sung bước làm sạch dữ liệu ngoại lai] | `1.3.1` | Thấp | [Đã duyệt / Nháp] | [DD/MM/YYYY] |
