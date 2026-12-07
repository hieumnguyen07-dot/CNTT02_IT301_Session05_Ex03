# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | Nội dung hàng sau thao tác | Kết quả trả về |
| --- | --- | --- |
| join YC01, YC02, YC03, YC04 | \['YC01', 'YC02', 'YC03', 'YC04'\] | None (sau mỗi lần gọi join) |
| serve() lần 1 | \['YC01', 'YC02', 'YC03'\] | 'YC04' |
| serve() lần 2 | \['YC01', 'YC02'\] | 'YC03' |
| position("YC04") | \['YC01', 'YC02'\] | Lỗi ValueError: 'YC04' is not in list |

Các thao tác sau dòng gây lỗi không được thực thi: position("YC09"), cancel("YC03"), cancel("YC09"), và lượt serve() / size() cuối cùng.

Thao tác làm sai thứ tự: Phương thức serve() đang gọi self.\_items.pop() không có tham số, khiến chương trình lấy và xóa phần tử ở cuối danh sách (người đặt sau cùng được phục vụ trước - LIFO) thay vì lấy ở đầu danh sách (ai đặt trước được phục vụ trước - FIFO).

## 2. serve đúng; Big-O; hàng 300 và 200.000 người

* Cách viết lại serve() theo quy định: Kiểm tra nếu danh sách rỗng thì trả về None; nếu không rỗng thì gọi self.\_items.pop(0) để lấy và xóa phần tử đầu tiên.
* Độ phức tạp Big-O: Thao tác self.\_items.pop(0) có độ phức tạp $O(n)$ (với $n$ là số phần tử hiện có trong hàng) vì sau khi lấy phần tử ở chỉ số 0, Python phải dồn $n - 1$ tham chiếu còn lại sang trái một vị trí. (Trường hợp hàng rỗng trả về None tốn $O(1)$).
* Với hàng 300 người: Mỗi lần gọi serve() tối đa phải dồn khoảng 299 tham chiếu. Ở quy mô vài trăm khách giờ cao điểm, thao tác này thực hiện rất nhanh và khó gây trễ đáng kể cho màn hình quầy.
* Với hàng 200.000 người: Mỗi lần gọi serve() có thể phải dồn tới gần 200.000 tham chiếu. Nếu phục vụ liên tục nhiều lượt, tổng chi phí tăng lên nhanh chóng theo cấp số nhân (hàng chục triệu lượt dịch chuyển), dễ làm chậm phản hồi của hệ thống. (Trong thực tế, nếu cần tối ưu serve() về $O(1)$ cho hàng đợi lớn, có thể cân nhắc collections.deque với popleft()).

## 3. position: vì sao nhỏ hơn một; mã không có

* Vì sao trả về số nhỏ hơn thực tế một đơn vị: Phương thức list.index(code) trả về chỉ số (index) đếm từ 0 (người đứng đầu có chỉ số 0), trong khi số thứ tự hiển thị cho hành khách đếm từ 1 (người đứng đầu là 1). Vì vậy kết quả của index luôn nhỏ hơn số thứ tự thực tế 1 đơn vị nếu không cộng thêm 1.
* Khi mã không có trong hàng: self.\_items.index(code) sẽ ném ra ngoại lệ ValueError gây lỗi chương trình nếu không kiểm tra sự tồn tại trước, thay vì trả về None.

## 4. cancel

* cancel báo lỗi khi nào: self.\_items.remove(code) báo lỗi ValueError khi code không có trong danh sách hiện tại — bao gồm mã chưa từng vào hàng, mã đã bị hủy trước đó, hoặc mã đã được phục vụ (đã bị xóa khỏi hàng) nhưng khách vẫn bấm hủy.
* Cách sửa để trả False: Kiểm tra trước xem code có nằm trong danh sách không (hoặc bắt ngoại lệ ValueError). Nếu không có thì trả về False; nếu có thì xóa phần tử đó và trả về True.

## 5. Số phần tử phải xét trong trường hợp xấu nhất

Gọi $n$ là số phần tử hiện có trong hàng:

* position(code) bản sửa: Trong trường hợp xấu nhất (code đứng cuối hàng hoặc không có trong hàng), phải xét tối đa $n$ phần tử.
* cancel(code) bản sửa: Trong trường hợp xấu nhất (code đứng cuối hàng hoặc không có trong hàng), phải xét tối đa $n$ phần tử.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| Hàng rỗng (chưa gọi join) | serve() -> None, size() -> 0, position("YC01") -> None, cancel("YC01") -> False | Đạt: serve() trả None, size() bằng 0, position("YC01") trả None, cancel("YC01") trả False |
| Hủy mã không có (hàng YC01, YC02; gọi cancel("YC09")) | cancel("YC09") -> False, size() -> 2, hàng giữ nguyên YC01, YC02 | Đạt: cancel("YC09") trả False, size() bằng 2, hàng giữ nguyên |
| Mã đứng đầu (hàng YC01, YC02, YC03; gọi cancel("YC01")) | cancel("YC01") -> True, serve() tiếp theo -> "YC02", size() -> 1 | Đạt: cancel("YC01") trả True, serve() tiếp theo trả "YC02" |
| Mã đứng cuối (hàng YC01, YC02, YC03; gọi cancel("YC03")) | cancel("YC03") -> True, position("YC02") -> 2, size() -> 2 | Đạt: cancel("YC03") trả True, position("YC02") bằng 2, size() bằng 2 |
