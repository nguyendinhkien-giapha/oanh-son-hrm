# OANH SƠN HRM V53 – Đồng bộ số hợp đồng trên cổng thông tin

## Đã sửa
- Khởi tạo `Số hợp đồng` = `01/2026` cho toàn bộ 64 hồ sơ nhân sự trong danh mục mặc định.
- Bổ sung bước tự rà soát dữ liệu IndexedDB khi mở ứng dụng: hồ sơ cũ nào chưa có số hợp đồng sẽ được bổ sung `01/2026`.
- Không ghi đè số hợp đồng đã có; chỉ điền khi trường đang trống. Chuẩn hóa định dạng số hợp đồng hiển thị.
- Giữ nguyên các trường dữ liệu, ảnh, giấy tờ và chức năng hiện có.

## Cập nhật GitHub Pages
1. Giải nén ZIP.
2. Thay `index.html` trên repository đang triển khai bằng file `index.html` trong gói này.
3. Commit/push và chờ GitHub Pages cập nhật.
4. Mở cổng thông tin, nhấn `Ctrl + F5` để tải bản mới.

## Lưu ý dữ liệu
Ứng dụng hiện lưu dữ liệu bằng IndexedDB trên từng trình duyệt/thiết bị. Cập nhật `index.html` không tự chuyển dữ liệu IndexedDB giữa các thiết bị. Bản sửa này tự bổ sung số hợp đồng còn thiếu vào dữ liệu đang có trên chính trình duyệt mở ứng dụng; không xóa dữ liệu cũ.
