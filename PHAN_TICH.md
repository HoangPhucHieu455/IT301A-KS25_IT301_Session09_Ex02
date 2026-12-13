# Phân tích lỗi: kiểm tra dấu ngoặc trong mẫu tin nhắn

## 1. matches của mã hiện tại; viết lại

- **Mã hiện tại trả gì với `matches("{", "]")`?**
  - Biểu thức `open_ch in "([{" and close_ch in ")]}"` chỉ kiểm tra `open_ch` là một dấu mở bất kỳ và `close_ch` là một dấu đóng bất kỳ, chứ không kiểm tra chúng **cùng loại**. Vì `"{" in "([{"` là `True` và `"]" in ")]}"` cũng là `True`, `matches("{", "]")` trả về **`True`** (sai!).
- **Viết lại `matches` đúng:**
  ```python
  def matches(open_ch, close_ch):
      return (open_ch, close_ch) in (("(", ")"), ("[", "]"), ("{", "}"))
  ```

## 2. Chạy tay mẫu thiếu dấu đóng

Chạy tay `is_balanced("Đơn (dự kiến {ngay}")` trên mã hiện tại (chỉ ghi các bước gặp dấu ngoặc):

| Ký tự ngoặc gặp | Thao tác | Ngăn xếp (`stack`) sau ký tự |
|---|---|---|
| *(bắt đầu)* | Khởi tạo | `[]` |
| `'('` | `stack.append('(')` | `['(']` |
| `'{'` | `stack.append('{')` | `['(', '{']` |
| `'}'` | `top = stack.pop()` (`'{'`), khớp `'}'` | `['(']` |

- **Khi hết chuỗi:** Ngăn xếp vẫn còn sót **`['(']`** (dấu `'('` chưa được đóng), nhưng dòng cuối hàm lại viết cứng `return True` không kiểm tra ngăn xếp rỗng nên hàm trả về **`True`** (báo nhầm là hợp lệ).

## 3. Chạy tay mẫu đóng thừa; cách sửa

- Chạy tay `is_balanced("Hoàn tiền) cho đơn {ma_don}")`:
  - Các chữ cái `"Hoàn tiền"` không phải ngoặc nên `stack` vẫn rỗng `[]`.
  - Khi gặp ký tự `')'` đầu tiên, nhánh `elif ch in ")]}":` chạy ngay dòng **`top = stack.pop()`** trên `stack` đang rỗng, gây lỗi **`IndexError: pop from empty list`** làm công cụ dừng đột ngột.
- **Cách sửa:** Ngay trước lệnh `top = stack.pop()`, kiểm tra nếu ngăn xếp rỗng (`if not stack:`) thì trả về `False` ngay lập tức; và cuối hàm đổi `return True` thành `return len(stack) == 0`.

## 4. Ba kiểu sai và ba dòng xử lý

| Kiểu sai | Dòng xử lý trong hàm sau khi sửa |
|---|---|
| **Lệch cặp** (mở `{` nhưng đóng `]`) | `if not matches(top, ch): return False` |
| **Đóng thừa** (gặp `)` khi chưa có dấu mở tương ứng) | `if not stack: return False` *(ngay trước `stack.pop()`)* |
| **Mở thừa** (hết chuỗi vẫn còn dấu mở chưa đóng) | `return len(stack) == 0` *(ở cuối hàm sau vòng lặp)* |

## 5. Số lần push, pop; Big-O

Với mẫu tin nhắn dài $n$ ký tự:
- **Số lần `push` (`append`) nhiều nhất:** **$n$ lần** (khi cả $n$ ký tự đều là dấu mở, ví dụ `"(((((..."`).
- **Số lần `pop` nhiều nhất:** **$\lfloor n / 2 \rfloor$ lần** (vì mỗi lần `pop` thành công phải tiêu thụ một dấu mở đã `push` trước đó và chính ký tự hiện tại là dấu đóng, nên tổng số cặp `push`–`pop` tối đa là $n / 2$).
- **Độ phức tạp thời gian:** **$O(n)$** — duyệt qua tối đa $n$ ký tự, mỗi ký tự chỉ thực hiện kiểm tra và tối đa một lần `append` hoặc `pop` ở cuối `list` trong $O(1)$.
- **Độ phức tạp bộ nhớ phụ:** **$O(n)$** — trường hợp xấu nhất chuỗi toàn dấu mở làm ngăn xếp `stack` chứa $n$ ký tự.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `""` *(chuỗi rỗng)* | `True` | `True` |
| `"([)]"` *(đóng chéo thứ tự lồng nhau)* | `False` | `False` |
| `")("` *(đóng trước mở sau)* | `False` | `False` |
| `"({[ma_don]})"` *(ngoặc lồng sâu ba tầng đúng thứ tự)* | `True` | `True` |
| `"((({["` *(chuỗi chỉ có dấu mở)* | `False` | `False` |

## 7. Phản ví dụ cho cách "chỉ đếm số dấu mở và số dấu đóng"

Nếu chỉ đếm tổng số dấu mở bằng tổng số dấu đóng (thậm chí đếm riêng từng loại ngoặc), cách đó vẫn báo **sai** (cho là hợp lệ) trên các mẫu:
1. **`")("`** (1 dấu mở `'('`, 1 dấu đóng `')'` — số lượng bằng nhau nhưng đóng xuất hiện trước mở).
2. **`"([)]"`** (1 cặp `()` và 1 cặp `[]` — đủ số lượng từng loại nhưng đóng sai thứ tự lồng nhau LIFO).
3. **`"Mã {ma_giam] giảm"`** (1 dấu mở `'{'`, 1 dấu đóng `']'` — bằng tổng số lượng nhưng lệch loại ngoặc).
