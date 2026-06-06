# 09 — Kiểm Soát & Tuân Thủ (Control & Compliance)

> Tài liệu này gom các **chốt kiểm soát** xuyên suốt công ty. Bộ phận Kiểm soát là chủ sở hữu, nhưng mọi đội đều có trách nhiệm tuân thủ.

## 1. Triết lý kiểm soát
1. **Độc lập:** người làm không tự nghiệm thu việc của mình. Kiểm soát báo cáo thẳng CEO.
2. **Truy vết:** hàng và tiền luôn có dấu vết — mọi chuyển giao đều có chứng từ/log.
3. **Tách quyền (segregation of duties):** không một người nắm trọn một chuỗi nhạy cảm.
4. **Phòng hơn chống:** thiết kế quy trình để sai phạm khó xảy ra, không chỉ bắt lỗi sau.

## 2. Bản đồ rủi ro & chốt kiểm soát

| Điểm rủi ro | Loại rủi ro | Chốt kiểm soát |
|-------------|-------------|----------------|
| Thu mua chọn NCC & giá | Thông đồng, giá khống | So ≥2 NCC, hạn mức duyệt, 3-way match |
| Nhập kho | Nhận thiếu/ảo | Kiểm đếm thực tế, GRN, đối chiếu PO |
| Tồn kho | Thất thoát, hao hụt | Quét mã, cycle count, kiểm kê độc lập đột xuất |
| Điều chỉnh tồn | Sửa tồn che thất thoát | Cần duyệt Kiểm soát, log đầy đủ |
| Lên đơn bán | Giá sai, KM khống | Khung giá/KM hệ thống, duyệt giảm giá |
| **Tiền mặt tài xế** | **Thất thoát, chiếm dụng** | **Đối soát cuối ca hằng ngày, chênh = 0** |
| **Tiền COD ở 3PL** | **Treo nợ, mất tiền** | **Theo dõi tuổi nợ, đối soát vận đơn ↔ tiền về** |
| Đổi trả/hoàn tiền | Hoàn khống, lạm dụng | Phiếu duyệt ↔ hàng về ↔ chứng từ hoàn |
| Cổng thanh toán web | Lệch tiền | Đối soát cổng ↔ đơn hằng ngày |

## 3. Ba chốt đối soát tiền hằng ngày (quan trọng nhất)

### Chốt 1 — Tiền mặt đội Giao hàng
```
Tổng tiền tài xế nộp cuối ca  ==  Tổng tiền phải thu của đơn "đã giao" trong ca
```
Chênh lệch (dù nhỏ) → Kiểm soát điều tra **ngay trong ngày**, không gộp dồn.

### Chốt 2 — Tiền COD từ 3PL
```
Tiền 3PL chuyển về  ==  Tổng COD của vận đơn 3PL "đã giao thành công"
```
Theo dõi **tuổi nợ COD**; vận đơn giao xong quá hạn mà tiền chưa về → đòi 3PL.

### Chốt 3 — Cổng thanh toán website
```
Tiền cổng thanh toán báo về  ==  Tổng đơn web "đã thanh toán online"
```

## 4. Tách quyền (Segregation of Duties)

| Chuỗi nhạy cảm | Không để một người làm cả |
|----------------|---------------------------|
| Mua hàng | Chọn NCC ≠ Duyệt PO ≠ Nhận hàng |
| Kho | Soạn hàng ≠ Duyệt điều chỉnh tồn |
| Tiền | Thu tiền (tài xế) ≠ Đối soát (Kiểm soát) ≠ Ghi sổ (Kế toán) |
| Đổi trả | Duyệt hoàn (Kiểm soát) ≠ Thu hồi hàng (Giao vận) ≠ Hoàn tiền (Kế toán) |

## 5. Lịch & phương pháp kiểm tra
(xem chi tiết trong [SOP 05](./03-quy-trinh-van-hanh/05-kiem-soat-sau-ban-hang.md))
- Hằng ngày: đối soát tiền (toàn bộ, không lấy mẫu).
- Hằng tuần: đếm kho ngẫu nhiên, rà PO mẫu, rà đơn bất thường.
- Hằng tháng: tổng hợp phát hiện → báo CEO → đề xuất sửa quy trình qua IDS.

## 6. Phân loại & xử lý phát hiện
| Loại | Xử lý |
|------|-------|
| Nhầm lẫn quy trình | Đào tạo lại + sửa SOP |
| Lỗ hổng hệ thống | Đưa vào IDS, sửa quy trình/phần mềm |
| **Gian lận** | Báo CEO, xử lý theo quy chế kỷ luật, thu hồi thiệt hại |

## 7. Câu hỏi tự kiểm cho lãnh đạo
- Hôm nay chênh lệch tiền mặt tài xế là bao nhiêu? Đã xử lý chưa?
- Có bao nhiêu tiền COD đang treo ở 3PL? Khoản nào quá hạn?
- SKU nào đang hao hụt bất thường nhiều tuần liền?
- Ai sở hữu tỷ lệ đổi trả? Gọi tên được ngay không?

---
*Đọc tiếp: [10 — Lộ trình triển khai 90 ngày](./10-trien-khai-90-ngay.md)*
