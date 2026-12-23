# Phiếu kết quả kiểm

Họ tên: ................................
Lớp: ................................
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chưa ghi nhận (cần điền theo máy thực tế).

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 6` (số mục đạt) | 95/95 mục đạt. |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa kiểm được trực tiếp bằng W3C trong phiên làm việc này. |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa kiểm được trực tiếp bằng W3C trong phiên làm việc này. |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Theo CSS: bề rộng 336 px; đệm 20 px cả bốn phía; viền 1 px cả bốn phía. |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | 378 px (336 + 40 px đệm + 2 px viền); thẻ tràn khỏi vùng nội dung và trang có thể cuộn ngang. |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | 12 px từ mép trên và 12 px từ mép phải (0.75rem). |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Không còn định vị theo thẻ K1; nhãn chuyển tới góc trên bên phải của khung nhìn/trang (điểm chứa định vị ban đầu), cách mép trên và phải 12 px. |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Theo CSS: header sticky giữ mép trên ở 0; `z-index: 10` giúp header nằm trên thẻ sản phẩm. |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Chữ trắng trên nền đỏ son và chữ đỏ son trên nền trắng: khoảng 6.57 : 1 cho cả hai. |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn K1: Quicksand. Câu mô tả: Noto Sans. Cần xác nhận trong mục Rendered Fonts trên trình duyệt thực tế. |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Theo kích thước và CSS hiện tại: không cuộn ngang ở 390 px và 1280 px khi giữ `box-sizing: border-box`. |
