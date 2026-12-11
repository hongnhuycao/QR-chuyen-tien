# 3T-QR · QR chuyển tiền thanh toán hóa đơn

Thả hoặc dán (Ctrl+V) hóa đơn điện tử, phiếu xuất kho (PDF, XML hoặc ảnh chụp), 3T-QR tự đọc thông tin và tạo mã **VietQR** có sẵn số tiền và nội dung chuyển khoản để gửi khách thanh toán.

**Dùng ngay:** https://hongnhuycao.github.io/QR-chuyen-tien/

## Tính năng

- Đọc **MST người mua, tên người mua, số hóa đơn, ký hiệu, tổng tiền thanh toán**.
- Lấy **số tài khoản, ngân hàng và tên thụ hưởng** in trên chứng từ. Có nhiều tài khoản thì cho chọn, và nhớ tài khoản đã chọn cho lần sau. Không ghi thì dùng tài khoản mặc định đã lưu.
- Chuyển vào **tài khoản cá nhân** thì nội dung là `CT`.
- Nội dung chuyển khoản mặc định: `<MST người mua> thanh toan hoa don so <số HĐ>`; không có MST thì dùng tên người mua. Tự bỏ dấu tiếng Việt.
- **Kiểm tra khớp:** đọc ảnh 2 lượt và so số tài khoản; tài khoản đã bấm "Xác nhận đúng" được lưu để đối chiếu STK, ngân hàng, tên chủ tài khoản cho các lần sau (lỡ đọc nhầm 1–2 chữ số thì tự sửa theo số đã xác nhận).
- Mã QR theo chuẩn VietQR / NAPAS 247, quét được bằng mọi app ngân hàng tại Việt Nam.
- **Nhập tay** khi khách không lấy hóa đơn: gõ STK, chọn ngân hàng, tên, số tiền là có QR; tài khoản đã dùng được nhớ để chọn nhanh lần sau.
- **Gộp nhiều hóa đơn** vào 1 mã QR: tick chọn các hóa đơn, trang cộng tổng tiền và ghi các số HĐ vào nội dung.
- Tải ảnh QR, copy ảnh để dán vào Zalo hoặc email, kèm tin nhắn soạn sẵn.
- Thả nhiều hóa đơn cùng lúc.

| Loại file | Cách đọc |
|---|---|
| XML hóa đơn điện tử (chuẩn của Tổng cục Thuế) | Đọc thẳng các trường, chính xác nhất |
| PDF có chữ | Tách chữ bằng pdf.js rồi dò theo nhãn |
| Ảnh chụp, PDF scan | Nhận dạng chữ (OCR tiếng Việt) bằng Tesseract.js |

## Quyền riêng tư

Mọi xử lý diễn ra ngay trên trình duyệt. Hóa đơn và số tài khoản **không được gửi lên máy chủ nào**. Tài khoản mặc định chỉ lưu trong trình duyệt của người dùng (localStorage).

## Lưu ý

- Luôn soát lại MST, số hóa đơn, số tiền và số tài khoản trước khi gửi khách, nhất là với ảnh chụp.
- Nên quét thử mã bằng app ngân hàng của mình trước khi gửi.
- Nội dung dài hơn 25 ký tự có thể bị một số app ngân hàng cắt bớt.

## Chạy ở máy

Đây là một file `index.html` duy nhất, không cần cài đặt. Mở trực tiếp bằng trình duyệt hoặc đưa lên bất kỳ máy chủ web tĩnh nào.

Thư viện dùng: [pdf.js](https://github.com/mozilla/pdf.js), [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), [Tesseract.js](https://github.com/naptha/tesseract.js).

## Giấy phép

MIT © 2026 3T
