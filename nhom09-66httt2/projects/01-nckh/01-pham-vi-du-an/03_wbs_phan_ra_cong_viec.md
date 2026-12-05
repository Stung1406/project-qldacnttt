# 03. Cấu Trúc Phân Rã Công Việc (WBS - Work Breakdown Structure)

> **Dự án:** Dự án 01 - Đề tài Nghiên cứu khoa học (NCKH)  
> **Nhóm thực hiện:** `nhom09-66httt2`  
> **Người phụ trách tệp:** [Họ và tên thành viên - Mã SV]

---

## 1. Sơ Đồ Cây WBS (Tối Thiểu 3 Cấp)

```text
1.0 [Tên Đề Tài NCKH của Nhóm 09 - 66HTTT2]
├── 1.1 Khởi tạo & Khảo sát (Giai đoạn 1)
│   ├── 1.1.1 Xác định bài toán, mục tiêu & phạm vi dự án
│   ├── 1.1.2 Nghiên cứu tổng quan tài liệu (Literature Review)
│   └── 1.1.3 Khảo sát hiện trạng & thu thập dữ liệu đầu vào
├── 1.2 Phân tích & Thiết kế (Giai đoạn 2)
│   ├── 1.2.1 Phân tích yêu cầu nghiệp vụ / yêu cầu hệ thống
│   ├── 1.2.2 Thiết kế kiến trúc / phương pháp / mô hình giải pháp
│   └── 1.2.3 Thiết kế cơ sở dữ liệu / kịch bản thực nghiệm
├── 1.3 Triển khai & Thực nghiệm (Giai đoạn 3)
│   ├── 1.3.1 Tiền xử lý dữ liệu / Dựng khung hệ thống
│   ├── 1.3.2 Cài đặt mô hình / Phát triển các module chính
│   └── 1.3.3 Tích hợp & chạy thực nghiệm
├── 1.4 Kiểm thử & Đánh giá (Giai đoạn 4)
│   ├── 1.4.1 Lập kế hoạch và kịch bản kiểm thử / đánh giá
│   ├── 1.4.2 Thực hiện kiểm thử, đo lường và hiệu chỉnh
│   └── 1.4.3 Tổng hợp phân tích kết quả thực nghiệm
└── 1.5 Tổng kết & Bàn giao (Giai đoạn 5)
    ├── 1.5.1 Viết báo cáo tổng kết đề tài NCKH
    ├── 1.5.2 Chuẩn bị slide và kịch bản thuyết trình
    └── 1.5.3 Nghiệm thu nội bộ, hoàn thiện hồ sơ và nộp bài
```

*(Lưu ý: Hãy tùy chỉnh tên và chi tiết các gói công việc Cấp 2, Cấp 3 sao cho khớp 100% với đề tài NCKH thực tế của nhóm.)*

---

## 2. Từ Điển WBS (WBS Dictionary)

| Mã WBS | Cấp | Tên gói công việc (Work Package) | Mô tả chi tiết công việc | Đầu ra dự kiến (Deliverable/Output) |
| :-: | :-: | :--- | :--- | :--- |
| `1.1.1` | 3 | Xác định bài toán, mục tiêu & phạm vi | [Mô tả công việc thực hiện] | [Tài liệu tổng quan, tuyên bố phạm vi] |
| `1.1.2` | 3 | Nghiên cứu tổng quan tài liệu | [Tìm kiếm, đọc, tổng hợp các bài báo/công trình liên quan] | [Bảng tổng hợp tài liệu tham khảo] |
| `1.1.3` | 3 | Khảo sát hiện trạng & thu thập dữ liệu | [Thiết kế phiếu khảo sát hoặc thu thập bộ dữ liệu gốc] | [Bộ dữ liệu thô / Báo cáo khảo sát] |
| `1.2.1` | 3 | Phân tích yêu cầu | [Phân tích yêu cầu chức năng, phi chức năng hoặc yêu cầu bài toán] | [Tài liệu đặc tả yêu cầu] |
| `1.2.2` | 3 | Thiết kế kiến trúc / mô hình | [Thiết kế luồng xử lý, kiến trúc hệ thống hoặc kiến trúc mô hình] | [Sơ đồ kiến trúc & tài liệu thiết kế] |
| `1.2.3` | 3 | Thiết kế dữ liệu / kịch bản thực nghiệm | [Thiết kế lược đồ CSDL hoặc quy trình đánh giá thực nghiệm] | [Thiết kế CSDL / Kịch bản thực nghiệm] |
| `1.3.1` | 3 | Tiền xử lý dữ liệu / Dựng khung hệ thống | [Làm sạch dữ liệu, thiết lập môi trường và cấu trúc dự án] | [Dữ liệu sạch / Source code khung] |
| `1.3.2` | 3 | Cài đặt mô hình / Phát triển module | [Lập trình các chức năng hoặc huấn luyện mô hình] | [Mã nguồn các module / Mô hình] |
| `1.3.3` | 3 | Tích hợp & chạy thực nghiệm | [Ghép nối các thành phần và chạy thử nghiệm toàn luồng] | [Bản build tích hợp / Log thực nghiệm] |
| `1.4.1` | 3 | Lập kế hoạch kiểm thử / đánh giá | [Xác định tiêu chí đánh giá, test case] | [Bộ test case / Tiêu chí đo lường] |
| `1.4.2` | 3 | Kiểm thử, đo lường và hiệu chỉnh | [Chạy kiểm thử, ghi nhận lỗi/chỉ số và tối ưu] | [Báo cáo test / Bản sửa lỗi] |
| `1.4.3` | 3 | Tổng hợp phân tích kết quả | [So sánh kết quả đạt được với mục tiêu và nghiên cứu trước] | [Báo cáo đánh giá kết quả] |
| `1.5.1` | 3 | Viết báo cáo tổng kết NCKH | [Biên soạn báo cáo khoa học theo chuẩn quy định] | [Bản thảo & bản hoàn chỉnh báo cáo] |
| `1.5.2` | 3 | Chuẩn bị slide và thuyết trình | [Thiết kế slide tóm tắt và chuẩn bị demo] | [Slide thuyết trình & kịch bản demo] |
| `1.5.3` | 3 | Nghiệm thu và nộp bài | [Rà soát chéo toàn bộ hồ sơ, đóng gói và nộp đúng hạn] | [Hồ sơ bàn giao hoàn chỉnh trên GitHub] |
