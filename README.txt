# Website Săn Voucher

## Chạy thử
Mở `index.html` bằng trình duyệt. Trang có dữ liệu DEMO được ghi rõ là minh họa, không phải voucher thật.

## Kết nối nguồn dữ liệu tự động
1. Cần có nguồn JSON HTTPS từ chương trình affiliate/đối tác/nền tảng mà bạn được phép sử dụng.
2. Nguồn phải cho phép trình duyệt đọc dữ liệu (CORS).
3. Dán URL JSON vào ô "Kết nối nguồn voucher được phép".
4. Cấu trúc dữ liệu mẫu nằm trong `voucher-feed.json`.

Mỗi voucher cần có:
- `platform`: `Shopee` hoặc `TikTok Shop`
- `code`, `title`, `url`, `expiry`
- Có thể thêm `discount`, `detail`, `category`, `updated`

Không có API/feed chính thức hoặc quyền truy cập thì không thể tự động lấy voucher thật một cách đáng tin cậy. Không scrape trái phép, không bịa mã, không cam kết mã còn hiệu lực. Luôn xác minh mã, hạn và điều kiện ở ứng dụng chính thức.

## Đưa lên mạng miễn phí
Có thể dùng GitHub Pages:
1. Tạo tài khoản GitHub (nếu đủ điều kiện; nếu chưa đủ tuổi, nhờ phụ huynh/người giám hộ hỗ trợ).
2. Tạo repository mới, tải `index.html` lên và đặt làm trang chủ.
3. Vào Settings -> Pages -> Deploy from a branch -> chọn `main` và `/root`.
4. GitHub cấp địa chỉ dạng `https://TEN-TAI-KHOAN.github.io/TEN-REPO/`.

## Kiếm tiền
Có thể bổ sung liên kết affiliate khi được chương trình tương ứng chấp thuận. Cần công khai rõ liên kết tiếp thị liên kết; điều khoản, thanh toán và tài khoản có thể yêu cầu người đủ tuổi hoặc người giám hộ. Quảng cáo chỉ nên tích hợp sau khi có nội dung hữu ích và đáp ứng chính sách của mạng quảng cáo.
