# Phân tích và thiết kế: chế độ "Phát ngược"

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về | Danh sách gốc sau khi gọi | Trong các bẫy |
|---|---|---|---|---|
| `reversed_copy(playlist)` | Một đối tượng `Playlist` | Một đối tượng `Playlist` mới có thứ tự bài hát ngược lại | Giữ nguyên các node, thứ tự, `head`, `tail`, `size` | Danh sách rỗng trả về Playlist rỗng; một bài vẫn giữ nguyên; bản sao không dùng chung node với gốc |
| `reverse_in_place(playlist)` | Một đối tượng `Playlist` | `None` | Thứ tự node bị đảo trực tiếp; cập nhật `head`, `tail`, giữ nguyên `size` | Không tạo node mới; danh sách rỗng hoặc một bài không lỗi; đảo hai lần trở về thứ tự ban đầu; `tail.next` phải là `None` |

## 2. Giải pháp 1: Tạo bản đảo bằng cách chèn node mới vào đầu
**Ý tưởng:**
Duyệt danh sách gốc từ đầu đến cuối. Với mỗi node, tạo một node mới chứa cùng giá trị rồi nối node mới vào đầu danh sách kết quả. Vì mỗi node mới đều được thêm vào đầu nên thứ tự trong bản kết quả sẽ ngược với danh sách gốc.

**Hình minh họa:**

Danh sách gốc:

`ZM001 -> ZM002 -> ZM003 -> None`

Lần lượt xử lý:

- Xử lý ZM001: `ZM001 -> None`
- Xử lý ZM002: `ZM002 -> ZM001 -> None`
- Xử lý ZM003: `ZM003 -> ZM002 -> ZM001 -> None`

Kết quả
- Gốc: `ZM001 -> ZM002 -> ZM003 -> None`
- Bản đảo: `ZM003 -> ZM002 -> ZM001 -> None`

Hai danh sách sử dụng các node khác nhau.

**Mã giả:**
reversed_copy(playlist):
    tạo Playlist mới result
    current = playlist.head

    trong khi current khác None:
        tạo node mới chứa current.value
        node_mới.next = result.head
        result.head = node_mới

        nếu result.tail đang là None:
            result.tail = node_mới

        result.size tăng 1
        current = current.next

    trả về result


## 3. Giải pháp 2: Đảo trực tiếp các liên kết bằng ba con trỏ

**Ý tưởng:**

Duyệt danh sách bằng ba con trỏ `previous`, `current` và `next_node`. Mỗi vòng lặp lưu node phía sau trước, sau đó đổi hướng liên kết `current.next` về node phía trước. Cuối cùng cập nhật `head` và `tail`.

**Hình minh họa:**

Ban đầu:

`ZM001 -> ZM002 -> ZM003 -> None`

Sau vòng lặp thứ nhất:

`ZM001 -> None`

Phần chưa xử lý:

`ZM002 -> ZM003 -> None`

Sau vòng lặp thứ hai:

`ZM002 -> ZM001 -> None`

Phần chưa xử lý:

`ZM003 -> None`

Sau vòng lặp thứ ba:

`ZM003 -> ZM002 -> ZM001 -> None`

Kết quả:

- `head` trỏ đến ZM003.
- `tail` trỏ đến ZM001.
- `tail.next = None`.

**Mã giả:**

```text
reverse_in_place(playlist):
    previous = None
    current = playlist.head
    old_head = playlist.head

    trong khi current khác None:
        next_node = current.next
        current.next = previous
        previous = current
        current = next_node

    playlist.head = previous
    playlist.tail = old_head
```

## 4. So sánh

| Tiêu chí | Giải pháp 1: Tạo bản đảo | Giải pháp 2: Đảo tại chỗ |
|---|---|---|
| Thời gian (Big-O) | O(n) | O(n) |
| Bộ nhớ dùng thêm (Big-O) | O(n), tạo thêm n node | O(1), chỉ dùng một số biến con trỏ |
| Giữ nguyên danh sách gốc? | Có | Không |
| Dễ đọc, dễ bảo trì | Dễ hiểu, ít thao tác liên kết phức tạp | Cần chú ý thứ tự cập nhật ba con trỏ |
| Phù hợp với bối cảnh | Phù hợp nút "Xem trước" vì không làm thay đổi danh sách đang phát | Phù hợp nút "Áp dụng" vì đảo trực tiếp, tiết kiệm bộ nhớ |

**Giải pháp cho nút "Xem trước" và lý do:**

Chọn giải pháp 1. Nút này cần hiển thị thứ tự ngược để người nghe xem thử nhưng không được thay đổi danh sách đang sử dụng. Tạo các node mới giúp bản đảo độc lập với danh sách gốc.

**Giải pháp cho nút "Áp dụng" và lý do:**

Chọn giải pháp 2. Nút này cần đảo trực tiếp danh sách hiện tại. Đảo các liên kết của node cũ có thời gian O(n), bộ nhớ dùng thêm O(1), không cần tạo thêm node nên phù hợp với điện thoại và danh sách có thể lên tới 10.000 bài.

**Với 10.000 bài, số node tạo thêm của từng giải pháp:**

- Giải pháp 1: tạo thêm 10.000 node.
- Giải pháp 2: tạo thêm 0 node.

## 5. Chạy tay: đảo tại chỗ ZM001 -> ZM002 -> ZM003

Quy ước:

- `previous`: node đứng trước, ban đầu là `None`.
- `current`: node đang xử lý.
- `next_node`: node phía sau được lưu lại trước khi đổi liên kết.

| Sau vòng lặp | Các biến con trỏ | Các liên kết lúc này |
|---|---|---|
| Trước vòng lặp | `previous = None`, `current = ZM001` | `ZM001 -> ZM002 -> ZM003 -> None` |
| 1 | `next_node = ZM002`, `previous = ZM001`, `current = ZM002` | Phần đã đảo: `ZM001 -> None`; phần chưa xử lý: `ZM002 -> ZM003 -> None` |
| 2 | `next_node = ZM003`, `previous = ZM002`, `current = ZM003` | Phần đã đảo: `ZM002 -> ZM001 -> None`; phần chưa xử lý: `ZM003 -> None` |
| 3 | `next_node = None`, `previous = ZM003`, `current = None` | `ZM003 -> ZM002 -> ZM001 -> None` |

Sau vòng lặp:

- `playlist.head = previous` → ZM003.
- `playlist.tail = old_head` → ZM001.
- `playlist.size` giữ nguyên là 3.
- `playlist.tail.next = None`.