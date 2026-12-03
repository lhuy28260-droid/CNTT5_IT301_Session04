# Phân tích và thiết kế: tra cứu giao dịch theo mã

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `find_transaction` | `codes` (`list[str]`), `target` (`str`), `index` (`int`, mặc định `0`) | Chỉ số (`int`, đếm từ `0`) của phần tử đầu tiên từ `index` trở đi khớp với `target` sau chuẩn hóa, hoặc `-1` nếu không thấy | Bẫy 1 (chữ thường/dấu cách): chuẩn hóa cả hai nên vẫn tìm đúng vị trí. Bẫy 2 (trùng): trả về vị trí đầu tiên. Bẫy 3 (list rỗng): trả về `-1`. Bẫy 5 (600 phần tử): tìm được vị trí `599` không tràn stack. |
| `count_matches` | `codes` (`list[str]`), `target` (`str`), `index` (`int`, mặc định `0`) | Số nguyên (`int` >= `0`) là số lần xuất hiện của `target` từ `index` trở đi sau khi chuẩn hóa | Bẫy 1: vẫn đếm đúng kể cả bản ghi viết thường hoặc thừa khoảng trắng. Bẫy 2: trả về `2` (hoặc số lần trùng thực tế). Bẫy 3 (list rỗng): trả về `0`. Bẫy 5 (600 phần tử): đếm bình thường không tràn stack. |
| `search_message` | `codes` (`list[str]`), `target` (`str`) | `"Tìm thấy <MÃ> ở dòng <dòng>."` (đếm từ `1`) hoặc `"Không tìm thấy giao dịch <MÃ>."` | Bẫy 1: in `<MÃ>` đã chuẩn hóa in hoa, gọn khoảng trắng. Bẫy 2 (trùng > 1): `"Tìm thấy <MÃ> ở dòng <dòng> (mã xuất hiện <k> lần, cần kiểm tra trùng)."`. Bẫy 3 (list rỗng): `"Không tìm thấy giao dịch <MÃ>."`. Bẫy 4 (`target` toàn khoảng trắng): `"Mã giao dịch trống, vui lòng nhập lại."`. |

## 2. Ba câu hỏi kiểm tra

| Câu hỏi | find_transaction | count_matches |
|---|---|---|
| Cơ sở | Nếu `index >= len(codes)` trả về `-1` (hết danh sách); nếu `normalize(codes[index]) == normalize(target)` trả về `index` (thấy ngay phần tử đầu tiên). | Nếu `index >= len(codes)` trả về `0` (không còn phần tử nào để xét). |
| Phần ghép | Nếu phần tử tại `index` chưa khớp thì kết quả chính là kết quả tìm ở phần còn lại từ `index + 1` trở đi. | Cộng `1` (nếu phần tử tại `index` khớp) hoặc `0` (nếu không khớp) với số lần khớp từ `index + 1` trở đi. |
| Tiến về cơ sở | Mỗi lần gọi tăng `index` lên `1` (`index + 1`), tiến dần tới `len(codes)` nên luôn chạm cơ sở và dừng. | Mỗi lần gọi tăng `index` lên `1` (`index + 1`), chắc chắn chạm `index >= len(codes)` và dừng. |

## 3. Cắt list và truyền vị trí

| Cách | Số phần tử bị sao chép với n giao dịch |
|---|---|
| `codes[1:]` | `(n - 1) + (n - 2) + ... + 1 + 0 = n(n - 1) / 2` phần tử (`O(n²)`) |
| `index` | `0` phần tử (chỉ truyền một số nguyên `index + 1`, `O(1)` mỗi lời gọi) |

Khi danh sách dài khoảng `600` phần tử, cắt `codes[1:]` tạo gần `180.000` phần tử bản sao chỉ cho một lần tra cứu, vừa tốn bộ nhớ vừa chậm; truyền `index` đọc thẳng trên list gốc mà không sao chép thêm phần tử nào.

## 4. Chạy tay find_transaction(["A", "B", "C"], "C")

1. **Lời gọi 1:** `index = 0` -> `normalize("A") != "C"` -> gọi `find_transaction(["A", "B", "C"], "C", 1)`
2. **Lời gọi 2:** `index = 1` -> `normalize("B") != "C"` -> gọi `find_transaction(["A", "B", "C"], "C", 2)`
3. **Lời gọi 3:** `index = 2` -> `normalize("C") == "C"` -> chạm điều kiện dừng, **trả về `2`**
4. **Quay lên:** Lời gọi 2 nhận `2` và trả về `2` -> Lời gọi 1 nhận `2` và trả về kết quả cuối cùng **`2`**.

## 5. Call stack khi tìm ở dòng 600; trường hợp 5.000 giao dịch

Lúc sâu nhất khi tìm mã ở dòng 600 (`index = 599`), trên call stack có **600 khung hàm** xếp chồng từ `index = 0` đến `index = 599`:

```text
find_transaction(codes, target, 599)  <-- đỉnh stack (khớp, bắt đầu trả về)
find_transaction(codes, target, 598)
...
find_transaction(codes, target, 1)
find_transaction(codes, target, 0)    <-- đáy stack
```

Nếu khách có **5.000 giao dịch** và mã nằm gần cuối (hoặc không có), số khung xếp chồng vượt quá giới hạn đệ quy mặc định của Python (~1.000 khung), chương trình sẽ văng lỗi **`RecursionError`**.
- **Cách xử lý:** với danh sách lớn hàng nghìn phần tử, chuyển sang **vòng lặp (`for` / `enumerate`)** để dùng bộ nhớ phụ `O(1)` thay vì giữ toàn bộ chuỗi khung hàm trên call stack.

## 6. Bộ dữ liệu thử (phủ đủ 5 bẫy)

Dùng trên `codes = ["MM2401", " mm2402", "MM2403 ", "MM2402", "MM2405"]` (và danh sách rỗng / 600 phần tử):

| Đầu vào | Bẫy kiểm tra | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|---|
| `search_message(codes, "MM2403")` | Trường hợp chuẩn | `Tìm thấy MM2403 ở dòng 3.` | `Tìm thấy MM2403 ở dòng 3.` |
| `search_message(codes, "mm2405 ")` | Bẫy 1 (chữ thường, dấu cách) | `Tìm thấy MM2405 ở dòng 5.` | `Tìm thấy MM2405 ở dòng 5.` |
| `search_message(codes, "MM2402")` | Bẫy 2 (mã bị trùng) | `Tìm thấy MM2402 ở dòng 2 (mã xuất hiện 2 lần, cần kiểm tra trùng).` | `Tìm thấy MM2402 ở dòng 2 (mã xuất hiện 2 lần, cần kiểm tra trùng).` |
| `search_message([], "MM2401")` | Bẫy 3 (danh sách rỗng) | `Không tìm thấy giao dịch MM2401.` | `Không tìm thấy giao dịch MM2401.` |
| `search_message(codes, "   ")` | Bẫy 4 (mã tìm trống) | `Mã giao dịch trống, vui lòng nhập lại.` | `Mã giao dịch trống, vui lòng nhập lại.` |
| `find_transaction(list_600, "MM00599")` | Bẫy 5 (600 giao dịch cuối) | `599` (không lỗi) | `599` |

## 7. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `find_transaction` | `O(n)` | `O(n)` (tối đa `n + 1` khung trên call stack) |
| `count_matches` | `O(n)` | `O(n)` (luôn dùng `n + 1` khung trên call stack) |
| `search_message` | `O(n)` | `O(n)` |

**Tổng số lời gọi đệ quy trong `search_message`:**
- Nếu `target` rỗng sau chuẩn hóa: `0` lời gọi đệ quy.
- Nếu không tìm thấy mã: chỉ chạy `find_transaction` từ `0` đến `n`, tổng **`n + 1`** lời gọi.
- Nếu tìm thấy ở vị trí `k` (`0 <= k < n`): `find_transaction` gọi `k + 1` lần và `count_matches` gọi `n + 1` lần, tổng **`k + n + 2`** lời gọi (trường hợp nhiều nhất khi mã ở cuối là `2n + 1` lời gọi).
