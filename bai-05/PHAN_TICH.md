# Phân tích lỗi: số cách đi trò chơi "Lì xì"

## 1. Liệt kê tay; giá trị đúng của cơ sở

| Số ô | Các cách đi | Số cách |
|---|---|---|
| 2 | `1-1`, `2` | 2 |
| 3 | `1-1-1`, `1-2`, `2-1` | 3 |
| 4 | `1-1-1-1`, `1-1-2`, `1-2-1`, `2-1-1`, `2-2` | 5 |

Cơ sở đúng:
- `route_count(0) = 1` (đã ở đích, có đúng 1 cách là không đi lượt nào).
- `route_count(1) = 1` (chỉ có đúng 1 cách là tiến 1 ô).
- Kiểm tra lại bằng công thức: `route_count(2) = route_count(1) + route_count(0) = 1 + 1 = 2`, khớp đúng với 2 cách liệt kê tay (`1-1` và `2`).
- Trường hợp cơ sở `return cells` trong mã cũ sai ở chỗ: khi `cells == 0` hàm lại trả về `0` thay vì `1` (làm thiếu 1 cách ở mọi nhánh bước 2 ô chạm đích), và khi `cells < 0` hàm lại trả về chính số âm `cells` thay vì `0`.

## 2. Ba câu hỏi kiểm tra (mã hiện tại); cells âm

1. **Trường hợp cơ sở trả đúng chưa?** **Chưa.** Với `cells == 0` hàm trả về `0` (đúng phải là `1`), với `cells < 0` hàm trả về số âm `cells` (đúng phải là `0`), chỉ riêng `cells == 1` trả về `1` là đúng.
2. **Từ kết quả bài toán nhỏ hơn, phần ghép ra kết quả lớn đúng chưa?** **Đúng.** Để đi hết `cells` ô (`cells >= 2`), lượt đầu chỉ có 2 lựa chọn tách biệt là tiến `1` ô (còn `cells - 1` ô) hoặc tiến `2` ô (còn `cells - 2` ô), nên tổng số cách là `route_count(cells - 1) + route_count(cells - 2)`.
3. **Mỗi lần gọi có tiến về trường hợp cơ sở không?** **Có.** Mỗi lời gọi đệ quy giảm `cells` đi `1` hoặc `2`, nên với mọi số nguyên `cells` đều chắc chắn tiến tới `cells <= 1` và dừng.

Với `cells` âm (ví dụ `-3`), mã hiện tại rơi vào nhánh `if cells <= 1: return cells` nên trả về chính số âm `-3`, sai với quy ước `0` cách đi.

## 3. Cây lời gọi route_count(5)

```text
                    rc(5)
                 /         \
             rc(4)          rc(3)
            /     \        /     \
         rc(3)   rc(2)   rc(2)   rc(1)
         /   \   /   \   /   \
      rc(2) rc(1) rc(1) rc(0) rc(1) rc(0)
      /   \
   rc(1) rc(0)
```

*(Viết gọn `rc` thay cho `route_count`).*
- Lời gọi `route_count(3)` xuất hiện **2 lần** (1 lần ở nhánh `rc(4)` và 1 lần ở nhánh phải `rc(5)`).
- Lời gọi `route_count(2)` xuất hiện **3 lần** (1 lần trong `rc(3)` bên trái, 1 lần ở nhánh phải của `rc(4)` và 1 lần trong `rc(3)` bên phải).
- Tổng số lời gọi cho `route_count(5)` là **15 lần**.

## 4. Số lời gọi đo được

Đo bằng biến đếm trên hàm đệ quy gốc chưa dùng bộ nhớ đệm:

| n | Số lời gọi |
|---|---|
| 10 | 177 |
| 20 | 21.891 |
| 25 | 242.785 |

Vì sao bản đồ 40 ô đứng yên: do hai nhánh `cells - 1` và `cells - 2` tính đi tính lại cùng các bài toán con chồng lấn nên số lời gọi tăng theo hàm mũ cỡ `O(2ⁿ)` (chính xác là tỷ lệ ~1,618 lần mỗi khi `n` tăng thêm 1). Tới `n = 40`, hàm phải thực hiện tới **331.160.281** (hơn 331 triệu) lời gọi đệ quy khiến chương trình chạy quá lâu và màn hình bị đứng yên; sang `n = 80` con số này vượt hàng chục triệu tỷ lần gọi nên không thể hoàn thành.

## 5. Cách cải thiện đã chọn; số lần tính với 80 ô; Big-O

- **Cách cải thiện đã chọn:** Thêm `@lru_cache(maxsize=None)` từ module `functools` lên hàm `route_count(cells)`, kết hợp sửa cơ sở: `if cells < 0: return 0` và `if cells <= 1: return 1`.
- **Số lần tính thật sự cho `route_count(80)`:** Kiểm tra qua `route_count.cache_info()` sau khi chạy `route_count(80)` thu được `misses=81, hits=78` — tức chỉ cần tính thật sự **81 lần** (tương ứng các giá trị từ `0` đến `80`; mọi lần gọi lặp lại đều lấy thẳng từ cache trong `O(1)`).
- **Big-O thời gian:** `O(n)` (với `n = cells`, mỗi bài toán con từ `0` đến `n` chỉ được tính đúng 1 lần).

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `route_count(0)` (bản đồ 0 ô) | `1` | `1` |
| `route_count(4)` (bản đồ 4 ô) | `5` | `5` |
| `route_count(-3)` (số ô âm) | `0` | `0` |
