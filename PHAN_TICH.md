# Phân tích và thiết kế tra bưu gửi VNPost

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả | Trường hợp lỗi |
|---|---|---|---|
| Xem kho | Không có | In vị trí và số hiệu theo thứ tự tăng | Kho rỗng không có dòng số hiệu |
| Nhận | Số hiệu dạng chuỗi | Trả mã viết hoa và vị trí, in `Đã nhận <mã> ở vị trí <i>` | Sai dạng hoặc đã có mã |
| Phát xong | Số hiệu dạng chuỗi | Trả mã, in `Đã phát <mã>` | Sai dạng hoặc không có mã |
| Kiểm tra hàng loạt | Chuỗi mã cách nhau bằng dấu phẩy hoặc khoảng trắng | Trả hai list có và không có, in số lượng và các mã thiếu | Rỗng báo chưa nhập; một mã sai làm cả lượt báo lỗi |
| Đo | Kích thước và số lượt tra, có giá trị mặc định | Danh sách bộ số gồm n, thời gian list, set và kích thước hai cấu trúc | Số đo phụ thuộc máy |
| Thoát | Chọn 6 | In số bưu gửi còn lại rồi dừng | Lựa chọn khác được báo không hợp lệ |

`check_code(text)` bỏ khoảng trắng hai đầu, viết hoa và kiểm tra EE + 9 chữ số + VN. Sai dạng báo `Số hiệu phải có dạng EE, 9 chữ số, VN`. Menu thêm tiền tố `Lỗi: ` cho thông báo lỗi. `has_list` và `has_set` nhận mã và trả bool.

## 2. Luồng chương trình

1. Tạo Tracker từ dữ liệu mẫu và in menu.
2. Đọc lựa chọn, gọi phương thức tương ứng.
3. Với nhận hoặc phát, cập nhật cả list và set khi mã hợp lệ và thao tác được phép.
4. Với hàng loạt, kiểm tra dạng tất cả mã trước khi tra, giữ thứ tự nhập trong từng nhóm kết quả.
5. In kết quả hoặc thông báo lỗi rồi quay lại menu. Chọn 6 thì thoát.

## 3. has_list và deliver

### has_list

1. Chuẩn hóa và kiểm tra mã.
2. Dùng `bisect_left` tìm vị trí chèn trong list đã xếp.
3. Nếu vị trí nhỏ hơn độ dài list và phần tử tại đó bằng mã thì trả True. Các trường hợp khác trả False.

### deliver

1. Kiểm tra và chuẩn hóa mã.
2. Tìm vị trí bằng `bisect_left`.
3. Nếu vị trí ngoài list hoặc mã tại vị trí khác mã cần phát thì báo `Không có số hiệu: <mã>`.
4. Xóa phần tử tại vị trí đó và xóa mã khỏi set. Trả mã đã phát.

Chạy tay với list mẫu 8 mã, mỗi ví dụ bắt đầu từ kho mẫu.

| Mã | Các vị trí giữa được xét | Vị trí chèn | Kết quả |
|---|---|---:|---|
| EE100200410VN | 4, 2, 3 | 4 | Có mã, phát xong xóa vị trí 4 |
| EE100200999VN | 4, 6, 7 | 8 | Không có, không xóa gì |

## 4. Số đo và Big-O

Python 3.14.4, Windows 11, Intel64 Family 6 Model 186 Stepping 2. Dùng `timeit` đo 20.000 lượt tra cùng một danh sách truy vấn, tạo dữ liệu trước khi đo. Thời gian gồm kiểm tra dạng mã trong cả hai cách. `sys.getsizeof` đo kích thước nông của list và set, chưa tính các chuỗi dùng chung.

| n | List nhị phân (ms) | Set (ms) | List (KB) | Set (KB) |
|---:|---:|---:|---:|---:|
| 100.000 | 35,67 | 19,96 | 781,30 | 4.096,21 |
| 200.000 | 43,82 | 23,84 | 1.562,55 | 8.192,21 |
| 400.000 | 33,87 | 18,85 | 3.125,05 | 16.384,21 |

Thời gian thay đổi theo tải máy và dữ liệu truy vấn. List luôn cần dịch phần tử khi chèn hoặc xóa ở giữa.

| Thao tác | List đã xếp | Set |
|---|---|---|
| Tra | O(log n) | Trung bình O(1), xấu nhất O(n) |
| Nhận | Tìm vị trí O(log n), chèn O(n) | Trung bình O(1) |
| Phát xong | Tìm O(log n), xóa O(n) | Trung bình O(1) |

Tracker giữ cả hai nên nhận và phát vẫn tốn O(n) do thao tác với list.

## 5. Chọn list hay set

Set phù hợp khi cần tra nhiều lần và có đủ bộ nhớ. List đã xếp hữu ích khi cần in theo thứ tự, tìm mã kế tiếp hoặc tiết kiệm bộ nhớ của cấu trúc chứa mã. Bưu cục nên dùng set cho tra nhanh và giữ list khi cần xem kho theo thứ tự, đồng thời cập nhật cả hai sau mỗi lần nhận hoặc phát.
