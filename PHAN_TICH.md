# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

Chương trình tạo sẵn 3 bưu cục: Cầu Giấy, Hà Đông, Long Biên. Mỗi bưu cục có danh sách bưu phẩm theo giờ nhận tăng dần. Mã bưu phẩm không phân biệt hoa thường, nhưng khi lưu sẽ được đổi thành chữ hoa.

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| :--- | :--- | :--- | :--- |
| 1. Xem các bưu cục | Không nhập thêm | In từng bưu cục, số thứ tự và số bưu phẩm. Ví dụ: 1. Cầu Giấy: 3 bưu phẩm | Bưu cục rỗng vẫn in 0 bưu phẩm |
| 2. Nhận bưu phẩm | Số thứ tự bưu cục (1..k), mã bưu phẩm (VP + 4 chữ số), giờ nhận (HH:MM từ 06:00 đến 21:00) | Thêm bưu phẩm vào bưu cục và in: Đã nhận MÃ tại bưu cục TÊN | Sai bưu cục: Lỗi: Bưu cục phải từ 1 đến k. Sai mã: Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số. Trùng mã: Lỗi: Mã bưu phẩm đã có: MÃ. Sai giờ: Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00. Giờ nhỏ hơn giờ cuối: Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (GIỜ) |
| 3. Xem bảng kê chung | Không nhập thêm | Dùng show_rows để in bảng kê đã trộn theo giờ, rồi in: Tổng n bưu phẩm, c phép so sánh. Dữ liệu gốc không đổi | Cùng giờ: bưu cục đứng trước đi trước. Không có bưu cục hoặc tất cả rỗng: bảng kê rỗng, 0 phép so sánh. Một bưu cục: trả list mới, không dùng chung list gốc |
| 4. Xem bưu phẩm trong khung giờ | Giờ bắt đầu và giờ kết thúc (HH:MM từ 06:00 đến 21:00) | In bưu phẩm trong khoảng, tính cả giờ đầu và giờ cuối, dùng show_rows | Sai giờ: Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00. Bắt đầu muộn hơn kết thúc: Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc. Không có bưu phẩm: Không có bưu phẩm trong khung giờ này |
| 5. Thoát | Chuỗi 5 | In Tạm biệt! rồi kết thúc chương trình | Nhập lựa chọn ngoài 1..5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. Lỗi không làm chương trình dừng |

## 2. Luồng chương trình

Bước 1: Dùng make_offices() để tạo danh sách bưu cục mẫu offices.

Bước 2: Vào vòng lặp while True. Gọi show_menu() để hiện menu, rồi đọc lựa chọn người dùng và bỏ khoảng trắng hai đầu.

Bước 3: Xử lý theo lựa chọn:

- Chọn 1: Duyệt offices bằng enumerate từ 1, in tên bưu cục và số bưu phẩm.
- Chọn 2: Đọc số bưu cục, mã và giờ. Gọi add_parcel trong try/except. Nếu đúng thì in Đã nhận MÃ tại bưu cục TÊN. Nếu gặp ValueError thì in Lỗi: kèm thông báo và giữ nguyên dữ liệu.
- Chọn 3: Gọi merge_all(offices) để lấy (rows, comparisons). Dùng show_rows(rows) để in bảng kê, rồi in Tổng n bưu phẩm, c phép so sánh.
- Chọn 4: Đọc giờ bắt đầu và giờ kết thúc. Gọi in_window trong try/except. Nếu rỗng thì in Không có bưu phẩm trong khung giờ này; nếu không rỗng thì dùng show_rows(). Nếu lỗi thì in Lỗi: kèm thông báo.
- Chọn 5: In Tạm biệt! và thoát vòng lặp.
- Chọn khác: In Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.

Bước 4: Quay lại Bước 2 cho đến khi người dùng chọn 5.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật merge_all từng bước

1. Tạo merged = list rỗng và total_comparisons = 0.
2. Duyệt từng bưu cục (tên, parcels) trong offices theo đúng thứ tự:
   - Gọi merge_two(merged, parcels), trong đó merged là bên trái, parcels là bên phải.
   - merge_two tạo result = rỗng, i = 0, j = 0, comparisons = 0.
   - Khi i < len(left) và j < len(right), tăng comparisons lên 1. Nếu giờ bên trái <= giờ bên phải thì thêm left[i] vào result và tăng i; ngược lại thêm right[j] và tăng j.
   - Nối phần còn lại của left và right vào result.
   - Trả về (result, comparisons).
   - Gán merged = result và cộng comparisons vào total_comparisons.
3. Trộn hết các bưu cục thì trả về (merged, total_comparisons).

Lưu ý: merge_two luôn tạo list mới. Nên dù chỉ có 1 bưu cục, kết quả vẫn là list mới và không trỏ chung với list gốc.

### Lưu đồ merge_all

    Bắt đầu (offices)
            |
            v
    merged = list rỗng; total_comparisons = 0
            |
            v
    +--> Còn bưu cục tiếp theo (parcels) trong offices ? --(Sai)--> Trả về (merged, total_comparisons) -> Kết thúc
    |       | (Đúng)
    |       v
    |    Gọi merge_two(left=merged, right=parcels):
    |      result = rỗng; i = 0; j = 0; comparisons = 0
    |      Lặp khi i < len(left) và j < len(right):
    |        comparisons += 1
    |        Nếu left[i].giờ <= right[j].giờ:
    |            thêm left[i] vào result; i += 1
    |        Ngược lại:
    |            thêm right[j] vào result; j += 1
    |      Nối phần dư left[i:] và right[j:] vào result
    |       |
    |       v
    |    merged = result
    |    total_comparisons += comparisons
    +-------+

### Chạy tay trên dữ liệu mẫu

Dữ liệu 3 bưu cục ban đầu:

- Bưu cục 1 (Cầu Giấy): 07:10 VP1001, 08:40 VP1004, 10:05 VP1007.
- Bưu cục 2 (Hà Đông): 07:10 VP1002, 09:00 VP1005.
- Bưu cục 3 (Long Biên): 06:55 VP1003, 08:40 VP1006, 11:30 VP1008.

| Bước | Bưu cục trộn vào | Chi tiết so sánh trong merge_two | Bảng kê merged sau bước | Phép so sánh lượt này | Tổng phép so sánh |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Khởi tạo | Chưa trộn | Chưa chạy | Rỗng | 0 | 0 |
| Bưu cục 1 | Cầu Giấy (3) | left rỗng nên không vào while, chép thẳng 3 bưu phẩm | VP1001 (07:10), VP1004 (08:40), VP1007 (10:05) | 0 | 0 |
| Bưu cục 2 | Hà Đông (2) | 4 lần so: 07:10 <= 07:10 (VP1001), 08:40 <= 07:10 (VP1002), 08:40 <= 09:00 (VP1004), 10:05 <= 09:00 (VP1005); nối dư VP1007 | VP1001 (07:10), VP1002 (07:10), VP1004 (08:40), VP1005 (09:00), VP1007 (10:05) | 4 | 4 |
| Bưu cục 3 | Long Biên (3) | 7 lần so: 07:10 <= 06:55 (VP1003), 07:10 <= 08:40 (VP1001), 07:10 <= 08:40 (VP1002), 08:40 <= 08:40 (VP1004), 09:00 <= 08:40 (VP1006), 09:00 <= 11:30 (VP1005), 10:05 <= 11:30 (VP1007); nối dư VP1008 | VP1003 (06:55), VP1001 (07:10), VP1002 (07:10), VP1004 (08:40), VP1006 (08:40), VP1005 (09:00), VP1007 (10:05), VP1008 (11:30) | 7 | 11 |

Sau từng bưu cục, tổng phép so sánh là 0, 4 và 11.

## 4. Quy định cùng giờ

Nếu hai bưu phẩm cùng giờ, bưu cục đứng trước trong offices phải đi trước. Nếu cùng một bưu cục thì giữ thứ tự nhận.

Điều này được giữ bằng 2 chỗ:

1. merge_all trộn từ đầu đến cuối. Mỗi lần merge_two(merged, parcels), merged chỉ chứa bưu cục đứng trước, còn parcels là bưu cục đứng sau.
2. merge_two dùng <=. Khi left và right cùng giờ, left <= right là True nên lấy phần tử bên trái trước. Vì bên trái là merged, bưu cục đứng trước sẽ đi trước.

Ví dụ: VP1001 Cầu Giấy 07:10 đi trước VP1002 Hà Đông 07:10. VP1004 Cầu Giấy 08:40 đi trước VP1006 Long Biên 08:40.

## 5. Chi phí khi có k bưu cục

Giả sử có k bưu cục, mỗi bưu cục có m bưu phẩm. Tổng số bưu phẩm là N = k * m.

Khi trộn lần lượt:

- Lần 1: trộn 0 với m, chép m phần tử.
- Lần 2: trộn m với m, chép 2m phần tử.
- Lần 3: trộn 2m với m, chép 3m phần tử.
- ...
- Lần k: trộn (k - 1)m với m, chép k*m phần tử.

Tổng phần tử phải chép:

    m + 2m + 3m + ... + k*m = m * k * (k + 1) / 2

Độ phức tạp cỡ O(k^2 * m), hay O(k * N). Tốn vì bưu phẩm của bưu cục đầu bị sao chép lại nhiều lần.

Gợi ý cách trộn khác:

- Cách 1 - Trộn theo cặp dạng cây nhị phân: trộn từng cặp bưu cục, rồi trộn các cặp lại với nhau. Sau khoảng log2(k) tầng sẽ còn 1 bảng kê. Mỗi tầng mỗi bưu phẩm chỉ chép 1 lần, tổng cỡ O(N log k). Khi cùng giờ, đặt bưu cục có số thứ tự nhỏ hơn ở bên trái để vẫn giữ ổn định.
- Cách 2 - Dùng Min-Heap k nhánh: đưa phần tử đầu của mỗi bưu cục vào heap cùng số thứ tự bưu cục. Mỗi bước lấy giờ nhỏ nhất ra kết quả; cùng giờ thì lấy bưu cục có số nhỏ hơn. Sau đó nạp phần tử kế tiếp của bưu cục đó vào heap. Mỗi phần tử chép 1 lần, tổng thời gian O(N log k).
