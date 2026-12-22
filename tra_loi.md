## 1. Bảng đo ở chế độ thiết bị 390 px
|Đo trên thẻ "Cơm cá kho tộ"| Số đo|
|---|---|
Bề rộng tính đến viền| 320px
Bề rộng vùng nội dung| 273.6px
Lề trái, lề phải| 27.2
Chiều cao tính đến viền| 175.6
Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang)| 425.6px
## 2. Nếu bỏ quy tắc `box-sizing`, thẻ rộng bao nhiêu và vì sao?
Nếu bỏ quy tắc `box-sizing: border-box`, thẻ rộng 366.4px vì khi đó thuộc tính `width: 320px` chỉ tính vùng nội dung. Padding trái phải cộng thêm 40px và border trái phải cộng thêm 6.4px.
## 3. Vì sao ở Cỡ chữ Lớn thẻ rộng hơn khung 390 px?
Vì đơn vị rem phụ thuộc vào kích thước chữ gốc của trình duyệt. Khi cỡ chữ tăng, 1rem tăng từ 16px lên 20px nên 20rem trở thành 400px, lớn hơn khung điện thoại 390px.
