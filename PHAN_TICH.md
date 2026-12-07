# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 |không cần nhập thêm |In từng dòng |Danh sách rỗng: không in đơn nào chỉ in 'Tổng: 0 đơn, thu hộ 0d' |
| 2 |Mã đơn: str, người nhận: str, quận: str, tiền thu hộ: str |chuẩn hóa mã in hoa thêm vào cuối danh sách và in... |Mã trống/trùng, người nhận/quận trống, tiền âm/chữ/số thực và giữ nguyên danh sách |
| 3 |Mã đơn cần tìm: str |In 'Tìm thấy: <mã>|<người nhận>|<quận>|<tiền>'|Gõ chữ thường thêm space thừa ('  gh1003 '): vẫn tìm thấy. Mã không có ('GH9999'): in 'Không tìm thấy đơn <mã>' |
| 4 |Tên quận: str |In 'Quận <tên> có <k> đơn' |Gõ hoa thường lẫn lộn hoặc quận không có đơn: vẫn đếm đúng, nếu không có thì in |
| Menu |Lựa chọn chức năng: str |Chạy chức năng tương ứng; chọn '5' thì in 'Đã lưu ca làm việc. Tạm biệt!' và thoát |Nhập chữ 'abc', số ngoài khoảng hoặc bấm Enter rỗng: in 'Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5' và hỏi lại |

## 2. Luồng chương trình
<!-- 1. Khởi tạo danh sách đơn hàng mẫu ban đầu bằng hàm make_orders() -->
<!-- 2. Bắt đầu vòng lặp vô hạn để hiện thị menu chức năng và lựa chọn của người dùng -->
<!-- 3. Kiểm tra lựa chọn: 
    - Chọn 1: Hiển thị toàn bộ danh sách đơn kèm số thứ tự và in tổng số đơn, tổng tiền cần thu hộ
    - CHọn 2: Nhập thông tin mới nếu hợp lệ thì thêm vào cuối danh sách , nếu sai thì bắt lỗi ValueError và in thông báo lỗi
    - CHọn 3: Nhập mã đơn cần tìm, duyệt tuần tự từ đầu danh sách và in kết quả tìm thấy kèm số lần so sánh 
    - Chọn 4: Nhập tên quận và in số lượng đơn thuộc quận đó và không phân biệt chữ hoa chữ thường 
    - CHọn 5: In thông báo tạm biệt và thoát chương trình bằng break
    - Nếu nhập sai/ngoài những lựa chọn trên: In thông báo nhắc nhập lại và quay về bước 2 
 -->

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu |1 lần |1 bước | (tốt nhất)
| Mã ở cuối |5 lần |n bước | (xấu nhất)
| Mã không có |5 lần |n bước | (xấu nhất)

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
|1 |O(n) |duyệt qua toàn bộ n đơn hàng một lần để hiển thị và cộng dồn tiền thu hộ|
|2 |O(n) |phải duyệt qua n đơn hiệu có để kiểm tra trùng mã trước khi chèn vào cuối danh sách |
|3 |O(n) |tìm kiếm tuần tự từ đầu danh sách, trường hợp xấu nhất duyệt hết n đơn |
|4 |O(n) |bắt buộc duyệt qua toàn bộ n đơn hàng để kiểm tra tên quận của từng đơn |