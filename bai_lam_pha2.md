# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
  https://share.gemini.google/RvnlfDC32MTw

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [ ] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Thiếu đơn vị ở media query (@media (min-width: 768)) | (min-width: 768) không hợp lệ và toàn bộ khối responsive cho tablet sẽ bị bỏ qua | sửa thành (min-width: 768px) |
| 2 | Thiếu display: flex trên .header-inner | .header-inner khai báo flex-direction và align-items (cả ở ngoài lẫn trong @media), nhưng không có display: flex, khiến các thuộc tính flex không có tác dụng. | Thêm display: flex; vào .header-inner. |
| 3 | img bị cố định height: 300px dễ làm méo/kéo giãn ảnh | Kết hợp width: 100% với height: 300px cứng mà không kiểm soát tỷ lệ khung hình khiến ảnh dễ bị bóp méo khi đổi kích thước màn hình. | Thêm object-fit: cover; để giữ khung 300px mà ảnh vẫn cắt gọn cân đối (hoặc dùng height: auto; nếu muốn giữ nguyên tỷ lệ gốc hoàn toàn) |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
