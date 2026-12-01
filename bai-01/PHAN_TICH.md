# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Danh sách hôm nay có 4 đơn nên `len(orders) - 1` bằng 3. Với điều kiện `i < 3`, biến `i` chỉ chạy các giá trị `0, 1, 2`.

Đơn ở vị trí cuối (`i = 3`, mã `DH1004`) không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | DH0901 (Đã giao) | Không khớp mã, tăng checked và i lên 1 |
| 2 | 1 | 1 | DH0902 (Đã hủy) | Gặp continue nên quay lại đầu vòng lặp, i và checked không tăng |
| 3 | 1 | 1 | DH0902 (Đã hủy) | Vẫn xét lại DH0902, i và checked vẫn là 1 |

Từ lượt 2 trở đi giá trị của `i` không thay đổi nữa (luôn bằng 1).

Vì sao vòng lặp không dừng: Khi gặp đơn `DH0902` có trạng thái "Đã hủy", lệnh `continue` nhảy thẳng lên đầu vòng lặp và bỏ qua dòng `i += 1`. Do `i` luôn bằng 1 nên điều kiện `i < 2` luôn đúng, vòng lặp chạy mãi không dừng.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng lệnh làm bỏ qua `i += 1` là lệnh `continue` nằm trong `if orders[i]["status"] == "Đã hủy":`.

Viết lại phần thân vòng lặp:

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] == "Đã hủy":
        i += 1
        continue
    if orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

Trong code hiện tại thì không, vì đoạn kiểm tra đơn "Đã hủy" và lệnh `continue` đặt trước dòng `checked += 1`. Khi gặp đơn đã hủy thì vòng lặp bỏ qua luôn nên không cộng vào `checked`.

## 5. Tra mã DH0902 phải trả về gì

Tra mã `DH0902` phải trả về `(None, 3)`.

Không được trả về vị trí `1` vì đơn `DH0902` có trạng thái "Đã hủy", mà đề quy định đơn đã hủy coi như không có. Hàm bỏ qua đơn này nhưng vẫn tính là đã xét, duyệt hết cả 3 đơn rồi trả về `(None, 3)`.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

- Trường hợp tốt nhất: xét 1 đơn (khi đơn cần tìm nằm ngay ở đầu danh sách và không bị hủy).
- Trường hợp xấu nhất: xét n đơn. Xảy ra khi đơn cần tìm nằm ở cuối danh sách, mã không có trong danh sách, hoặc mã cần tìm là đơn đã hủy nên phải duyệt hết n đơn.

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `find_order(today, "DH1004")` | `(3, 4)` | `(3, 4)` |
| Mã không có | `find_order(today, "DH9999")` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `find_order([], "DH1001")` | `(None, 0)` | `(None, 0)` |
