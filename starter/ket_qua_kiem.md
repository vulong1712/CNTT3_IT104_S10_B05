# Phiếu kết quả kiểm

Họ tên: Nguyễn Vũ Long
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Google Chrome 159.0.8154.113

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Không kiểm được: dịch vụ W3C đang offline do sự cố bảo mật |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Không kiểm được: dịch vụ W3C đang offline do sự cố bảo mật |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng (`rgb(255, 255, 255)`), vì `.footer-col h2` có 1 lớp và 1 thẻ (0,1,1), cao hơn quy tắc `h1, h2, h3` có 0 lớp và 1 thẻ (0,0,1) nên vẫn thắng dù đứng trước |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa (`rgb(31, 95, 139)`), vì `h2` ở đầu và `h1, h2, h3` ở cuối đều có 0 lớp và 1 thẻ (0,0,1); quy tắc cuối tệp thắng nên màu xanh mưa được áp dụng |
