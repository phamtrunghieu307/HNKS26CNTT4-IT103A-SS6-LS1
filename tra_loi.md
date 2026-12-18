## 1. Số tệp phông tải về (Network -> lọc Font, tắt bộ nhớ đệm)

- Trang `index.html`: **[Điền số tệp]** tệp
  - `[Dán tên các tệp .woff2 hiển thị ở thẻ Network]`
- Trang `dat-lich.html`: **[Điền số tệp]** tệp
  - `[Dán tên các tệp .woff2 hiển thị ở thẻ Network]`

## 2. Rendered Fonts đo được

| Phần tử | Rendered Fonts | Ghi chú |
|---|---|---|
| `h1` của hai trang | Literata | Đúng thiết kế (700) |
| Liên kết "Đặt lịch đo" | Lexend | Đúng thiết kế (500) |
| Ô "Kiểu áo" (`th`) | Lexend | Đúng thiết kế (500) |
| Nhãn "Họ tên" (`label`) | Lexend | Đúng thiết kế (500) |
| Ô nhập "Họ tên" (`input`) | [Điền phông đo được, vd: Arial] | Khác với nhãn vì các phần tử biểu mẫu (`input`, `select`, `textarea`, `button`) không tự kế thừa `font-family` từ `body`, trình duyệt vẽ chúng bằng phông mặc định riêng. |