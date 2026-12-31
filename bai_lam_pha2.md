# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):*Gemini*
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:*
https://share.google/aimode/QDwwLW9vpxiZgUGnR
https://share.google/aimode/jpzFHFIZM1L5fFD0D*

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file rangxinh/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 3 / 3 thẻ mỗi hàng
- [ ] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [ ] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | 
Lỗi 1: Thiết lập cứng kích thước ảnh gây méo hình và vỡ tỉ lệ

• Dòng mã gây lỗi:css
img {
  width: 100%;
  height: 300px;
}|Hậu quả: Ở mọi bề rộng khung nhìn (từ 320px đến 1400px), tất cả hình ảnh trên trang đều bị kéo giãn ngang hết cỡ theo chiều rộng khung chứa và ép cố định chiều cao thành 300px. Điều này làm ảnh bị bóp méo, sai lệch tỉ lệ gốc (mất cân đối chiều ngang/dọc) và có thể phóng to quá kích thước thật khiến ảnh bị mờ/vỡ hạt. |Cách sửa: Đổi thành max-width: 100%; và height: auto; để ảnh không vượt quá khung chứa mà vẫn giữ nguyên tỉ lệ gốc.
 |
| 2 | 
Lỗi 2: Thiếu đơn vị px trong truy vấn @media

• Dòng mã gây lỗi:css
@media (min-width: 768) {| Hậu quả: Vì thiếu đơn vị px nên trình duyệt xem đây là lỗi cú pháp và bỏ qua toàn bộ khối @media này. Ở bề rộng từ 768px trở lên (như 768px, 1280px), giao diện không chuyển sang bố cục ngang: khối .hero vẫn xếp dọc (ảnh rộng 100% nằm chồng với chữ) và khối thẻ .card vẫn xếp dọc 1 thẻ/hàng thay vì chia 3 thẻ/hàng.| Cách sửa: Bổ sung đơn vị px vào điều kiện truy vấn: @media (min-width: 768px) {.|
| 3 | 
Lỗi 3: Đặt flex-basis: 33.33% làm rớt thẻ xuống hàng mới

• Dòng mã gây lỗi:css
.card {
  flex-basis: 33.33%;
}| Hậu quả: Ở bề rộng từ 768px trở lên (khi đã sửa lỗi thiếu px ở trên), tổng chiều rộng của 3 thẻ là 33.33% × 3 = 99.99%. Khi cộng thêm khoảng cách gap giữa các thẻ (do .card-list có thiết lập gap), tổng chiều rộng vượt quá 100% khung chứa nên chỉ hiển thị được 2 thẻ trên hàng đầu, thẻ thứ 3 bị đẩy rớt xuống hàng dưới thay vì xếp 3 thẻ mỗi hàng.| Cách sửa: Giảm flex-basis xuống 31% (flex-basis: 31%;) để chừa đủ không gian cho khoảng cách gap giữa 3 thẻ.|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1| 351px| không|
| 768px | 3| 
	~214.1px (tùy thuộc gap của .card-list)
| không|
| 1280px | 3| 
	~353.4px (tùy thuộc gap của .card-list)
| không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

 Nếu trang của bạn hiển thị đúng (1 thẻ ở 390px; 3 thẻ ở 768px và 1280px; không có thanh cuộn ngang): Bạn có thể xóa dòng 55–57 hoặc ghi: "Tất cả số đo và bố cục ở các mốc 390px, 768px, 1280px đều khớp với yêu cầu Mục 4.7 và trang không bị cuộn ngang."
 Nếu bị sai (ví dụ ở 768px vẫn xếp 1 thẻ hoặc bị cuộn ngang): Bạn hãy kiểm tra lại phần .card-list ở Mục 4.6 đã có display: flex; flex-wrap: wrap; chưa nhé.
