# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Danh sách order gồm mã, người nhận, quận, tiền | In ra danh sách đơn hàng | Danh sách rỗng thông báo mảng rỗng |
| 2 | mã(str), người nhận(int), quận(str), tiền thu hộ(int) | Thêm vào cuối danh sách và thông báo thành công | Bẫy 1: nhập số tiền âm, mã bị trùng, dữ liệu trống|
| 3 | mã tra cứu(str) | In ra đúng mã đơn hàng người nhập | Bẫy 2: In ra "Không tìm thấy đơn <mã>"|
| 4 | tên quận(str) | In tên quận và số lượng đơn | In ra "Không tìm thấy quận" |
| Menu | Lựa chọn(str) | In ra khung lựa chọn chức năng | Bẫy 3: In ra "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5" |

## 2. Luồng chương trình
```
HÀM main():
    orders <- make_orders()
    LẶP VÔ HẠN:
        in_menu_chinh()
        choice <- doc_input("Chọn chức năng (1-5): ").strip()
        NẾU choice == "1":
            hien_thi_danh_sach_va_tong_cod(orders)
        NGƯỢC LẠI NẾU choice == "2":
            them_don_moi(orders)
        NGƯỢC LẠI NẾU choice == "3":
            tra_cuu_theo_ma(orders)
        NGƯỢC LẠI NẾU choice == "4":
            dem_theo_quan(orders)
        NGƯỢC LẠI NẾU choice == "5":
            in("Đã lưu ca làm việc. Tạm biệt!")
            DỪNG
        NGƯỢC LẠI:
            in("Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.")
```
## 3. Số lần so sánh của tra cứu
| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | GH1001 | 1 |
| Mã ở cuối | GH1005 | n |
| Mã không có | GH9999 | n|

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1 | O(n) | Duyệt một lượt qua toàn bộ n đơn để in danh sách và cộng dồn tiền thu|
| 2 | O(n) | Duyệt tối đa n đơn hiện có để kiểm tra trùng mã trước khi thêm vào cuối danh sách |
| 3 | O(n) | Tìm kiếm tuần tự từ đầu danh sách, dừng sớm nếu thấy hoặc tối đa n lần so sánh|
| 4 | O(n) | Duyệt qua toàn bộ n đơn để đếm số đơn khớp tên quận |