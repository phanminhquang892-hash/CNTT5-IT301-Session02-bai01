# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (3 cách xem) | Cách xem và k (số nguyên dương) | Toàn bộ và tổng số khách, k người đầu hoặc cuối | k sai báo lỗi số hành khách phải là số nguyên dương, k quá lớn thì in tất cả |
| 2 | Mã, tên (chuỗi), hành lý (số nguyên) | Mã và vị trí check-in từ 1 | Báo lỗi mã sai, mã trùng, tên trống hoặc hành lý ngoài 0–40 kg hay không nguyên |
| 3 (2 cách tìm) | Cách tìm và mã (chuỗi) | Thông tin khách hoặc không có mã, số lần so sánh | Báo lỗi mã sai định dạng |
| 4 | Danh sách khách (list) | Tổng kg và số khách vượt 20 kg | Danh sách rỗng cho tổng 0 và số khách vượt 0 |
| Menu chính, menu phụ | Lựa chọn (chuỗi) | Chạy chức năng đã chọn, chọn 5 ở menu chính thì thoát | Báo lựa chọn không hợp lệ và quay lại menu chính |

## 2. Luồng chương trình

- Tạo danh sách mẫu rồi in menu chính
- Nhập lựa chọn và chạy chức năng tương ứng
- Kiểm tra dữ liệu, nếu sai thì báo lỗi và giữ nguyên danh sách
- Check-in hợp lệ thì chèn đúng vị trí, kể cả đầu hoặc cuối danh sách
- Quay lại menu chính, chọn 5 thì thoát

## 3. Số lần so sánh của hai cách tìm

| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---|---|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

Dừng sớm có lợi khi không có mã cần tìm và gặp mã lớn hơn trước cuối danh sách

Khi tìm thấy mã hoặc mã lớn hơn tất cả các mã trong danh sách thì hai cách có số bước bằng nhau

Cả hai có độ phức tạp xấu nhất O(n)

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê

Tìm vị trí mất tối đa n lần xét, chèn vào list có thể phải dịch tối đa n phần tử nên tổng thời gian là O(n)

Thống kê chỉ duyệt một lần và dùng hai biến đếm, không tạo list phụ nên thời gian O(n), bộ nhớ phụ O(1)
