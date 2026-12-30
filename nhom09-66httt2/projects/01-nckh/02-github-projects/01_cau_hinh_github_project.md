# Cấu hình GitHub Project #13 — Nhiệm vụ 02

> **Nhóm:** `nhom09-66httt2` · **Repository:** `Stung1406/project-qldacnttt` · **Nhánh:** `nhom09-66httt2`
> **Quản lý Project:** Nguyễn Sơn Tùng (`Stung1406`, PM)

## 1. Liên kết và quyền truy cập

- **GitHub Project #13:** [QLDACNTT — nhom09-66httt2](https://github.com/users/Stung1406/projects/13)
- **Danh sách Issues của repository:** [Stung1406/project-qldacnttt/issues](https://github.com/Stung1406/project-qldacnttt/issues)
- **Repository:** [Stung1406/project-qldacnttt](https://github.com/Stung1406/project-qldacnttt)
- Project được cấu hình công khai để xem. Issues thuộc repository công khai; quyền chỉnh sửa Project được quản lý riêng trong **Project → Settings → Manage access**.

## 2. Milestones

| Milestone | Phạm vi | Hạn hoàn thành |
|---|---|---:|
| GĐ1 - 1.1 Khởi tạo & Nghiên cứu | Khởi tạo, nghiên cứu và chỉ số | 2026-11-20 |
| GĐ2 - 1.2 Phân tích & Thiết kế | SRS, kiến trúc, CSDL và UI/UX | 2026-12-02 |
| GĐ3 - 1.3 Xây dựng Prototype | Nền tảng, các module và Dashboard | 2027-01-04 |
| GĐ4 - 1.4 Kiểm thử & Đánh giá | Dữ liệu mẫu, kiểm thử và phân tích | 2027-01-20 |
| GĐ5 - 1.5 Tổng kết & Bàn giao | Báo cáo, demo, nghiệm thu và nộp bài | 2027-01-31 |
| `M_FINAL Đồ án Cuối kỳ CSE392` *(Milestone #6 — mở rộng cuối kỳ)* | Hồ sơ quản trị tổng hợp `05-do-an-cuoi-ky/` (`#26`–`#35`, khóa kho trước buổi bảo vệ `2027-01-15` 24 giờ) | 2027-01-14 |

*(Cập nhật Task 04 ngày `2026-12-24` & mở rộng cuối kỳ ngày `2026-12-29`: Lịch triển khai đề tài NCKH giữ nguyên **khung 3 tháng (`2026-11-02` → `2027-01-31`, 91 ngày)**, đồng bộ trực tiếp theo Schedule Baseline PDM/CPM trong `04-lich-bieu-va-duong-gang/` (`D_CP = 91` ngày, 11 gói đường găng gắn nhãn `critical-path`), hạn 5 Milestone `#1`–`#5` khớp $EF$ gói cuối từng giai đoạn; Milestone `#6` (`M_FINAL`) quản lý riêng tiến độ khóa kho Đồ án Cuối kỳ CSE392 ngày `2027-01-14`.)*

## 3. Labels

| Nhóm | Labels |
|---|---|
| Loại công việc | `type:research`, `type:docs`, `type:design`, `type:dev`, `type:test`, `type:change-request` |
| Mức ưu tiên | `priority:high`, `priority:medium`, `priority:low` |
| Kiểm soát & Đường găng (Task 02–04) | `blocked`, `out-of-scope`, `critical-path` (`#B60205`) |
| Đồ án Cuối kỳ (`M_FINAL`, Task 05) | `final-project` (`#1D76DB`), `risk:high` (`#B60205`), `quality-gate` (`#0E8A16`) |

## 4. Project fields

| Field | Kiểu | Các giá trị / cách dùng |
|---|---|---|
| Status | Single select | Todo, In Progress, In Review, Done |
| Priority | Single select | High, Medium, Low |
| Start Date | Date | Ngày dự kiến bắt đầu |
| Target Date | Date | Ngày dự kiến hoàn tất |
| Estimate | Number | Ước lượng công việc, đơn vị giờ-người theo PERT |
| Phase | Single select | GĐ1 - 1.1, GĐ2 - 1.2, GĐ3 - 1.3, GĐ4 - 1.4, GĐ5 - 1.5 |

## 5. Issue template và quy ước làm việc

Mỗi Issue công việc cần có đủ năm phần:

1. **Mã WBS** — ví dụ `1.5.2`.
2. **Mô tả công việc** — phạm vi, hoạt động và trách nhiệm thực hiện.
3. **Sản phẩm đầu ra** — tệp, mã nguồn hoặc minh chứng cần bàn giao.
4. **Phụ thuộc (Depends on)** — số Issue tiền nhiệm, ghi rõ quan hệ phụ thuộc.
5. **Tiêu chí nghiệm thu (Acceptance Criteria)** — các checkbox `- [ ] ...`; chỉ chuyển sang hoàn tất sau khi PM kiểm tra minh chứng.

Quy ước trạng thái: thành viên cập nhật Issue và Project khi bắt đầu hoặc bàn giao để review; người nghiệm thu kiểm tra tiêu chí và minh chứng, sau đó cập nhật trạng thái hoàn tất. Yêu cầu thay đổi phạm vi phải được ghi nhận và xem xét riêng trước khi thực hiện.

## 6. Views đã thiết lập

- **Table:** các cột Title, Assignees, Status, Milestone, Labels, Priority, Estimate, Start Date, Target Date; nhóm theo Milestone.
- **Board:** nhóm theo Status với Todo, In Progress, In Review và Done.
- **Roadmap:** hiển thị tiến độ theo hai trường ngày Start Date và Target Date.

Ảnh chụp trong thư mục `images/` là minh chứng trực tiếp từ Project. Ảnh Table hiển thị các cột đầu tiên do chiều rộng màn hình; các field còn lại nằm tiếp về bên phải.

## 7. Ảnh minh họa

### Table — nhóm theo Milestone
![Table view](images/table_view.png)

### Board — nhóm theo Status
![Board view](images/board_view.png)

### Roadmap — Start Date và Target Date
![Roadmap view](images/roadmap_view.png)

### Issue mẫu — quyết định xử lý CR-01
![Issue review sample](images/issue_review_sample.png)

Issue mẫu #25 ghi nhận quyết định **Not planned** cho đề xuất ngoài phạm vi hiện tại (đã cập nhật vào Change Log tại `01-pham-vi-du-an/05_kiem_soat_thay_doi_pham_vi.md`). Issue #24 vẫn ở In Review để bổ sung phần tổng quan và tài liệu tham khảo còn thiếu; việc chuyển sang Done phụ thuộc hoàn tất tiêu chí nghiệm thu. Các ảnh chụp trong `images/` ghi nhận cấu hình khung nhìn ban đầu của Project #13; mốc thời gian thực tế trên GitHub Project #13 và 5 Milestone `#1`–`#5` đã được cập nhật đồng bộ theo Schedule Baseline PDM/CPM ngày `2026-12-24` (minh chứng mới tại `04-lich-bieu-va-duong-gang/images/roadmap_baseline.png`), và bổ sung Milestone `#6 (M_FINAL)` cùng bộ nhãn cuối kỳ ngày `2026-12-29`.

## 8. Tech Stack chuẩn đã chốt đồng bộ

Bộ công nghệ duy nhất đã được nhóm chốt từ Task 01 (`03_wbs_phan_ra_cong_viec.md`) và đồng bộ xuyên suốt các Issues `#9`–`#24` trên GitHub Project #13:

- **Frontend & Biểu đồ:** `React 18 + TypeScript + Vite + Tailwind CSS + Chart.js + react-diff-viewer-continued` (trên `Node.js 20.x LTS`)
- **Backend & Phân tích dữ liệu:** `Python 3.11 + FastAPI + pydantic + pandas + difflib`
- **Cơ sở dữ liệu:** `SQLite 3` (`src/database/app.db`)
- **Tích hợp AI tạo sinh:** `Google Gemini API (gemini-2.5-flash, Free Tier)` kèm `Replay Log JSON` (`AI_MODE=replay` mặc định)
- **Công cụ thiết kế, kiểm thử & tài liệu:** `Visual Studio Code`, `Draw.io`, `Figma Free`, `Git/GitHub`, `Pytest`, `Vitest`, `Postman`, `OBS Studio`, `PowerPoint`, `Markdown-to-PDF`
