# ATBM Quiz — Nhập môn An toàn và Bảo mật thông tin

Website trắc nghiệm tĩnh, chạy trực tiếp trên trình duyệt và có thể triển khai lên GitHub Pages, Netlify hoặc hosting tĩnh.

## Nội dung
- `index.html`: giao diện website.
- `styles.css`: giao diện responsive cho máy tính và điện thoại.
- `app.js`: xử lý chọn bộ đề, làm bài, chấm điểm và xem lại đáp án.
- `questions.json`: ngân hàng 530 câu hỏi được trích xuất từ PDF người dùng cung cấp.

## Cách chạy trên máy
1. Giải nén ZIP.
2. Mở thư mục bằng VS Code.
3. Chạy bằng extension **Live Server** (không nên mở `index.html` trực tiếp vì trình duyệt có thể chặn `fetch` file JSON).
4. Nhấn **Go Live** để mở website.

## Đưa lên GitHub Pages
1. Tạo một repository GitHub mới.
2. Upload đủ 4 file trên vào thư mục gốc của repository.
3. Mở **Settings → Pages**.
4. Ở **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, folder `/ (root)`, rồi Save.
6. Đợi GitHub Pages triển khai và mở URL được cấp.

## Phân loại câu hỏi
- Bộ lý thuyết được gom theo chủ đề kiến thức bằng từ khóa từ nội dung câu hỏi.
- Bộ tính toán gồm các câu có dấu hiệu yêu cầu thao tác số học, mã hóa/giải mã hoặc áp dụng thuật toán.
- PDF nguồn không cung cấp nhãn chương nhất quán cho toàn bộ 530 câu, vì vậy các nhóm chủ đề là phân loại biên tập, không phải tên chương chính thức của đề cương môn học. Nhóm “Tổng hợp / cần rà soát” giữ lại các câu chưa thể gán chủ đề đủ chắc chắn.
- Đáp án được lấy theo dấu `*` trong PDF. Nên rà soát thủ công các câu có lỗi OCR/định dạng ở bản nguồn trước khi dùng làm đề thi chính thức.

## Ghi chú
Website lưu kết quả gần nhất bằng `localStorage` trên trình duyệt đang sử dụng. Dữ liệu không được đồng bộ giữa các thiết bị.
