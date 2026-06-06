# SOP 05 — Kiểm Soát & Hỗ Trợ Sau Bán Hàng

**Đội sở hữu:** Kiểm soát · **Tính chất:** lớp **độc lập**, báo cáo thẳng CEO, không kiêm nhiệm việc của đội bị kiểm tra.

## Phần 1 — Kiểm tra hoạt động các đội (Control)

### Lịch kiểm tra định kỳ

| Tần suất | Đối tượng | Việc kiểm |
|----------|-----------|-----------|
| **Hằng ngày** | Giao vận | Đối soát tiền mặt nộp vs đơn đã giao; tiền COD 3PL |
| **Hằng ngày** | Bán hàng | Rà mẫu đơn bất thường (giá trị lớn, huỷ nhiều) |
| **Hằng tuần** | Kho | Đếm ngẫu nhiên mẫu SKU (không báo trước), soi lệch tồn |
| **Hằng tuần** | Thu mua | Rà mẫu PO: giá nhập, 3-way match |
| **Hằng tháng** | Toàn bộ | Tổng hợp phát hiện → báo cáo CEO |

### Phương pháp
- **Lấy mẫu ngẫu nhiên** thay vì kiểm 100% (trừ điểm rủi ro cao như tiền mặt → kiểm toàn bộ).
- **Đối chiếu chéo nguồn dữ liệu:** đơn ↔ phiếu xuất ↔ trạng thái giao ↔ tiền về.
- **Theo dấu hiệu bất thường:** đơn huỷ tăng đột biến, một tài xế chênh tiền lặp lại, một SKU hao hụt liên tục.

### Khi phát hiện sai phạm
1. Lập **biên bản phát hiện** (mô tả, bằng chứng, mức độ).
2. Phân loại: nhầm lẫn quy trình / lỗ hổng hệ thống / **gian lận**.
3. Nhầm/lỗ hổng → đề xuất sửa quy trình (đưa vào [Danh sách vấn đề - IDS](../06-giai-quyet-van-de-ids.md)).
4. Gian lận → báo CEO, xử lý theo quy chế kỷ luật.

## Phần 2 — Hỗ trợ sau bán hàng (After-sales)

### Tiếp nhận & xử lý khiếu nại

| Bước | Việc làm | SLA |
|------|----------|-----|
| 1 | Tiếp nhận khiếu nại (gọi/chat/hotline) | Phản hồi trong thời gian chuẩn |
| 2 | Phân loại: giao sai/thiếu · hàng lỗi · bảo hành · thái độ · khác | Ngay khi tiếp nhận |
| 3 | Xác minh (tra đơn, lịch sử, bằng chứng giao) | Theo loại |
| 4 | Đưa phương án: đổi / trả / hoàn / bảo hành / bồi thường | Theo khung quyền hạn |
| 5 | Thực thi (phối hợp Kho + Giao vận) | Theo [SOP 06](./06-doi-tra-hoan-tien.md) |
| 6 | Đóng khiếu nại, ghi nhận, **gọi khảo sát hài lòng** | Sau khi xử lý xong |

### Chăm sóc chủ động
- Gọi/nhắn **khảo sát hài lòng (CSAT)** sau giao với mẫu đơn ngẫu nhiên.
- Theo dõi khách phàn nàn lặp lại → tìm gốc rễ (sản phẩm? giao? tư vấn?).
- Tổng hợp **nguyên nhân khiếu nại theo nhóm** → phản hồi về đội liên quan để sửa gốc.

## Chỉ số đo của Kiểm soát
| Chỉ số | Mục tiêu |
|--------|----------|
| Tỷ lệ đối soát tiền khớp | 100% |
| Số sai phạm/thất thoát phát hiện | theo dõi xu hướng giảm |
| Thời gian xử lý khiếu nại | trong SLA |
| Điểm hài lòng sau bán (CSAT) | ≥ mục tiêu |
| Tỷ lệ đổi trả | theo dõi & giảm |

## Nguyên tắc giữ tính độc lập
1. Kiểm soát **không trực thuộc** trưởng đội bị kiểm tra; báo cáo thẳng CEO.
2. **Không tự kiểm việc mình làm** — nếu Kiểm soát có tham gia vận hành ở đâu, người khác kiểm điểm đó.
3. Mọi phát hiện đều có **bằng chứng truy vết**, không kết luận cảm tính.

---
*Liên quan: [SOP 06 — Đổi trả](./06-doi-tra-hoan-tien.md) · [TL 09 — Kiểm soát & tuân thủ](../09-kiem-soat-tuan-thu.md)*
