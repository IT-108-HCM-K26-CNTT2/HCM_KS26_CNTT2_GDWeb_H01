# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:Nguyễn Trọng Nhân
- **Lớp:CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://claude.ai/share/74ccba63-5c6a-4f1f-8754-dbe32a9e5861

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [ ] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
Lỗi	Dòng mã gây lỗi	Hậu quả (ở bề rộng nào, thấy gì)	Cách sửa
Ảnh bị ép chiều cao cố định	img { width: 100%; height: 300px; } (dòng 2–5)	Mọi bề rộng: ảnh bị méo (kéo giãn hoặc bẹp) vì luôn cao 300px	img { max-width: 100%; height: auto; }
Thiếu đơn vị px	@media (min-width: 768) (dòng 12)	Từ 768px đến 1023px: cả khối bị bỏ qua, mỗi card vẫn chiếm nguyên một hàng, không chia 2 cột	@media (min-width: 768px)
Viết ngược hướng header (sai mobile-first)	flex-direction: row; (dòng 8) và flex-direction: column; (dòng 14)	Dưới 768px: logo, menu, mạng xã hội bị dồn một hàng, chật hoặc tràn ngang. Nếu thêm px mà không đổi, từ 768px trở lên header lại xếp dọc	Mặc định: flex-direction: column; align-items: center;. Trong @media (min-width: 768px): flex-direction: row;

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
Bề rộng	Số thẻ trên hàng đầu	Chiều rộng thẻ đầu tiên (px)	Trang có cuộn ngang không
390px	1	374	Có (ảnh rộng 600px)
768px	1	752	Không
1280px	1	1264	Không

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Chỗ sai
Trang trơn, không màu, không bố cục
Các phần lồng hết vào header
Nguyên nhân
cChưa link css/style.css, lại đang mở file trong .zip
Cá	header, nav, main, footer bị đóng bằng </div>
