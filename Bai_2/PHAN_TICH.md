# phân tích và thiết kế: dọn đơn pharmacity

## 1 input / output

| chức năng | dữ liệu nhập | kết quả in ra khi hợp lệ | thông báo trong các bẫy |
|---|---|---|---|
| 1 xem danh sách đơn | không cần nhập thêm, danh sách đơn hiện tại kiểu list | từng dòng dạng i mã \| trạng thái \| tiền và cuối cùng tổng n đơn | danh sách rỗng in chưa có đơn nào |
| 2 nhận đơn | mã đơn kiểu str, số tiền kiểu str | thêm đơn mới trạng thái MOI vào cuối và in đã nhận đơn | mã sai dạng in lỗi mã đơn phải có dạng PC và 4 chữ số, tiền không phải số nguyên dương in lỗi số tiền phải là số nguyên dương |
| 3 hủy đơn | mã đơn kiểu str | chuyển mọi đơn cùng mã đang MOI sang HUY và in đã hủy k đơn | mã không tồn tại hoặc đã HUY hết in lỗi không có đơn mã đang chờ |
| 41 bỏ đơn hủy | thao tác 1 kiểu str | dồn đơn MOI lên đầu giữ nguyên thứ tự rồi cắt đuôi, in đã bỏ k đơn hủy còn n đơn | danh sách rỗng hoặc không có đơn HUY vẫn chạy bình thường trả về bỏ 0 đơn, 200000 đơn bỏ 100000 đơn xong dưới 2 giây |
| 42 gộp đơn trùng liền nhau | thao tác 2 kiểu str | giữ đơn đầu mỗi nhóm liền nhau cùng mã, in đã gộp k đơn trùng còn n đơn | danh sách rỗng hoặc 1 đơn bỏ 0 đơn, dạng A B A không liền nhau nên không gộp |
| 43 đảo thứ tự | thao tác 3 kiểu str | đảo tại chỗ bằng hai chỉ số đầu cuối, in đã đảo thứ tự danh sách | danh sách rỗng hoặc 1 đơn giữ nguyên không lỗi |
| 4 menu phụ sai | chuỗi khác 1 2 3 | không thực hiện thao tác dọn | in lựa chọn không hợp lệ và quay lại menu chính |
| 5 thoát | lựa chọn 5 kiểu str | in đã chốt danh sách đơn tạm biệt và dừng vòng lặp | không áp dụng |
| menu chính sai | chuỗi khác 1 đến 5 | không có | in lựa chọn không hợp lệ vui lòng nhập số từ 1 đến 5 và lặp lại menu |

## 2 luồng chương trình

- bước 1 khởi tạo danh sách đơn mẫu từ hàm make_orders
- bước 2 lặp vô hạn: in menu chính gồm 5 lựa chọn và đọc chuỗi lựa chọn từ người dùng
- bước 3 nếu chọn 1: nếu danh sách rỗng in chưa có đơn nào, ngược lại duyệt từ 1 đến n in từng đơn và dòng tổng n đơn
- bước 4 nếu chọn 2: đọc mã đơn và chuỗi số tiền, gọi add_order để chuẩn hóa chữ hoa và kiểm tra PC kèm 4 chữ số cùng số nguyên dương, hợp lệ thì thêm cuối danh sách, nếu lỗi ValueError thì bắt và in thông báo lỗi rồi quay lại menu
- bước 5 nếu chọn 3: đọc mã đơn, gọi cancel_order duyệt toàn bộ danh sách đổi trạng thái MOI sang HUY cho mã khớp, nếu số đơn hủy bằng 0 thì ném ValueError và chương trình bắt in thông báo lỗi
- bước 6 nếu chọn 4: in menu phụ gồm 3 thao tác, chọn 1 gọi drop_cancelled, chọn 2 gọi merge_duplicates, chọn 3 gọi reverse_in_place, chọn khác thì báo lựa chọn không hợp lệ
- bước 7 nếu chọn 5: in lời chào kết thúc và thoát vòng lặp
- bước 8 nếu nhập ngoài 1 đến 5: in nhắc nhập từ 1 đến 5 và tiếp tục vòng lặp

## 3 chạy tay compact

danh sách đầu: PC1001 MOI, PC1002 HUY, PC1003 MOI, PC1003 MOI, PC1004 HUY, PC1005 MOI, PC1005 MOI, PC1005 MOI, PC1006 MOI

| chỉ số đọc | chỉ số ghi | danh sách mã sau bước | số lần gán |
|---|---|---|---|
| 0 | 1 | PC1001 PC1002 PC1003 PC1003 PC1004 PC1005 PC1005 PC1005 PC1006 | 0 |
| 1 | 1 | PC1001 PC1002 PC1003 PC1003 PC1004 PC1005 PC1005 PC1005 PC1006 | 0 |
| 2 | 2 | PC1001 PC1003 PC1002 PC1003 PC1004 PC1005 PC1005 PC1005 PC1006 | 2 |
| 3 | 3 | PC1001 PC1003 PC1003 PC1002 PC1004 PC1005 PC1005 PC1005 PC1006 | 4 |
| 4 | 3 | PC1001 PC1003 PC1003 PC1002 PC1004 PC1005 PC1005 PC1005 PC1006 | 4 |
| 5 | 4 | PC1001 PC1003 PC1003 PC1005 PC1004 PC1002 PC1005 PC1005 PC1006 | 6 |
| 6 | 5 | PC1001 PC1003 PC1003 PC1005 PC1005 PC1002 PC1004 PC1005 PC1006 | 8 |
| 7 | 6 | PC1001 PC1003 PC1003 PC1005 PC1005 PC1005 PC1004 PC1002 PC1006 | 10 |
| 8 | 7 | PC1001 PC1003 PC1003 PC1005 PC1005 PC1005 PC1006 PC1002 PC1004 | 12 |

kết quả sau compact: giữ 7 đơn MOI ở đầu đúng thứ tự nhận, 2 đơn HUY ở cuối, tổng số lần gán phần tử vào list là 12

## 4 remove trong vòng lặp và dồn tại chỗ

| cách | số phần tử bị dịch | big o |
|---|---|---|
| remove trong vòng lặp | mỗi lần xóa 1 đơn hủy phải dịch trái toàn bộ phần sau, với k đơn hủy trên n đơn số lượt dịch cỡ n nhân k | O n^2 |
| dồn tại chỗ | chỉ duyệt 1 lượt và hoán đổi trực tiếp từng cặp, không dịch đuôi trong vòng lặp, tối đa 2n lần gán | O n |

vì sao del orders[k:] ở cuối chỉ chạy một lần là chấp nhận được: khi cắt bỏ đoạn đuôi từ chỉ số k đến hết danh sách thì không có phần tử nào nằm phía sau đoạn bị xóa nên không phát sinh dịch chuyển phần tử, thao tác chỉ giải phóng các phần tử dư ở cuối và cập nhật độ dài danh sách đúng một lần sau khi vòng lặp kết thúc nên tổng độ phức tạp vẫn giữ ở mức tuyến tính O n
