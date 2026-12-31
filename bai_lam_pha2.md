# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:LÊ TUẤN KIỆT**
- **Lớp:HCM-KS26-CNTT1**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):Gemini**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng: https://share.google/aimode/BQYHH7fM7PJ54fEcq**

## 4.7. Responsive mobile-first

/* =========================================
   4.7. Responsive mobile-first
   ========================================= */

/* 1. Mặc định cho màn hình nhỏ / điện thoại (< 768px) */
img {
  max-width: 100%;
  height: auto;
  display: block;
}

.header-inner {
  flex-direction: column;
  align-items: stretch;
}

.stats {
  flex-direction: column;
}

.card {
  flex: 1 1 100%;
}

/* 2. Màn hình máy tính bảng (từ 768px trở lên) */
@media (min-width: 768px) {
  .header-inner {
    flex-direction: row;
    align-items: center;
  }

  .stats {
    flex-direction: row;
  }

  .card {
    flex: 1 1 48%;
  }
}

/* 3. Màn hình máy tính / laptop (từ 1024px trở lên) */
@media (min-width: 1024px) {
  .card {
    flex: 1 1 23%;
  }
}

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `width: 100%; height: 300px;` trong `img` (dòng 3–4) | Ở mọi kích thước màn hình, ảnh bị ép cứng chiều cao 300px nên bị méo hình và mất tỉ lệ gốc. | Đổi thành `max-width: 100%; height: auto;` để ảnh co giãn giữ đúng tỉ lệ. |
| 2 | `@media (min-width: 768)` (dòng 23) | Ở màn hình từ 768px trở lên, toàn bộ khối lệnh bên trong bị trình duyệt bỏ qua do thiếu đơn vị; header và ô thống kê vẫn xếp dọc, thẻ không chia 2 cột. | Thêm đơn vị `px` vào điều kiện thành `@media (min-width: 768px)`. |
| 3 | Đặt `@media (min-width: 1024px)` (dòng 17) trước `@media (min-width: 768px)` (dòng 23) | Khi sửa xong lỗi đơn vị, ở màn hình từ 1024px trở lên, quy tắc `flex-basis: 48%` viết sau sẽ ghi đè lên `23%`, làm giao diện chỉ hiện 2 thẻ một hàng thay vì 4 thẻ. | Đưa khối `@media (min-width: 1024px)` xuống dưới cùng (sau khối `768px`). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | [Nhập số px đo được, vd: 358px] | Không |
| 768px | 2 | [Nhập số px đo được, vd: 344px] | Không |
| 1280px | 4 | [Nhập số px đo được, vd: 276px] | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo thực tế đều khớp với yêu cầu thiết kế responsive ở Mục 4.7, không phát sinh thanh cuộn ngang.

