# Công cụ tạo mã QR offline

Ứng dụng tạo ảnh mã QR ngay trong trình duyệt. Toàn bộ giao diện, CSS và JavaScript nằm trong `index.html`; không cần cài đặt, máy chủ, backend, build tool, CDN hay kết nối mạng. Encoder QR byte-mode ECC-L được tự triển khai bằng JavaScript thuần, không nhúng thư viện mã QR bên thứ ba.

## Mở ứng dụng trực tiếp (`file://`)

1. Tải hoặc sao chép thư mục `tool-tao-ma-qr` về máy tính. Trong thư mục chỉ cần có `index.html` và `README.md`.
2. Mở thư mục đó trong File Explorer (Windows), Finder (macOS) hoặc trình quản lý tệp của Linux.
3. Nhấp đúp `index.html`. Nếu hệ điều hành hỏi ứng dụng để mở, chọn trình duyệt hiện đại như Firefox, Chrome, Edge hoặc Safari.
4. Kiểm tra nhãn **“Hoạt động không cần mạng”**. Không cần chạy lệnh, cài đặt gói hoặc khởi động server.

Ứng dụng dùng các API trình duyệt cơ bản (Canvas, `TextEncoder` và thao tác tải tệp). Nên dùng phiên bản trình duyệt còn được hỗ trợ. Chế độ `file://` được thiết kế để tạo QR và tải PNG cục bộ.

## Cách sử dụng

1. Chọn loại nội dung ở đầu biểu mẫu.
2. Điền các trường tương ứng:
   - **Văn bản hoặc URL:** nhập nội dung cần mã hóa. URL được giữ nguyên dưới dạng byte; thiết bị quét có thể tự nhận dạng nó là liên kết.
   - **Wi‑Fi:** nhập SSID, kiểu bảo mật và mật khẩu (nếu có). Payload theo cú pháp `WIFI:T:WPA;S:ten-mang;P:mat-khau;;`. Ký tự đặc biệt `\\`, `;`, `,`, `:` trong tên mạng/mật khẩu được escape theo quy ước Wi‑Fi phổ biến. Mã chứa thông tin truy cập mạng; chỉ chia sẻ với người bạn tin cậy.
   - **Danh thiếp (vCard):** nhập họ tên và tùy chọn tổ chức, điện thoại, email, website. Nội dung được tạo theo vCard 3.0.
   - **Chuyển khoản / tài khoản:** nhập ngân hàng/đơn vị, chủ tài khoản, số tài khoản; số tiền và nội dung chuyển khoản là tùy chọn. QR này chỉ chứa **văn bản thuần**, không phải chuẩn VietQR. Không đảm bảo hay khẳng định ứng dụng ngân hàng sẽ tự nhận diện, điền sẵn hoặc tạo giao dịch. Người nhận cần tự xác minh thông tin và nhập giao dịch trong ứng dụng ngân hàng chính thức.
3. Nhấn **Tạo mã QR**. Ứng dụng chọn phiên bản nhỏ nhất trong dải 1–5 có thể chứa nội dung.
4. Quét ảnh xem trước để xác nhận dữ liệu, hoặc nhấn **Sao chép nội dung** để chép payload dạng chữ.
5. Nhấn **Tải PNG** để lưu ảnh PNG lên thiết bị. Tệp có tên dạng `ma-qr-vN.png`.

Mã được sinh cục bộ sau thao tác của người dùng. Nội dung không được gửi qua mạng và ứng dụng không lưu nội dung vào bộ nhớ bền vững hay local storage.

## Tính năng và giới hạn

- QR Model 2, chế độ mã hóa byte, mức sửa lỗi **ECC-L**, phiên bản **1–5**.
- Có finder pattern, timing pattern, alignment pattern, thông tin format, module tối cố định, mã hóa Reed–Solomon (GF(256), đa thức 0x11D), tám mask và chọn mask theo điểm phạt. Theo QR spec, vùng version-information chỉ có từ phiên bản 7 trở lên; phiên bản 1–5 không có vùng bit đó, kích thước matrix biểu thị phiên bản.
- Phiên bản 1–5 ECC-L có từ 19 đến 108 codeword dữ liệu; do phần mode và bộ đếm độ dài, tối đa ứng dụng nhận là **106 byte UTF‑8**. Đây là số byte chứ không phải số ký tự: tiếng Việt có dấu và emoji thường tốn nhiều byte. Ứng dụng báo số byte thực và từ chối nội dung vượt giới hạn thay vì cắt cụt.
- Chỉ hỗ trợ ECC-L và byte-mode trong phiên bản 1–5; không hỗ trợ các mode QR khác, phiên bản lớn hơn, ECI, Structured Append, logo/đổi màu, hoặc chuẩn thanh toán VietQR.
- Với thông tin tài khoản, mã QR là payload chữ do ứng dụng ghép, không phải QR thanh toán có cấu trúc. Kiểm tra người nhận, ngân hàng và số tài khoản qua một kênh đáng tin trước khi chuyển tiền.
- Tính năng clipboard phụ thuộc quyền của trình duyệt. Trên một số cấu hình `file://`, API clipboard có thể bị chặn; ứng dụng thử cơ chế sao chép dự phòng. Tải PNG vẫn có thể dùng độc lập.
- Không có tính năng lưu lịch sử. Khi đóng trang hoặc tải lại, dữ liệu nhập trên trang sẽ mất.

## Xử lý sự cố

- **Báo nội dung quá dài:** rút ngắn văn bản, bỏ thông tin tùy chọn hoặc chia nội dung thành mã riêng. Giới hạn là 106 byte UTF‑8, không phải 106 ký tự.
- **QR Wi‑Fi không kết nối:** kiểm tra chính xác SSID (bao gồm chữ hoa/thường), mật khẩu, kiểu bảo mật và xem bộ đọc QR của thiết bị có hỗ trợ cú pháp Wi‑Fi hay không. Mạng không mật khẩu dùng lựa chọn **Không mật khẩu**.
- **Ứng dụng quét không nhận Wi‑Fi/vCard:** một số ứng dụng chỉ hiển thị nội dung thô hoặc hỗ trợ cú pháp khác nhau. Sao chép payload để kiểm tra, hoặc dùng ứng dụng quét có hỗ trợ Wi‑Fi/vCard.
- **Ứng dụng ngân hàng không nhận QR chuyển khoản:** đây là kết quả dự kiến có thể xảy ra; QR chuyển khoản trong app này là văn bản thuần, không phải VietQR. Hãy nhập thông tin bằng tay và xác minh trong ứng dụng ngân hàng chính thức.
- **Không sao chép được:** kiểm tra quyền clipboard, thử mở bằng trình duyệt hiện đại khác hoặc chọn và sao chép nội dung qua ứng dụng quét; tải PNG không phụ thuộc clipboard.
- **Không thấy file PNG:** cho phép tải xuống trong trình duyệt và kiểm tra thư mục Downloads. Thử tạo lại sau khi trình duyệt tải xong.
- **Trang không hoạt động khi mở:** xác nhận đã mở `index.html` bằng trình duyệt (không phải trình soạn thảo văn bản) và tệp được sao chép đầy đủ. Không cần internet.
