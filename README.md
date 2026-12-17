# Noen

Thiệp cây thông neon Giáng Sinh gửi Lê Thùy Trang, có hiệu ứng cây thông, tuyết và lời chúc khi mở quà.

## Chạy trên máy

```sh
python3 -m http.server 5173 --bind 127.0.0.1
```

Mở http://127.0.0.1:5173 trong trình duyệt.

## Nội dung

Sửa tên người nhận, lời chúc và nhạc nền trong `noi-dung.js`. Nhạc là tùy chọn; chép file MP3 vào cùng thư mục rồi đặt tên trong trường `nhac` để bật nhạc.

Trang chỉ dùng một hiệu ứng cây thông trong `index.html`. Để triển khai GitHub Pages, vào Settings → Pages, chọn Deploy from a branch, nhánh main và thư mục / (root), rồi Save.
