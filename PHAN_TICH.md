# PHÂN TÍCH LỖI – Bài 6: Hàng chờ đóng gói ở kho Tiki (chuỗi nút)

## 1. Chuỗi nút sau 3 lần enqueue của mã cũ

Mã cũ chỉ gán `tail = node` khi hàng rỗng; nhánh `else` chỉ nối `tail.next = node` mà **không dời tail**.

| Lần | Thao tác | Kết quả |
|---|---|---|
| 1 | enqueue TK101 | tail is None → head = tail = TK101 |
| 2 | enqueue TK102 | `tail.next = TK102` → TK101 → TK102, **tail vẫn là TK101** |
| 3 | enqueue TK103 | `tail.next = TK103` → **ghi đè** TK101.next |

Kết quả cuối:

```
head ─► [TK101] ─► [TK103] ─► None
tail ─► [TK101]            (tail kẹt ở nút đầu)

[TK102] ─► [TK103]         (nút mồ côi, không còn nút nào trỏ tới)
```

- head trỏ TK101, tail cũng trỏ TK101.
- Nút TK102 nằm ngoài chuỗi: nó vẫn trỏ tới TK103 nhưng không có nút nào trỏ tới nó.
- **TK102 mất** vì tail không dời, lần enqueue thứ 3 ghi đè `next` của TK101 (đang là TK102) thành TK103. `_size` vẫn tăng lên 3 nên size báo 3 trong khi chuỗi chỉ có 2 nút. Vì vậy lần dequeue thứ 3 gặp head = None và báo "hàng đợi rỗng" dù size còn 1.

## 2. Sửa enqueue và lỗi peek

```python
def enqueue(self, order):
    node = Node(order)
    if self.tail is None:      # hàng rỗng
        self.head = node
    else:                      # gắn sau tail
        self.tail.next = node
    self.tail = node           # cả 2 trường hợp tail đều trỏ nút mới
    self._size += 1
```

Sau khi sửa, `peek()` trả sai vì nó đang `return self.tail.value`. tail là **cuối hàng** (đơn vừa vào), còn đơn tiếp theo được đóng gói nằm ở **head**. Với TK101, TK102, TK103 nó trả TK103 thay vì TK101.

```python
def peek(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    return self.head.value
```

## 3. Chạy tay "hàng rỗng rồi thêm 2 đơn" (đã sửa enqueue, peek, chưa sửa dequeue)

Chuỗi trước khi đóng gói: head → TK101 → TK102 → TK103, tail → TK103.

- Sau dequeue lấy TK103 (lần thứ 3): `head = head.next = None`. Nhưng **tail vẫn trỏ TK103** (nút đã bị lấy ra).
- enqueue TK104: `tail is None` là **False** nên đi nhánh else, `tail.next = TK104`: TK104 bị gắn vào sau nút TK103 **đã bị lấy ra**, nằm ngoài hàng. Rồi tail = TK104.
- Kết quả: head vẫn None, tail → TK104. enqueue TK105 gắn tiếp sau TK104, cũng ngoài hàng.
- dequeue thấy head is None → báo "hàng đợi rỗng", dù size = 2. Đơn mới không đóng gói được.

## 4. Sửa dequeue và lý do enqueue dựa vào `tail is None`

```python
def dequeue(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    value = self.head.value
    self.head = self.head.next
    if self.head is None:      # vừa lấy nút cuối cùng
        self.tail = None
    self._size -= 1
    return value
```

enqueue dùng `tail is None` để nhận biết hàng rỗng vì ta giữ quy ước (bất biến): **head là None khi và chỉ khi tail là None**. Hàng rỗng thì cả hai là None; hàng có đơn thì cả hai khác None. Muốn gắn nút mới ta cần `tail.next`, nên kiểm tra đúng cái sắp dùng (tail) là hợp lý. Nếu dequeue quên đưa tail về None thì quy ước vỡ: tail còn trỏ nút cũ, enqueue tưởng hàng chưa rỗng và gắn nút vào chuỗi đã bị bỏ đi (lỗi ở mục 3).

## 5. Big-O

| Thao tác | Độ phức tạp | Lý do |
|---|---|---|
| enqueue | O(1) | Có tail nên gắn thẳng sau tail |
| dequeue | O(1) | Chỉ đổi head sang `head.next` |
| peek | O(1) | Đọc `head.value` |
| size | O(1) | Trả về biến đếm `_size` |

Nếu **không có tail**, enqueue phải duyệt từ head đến nút cuối rồi mới gắn: **O(n)** với n là số đơn đang chờ.

## 6. Bốn bộ dữ liệu thử

| # | Tình huống | Thao tác | Kết quả mong đợi |
|---|---|---|---|
| 1 | Hàng 1 đơn | enqueue "A"; peek; dequeue | peek = "A", size = 1; dequeue = "A", size = 0; head và tail đều None |
| 2 | Lấy hết rồi thêm lại | enqueue "A"; dequeue; enqueue "X", "Y"; dequeue 2 lần | Lần lượt "X", "Y"; size = 0 |
| 3 | peek khi rỗng | hàng mới tạo; peek (và dequeue) | Cả hai báo `IndexError("hàng đợi rỗng")` |
| 4 | Thêm xen kẽ lấy | enqueue "A", "B"; dequeue; enqueue "C"; dequeue 2 lần | "A", rồi "B", "C"; size = 0 |

## 7. Vì sao test kiểm tra `q.tail is None` ngay sau khi lấy hết

Khi lấy nút cuối, giá trị dequeue trả về vẫn đúng (lấy từ `head.value`), nên chỉ kiểm tra kết quả trả về thì **không phát hiện được lỗi quên reset tail**. Lỗi chỉ lộ ra ở lần enqueue sau đó, khi đơn mới bị gắn vào nút đã bỏ. Dòng `assert q.tail is None` kiểm tra trực tiếp quy ước "hàng rỗng thì tail là None" ngay tại thời điểm xảy ra lỗi, nên bắt lỗi sớm và chỉ rõ nguyên nhân.

## Kết quả sau khi sửa

```
Đầu hàng: TK101 | số đơn: 3
Đóng gói: TK101 TK102 TK103
Sau khi hàng rỗng, thêm 2 đơn: TK104 TK105 | còn: 0
```

`pytest -q`: 4 passed.
