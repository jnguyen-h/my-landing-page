# Thực đơn BLW của Heo

Trang tĩnh: thời gian biểu, thực đơn ăn dặm tự chỉ huy 4 tuần xoay vòng và công thức không gia vị cho bé 11 tháng.

- `index.html`: giao diện. Tự chọn tuần hiện tại theo ngày (tuần 1 bắt đầu từ `start` trong `menu.json`), hết tuần 4 quay lại tuần 1. Có thể mở thẳng một tuần bằng `#tuan-1` … `#tuan-4`.
- `menu.json`: toàn bộ món, công thức, lịch trong ngày. Sửa file này rồi đẩy lên `main` là trang tự cập nhật (workflow `.github/workflows/pages.yml` triển khai lại).
- `img/`: ảnh món ăn thu nhỏ, lấy từ các bài viết Vào bếp của Điện Máy Xanh (link bài gốc hiện dưới từng ảnh).

Xem thử trên máy: `python3 -m http.server` trong thư mục repo rồi mở `http://localhost:8000/an-dam-heo/`.
