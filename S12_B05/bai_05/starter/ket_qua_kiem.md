# Phiếu kết quả kiểm

Họ tên: Đào Tuấn Minh
Lớp: HN-K26-CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): coccoc:://version

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 106/1006 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | trang w3c bị lỗi |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | trang w3c bị lỗi |
| 390 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | xếp dọc, ẩn, 1 thẻ mỗi dòng |
| 768 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | xếp dọc, ẩn, 2 thẻ  dòng |
| 1024 px: phần đầu trang xếp dọc hay một hàng; khung lọc rộng bao nhiêu; số thẻ mỗi dòng; nút Giỏ hàng cao bao nhiêu | một hàng, 220px, 4 thẻ mỗi dòng |
| 1280 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | một hàng, hiện, 4 thẻ mỗi  |
| Kéo bề rộng từ 320 px tới 1400 px: có lúc nào hiện thanh cuộn ngang không | không |
| Ngăn Styles ở 1024 px, chọn một thẻ: dòng `flex-basis` nào đang thắng, nằm trong khối `@media` nào; dòng nào bị gạch | flex-basis: 20% trong @media (min-width: 1024px) thắng; bị ghi đè: flex-basis: 40% (@media (min-width: 768px)) và flex: 1 1 100% (quy tắc gốc .product-card) |
