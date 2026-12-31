# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 06
- **Họ tên:** Phạm Duy Quang
- **Lớp:** HN-KS26-CNTT2
- **Link repository:** https://github.com/quangdev05/HN-KS26-CNTT2_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một
  dòng:** https://claude.ai/share/a5fc58e3-fb94-4f23-b925-8acbd4276e7f

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file doithong/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 1 thẻ mỗi hàng
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi                    | Dòng mã gây lỗi                                                                   | Hậu quả (ở bề rộng nào, thấy gì)                                                                                                                                                       | Cách sửa                                                                                          |
|------------------------|-----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| 1 (logic: giá trị sai) | img { width: 100%; height: 300px; }                                               | Chiều cao bị ép cứng nên không giữ tỷ lệ. Banner (gốc 3:1) thành 343×300 ở 390px, 676×300 ở 768px, 1100×300 ở 1280px nên bị méo. Ảnh phòng không méo vì .card-img img ưu tiên cao hơn. | img { max-width: 100%; height: auto; }                                                            |
| 2 (cú pháp điều kiện)  | @media (min-width: 768)                                                           | Thiếu đơn vị px nên điều kiện không hợp lệ, trình duyệt bỏ qua cả khối ở mọi bề rộng. Quy tắc .card bên trong không bao giờ chạy.                                                      | @media (min-width: 768px)                                                                         |
| 3 (logic bố cục)       | .card { flex-direction: row; } và trong @media: .card { flex-direction: column; } | Ngược mobile-first. Ở 390px thẻ nằm ngang, ảnh chỉ còn rộng khoảng 124px. Nếu chỉ sửa lỗi 2 thì từ 768px thẻ lại xếp dọc, ảnh phóng to 642×428.                                        | .card { flex-direction: column; } và @media (min-width: 768px) { .card { flex-direction: row; } } |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---------|----------------------|------------------------------|---------------------------|
| 390px   | 1                    | 343.5                        | Không                     |
| 768px   | 1                    | 675.8                        | Không                     |
| 1280px  | 1                    | 1100                         | Không                     |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
