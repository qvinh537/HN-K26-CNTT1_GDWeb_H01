# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 12
- **Họ tên: Phạm Quang Vinh**
- **Lớp: CNTT1**
- **Link repository: https://github.com/qvinh537/HN-K26-CNTT1_GDWeb_H01**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng: https://claude.ai/share/f0c564c2-46eb-42ee-b6a8-630f99ef8a13**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file banhxe/css/style.css.

- [X] Ảnh co giãn
- [X] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [X] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | img { height: 300px; }| Mọi bề rộng: ảnh bị ép cao 300px, méo tỉ lệ| max-width: 100%; height: auto;|
| 2 |@media (min-width: 768px) đặt sau khối 1024px |Từ 1024px: 48% đè 33.33%, chỉ có 2 thẻ mỗi hàng | Đưa khối 768px lên trước|
| 3 |flex-basis: 33.33% |Từ 1024px: cộng thêm gap thì vượt 100%, thẻ thứ 3 rớt dòng (lộ ra sau khi sửa lỗi 2)|Dùng 31% |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1| 358.8| Không|
| 768px | 2| 339.1 |Không|
| 1280px | 3|280.7 | Không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo đúng yêu cầu ở Mục 4.7: 390px có 1 thẻ, 768px có 2 thẻ, 1280px có 3 thẻ mỗi hàng và không cuộn ngang.
