# STUDY36 - Trắc nghiệm Giáo dục học

[**Mở trang làm bài**](https://beclone.github.io/STUDY36/)

STUDY36 có 1.103 câu trắc nghiệm để tự ôn tập.

| Học phần | Nội dung | Sau khi gửi đáp án |
| --- | --- | --- |
| [Giáo dục học 1](https://beclone.github.io/STUDY36/#gdh1) | 11 đề, 703 câu | Đáp án và lời giải |
| [Giáo dục học 2](https://beclone.github.io/STUDY36/#gdh2) | 5 chương, 400 câu nâng cao | Đáp án và mục ôn tập |

Giáo dục học 2 mở mặc định. Mỗi chương gồm 55 câu lý thuyết và 25 câu vận dụng. Đây là bộ câu hỏi tự biên soạn để ôn tập.

## Cách ôn tập

1. Chọn đề trên trang chủ. Thời lượng gợi ý được tính theo một phút mỗi câu.
2. Chọn phương án rồi nhấn **Gửi câu trả lời** để khóa lựa chọn và xem đáp án. Màu xanh lá chỉ đáp án đúng, màu đỏ chỉ lựa chọn sai.
3. Mở **Danh sách câu hỏi** để chuyển nhanh giữa các câu.
4. Nhấn **Nộp bài** để xem kết quả. Điểm bằng số câu đúng chia tổng số câu rồi nhân 100. Câu chưa gửi được thống kê riêng và không được tính điểm.

Dùng **Enter** để gửi phương án đã chọn, **←** để về câu trước và **→** để sang câu sau. Danh sách câu nằm bên phải trên máy tính và có thể mở phía trên câu hỏi trên màn hình nhỏ.

Tiến độ chỉ được lưu trong phiên làm bài và sẽ mất khi tải lại trang.

## Kết quả minh họa

<img src="ket-qua.png" alt="Bảng điểm trên máy tính" width="65%"> <img src="mobile-result.png" alt="Bảng điểm trên điện thoại" width="30%">

## Chạy và cập nhật

Tải kho mã, giải nén và mở **index.html** bằng trình duyệt. Giữ **data.js** cùng thư mục với **index.html**.

- **index.html** chứa giao diện, bộ đếm thời gian và logic chấm điểm.
- **data.js** chứa các đề. Mỗi câu có nội dung `t`, các lựa chọn `o`, chỉ số đáp án đúng `k` (tính từ 0, đặt trong mảng) và lời giải `e` hoặc mục ôn tập `topic`.

GitHub Pages phục vụ trang tĩnh từ thư mục gốc của nhánh **main**. Sau khi chỉnh sửa, đẩy thay đổi lên nhánh này để cập nhật website. Toàn bộ câu hỏi và đáp án được gửi đến trình duyệt nên trang thích hợp cho tự ôn tập.
