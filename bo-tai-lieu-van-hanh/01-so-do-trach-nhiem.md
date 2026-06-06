# 01 — Sơ Đồ Trách Nhiệm (Accountability Chart)

> Đây **không phải** sơ đồ tổ chức (org chart). Sơ đồ trách nhiệm trả lời một câu duy nhất: **"Ai sở hữu kết quả này?"**
>
> **Sở hữu** nghĩa là điểm dừng cuối cùng nằm ở một người. Nhiều người có thể *làm* trong một chức năng, nhưng chỉ **một người chịu trách nhiệm về kết quả**.

## 1. Sơ đồ tổng thể

```
                          GIÁM ĐỐC (CEO)
                                │
   ┌──────────────┬────────────┼─────────────┬───────────────┐
   │              │            │             │               │
THU MUA        KHO         BÁN HÀNG      GIAO HÀNG       KIỂM SOÁT
(Trưởng       (Trưởng      (Trưởng       (Trưởng         (Trưởng
 Thu mua)      Kho)         Bán hàng)     Giao vận)       Kiểm soát)
   │              │            │             │               │
 • Chọn NCC    • Nhập kho   • Đơn web     • Điều xe       • Kiểm tra chéo
 • Đặt PO      • Lưu trữ    • Đơn gọi     • Giao nội bộ   • Đối soát tiền
 • Giá nhập    • Xuất kho   • Đơn chat    • Quản lý COD   • Sau bán hàng
 • Công nợ NCC • Kiểm kê    • Chốt đơn    • Thu tiền mặt  • Xử lý đổi trả
```

> Ở giai đoạn nhỏ, **một người có thể giữ nhiều ghế** (ví dụ CEO kiêm phụ trách Thu mua). Điều đó chấp nhận được — miễn là **ghi rõ ràng** ai đang giữ ghế nào.

## 2. Bảng sở hữu chức năng (Function Ownership)

| Chức năng (kết quả cần đạt) | Người sở hữu | Người cùng làm |
|------------------------------|--------------|----------------|
| Đủ hàng để bán, giá nhập tối ưu, công nợ NCC đúng hạn | **Trưởng Thu mua** | NV thu mua |
| Hàng trong kho đúng số lượng, đúng vị trí, không thất thoát | **Trưởng Kho** | Thủ kho, NV soạn hàng |
| Đơn được lên đúng — đủ — nhanh từ mọi kênh | **Trưởng Bán hàng** | NV bán hàng, NV trực chat/điện thoại |
| Hàng đến tay khách đúng giờ, tiền COD/tiền mặt thu đủ | **Trưởng Giao vận** | Tài xế ô tô, shipper xe máy |
| Phát hiện sai phạm/thất thoát, sau bán hàng tốt | **Trưởng Kiểm soát** | NV kiểm soát, NV CSKH |
| Định hướng, phân bổ nguồn lực, ra quyết định lớn | **CEO** | — |
| Sức khỏe dòng tiền, đối soát tài chính tổng | **CEO / Kế toán** | Kế toán, Kiểm soát |

## 3. Phát hiện khoảng trống & chồng chéo

Khi dựng sơ đồ này trong workshop, phải soi hai loại lỗi:

**Khoảng trống (không ai sở hữu):**
- Ai chịu trách nhiệm khi **hàng tồn lâu không bán được** (hàng chậm luân chuyển)? → Gán cho **Thu mua** (mua sai) phối hợp **Bán hàng** (đẩy khuyến mãi).
- Ai sở hữu **chất lượng dữ liệu khách hàng** (SĐT/địa chỉ sai)? → **Bán hàng** sở hữu tại điểm nhập đơn.
- Ai sở hữu **tỷ lệ giao thất bại**? → **Giao vận** sở hữu, **Kiểm soát** giám sát.

**Chồng chéo (hai người tưởng cùng sở hữu):**
- Đổi trả hàng: **Kiểm soát** sở hữu *quyết định cho đổi/trả*; **Kho** sở hữu *nhập lại hàng*; **Giao vận** sở hữu *thu hồi hàng*. → Ranh giới rõ trong [SOP 06](./03-quy-trinh-van-hanh/06-doi-tra-hoan-tien.md).
- Hết hàng khi đang bán: **Thu mua** sở hữu *bổ sung tồn*; **Bán hàng** sở hữu *không nhận đơn hàng đã hết*. Tín hiệu nối hai bên là **cảnh báo tồn an toàn** trên bộ quản trị.

## 4. Nguyên tắc bất di bất dịch

1. **Không sở hữu chung.** "Anh A và anh B cùng lo" = không ai lo.
2. **Một người — nhiều ghế thì được; một ghế — nhiều chủ thì không.**
3. **Xem lại mỗi quý.** Công ty lớn lên thì quyền sở hữu dịch chuyển. Cập nhật ngay khi có thay đổi.
4. **Công khai.** Sơ đồ này dán nơi mọi người thấy; mọi nhân viên biết mình hỏi ai về việc gì.

## 5. Ma trận RACI cho 6 nghiệp vụ chính

> R = Thực hiện · A = Chịu trách nhiệm cuối (chỉ 1) · C = Tư vấn · I = Được thông báo

| Nghiệp vụ | Thu mua | Kho | Bán hàng | Giao vận | Kiểm soát | CEO |
|-----------|:-------:|:---:|:--------:|:--------:|:---------:|:---:|
| Nhập hàng từ đại lý | **A**/R | R | I | — | C | I |
| Lưu kho & kiểm kê | I | **A**/R | — | — | C | I |
| Lên đơn bán | I | I | **A**/R | I | C | — |
| Giao hàng & thu COD | — | C | I | **A**/R | C | — |
| Đổi trả & hoàn tiền | I | R | C | R | **A** | I |
| Đối soát tiền hằng ngày | I | I | I | R | **A** | I |

---

*Đọc tiếp: [02 — Các đội nhóm & vai trò](./02-cac-doi-nhom-va-vai-tro.md)*
