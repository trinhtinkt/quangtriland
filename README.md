# QUẢNG TRỊ LAND — GitHub Pages MVP

Ứng dụng web tĩnh để tra cứu và lưu liên kết tin rao bất động sản tại Đông Hà và toàn tỉnh Quảng Trị.

## Đưa lên GitHub Pages

1. Tạo một repository GitHub, ví dụ `quang-tri-land`.
2. Tải `index.html` lên thư mục gốc của repository.
3. Mở **Settings → Pages**.
4. Ở **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, folder `/ (root)`, rồi Save.
6. Chờ GitHub Pages xuất bản website. Địa chỉ thường có dạng `https://TEN-TAI-KHOAN.github.io/quang-tri-land/`.

Nếu dùng repository có tên `TEN-TAI-KHOAN.github.io`, địa chỉ website thường là `https://TEN-TAI-KHOAN.github.io/`.

## Tính năng hiện tại

- Tìm kiếm theo từ khóa.
- Lọc theo khu vực, loại bất động sản và nguồn.
- Mở trang tìm kiếm tương ứng trên Google, Facebook và website rao bán.
- Thêm URL tin rao, ghi chú khu vực, loại hình, giá và nguồn.
- Lưu các URL đã thêm trong localStorage của trình duyệt.
- Responsive cho điện thoại và máy tính.

## Giới hạn quan trọng

Đây là **website tĩnh**, không có máy chủ. Vì vậy:
- Không tự động đọc được mọi website hay nội dung trong nhóm Facebook.
- Không đồng bộ các liên kết người dùng lưu sang thiết bị khác.
- Không có crawler chạy nền, lịch cập nhật hay cơ sở dữ liệu dùng chung.
- Hai tin mẫu trong giao diện chỉ để minh họa, không phải tin đăng thật.

Để tự động tổng hợp dữ liệu ổn định, cần bổ sung backend (ví dụ serverless functions hoặc máy chủ riêng) và kết nối API/RSS/feed hoặc nguồn dữ liệu được cấp phép. Facebook cần dùng API và quyền truy cập phù hợp; không vượt cơ chế đăng nhập, quyền riêng tư hoặc giới hạn nền tảng.

## Định hướng nâng cấp

1. Backend + database để mọi người cùng xem chung dữ liệu.
2. Bộ nhập dữ liệu từ RSS/API/CSV và nguồn được cấp phép.
3. Hàng đợi kiểm duyệt, chống trùng lặp URL và lưu lịch sử thay đổi.
4. Trang quản trị nguồn dữ liệu, lịch đồng bộ và lỗi đồng bộ.
5. Bộ lọc theo xã/phường, giá, diện tích và bản đồ.
