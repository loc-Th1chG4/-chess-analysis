# Phân tích ván cờ

Trang web phân tích ván cờ vua từ mã PGN, không giới hạn số ván. Stockfish 19 chạy ngay trong trình duyệt.
Trang chấm từng nước (Thiên tài, Tuyệt, Khó nhằn, Tốt nhất, Tuyệt vời, Tốt, Chủ đề sách, Không chính xác, Sai lầm, Bỏ lỡ, Sai lầm ngớ ngẩn), và có:

- Bàn cờ có hiệu ứng, 39 bộ quân, hơn 20 kiểu bàn cờ
- Vẽ mũi tên và tô ô bằng chuột phải
- Kéo quân để thử nước đi
- Cài đặt và các ván đã phân tích được lưu trong trình duyệt

## Đưa lên GitHub Pages (làm một lần)

1. Tạo một repository mới trên GitHub, ví dụ `phan-tich-co`.
2. Đẩy toàn bộ thư mục này lên:
   ```bash
   git remote add origin https://github.com/<tên-bạn>/<tên-repo>.git
   git push -u origin main
   ```
3. Trên GitHub, vào **Settings → Pages**. Ở mục *Source*, chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, rồi bấm Save.
4. Khoảng 1–2 phút sau, trang có ở `https://<tên-bạn>.github.io/phan-tich-co/`.

## Cập nhật phiên bản mới

Sửa hoặc thay tệp (thường chỉ là `index.html`), rồi chạy:
```bash
git add -A
git commit -m "Mô tả thay đổi"
git push
```
GitHub Pages sẽ tự đăng lại sau 1–2 phút. Cài đặt và các ván đã lưu của người dùng vẫn được giữ, vì chúng nằm trong trình duyệt của họ, không nằm trong repo.

## Cấu trúc

- `index.html`: toàn bộ giao diện và logic
- `engine/`: Stockfish 19 (bản nhẹ và bản đầy đủ được chia thành 10 phần, mỗi phần khoảng 10 MB)
- `ps/`: các bộ quân, mỗi bộ một tệp

## Giấy phép

- Stockfish.js (GPLv3): https://github.com/nmrugg/stockfish.js. Vì phát hành kèm Stockfish, dự án này cũng theo GPLv3 (xem `LICENSE`).
- Các bộ quân lấy từ lichess, giữ nguyên giấy phép của từng tác giả: xem `ps/CREDITS.txt`.
- chess.js (BSD-2) được tải từ cdnjs.
