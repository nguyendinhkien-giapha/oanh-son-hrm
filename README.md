# OANH SƠN HRM V53 – Đồng bộ cổng thông tin

## Nội dung
- `index.html`: bản ứng dụng V53 có cột **Số hợp đồng** ngay sau **Mã NV**.
- `contract-template.docx`: mẫu hợp đồng lao động.
- `icon-oanh-son-hrm.png`, `apple-touch-icon.png`: biểu tượng ứng dụng.

## Cập nhật GitHub Pages
1. Giải nén ZIP này.
2. Mở repository đang triển khai tại `nguyendinhkien-giapha.github.io/oanh-son-hrm/`.
3. Thay tệp `index.html` hiện tại bằng `index.html` trong gói này (đặt đúng thư mục gốc của thư mục `oanh-son-hrm`).
4. Giữ các tệp biểu tượng và mẫu hợp đồng đi kèm; commit/push thay đổi.
5. Sau khi GitHub Pages cập nhật, mở lại trang và nhấn `Ctrl + F5` để tải bản mới.

## Xác nhận cột số hợp đồng
Trong bản này, tiêu đề bảng đã có `Số hợp đồng` ngay sau `Mã NV`; hàm hiển thị dòng nhân viên cũng đọc `contractNo` và định dạng dạng `01/2026`.

## Lưu ý dữ liệu
Ứng dụng lưu dữ liệu bằng IndexedDB trên từng trình duyệt/thiết bị. Thay `index.html` trên GitHub không tự chuyển dữ liệu IndexedDB từ máy tính sang thiết bị khác. Trước khi thay bản đang dùng, hãy sao lưu dữ liệu từ ứng dụng hiện tại và không xóa dữ liệu trình duyệt.
