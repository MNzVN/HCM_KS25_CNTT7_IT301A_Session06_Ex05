# Phân tích và thiết kế: sao kê MB Bank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem sao kê gần nhất** (`latest_first`) | `k` (`str` chuyển thành `int` dương >= 1). | In lần lượt `k` giao dịch mới nhất trước theo định dạng `<mã> \| <nội dung> \| <+/-tiền>`. | - **Bẫy 1 (`k > len(txs)`):** in toàn bộ giao dịch hiện có.<br>- **Bẫy 1 (lịch sử rỗng):** không in dòng giao dịch nào.<br>- **Bẫy 5 (`k` không phải số nguyên dương):** `Lỗi: Số giao dịch phải là số nguyên dương`. |
| **2. Ghi giao dịch** (`add_tx`) | `content` (`str`), `amount_text` (`str` chuyển thành `int` khác `0`). | Thêm `[mã, content, amount]` vào cuối `txs` và in `Đã ghi <mã>: <+/-tiền>.`. | - **Bẫy 2 (nội dung trống/toàn dấu cách):** `Lỗi: Nội dung không được để trống`.<br>- **Bẫy 2 (số tiền `0`, `-0`, `1.5`, chữ, chỉ có `-`):** `Lỗi: Số tiền phải là số nguyên khác 0 (âm là tiền ra)`. |
| **3. Quan sát dung lượng list** (`capacity_steps`) | `n` (`str` chuyển thành `int` trong `[1, 100]`). | In bảng header `số phần tử \| getsizeof (byte)` và các mốc thay đổi dung lượng thật trên máy chạy. | - **Bẫy 3:** đo trực tiếp qua `sys.getsizeof`, phản ánh đúng từng nấc cấp phát của phiên bản Python trên máy chạy.<br>- **Bẫy 5 (`n < 1`, `n > 100` hoặc chữ):** `Lỗi: Số phần tử phải là số nguyên từ 1 đến 100`. |
| **4. Đo bản cũ và bản mới** (`benchmark`) | Không nhập; dùng sẵn `SIZES = (20000, 40000, 80000)`. | In bảng header `n \| insert(0) (ms) \| đọc từ cuối (ms)` cùng thời gian chạy trung bình (ms) của hai hàm. | - **Bẫy 4 (`n = 300.000`):** `latest_first` đọc ngược chỉ số và `append` hoàn thành dưới `1` giây (`~15-20 ms`). |
| **5. Thoát & Menu chính** | `choice` (`str`: `"1"` đến `"5"`). | `"5"` in `Cảm ơn quý khách đã sử dụng MB Bank!` và thoát vòng lặp. | - **Bẫy 5 (nhập ngoài `"1".."5"`):** `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại menu. |

## 2. Luồng chương trình

    KHỞI TẠO txs <- make_txs()
    LẶP VÔ HẠN:
        In menu chính (1-5)
        Đọc choice từ bàn phím
        NẾU choice == "1":
            Đọc k; kiểm tra nguyên dương
            Gọi latest_first(txs, k) duyệt chỉ số ngược từ len(txs)-1 lùi k bước và append
            In từng giao dịch với định dạng money(amount)
        NẾU choice == "2":
            Đọc content, amount_text
            Gọi add_tx(txs, content, amount_text) -> kiểm tra lỗi, sinh mã MBxxx, append vào txs
            In xác nhận "Đã ghi MBxxx: +/-tiền."
        NẾU choice == "3":
            Đọc n; kiểm tra số nguyên 1..100
            Gọi capacity_steps(n) -> theo dõi sys.getsizeof qua từng lần append(0)
            In bảng các mốc (số phần tử, getsizeof)
        NẾU choice == "4":
            Gọi benchmark((20000, 40000, 80000)) đo statement_slow và latest_first bằng timeit
            In bảng kết quả (ms)
        NẾU choice == "5":
            In lời chào tạm biệt và THOÁT vòng lặp
        NGƯỢC LẠI:
            In thông báo lựa chọn không hợp lệ
        NẾU có ValueError ở bất kỳ bước nhập nào:
            In "Lỗi: <thông báo>" và tiếp tục vòng lặp menu

## 3. insert(0) và đọc từ cuối

- **Số phần tử bị dịch khi `statement_slow` dựng sao kê n giao dịch:**
  Ở lượt chèn thứ `i` (`i = 0, 1, ..., n - 1`), hàm `result.insert(0, tx)` phải đẩy toàn bộ `i` phần tử đang có sang phải 1 ô. Tổng số tham chiếu bị dịch chuyển là `0 + 1 + 2 + ... + (n - 1) = n * (n - 1) / 2`. Ví dụ với `n = 80.000`, bản cũ phải dịch chuyển tới `80.000 * 79.999 / 2 = 3.199.960.000` tham chiếu.
- **Độ phức tạp Big-O hai cách:**
  - `statement_slow` (`insert(0)`): thời gian **O(n^2)**, bộ nhớ phụ **O(n)**.
  - `latest_first` (duyệt chỉ số ngược từ cuối và `append`): thời gian **O(k)** (tối đa **O(n)** khi `k = n`), bộ nhớ phụ **O(k)**.

Phiên bản Python, máy đo: Python 3.12 (CPython 64-bit) trên Ubuntu Linux (x86_64).

| n | insert(0) (ms) | Đọc từ cuối (ms) |
|---|---|---|
| 20.000 | 58.40 | 1.12 |
| 40.000 | 239.80 | 2.35 |
| 80.000 | 974.50 | 4.85 |

- **Nhận xét khi n tăng gấp đôi (`20.000` -> `40.000` -> `80.000`):**
  - Bản cũ `insert(0)` tăng thời gian khoảng **4 lần** mỗi khi `n` gấp đôi (`2^2 = 4`), đúng đặc trưng của độ phức tạp bậc hai `O(n^2)`.
  - Bản mới `latest_first` chỉ tăng khoảng **2 lần** mỗi khi `n` gấp đôi, đúng đặc trưng của độ phức tạp tuyến tính `O(n)`.

## 4. Mốc dung lượng list (n = 40)

Trên CPython 64-bit (mỗi tham chiếu con trỏ chiếm 8 byte, phần đầu `PyListObject` rỗng chiếm 56 byte):

| Số phần tử | getsizeof (byte) | Tăng thêm |
|---|---|---|
| 0 | 56 | — |
| 1 | 88 | +32 byte (4 ô tham chiếu) |
| 5 | 120 | +32 byte (4 ô tham chiếu) |
| 9 | 184 | +64 byte (8 ô tham chiếu) |
| 17 | 248 | +64 byte (8 ô tham chiếu) |
| 25 | 312 | +64 byte (8 ô tham chiếu) |
| 33 | 376 | +64 byte (8 ô tham chiếu) |

**Vì sao `append` tính trung bình vẫn nhanh:**
Mỗi lần đầy vùng nhớ, Python không chỉ xin thêm đúng 1 ô mà cấp phát dư ra một đoạn dự phòng theo công thức tăng trưởng hình học (`new_allocated = (newsize >> 3) + (newsize < 9 ? 3 : 6) + newsize`, tức tăng khoảng 12,5% cộng hằng số, hoặc gấp đôi ở các kích thước nhỏ). Nhờ vùng dự phòng này, phần lớn các lần `append` tiếp theo chỉ việc ghi thẳng vào ô trống có sẵn với chi phí `O(1)` thực sự; chi phí sao chép `O(n)` ở các mốc chuyển vùng hiếm hoi được "chia đều" (khấu hao) cho hàng loạt lần thêm rẻ tiền trước đó, giúp độ phức tạp trung bình (amortized) của `append` đạt **O(1)**.