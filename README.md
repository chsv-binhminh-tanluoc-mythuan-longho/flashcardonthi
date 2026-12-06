# Thẻ ôn Sản – Nhi

Web app flashcard ôn thi Sản khoa và Nhi khoa. Một file `index.html`, không cần cài đặt.

## Cách ôn
- **Vuốt thẻ sang phải** = đã thuộc, **vuốt sang trái** = chưa thuộc (hoặc bấm phím → và ←, hoặc hai nút nhỏ dưới thẻ).
- Chạm vào thẻ hoặc bấm **Lật thẻ** để xem đáp án và ô gợi nhớ.
- Hết lượt, app tự mở **vòng ôn lại** cho các thẻ chưa thuộc, lặp đến khi thuộc hết.
- **Trước / Sau** để xem thẻ mà không chấm. Biểu tượng đánh dấu để lưu thẻ cần xem lại.
- Nút ba chấm: xáo trộn, bắt đầu lại, hiện đáp án trước, sửa thẻ.

## Dữ liệu được lưu ở đâu?
- Thẻ lưu **trong trình duyệt** của thiết bị. Repo GitHub chỉ chứa mã app, không chứa thẻ của bạn.
- Dùng nhiều thiết bị: bấm biểu tượng **đám mây** để đồng bộ qua một file riêng trong Google Drive của bạn.
- Luôn có **Sao lưu / Khôi phục** (file `.json`) làm dự phòng.

## Đồng bộ Google Drive (làm một lần)
1. Trong app bấm biểu tượng đám mây → **Sao chép mã script** (app tự tạo mã bí mật).
2. Vào https://script.google.com → Dự án mới → dán mã → Lưu.
3. Deploy → New deployment → Web app → Execute as: **Me**, Who has access: **Anyone** → Deploy, cấp quyền.
4. Dán **Web app URL** và mã bí mật vào app → Kết nối.
5. Thiết bị khác: nhập cùng URL và mã bí mật.

Nếu sửa mã script sau này, phải tạo **New deployment** mới (URL sẽ đổi).

## Đưa lên GitHub Pages
1. Tạo repo mới, tải `index.html`, `README.md`, `.nojekyll` lên.
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.

Đừng đưa ngân hàng câu hỏi có bản quyền vào repo public.
