# Phân tích và thiết kế: lịch sử "Nghe gần đây"

## 1. Input / Output

| Chức năng | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
| --- | --- | --- | --- |
| `record(code, title)` | `code`: `str`, `title`: `str` | Ghi bài mới vào đầu lịch sử: `"Đã ghi: <MÃ> - <TÊN>"`; nếu đã có ở giữa/cuối thì đưa lên đầu: `"Đã đưa lên đầu: <MÃ> - <TÊN>"` | **Bẫy 1 (chuẩn hóa):** `code.strip().upper()`, `title.strip()` (vd `"  zm002 "`, `" Mưa đêm "` → `"ZM002 - Mưa đêm"`). **Bẫy 2 (nghe lại bài cũ):** không tạo node trùng, cập nhật chuỗi và đưa lên đầu. **Bẫy 3 (đã ở đầu):** giữ nguyên danh sách, trả `"Bài <MÃ> đang ở đầu lịch sử."`. **Bẫy 4 (vượt `limit`):** bỏ node `tail` cũ nhất rồi chèn bài mới lên đầu, trả `"Đã ghi: <MÃ> - <TÊN> (bỏ bài cũ nhất: <CŨ>)"` |
| `remove_song(code)` | `code`: `str` | Xóa node có mã tương ứng (sau `strip().upper()`): `"Đã xóa khỏi lịch sử: <MÃ> - <TÊN>"` | Không tìm thấy hoặc lịch sử rỗng → `"Không tìm thấy bài <MÃ> trong lịch sử."`. **Bẫy 5 (xóa đầu/cuối/node duy nhất):** cập nhật đúng `head`, `tail`, `size`, đảm bảo `head.prev is None` và `tail.next is None` (khi rỗng cả `head` và `tail` đều là `None`) |
| `to_lines()` | Không có | `list[str]` đánh số từ `1` theo thứ tự từ `head` qua `next` (mới nhất trước): `["1. ...", "2. ..."]` | Lịch sử rỗng → `["Chưa có lịch sử nghe."]` |
| `to_lines_oldest_first()` | Không có | `list[str]` đánh số từ `1` theo thứ tự từ `tail` qua `prev` (cũ nhất trước): `["1. ...", "2. ..."]` | Lịch sử rỗng → `["Chưa có lịch sử nghe."]` |

## 2. Giải pháp

Cách tổ chức mã để không lặp các đoạn sửa liên kết: tách ba phương thức hỗ trợ dùng chung trong `RecentHistory`:
- `_find_by_code(code)`: duyệt từ `head` theo `next` để tìm node có phần mã (`value.split(" - ", 1)[0]`) khớp `code`.
- `_detach(node)`: gỡ một node bất kỳ khỏi danh sách liên kết đôi (xử lý đủ 4 trường hợp đầu / giữa / cuối / duy nhất), ngắt `node.prev = node.next = None` và giảm `size -= 1`. Cả `record` (khi đưa bài cũ lên đầu hoặc khi bỏ bài `tail` vượt `limit`) lẫn `remove_song` đều gọi `_detach`.
- `_add_first_node(node)`: chèn một node vào `head` (cập nhật `head.prev` cũ hoặc `tail` nếu danh sách đang rỗng) và tăng `size += 1`.

Hình vẽ bốn trường hợp gỡ node và các liên kết phải sửa:

```text
1. Node ở đầu (X = head, có B sau):
   head -> [X] <-> [B] ...   ===>   head -> [B] (B.prev = None)

2. Node ở giữa (có A trước, B sau):
   ... [A] <-> [X] <-> [B] ... ===> ... [A] <-> [B] (A.next = B, B.prev = A)

3. Node ở cuối (có A trước, X = tail):
   ... [A] <-> [X] <- tail   ===>   [A] <- tail (A.next = None)

4. Node duy nhất (X = head = tail):
   head -> [X] <- tail       ===>   head = None, tail = None
```

| Trường hợp | Liên kết phải sửa |
| --- | --- |
| Node ở đầu | `self.head = node.next`, và nếu `node.next` tồn tại thì `node.next.prev = None` (rồi xóa `node.prev = node.next = None`, `size -= 1`) |
| Node ở giữa | `node.prev.next = node.next` và `node.next.prev = node.prev` (rồi xóa `node.prev = node.next = None`, `size -= 1`) |
| Node ở cuối | `self.tail = node.prev`, và nếu `node.prev` tồn tại thì `node.prev.next = None` (rồi xóa `node.prev = node.next = None`, `size -= 1`) |
| Node duy nhất | `node.prev` và `node.next` đều là `None` nên cả hai nhánh `else` kích hoạt: `self.head = None` và `self.tail = None`, `size` về `0` |

## 3. Mã giả của record (đủ bốn nhánh)

```text
HÀM record(code, title):
    code ← chuẩn hóa(code).viết_hoa()
    title ← chuẩn hóa(title)
    entry ← code + " - " + title

    existing ← _find_by_code(code)
    NẾU existing ≠ None:
        NẾU existing == head:                       # Nhánh 1: bài đã ở đầu
            TRẢ VỀ "Bài " + code + " đang ở đầu lịch sử."
        _detach(existing)                           # Nhánh 2: bài cũ ở giữa/cuối
        existing.value ← entry
        _add_first_node(existing)
        TRẢ VỀ "Đã đưa lên đầu: " + entry

    NẾU size < limit:                               # Nhánh 3: bài mới, chưa đầy
        _add_first_node(Node(entry))
        TRẢ VỀ "Đã ghi: " + entry

    oldest ← tail                                   # Nhánh 4: bài mới, đầy giới hạn
    NẾU oldest ≠ None:
        _detach(oldest)
    _add_first_node(Node(entry))
    TRẢ VỀ "Đã ghi: " + entry + " (bỏ bài cũ nhất: " + oldest.value + ")"
```

## 4. Big-O thời gian (n là số bài trong lịch sử)

| Chức năng | Big-O | Lý do |
| --- | --- | --- |
| `record` | $O(n)$ | Phải gọi `_find_by_code(code)` duyệt tối đa $n$ node từ `head` để kiểm tra bài đã tồn tại hay chưa; các thao tác cập nhật liên kết còn lại đều là $O(1)$ |
| `remove_song` | $O(n)$ | Gọi `_find_by_code(code)` duyệt tối đa $n$ node để tìm node cần xóa; thao tác `_detach(node)` chỉ sửa tối đa 4 con trỏ nên tốn $O(1)$ |
| `to_lines` | $O(n)$ | Duyệt đúng 1 lượt qua tất cả $n$ node từ `head` theo `next` để tạo danh sách kết quả |
| `to_lines_oldest_first` | $O(n)$ | Duyệt đúng 1 lượt qua tất cả $n$ node từ `tail` theo `prev` (không cần đảo ngược list phụ) |

Trong `record`: bước $O(n)$ là tìm kiếm tuyến tính `_find_by_code(code)` từ `head` để kiểm tra trùng mã; bước $O(1)$ là gỡ node (`_detach`) — gồm cả gỡ bài cũ ở giữa/cuối lẫn gỡ `tail` khi vượt `limit` — và chèn node lên đầu (`_add_first_node`).
