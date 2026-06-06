# 00 — Tổng Quan Công Ty

## 1. Mô hình kinh doanh

Công ty là một doanh nghiệp **thương mại điện tử có kho vận nội bộ**. Khác với mô hình dropship, công ty **trực tiếp sở hữu hàng tồn kho** và **tự vận hành khâu giao hàng**. Điều này tạo ra ba khối giá trị phải phối hợp chặt:

1. **Khối Đầu vào (Supply):** Thu mua nhập hàng từ các **đại lý/nhà cung cấp** → nhập về **kho nhiều cơ sở**.
2. **Khối Bán hàng (Demand):** Khách đặt qua **website**, **gọi điện**, hoặc **chat** → đội Bán hàng lên đơn trên hệ thống quản trị.
3. **Khối Giao nhận (Fulfillment):** Kho soạn hàng → đội Giao hàng (ô tô + xe máy) giao tận tay, hoặc chuyển **dịch vụ COD** cho khách ở xa.

Bao trùm cả ba khối là **Bộ phận Kiểm soát** — đóng vai trò "lớp kiểm tra độc lập" và **hỗ trợ sau bán hàng**.

## 2. Dòng chảy hàng hóa (Physical flow)

```
Đại lý / NCC
    │  (đặt mua — Đội Thu mua)
    ▼
NHẬP KHO  ──►  LƯU KHO (nhiều cơ sở)  ──►  SOẠN HÀNG  ──►  XUẤT KHO
    │              (Đội Kho)                  │               │
    │                                         │               ▼
    └── kiểm đếm, đối chiếu PO           theo đơn bán    ┌─────────────┐
                                                          │ GIAO HÀNG    │
                                                          │ • Xe nội bộ  │──► Khách gần
                                                          │ • COD (3PL)  │──► Khách xa
                                                          └─────────────┘
```

## 3. Dòng chảy đơn hàng (Order flow)

```
KHÁCH HÀNG
   ├── Website ──────────┐
   ├── Gọi điện ─────────┤──►  ĐỘI BÁN HÀNG  ──►  Đơn trên Bộ quản trị
   └── Chat ─────────────┘        (xác nhận, lên đơn, chốt)
                                         │
                                         ▼
                              KHO soạn & xuất hàng
                                         │
                                         ▼
                              GIAO HÀNG (nội bộ / COD)
                                         │
                                         ▼
                    KIỂM SOÁT đối soát + chăm sóc sau bán
```

## 4. Dòng tiền (Cash flow) — điểm cần kiểm soát chặt

| Giai đoạn | Tiền ra/vào | Rủi ro chính |
|-----------|-------------|--------------|
| Thu mua nhập hàng | Tiền **ra** trả đại lý | Mua thừa → tồn ứ vốn; mua thiếu → hết hàng |
| Bán hàng trả trước (web) | Tiền **vào** qua cổng thanh toán | Đối soát cổng thanh toán vs đơn |
| Bán hàng COD | Tiền **vào sau** khi giao xong | **Tiền treo trên đường**, đối tác COD chậm trả |
| Giao hàng nội bộ thu tiền mặt | Tiền **vào** qua tài xế | **Gian lận/thất thoát tiền mặt tài xế** |
| Hoàn tiền đổi trả | Tiền **ra** | Lạm dụng đổi trả, hoàn sai |

> Hai điểm dễ thất thoát nhất: **tiền mặt tài xế thu hộ** và **tiền COD treo ở đối tác vận chuyển**. Bộ phận Kiểm soát phải đối soát hai dòng này hằng ngày (xem TL 09).

## 5. Các kênh bán & đặc thù lên đơn

| Kênh | Cách vào đơn | Đặc thù |
|------|--------------|---------|
| **Website** | Khách tự đặt → đơn tự sinh trên bộ quản trị | Cần xác nhận lại đơn ảo/sai SĐT |
| **Điện thoại** | Khách gọi → NV nghe máy, tư vấn, lên đơn tay | Phải ghi âm/ghi chú; dễ sai địa chỉ |
| **Chat** (Zalo/FB/web) | Khách nhắn → NV chốt → lên đơn tay | Lưu lịch sử chat làm bằng chứng |

## 6. Từ điển thuật ngữ (Glossary)

| Thuật ngữ | Ý nghĩa |
|-----------|---------|
| **PO** (Purchase Order) | Đơn đặt mua gửi đại lý/NCC |
| **GRN** (Goods Receipt Note) | Phiếu nhập kho khi nhận hàng |
| **SO** (Sales Order) | Đơn bán cho khách |
| **Picking / Soạn hàng** | Lấy hàng trong kho theo đơn |
| **Packing / Đóng gói** | Đóng gói chờ giao |
| **COD** (Cash on Delivery) | Giao hàng thu tiền hộ |
| **3PL** | Đối tác vận chuyển bên thứ ba (cho khách xa) |
| **SKU** | Mã hàng hóa định danh duy nhất |
| **Tồn an toàn (Safety stock)** | Mức tồn tối thiểu để không hết hàng |
| **Đối soát** | So khớp số liệu giữa hai nguồn (vd: tiền tài xế nộp vs đơn đã giao) |
| **Bộ quản trị** | Hệ thống phần mềm quản lý đơn/kho/khách (admin panel) |
| **L10** | Cuộc họp lãnh đạo tuần (xem TL 05) |
| **Rock** | Mục tiêu trọng yếu 90 ngày (xem TL 07) |
| **IDS** | Identify–Discuss–Solve: quy trình giải quyết vấn đề (TL 06) |

## 7. Nguyên tắc vận hành cốt lõi

1. **Một kết quả — một người sở hữu.** Không có "cả hai cùng chịu trách nhiệm".
2. **Số liệu trước, ý kiến sau.** Mọi tranh luận quy về con số trên Scorecard.
3. **Kiểm soát độc lập.** Người làm không tự nghiệm thu việc của chính mình — Kiểm soát là lớp độc lập.
4. **Hàng và tiền luôn có dấu vết.** Mọi lần chuyển hàng/tiền đều có phiếu/log truy vết được.
5. **Khách hàng là thước đo cuối.** Giao đúng — đủ — đúng giờ; sau bán hỗ trợ nhanh.

---

*Đọc tiếp: [01 — Sơ đồ trách nhiệm](./01-so-do-trach-nhiem.md)*
