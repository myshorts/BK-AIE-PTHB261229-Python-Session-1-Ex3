# BK-AIE-PTHB261229-Python-Session-1-Ex3
Trong Python, `input()` luôn trả về dữ liệu kiểu `str` (chuỗi), kể cả khi người dùng nhập các ký tự trông giống số. Ví dụ, nhập `65.5` thì biến nhận giá trị chuỗi `"65.5"`, không phải số thực `65.5`.
Với dữ liệu nhập chiều cao `1.65` và cân nặng `65.5`:

1. `input()` đọc mỗi giá trị dưới dạng chuỗi.
2. `float()` chuyển các chuỗi `"1.65"` và `"65.5"` thành số thực.
3. Hai biến được lưu dưới kiểu `float`.
4. `type(weight)` trả về `<class 'float'>`.
