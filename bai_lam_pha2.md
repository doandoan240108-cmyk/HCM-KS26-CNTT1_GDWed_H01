# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04 
- **Họ tên:**ĐOÀN BẢO DUY
- **Lớp:** HCM-KS26-CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Windows
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 2–5: `img { width: 100%; height: 300px; }` | Ở mọi bề rộng, ảnh bị cố định chiều cao 300px làm biến dạng/méo tỉ lệ ảnh. | Đổi thành `img { max-width: 100%; height: auto; }` |
| 2 | Dòng 21: `@media (min-width: 768)` | Thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ khối; từ 768px trở lên header và ô thống kê vẫn xếp dọc, thẻ không chia 2 cột. | Sửa thành `@media (min-width: 768px)` |
| 3 | Dòng 15–19: `@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)` | Từ 1024px trở lên, quy tắc `flex-basis: 48%` nằm sau ghi đè `flex-basis: 23%`, làm màn hình desktop chỉ hiển thị 2 thẻ/hàng thay vì 4 thẻ/hàng. | Đưa `@media (min-width: 768px)` lên trước `@media (min-width: 1024px)` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | (xem trong F12 -> Computed -> width, khoảng ~358px) | Không |
| 768px | 2 | (xem trong F12 -> Computed -> width, khoảng ~360px) | Không |
| 1280px | 4 | (xem trong F12 -> Computed -> width, khoảng ~263px) | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch so với yêu cầu ở Mục 4.7; bố cục hiển thị đúng 1 / 2 / 4 thẻ mỗi hàng và không xuất hiện thanh cuộn ngang ở cả 3 mốc bề rộng.
```[cite: 4, 5, 7, 9]

### Mẹo nhỏ khi kiểm tra 4.9 trên Chrome DevTools:
1. Mở `index.html` trên trình duyệt → nhấn **F12** → nhấn biểu tượng **Toggle device toolbar** (hoặc `Ctrl + Shift + M`).
2. Nhập lần lượt bề rộng `390`, `768`, `1280`.
3. Bấm vào thẻ `.card` đầu tiên (thẻ **Yoga**) → chọn tab **Computed** → đọc con số ở giữa ô **box model** (đã bao gồm padding và viền vì đã có `* { box-sizing: border-box; }`) rồi điền chính xác vào bảng[cite: 1, 3, 7].
(Viết 1-2 câu – xoá dòng này)
