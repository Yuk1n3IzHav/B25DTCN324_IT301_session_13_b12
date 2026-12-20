# Bài: Sổ lượt dùng mã khuyến mãi Xanh SM

## 1. Phân tích Input/Output

| Hàm/phương thức | Đầu vào | Kết quả thường | Trường hợp biên / bẫy |
|---|---|---|---|
| `normalize(text)` (có sẵn) | `text: str` | Chuỗi đã bỏ khoảng trắng hai đầu và đổi thành chữ hoa | Ví dụ `" kh001 "` thành `"KH001"`; dùng thống nhất cho cả mã khách và mã khuyến mãi. |
| `PromoBook.__init__()` | Không có | Khởi tạo sổ mã và tập lịch sử sử dụng rỗng | Chưa có mã nào; `remaining()` với mọi mã trả `-1`. |
| `add_code(code, max_uses)` | `code: str`, `max_uses: int` | Trả thông báo thêm mã và lưu số lượt ban đầu | Chuẩn hóa mã trước khi tra cứu. Mã đã tồn tại (không phân biệt hoa thường) trả `Mã đã tồn tại: ...`, không ghi đè lượt. `max_uses < 1` trả `Số lượt không hợp lệ: ...`, không thêm mã. |
| `use(customer, code)` | `customer: str`, `code: str` | Trả thông báo áp dụng thành công, giảm lượt đúng 1 và ghi nhận cặp khách-mã | Kiểm tra theo thứ tự: mã tồn tại → khách đã dùng mã → còn lượt. Mã không tồn tại, khách đã dùng, hoặc hết lượt đều trả đúng thông báo tương ứng và không thay đổi dữ liệu. Chuẩn hóa cả hai chuỗi trước khi kiểm tra. |
| `remaining(code)` | `code: str` | Trả số lượt còn lại (`int`) | Chuẩn hóa mã; mã không tồn tại trả `-1`. Hết lượt trả `0`, không trả số âm. |

## 2. Thiết kế cấu trúc dữ liệu

Lớp `PromoBook` lưu hai cấu trúc:

- `self.codes`: `dict[str, int]`, ánh xạ mã khuyến mãi đã chuẩn hóa sang số lượt còn lại. Vì vậy tra mã và lấy số lượt trung bình O(1).
- `self.used`: `set[tuple[str, str]]`, chứa các cặp `(customer, code)` đã sử dụng. Kiểm tra một khách đã dùng một mã hay chưa trung bình O(1).

Dùng tuple vì một lần sử dụng được xác định bởi **hai giá trị cùng nhau**: khách và mã. Tuple bất biến, có thể băm nên dùng được làm phần tử của set. Nếu chỉ lưu mã thì không phân biệt được khách nào đã dùng; nếu chỉ lưu khách thì không cho phép một khách dùng mã khác.

Không dùng list để tra lịch sử vì `x in list` phải lần lượt so sánh nhiều phần tử, thời gian O(u). `set` phù hợp cho các lần kiểm tra lặp lại.

## 3. Chạy tay kịch bản

Kịch bản ở cuối tệp có **5 lệnh `use`** (không phải 6). Bảng dưới ghi đủ 5 lệnh gốc và thêm một lệnh thứ 6 minh họa khách KH003 dùng mã khác. Để thực hiện lệnh thêm, giả sử sổ có thêm mã `SANBAY` với 1 lượt.

Khởi tạo: `XANH50 = 2`, `SANBAY = 1`, `used = set()`.

| Lệnh | Kết quả | Số lượt còn lại XANH50 / SANBAY | Tập `used` sau lệnh |
|---|---|---|---|
| `use("KH001", "XANH50")` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` | 1 / 1 | `{("KH001", "XANH50")}` |
| `use("kh001", " xanh50")` | `KH001 đã dùng mã XANH50` | 1 / 1 | Không đổi |
| `use("KH002", "XANH50")` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` | 0 / 1 | Thêm `("KH002", "XANH50")` |
| `use("KH003", "XANH50")` | `Mã XANH50 đã hết lượt` | 0 / 1 | Không đổi |
| `use("KH003", "TET2026")` | `Mã không tồn tại: TET2026` | 0 / 1 | Không đổi |
| `use("KH003", "SANBAY")` *(lệnh bổ sung)* | `Áp dụng SANBAY cho KH003 (còn 0 lượt)` | 0 / 0 | Thêm `("KH003", "SANBAY")` |

Trong kịch bản chạy thử nguyên bản, `SANBAY` không được thêm vì lệnh `add_code("SANBAY", 0)` bị từ chối; do đó chỉ có năm lệnh `use` gốc và kết quả cuối là `Còn lại: 0 -1`.

## 4. Vì sao thứ tự kiểm tra trong `use` quan trọng?

Thứ tự được yêu cầu là:

1. Mã có tồn tại không?
2. Cặp `(customer, code)` đã có trong `used` chưa?
3. Mã còn lượt không?

Ví dụ mã `A` có 1 lượt. KH1 dùng thành công, làm mã hết lượt. KH1 gửi lại yêu cầu dùng `A`: cả điều kiện “đã dùng” và “hết lượt” đều đúng. Theo thứ tự đặc tả, phải trả `KH1 đã dùng mã A`. Nếu kiểm tra hết lượt trước, hệ thống sẽ trả `Mã A đã hết lượt`, sai lý do từ chối mà đề yêu cầu ưu tiên.

## 5. Vì sao không nên lưu lịch sử bằng list?

Với dữ liệu kiểm thử 100.000 yêu cầu:

- 60.000 yêu cầu đầu tiên là 60.000 khách khác nhau và được chấp nhận.
- 40.000 yêu cầu sau là khách đã xuất hiện; trong chuỗi cụ thể, 20.000 yêu cầu cuối lặp lại 20.000 khách đầu tiên.

Nếu dùng list và tìm tuyến tính:

- Khi thêm 60.000 khách mới, tổng số so sánh xấp xỉ `0 + 1 + ... + 59.999 = 1.799.970.000`.
- Khi 20.000 khách đầu tiên gửi lại, tìm trong list có độ dài 60.000 tốn tổng cộng khoảng `200.010.000` so sánh (vị trí khách lần lượt từ đầu list).
- Tổng khoảng **1.999.980.000**, tức xấp xỉ **2 tỷ phép so sánh** cho chuỗi kiểm thử này. Với trường hợp tổng quát, chi phí có thể tăng theo O(q × u), q là số yêu cầu và u là số khách đã lưu.

Dùng set giúp tra cứu trung bình O(1), nên xử lý 100.000 yêu cầu nhanh hơn nhiều.

## 6. Kịch bản riêng: ba khách dùng mã 2 lượt, có khách dùng lại

Thiết lập `TET = 2`, sau đó dự đoán trước:

| Lệnh | Dự đoán thông báo | Lượt còn lại |
|---|---|---:|
| `use("KH001", "TET")` | `Áp dụng TET cho KH001 (còn 1 lượt)` | 1 |
| `use("KH002", "TET")` | `Áp dụng TET cho KH002 (còn 0 lượt)` | 0 |
| `use("KH001", "TET")` | `KH001 đã dùng mã TET` (kiểm tra đã dùng trước hết lượt) | 0 |
| `use("KH003", "TET")` | `Mã TET đã hết lượt` | 0 |

Kết quả chạy thực tế phải trùng bốn thông báo dự đoán. Lượt không âm và yêu cầu bị từ chối không làm thay đổi `codes` hoặc `used`.

## 7. Bộ dữ liệu kiểm thử

| # | Thiết lập / đầu vào | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---:|---|---|---|
| 1 | `add_code("XANH50", 2)` | `Đã thêm mã XANH50 (2 lượt)`; `remaining("xanh50") == 2` | Đạt: đúng thông báo, còn 2. |
| 2 | Sau #1, `add_code(" xanh50 ", 9)` | `Mã đã tồn tại: XANH50`; lượt vẫn 2 | Đạt: không ghi đè, còn 2. |
| 3 | `add_code("SANBAY", 0)` | `Số lượt không hợp lệ: 0`; `remaining("SANBAY") == -1` | Đạt: không thêm mã. |
| 4 | Thêm `A` có 3 lượt; `use(" kh001 ", " a ")`, rồi `use("KH001", "A")` | Lần đầu áp dụng còn 2; lần hai `KH001 đã dùng mã A`; còn 2 | Đạt: chuẩn hóa và chặn lần dùng lại. |
| 5 | Thêm `A` có 1 lượt; KH1 dùng `A`, rồi KH1 dùng lại `A` | Lần đầu còn 0; lần hai báo `KH1 đã dùng mã A` (không báo hết lượt) | Đạt: ưu tiên kiểm tra đã dùng. |
| 6 | Thêm `A` và `B`, mỗi mã 2 lượt; KH1 dùng `A`, sau đó dùng `B` | Cả hai thành công; mỗi mã còn 1 | Đạt: khách được dùng mã khác. |
| 7 | Thêm `TET` có 60.000 lượt; gửi 100.000 yêu cầu từ 80.000 mã khách theo vòng lặp đề cho | Có đúng 60.000 lần thành công; còn 0; kết quả cuối `KH019999 đã dùng mã TET` | Đạt: test hiệu năng hoàn thành trong giới hạn 2 giây. |

## 8. Độ phức tạp thời gian và bộ nhớ

Ký hiệu:

- `c`: số mã khuyến mãi đã thêm.
- `u`: số cặp khách-mã đã sử dụng thành công.
- `L`: tổng độ dài chuỗi đầu vào cần chuẩn hóa.

| Hàm/phương thức | Thời gian trung bình | Bộ nhớ phụ / dữ liệu lưu | Lý do |
|---|---|---|---|
| `normalize(text)` | O(L) | O(L) cho chuỗi kết quả | Phải tạo chuỗi đã strip và uppercase. |
| `__init__()` | O(1) | O(1) ban đầu | Tạo dict và set rỗng. |
| `add_code()` | O(L) trung bình | O(1) cho mỗi mã mới; tổng dict O(c) | Chuẩn hóa chuỗi O(L), tra và thêm dict trung bình O(1). |
| `use()` | O(Lc + Lu) theo độ dài chuỗi thực tế; ngoài chi phí chuẩn hóa là O(1) trung bình | O(1) cho mỗi lần thành công; tổng lịch sử set O(u) | Tra dict, kiểm tra tuple trong set, giảm số lượt và thêm tuple đều trung bình O(1). Không thành công không thêm dữ liệu. |
| `remaining()` | O(L) | O(1) | Chuẩn hóa mã rồi tra dict trung bình O(1). |

Tổng bộ nhớ lưu trữ của đối tượng là **O(c + u)**: dict lưu mỗi mã một số nguyên; set lưu mỗi lần sử dụng thành công một tuple. Mỗi yêu cầu `use` chỉ tạo thêm tối đa một tuple, không tạo bản sao toàn bộ lịch sử. Các độ phức tạp tra cứu dict/set là trung bình O(1), có thể khác trong trường hợp va chạm băm bất lợi.

## 9. Kết quả xác minh

Chạy `pytest -q test_luot_dung_ma.py`: **6 passed**.

Chạy `python luot_dung_ma.py` in đúng kịch bản:

```text
Đã thêm mã XANH50 (2 lượt)
Mã đã tồn tại: XANH50
Số lượt không hợp lệ: 0
Áp dụng XANH50 cho KH001 (còn 1 lượt)
KH001 đã dùng mã XANH50
Áp dụng XANH50 cho KH002 (còn 0 lượt)
Mã XANH50 đã hết lượt
Mã không tồn tại: TET2026
Còn lại: 0 -1
```
