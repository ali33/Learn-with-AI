# SOP 01 — Thu Mua & Nhập Hàng

**Đội sở hữu:** Thu mua · **Phối hợp:** Kho (nhận hàng), Kiểm soát (giám sát), Kế toán (công nợ).

## Mục đích
Đảm bảo luôn đủ hàng để bán với giá nhập tối ưu, không ứ vốn vào hàng ế, mọi lần nhập đều có chứng từ truy vết.

## Khi nào kích hoạt
- Hệ thống cảnh báo **tồn dưới mức an toàn** của một SKU.
- Dự báo nhu cầu tăng (mùa vụ, khuyến mãi sắp tới).
- Có SKU mới cần đưa vào kinh doanh.

## Quy trình từng bước

| Bước | Việc làm | Người làm | Đầu ra |
|------|----------|-----------|--------|
| 1 | Rà soát tồn kho & dự báo nhu cầu (xem báo cáo bán 30/60/90 ngày) | NV Thu mua | Danh sách cần mua |
| 2 | Chọn nhà cung cấp (so giá ≥ 2 NCC với hàng giá trị lớn) | NV Thu mua | NCC được chọn + lý do |
| 3 | Lập **PO** trên bộ quản trị: SKU, số lượng, giá, ngày giao | NV Thu mua | PO nháp |
| 4 | Duyệt PO theo hạn mức (xem bảng duyệt bên dưới) | Trưởng Thu mua / CEO | PO đã duyệt |
| 5 | Gửi PO cho NCC, xác nhận lịch giao | NV Thu mua | PO xác nhận |
| 6 | Theo dõi tiến độ; nhắc NCC nếu trễ | NV Thu mua | Cập nhật trạng thái PO |
| 7 | Hàng về → bàn giao Kho kiểm đếm (chuyển sang [SOP 02](./02-kho-luu-tru-xuat-nhap.md)) | Thu mua → Kho | Hàng tại cửa kho |
| 8 | Đối chiếu hóa đơn NCC vs PO vs GRN; ghi công nợ | Thu mua + Kế toán | Công nợ phải trả |

## Hạn mức duyệt PO

| Giá trị PO | Người duyệt |
|------------|-------------|
| < 10 triệu | Trưởng Thu mua |
| 10–50 triệu | Trưởng Thu mua + Kiểm soát |
| > 50 triệu | CEO |

> Quy tắc 3 khớp (3-way match): **PO ↔ Hóa đơn NCC ↔ GRN (phiếu nhập thực tế)** phải khớp trước khi thanh toán. Lệch thì Kiểm soát điều tra.

## Quy tắc chống rủi ro
- **Không nhập "tay không chứng từ".** Mọi lô hàng phải gắn với một PO.
- **Không gom đơn cá nhân.** Một NV không vừa chọn NCC, vừa duyệt, vừa nhận hàng — tách vai.
- **Cảnh báo hàng chậm luân chuyển:** SKU tồn > 90 ngày không bán → đưa vào danh sách xả hàng, phối hợp Bán hàng.

## Sai sót thường gặp & cách chặn
| Sai sót | Hậu quả | Cách chặn |
|---------|---------|-----------|
| Mua thừa | Ứ vốn, hàng ế | Bám dự báo bán thực tế, không mua theo cảm tính |
| Mua thiếu | Hết hàng, mất đơn | Đặt mức tồn an toàn theo tốc độ bán |
| Giá nhập cao bất thường | Thất thoát/thông đồng | So ≥2 NCC, Kiểm soát rà mẫu |
| Nhận thiếu so PO | Trả tiền hàng không có | 3-way match bắt buộc |

---
*Liên quan: [SOP 02 — Kho](./02-kho-luu-tru-xuat-nhap.md) · [TL 09 — Kiểm soát](../09-kiem-soat-tuan-thu.md)*
