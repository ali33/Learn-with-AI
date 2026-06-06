# SOP 02 — Kho: Nhập, Lưu, Xuất, Kiểm Kê

**Đội sở hữu:** Kho · **Phối hợp:** Thu mua (nhập), Bán hàng (đơn), Giao hàng (xuất), Kiểm soát (kiểm kê độc lập).

## A. Nhập kho (Goods Receipt)

| Bước | Việc làm | Đầu ra |
|------|----------|--------|
| 1 | Nhận hàng từ NCC kèm PO | Hàng tại cửa kho |
| 2 | **Kiểm đếm thực tế** theo PO: số lượng, SKU, chất lượng, hạn dùng | Kết quả kiểm |
| 3 | Đối chiếu lệch (thừa/thiếu/hỏng) → ghi biên bản | Biên bản lệch (nếu có) |
| 4 | Lập **GRN (phiếu nhập)** trên bộ quản trị → tồn tăng | GRN, tồn cập nhật |
| 5 | Cất hàng vào **vị trí định danh** (khu–kệ–tầng) | Sơ đồ vị trí cập nhật |

> **Hàng lệch PO không tự nhập bừa.** Thiếu/hỏng → báo Thu mua + Kiểm soát trước khi chốt GRN.

## B. Lưu trữ & quản lý đa cơ sở

- Mỗi SKU có **vị trí cố định** tại từng cơ sở; quét mã khi cất/lấy.
- **Quy tắc gán kho xuất cho đơn:** ưu tiên (1) cơ sở **còn đủ tồn**, (2) **gần khách nhất**, (3) cân bằng tải giữa các cơ sở.
- **Điều chuyển nội bộ:** khi một cơ sở thiếu mà cơ sở khác thừa → lập phiếu điều chuyển (có xuất–nhập hai đầu, Kiểm soát theo dõi).
- Hàng dễ hỏng/hạn ngắn: áp **FEFO** (hết hạn trước xuất trước); hàng thường: **FIFO**.

## C. Xuất kho theo đơn (Picking → Packing → Dispatch)

| Bước | Việc làm | Đầu ra |
|------|----------|--------|
| 1 | Nhận đơn đã chốt từ Bán hàng (hàng đợi soạn) | Danh sách soạn |
| 2 | **Soạn hàng (picking)** theo vị trí, quét mã từng SKU | Hàng đã lấy |
| 3 | **Đóng gói (packing)**, dán nhãn đơn + địa chỉ | Kiện hàng |
| 4 | Lập **phiếu xuất kho** → tồn giảm | Phiếu xuất, tồn cập nhật |
| 5 | Bàn giao Giao hàng, ký nhận số kiện | Biên bản bàn giao |

> **Không xuất hàng không có đơn.** Mọi lần xuất phải gắn mã đơn (SO) hoặc phiếu điều chuyển.

## D. Kiểm kê (Cycle Count & Stocktake)

- **Đếm vòng (cycle count):** mỗi ngày đếm một nhóm SKU luân phiên → cả kho được phủ trong tháng.
- **Kiểm kê toàn bộ:** định kỳ (vd hằng quý) + đột xuất khi nghi ngờ.
- **Kiểm kê độc lập:** Kiểm soát đếm ngẫu nhiên mẫu, **không báo trước**, để phát hiện thất thoát.
- Lệch tồn (thực tế ≠ hệ thống) → lập biên bản, điều tra nguyên nhân, điều chỉnh có phê duyệt Kiểm soát.

## Chỉ số đo của Kho
| Chỉ số | Mục tiêu |
|--------|----------|
| Độ chính xác tồn kho | ≥ 99% |
| Thời gian soạn 1 đơn | theo chuẩn nội bộ |
| Tỷ lệ soạn sai/thiếu | < 0.5% |
| Tỷ lệ thất thoát/hỏng | càng thấp càng tốt |

## Quy tắc chống thất thoát
1. **Tách quyền:** người soạn hàng ≠ người duyệt điều chỉnh tồn.
2. **Quét mã mọi thao tác** nhập/xuất/chuyển — không sửa tồn bằng tay tùy tiện.
3. Điều chỉnh tồn > ngưỡng phải có **phê duyệt Kiểm soát**.
4. Camera khu vực kho + nhật ký ra/vào.

---
*Liên quan: [SOP 01 — Thu mua](./01-thu-mua-nhap-hang.md) · [SOP 03 — Bán hàng](./03-ban-hang-len-don.md) · [SOP 04 — Giao hàng](./04-giao-hang-cod.md)*
