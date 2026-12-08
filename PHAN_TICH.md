
# PHÂN TÍCH BÀI 4 – LỊCH TRỰC GRABBIKE

## 1. Lỗi make_board

Mã cũ:
```python
return [[]] * days
```

Khi gọi make_board(3), list ngoài có 3 ô nhưng cả 3 ô cùng tham chiếu đến 1 list con.

Sơ đồ:
```text
board
  |
  +----> [0] ----+
  +----> [1] ----+----> list con chung []
  +----> [2] ----+
```

Kiểm tra:
```python
board = make_board(3)
print(board[0] is board[1])
```
Kết quả mã cũ: True.

Cách sửa:
```python
return [[] for _ in range(days)]
```

Sau khi sửa, mỗi ngày có một list riêng.
Kết quả kiểm tra: False.

## 2. Lỗi remove_absent

Danh sách ban đầu:
```python
["An", "Bình", "Chi", "Dũng", "Em"]
```

Danh sách vắng:
```python
["Bình", "Chi"]
```

Diễn biến mã cũ:

| Lượt | Chỉ số | Tên đang xét | Danh sách sau lượt |
|---|---|---|---|
| 1 | 0 | An | An, Bình, Chi, Dũng, Em |
| 2 | 1 | Bình | An, Chi, Dũng, Em |
| 3 | 2 | Dũng | An, Chi, Dũng, Em |
| 4 | 3 | Em | An, Chi, Dũng, Em |

Chi bị bỏ qua vì sau khi xóa Bình, Chi dịch từ vị trí 2 sang vị trí 1 nhưng vòng lặp tiếp tục sang vị trí kế tiếp.

Với danh sách ["An", "An", "Bình", "An"] và vắng ["An"], kết quả mã cũ là:
```python
["An", "Bình"]
```

## 3. Cách sửa

Sử dụng set để kiểm tra tên vắng và list comprehension để lọc:

```python
absent_set = set(absent)
drivers[:] = [name for name in drivers if name not in absent_set]
```

Sử dụng drivers[:] giúp thay đổi nội dung list gốc, không tạo list mới để thay thế biến.

Kiểm tra:
```python
drivers = ["An", "Bình", "Chi"]
old = drivers

remove_absent(drivers, ["Bình"])

print(old is drivers)
```

Kết quả: True.

Độ phức tạp:
- Thời gian: O(n + m), với n là số tài xế và m là số tên vắng.
- Bộ nhớ phụ: O(n + m) trong trường hợp tổng quát.

## 4. Các bộ dữ liệu kiểm thử

| Trường hợp | Đầu vào | Kết quả mong đợi |
|---|---|---|
| Hai người vắng liền nhau | An, Bình, Chi, Dũng, Em; vắng Bình, Chi | An, Dũng, Em |
| Tên trùng nhiều lần | An, An, Bình, An; vắng An | Bình |
| Không ai vắng | An, Bình; vắng rỗng | An, Bình |
| Cả danh sách vắng | An, Bình; vắng An, Bình | Danh sách rỗng |

## 5. Kết luận

Đã sửa hai lỗi:
- make_board tạo list con riêng cho từng ngày.
- remove_absent xóa đúng tất cả tài xế vắng và giữ nguyên list gốc.

Các hàm giữ nguyên tên và tham số theo yêu cầu.

