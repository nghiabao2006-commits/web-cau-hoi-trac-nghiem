# Báo cáo rà soát ngân hàng câu hỏi AT&BM

- Tổng số câu: 530.
- Đã bổ sung trường `explanation` cho toàn bộ câu hỏi để hiển thị sau khi chọn đáp án.
- Các câu có chỉnh sửa hoặc làm rõ được gắn `reviewNote` trong `questions.json`; website hiển thị lưu ý này ngay dưới phần giải thích.
- Các câu tính toán RSA đã được kiểm tra lại bằng phép lũy thừa modulo; các câu Hill/Vigenere giữ nguyên khi phép tính và lựa chọn khớp.

## Những nhóm lỗi đã xử lý

1. Nhầm lẫn bộ ba CIA: câu về tính bí mật được sửa sang tình huống người dùng xem được dữ liệu của người khác; câu về khả dụng được thu hẹp để tránh có hai đáp án cùng đúng.
2. Mật mã dịch chuyển: tính lại `center`, k=5 thành `HJSYJW` và `moday`, k=18 thành `EGVSQ`; do không có lựa chọn gốc nào khớp, đã thêm đáp án tính được.
3. RSA: câu B mã hóa thông tin gửi cho A được sửa sang khóa công khai của A `(e,n)=(5,51)`. Các phép tính RSA khác được kiểm tra lại.
4. Chứng chỉ số/TLS: sửa quan hệ chứng chỉ số là danh tính gắn với khóa công khai; kết nối trình duyệt–máy chủ dùng chứng chỉ số máy chủ.
5. Chữ ký số: sửa khóa tạo chữ ký thành khóa riêng người gửi; mô tả chữ ký số được sửa để nhấn mạnh xác thực nguồn gốc và toàn vẹn.
6. HMAC: sửa nội dung đáp án vì HMAC không mã hóa thông điệp; nó kết hợp khóa bí mật với hàm băm để tạo mã xác thực.
7. Các câu diễn đạt tuyệt đối hoặc có nhiều đáp án hợp lý (NAT, firewall “an toàn nhất”, CD, DoS/DDoS, PFS...) đã được làm rõ hoặc ghi chú để tránh học thuộc một mệnh đề sai.

## Lưu ý

Đây là bản rà soát học thuật dựa trên nội dung PDF, kiểm tra tính nhất quán của các câu lặp và tính lại các bài toán có thể kiểm chứng. Một số câu gốc dịch máy hoặc thiếu ngữ cảnh đã được viết lại để có đáp án đơn nhất; các câu đó có `reviewNote`. Khi dùng làm tài liệu ôn thi chính thức, nên đối chiếu thêm với slide/giáo trình và giảng viên, nhất là câu hỏi phụ thuộc giáo trình hoặc phiên bản công nghệ.
