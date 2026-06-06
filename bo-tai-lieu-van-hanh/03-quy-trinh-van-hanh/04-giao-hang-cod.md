# SOP 04 — Giao Hàng & COD

**Đội sở hữu:** Giao vận · **Phối hợp:** Kho (nhận hàng xuất), Kiểm soát/Kế toán (đối soát tiền), 3PL (khách xa).

## Phân loại đơn để điều phối

| Loại đơn | Phương tiện | Ghi chú |
|----------|-------------|---------|
| Đơn lẻ, nội thành, nhẹ | **Xe máy (shipper)** | Nhanh, linh hoạt |
| Đơn nhiều/cồng kềnh, nội vùng | **Xe ô tô** | Gom tuyến theo khu vực |
| Khách **ở xa** ngoài vùng phục vụ | **Dịch vụ COD (3PL)** | Bàn giao đối tác vận chuyển |

## A. Giao bằng đội xe nội bộ (ô tô + xe máy)

| Bước | Việc làm | Đầu ra |
|------|----------|--------|
| 1 | Nhận kiện hàng + danh sách đơn từ Kho, ký nhận số kiện | Biên bản bàn giao |
| 2 | **Điều phối tuyến:** gom đơn theo khu vực, phân xe ô tô/xe máy | Lộ trình giao |
| 3 | Giao tận tay; khách kiểm hàng; **thu tiền** (nếu thu hộ) | Đơn "đã giao" |
| 4 | Cập nhật trạng thái real-time trên bộ quản trị | Trạng thái đơn |
| 5 | Giao thất bại → ghi lý do, hẹn lại hoặc hoàn về kho | Phiếu hoàn (nếu có) |
| 6 | **Cuối ca: nộp tiền mặt thu hộ**, đối chiếu danh sách đơn đã giao | Biên bản nộp tiền |

> **Tiền mặt không qua ca.** Tài xế nộp đủ tiền thu hộ cuối mỗi ca. Kiểm soát đối soát ngay (xem [TL 09](../09-kiem-soat-tuan-thu.md)).

## B. Giao qua dịch vụ COD (3PL) — khách ở xa

| Bước | Việc làm | Đầu ra |
|------|----------|--------|
| 1 | Đơn khách xa → tạo vận đơn 3PL, in tem | Mã vận đơn |
| 2 | Bàn giao hàng cho 3PL, ký biên bản | Biên bản bàn giao 3PL |
| 3 | **Theo dõi hành trình** vận đơn đến khi giao xong | Trạng thái cập nhật |
| 4 | 3PL giao xong → thu tiền hộ → **đối soát tiền COD về** | Bảng đối soát COD |
| 5 | Đơn 3PL giao thất bại → theo dõi hoàn về kho | Phiếu hoàn |

> **Tiền COD treo ở 3PL** là rủi ro dòng tiền lớn. Theo dõi tuổi nợ COD; quá hạn đối tác chưa trả → Kiểm soát/Kế toán đòi.

## Xử lý giao thất bại
| Tình huống | Cách xử lý |
|------------|-----------|
| Khách không nghe máy | Gọi lại ≥ 2 lần, nhắn tin, hẹn khung giờ khác |
| Khách đổi ý/từ chối nhận | Ghi lý do, hoàn hàng về kho, báo Kiểm soát |
| Sai địa chỉ | Liên hệ Bán hàng xác minh lại |
| Khách muốn đổi hàng tại chỗ | **Không tự quyết** — theo [SOP 06](./06-doi-tra-hoan-tien.md), báo Kiểm soát |

## Chỉ số đo của Giao vận
| Chỉ số | Mục tiêu |
|--------|----------|
| Tỷ lệ giao thành công lần đầu | càng cao càng tốt |
| % đơn giao đúng hẹn | ≥ mục tiêu nội bộ |
| **Chênh lệch tiền nộp vs phải nộp** | **= 0** |
| Tỷ lệ tiền COD treo quá hạn ở 3PL | càng thấp càng tốt |
| Chi phí giao/đơn | tối ưu theo tuyến |

## Quy tắc chống thất thoát tiền mặt
1. **Mỗi đơn thu hộ gắn số tiền cố định** trên hệ thống — tài xế không tự sửa.
2. **Đối soát hằng ngày:** tổng tiền nộp = tổng tiền phải thu của đơn đã giao.
3. Chênh lệch dù nhỏ → Kiểm soát điều tra ngay trong ngày, không gộp dồn.
4. Tài xế giữ tiền/hàng quá quy định → cảnh báo, xử lý theo quy chế.

---
*Liên quan: [SOP 02 — Kho](./02-kho-luu-tru-xuat-nhap.md) · [SOP 06 — Đổi trả](./06-doi-tra-hoan-tien.md) · [TL 09 — Kiểm soát](../09-kiem-soat-tuan-thu.md)*
