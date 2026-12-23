# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 95/95 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 3 |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 3 |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | 336px, đệm 20px, viền 1px |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | 378px, có cuộn ngang |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | 12px và 12px |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Chạy theo phần tử cha gần nhất có định vị; nếu không có thì theo khung nhìn |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Phần đầu trang dính ở mép trên, nằm trên các thẻ |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | 6,57 : 1 |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Quicksand và Noto Sans |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | không |