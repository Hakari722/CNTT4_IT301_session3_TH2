# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho sách | Không nhập thêm dữ liệu (nhận `books` là `list` các `list` 4 phần tử `[mã sách, tên sách, số cuốn tồn, giá bán]`) | Từng dòng đánh số `1. <format_book(book)>` và dòng `Tổng: <a> đầu sách, <b> cuốn, trị giá <money(c)>` | `Kho sách đang trống.` (khi `books` rỗng) |
| 2. Nhập sách | Nếu mã đã có: mã sách (`str`), số lượng nhập thêm (`str`). Nếu mã mới: mã sách (`str`), tên sách (`str`), giá bán (`str`), số lượng nhập (`str`) | Mã đã có: `Mã đã có: <tên> (tồn <n>).` rồi `Đã cộng thêm sách. Tồn mới: <tồn mới>.` Mã mới: `Đã thêm sách mới <MÃ>. Kho có <k> đầu sách.` | `Lỗi: Mã sách không được để trống`; `Lỗi: Mã sách <MÃ> đã có trong kho`; `Lỗi: Tên sách không được để trống`; `Lỗi: Giá bán phải là số nguyên dương`; `Lỗi: Số lượng phải là số nguyên dương` (kho giữ nguyên khi có lỗi) |
| 3. Bán sách | Mã sách (`str`), số lượng bán (`str`) | `Đã bán. <tên sách> còn <n> cuốn.` (nếu bán hết tồn thì `<n> = 0`) | `Lỗi: Mã sách <MÃ> không có trong kho`; `Lỗi: Số lượng phải là số nguyên dương`; `Lỗi: Không đủ sách: còn <n> cuốn` (kho giữ nguyên khi có lỗi) |
| 4. Top 3 tồn nhiều nhất | Không nhập thêm dữ liệu (nhận `books` và $k = 3$) | `Top 3 sách tồn nhiều nhất:` và tối đa 3 dòng đánh số `1.`..`3.` theo định dạng `<format_book(book)>`, giữ nguyên thứ tự `books` | `Kho sách đang trống.` (khi `books` rỗng) |
| Menu | Lựa chọn chức năng (`str` qua `input()`, kỳ vọng `"1"` đến `"5"`) | Gọi chức năng `1`–`4`; chọn `"5"` in `Đã đóng sổ kho. Hẹn gặp lại!` và thoát vòng lặp | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (hỏi lại) |

## 2. Luồng chương trình

1. Khởi tạo danh sách kho bằng `books = make_books()` (tạo bản sao từ `SAMPLE_BOOKS` để không làm thay đổi dữ liệu mẫu).
2. Vào vòng lặp `while True`: gọi `show_menu()` để in menu chính và đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`.
3. Nếu `choice == "1"`: gọi `show_books(books)` — nếu `books` rỗng thì in `Kho sách đang trống.`; ngược lại duyệt in từng đầu sách kèm số thứ tự và gọi `stock_summary(books)` để in tổng số đầu sách, tổng số cuốn và tổng trị giá tồn.
4. Nếu `choice == "2"`: gọi `receive_menu(books)`:
   - Đọc `code` và tìm bằng `find_book(books, code)` (bỏ khoảng trắng hai đầu, không phân biệt hoa thường).
   - Nếu tìm thấy (`existing_book is not None`): in tên và số tồn hiện tại, đọc số lượng nhập thêm, gọi `add_stock(existing_book, qty_text)` để kiểm tra số nguyên dương qua `parse_positive` và cộng dồn tồn; nếu sai, bắt `ValueError` và in `Lỗi: <thông báo>`.
   - Nếu chưa có: đọc thêm `title`, `price_text`, `qty_text`, gọi `add_book(...)` kiểm tra tuần tự (mã không rỗng, chưa trùng mã, tên không rỗng, giá nguyên dương, số lượng nguyên dương) trước khi `books.append(new_book)`; nếu sai, bắt `ValueError` và in `Lỗi: <thông báo>`, kho không đổi.
5. Nếu `choice == "3"`: gọi `sell_menu(books)` đọc `code` và `qty_text`, gọi `sell_book(books, code, qty_text)` kiểm tra mã tồn tại, số lượng nguyên dương và không vượt quá số tồn hiện có trước khi trừ tồn; nếu sai, bắt `ValueError` và in `Lỗi: <thông báo>`.
6. Nếu `choice == "4"`: gọi `top_menu(books)` — nếu `books` rỗng thì in `Kho sách đang trống.`; ngược lại in tiêu đề và gọi `top_stock(books, 3)` để in tối đa 3 đầu sách có tồn cao nhất.
7. Nếu `choice == "5"`: in `Đã đóng sổ kho. Hẹn gặp lại!` và `break` thoát vòng lặp.
8. Các giá trị `choice` khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại đầu vòng lặp.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- **Vì sao không sắp xếp thẳng trên danh sách kho (`books.sort(...)`):**
  1. Nếu dùng `books.sort(...)` tại chỗ, thứ tự nhập/hiển thị gốc của kho sẽ bị xáo trộn sau mỗi lần xem Top 3. Khi xem lại kho (Chức năng 1), người dùng sẽ không còn thấy thứ tự ban đầu hay thứ tự các đầu sách mới thêm ở cuối kho.
  2. Chức năng 4 yêu cầu khi hai đầu sách có số cuốn tồn bằng nhau thì phải **giữ nguyên thứ tự trong kho** (ví dụ `FB002` đứng trước `FB004` cùng tồn `25`), đồng thời **không làm đổi thứ tự của `books`**.
- **Cách làm và bộ nhớ phụ theo $n$ (số đầu sách):**
  - Hàm `top_stock(books, k)` dùng `sorted(books, key=lambda book: book[2], reverse=True)[:k]`.
  - `sorted()` tạo một danh sách mới chứa các tham chiếu tới $n$ đầu sách, sắp xếp ổn định (Timsort trong Python giữ nguyên thứ tự tương đối khi khóa `book[2]` bằng nhau kể cả với `reverse=True`), rồi cắt lấy $k$ phần tử đầu tiên mà không sửa `books`.
  - **Bộ nhớ phụ:** tốn thêm $O(n)$ (chính xác là một danh sách tạm kích thước $n$ cùng bộ nhớ đệm của Timsort tối đa $O(n)$ trong trường hợp xấu nhất, và danh sách kết quả kích thước $\min(k, n)$).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho sách (`show_books` / `stock_summary`) | $O(n)$ | Duyệt qua toàn bộ $n$ đầu sách để in từng dòng và tính tổng số cuốn, tổng giá trị tồn |
| 2. Nhập sách (`receive_menu` / `find_book`, `add_stock`, `add_book`) | $O(n)$ | Phải duyệt tuyến tính qua tối đa $n$ đầu sách trong `find_book` để kiểm tra mã đã tồn tại hay chưa; các bước cộng tồn hoặc `append` vào cuối danh sách đều mất $O(1)$ |
| 3. Bán sách (`sell_menu` / `sell_book`) | $O(n)$ | Phải duyệt tuyến tính qua tối đa $n$ đầu sách trong `find_book` để tìm đúng mã cần bán; bước kiểm tra và trừ tồn mất $O(1)$ |
| 4. Top 3 tồn nhiều nhất (`top_menu` / `top_stock`) | $O(n \log n)$ | Dùng `sorted()` (Timsort) để sắp xếp bản sao gồm $n$ đầu sách theo số tồn giảm dần trước khi lấy $k = 3$ phần tử đầu |
