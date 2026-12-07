# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | không có| in ra danh sách đã có trong SAMPLE\_ORDERS theo kiểu (Tổng: <số đơn> đơn, thu hộ <tổng tiền>) | Không có |
| 2 | String |in ra đã thêm danh sách thành công (Đã thêm đơn <mã>. Hiện có <n> đơn.) | người dùng thêm kiểu dữ liệu đã có sẵn trong list từ trước hoặc người dùng nhập khoảng trắng | 
| 3 | String | in ra đúng với những gì người dùng đã tìm kiếm | bẫy là hay tìm kiếm ko phân biệt hoa thường |
| 4 | String | in đơn có tên quận tìm thấy và có cả số đơn  | bẫy ở đây là so sánh tên quận không phân biệt chữ hoa, chữ thường |
| Menu | Int | in ra những chúc năng hiển thị ở Menu chính | bẫy ở đây là nếu nhấn những gì ko nằm trong menu ví dụ như (abc,7,2.5) thì chương trình sẽ báo lỗi |

## 2. Luồng chương trình

luồng của chương trình là: đầu tiên là khởi động, sau đó tạo danh sách đơn dựa trên make_orders(), tiếp theo in tiêu đề và cách chức năng có trong Menu chính , sau đó người dùng nhập các chúc năng muốn sử dụng, cuối cùng là kiểm tra lựa chọn có hợp lệ không và lựa chọn khi nhập đúng từng chúc năng

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 (`GH1001`) | 1 (tốt nhất) |
| Mã ở cuối | 5 (`GH1005`) | n |
| Mã không có | 5 (`GH9999`) | n (xấu nhất) |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách và tổng tiền thu hộ | O(n) | Duyệt qua toàn bộ n đơn để in và tính tổng tiền thu hộ |
| 2. Thêm đơn mới | O(n) | Kiểm tra trùng mã cần duyệt tối đa n đơn trước khi thêm vào cuối danh sách |
| 3. Tra cứu đơn theo mã | O(n) | Tìm kiếm tuyến tính từ đầu danh sách; tốt nhất O(1), xấu nhất O(n) |
| 4. Đếm đơn theo quận | O(n) | Duyệt qua toàn bộ n đơn để so sánh tên quận và đếm |
