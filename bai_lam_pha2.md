# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 11
- **Họ tên:** Nguyễn Đăng Minh Nhật
- **Lớp:** CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
https://share.gemini.google/CWD8FyPcUej8

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file maytra/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 2 / 3 / 4 thẻ mỗi hàng
- [ ] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng (từ 320px đến 1400px), ảnh bị ép cứng chiều cao `300px` và kéo giãn `width: 100%` nên bị méo, vỡ tỉ lệ gốc (cả ảnh nhỏ cũng bị phóng to quá kích thước). | Đổi thành `img { max-width: 100%; height: auto; }` để ảnh tự co giãn trong khung chứa và giữ nguyên tỉ lệ gốc. |
| 2 | `@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)` | Từ `1024px` trở lên (ví dụ `1280px`), cả hai điều kiện `min-width` đều đúng. Vì quy tắc `768px` viết sau nên sẽ **ghi đè** lên `1024px`, khiến `.card` nhận `flex-basis: 31%` (chỉ hiện **3 thẻ/hàng** thay vì 4 thẻ/hàng). | Đảo thứ tự đúng chuẩn mobile-first: đặt khối `@media (min-width: 768px)` **trước** khối `@media (min-width: 1024px)`. |
| 3 | `.card { flex-basis: 25%; }` (trong `@media (min-width: 1024px)`) | Từ `1024px` trở lên, 4 thẻ × `25%` = `100%`, cộng thêm khoảng cách `gap` (1rem) của `.card-list` sẽ vượt quá `100%` chiều rộng khung chứa, khiến thẻ thứ 4 bị **rớt xuống dòng** (chỉ còn 3 thẻ/hàng). | Giảm xuống `flex-basis: 23%;` (hoặc dùng `calc(25% - ...)`) để chừa chỗ cho `gap`, đảm bảo đủ 4 thẻ trên một hàng. |
## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 2 | 171px | Không |
| 768px | 3 | 225px | Không |
| 1280px | 4 | 282px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo thực tế khớp hoàn toàn với yêu cầu ở Mục 4.7 (lần lượt 2, 3, 4 thẻ mỗi hàng ở 390px, 768px, 1280px và không có cuộn ngang).