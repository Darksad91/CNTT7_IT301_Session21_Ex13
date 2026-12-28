# Phân tích và thiết kế: lọc lượt bấm lặp khi đặt phòng

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `first_repeat_brute` | `records` (list tuple 3 chuỗi hoặc rỗng/`None`), `k` (int) | `(i, j)` đầu tiên với `j` nhỏ nhất, `i` gần `j` nhất, `0 < j - i <= k`; không có trả `None` | `k < 0` báo `ValueError("k không được âm")`; `k = 0` hoặc `records` rỗng/`None` trả `None` |
| `first_repeat` | `records`, `k` | Giống `first_repeat_brute` (duyệt 1 lượt bằng từ điển) | Giống `first_repeat_brute` |
| `repeats_within` | `records`, `k` | List chỉ số `j` tăng dần là bấm lặp | `k < 0` báo `ValueError("k không được âm")`; `k = 0` hoặc rỗng/`None` trả `[]` |
| `clean` | `records`, `k` | List mới giữ lại bản ghi không lặp theo đúng thứ tự; không sửa `records` | `k < 0` báo `ValueError("k không được âm")`; `k = 0` trả bản sao `records`; rỗng/`None` trả `[]` |
| `repeat_line` | `records`, `k` | Chuỗi tổng kết dòng lặp (đếm từ 1) và số bản ghi giữ lại | `k < 0` báo `ValueError`; không có lặp hoặc `k = 0` in `không có lượt bấm lặp` |

## 2. Giải pháp 1: vét cạn (các bước, chạy tay k = 2)

- **Ý tưởng:** Với mỗi bản ghi `j`, dò ngược tối đa `k` bản ghi ngay trước nó (`i` từ `j - 1` về `max(0, j - k)`) để tìm bản ghi cùng khóa `key_of`.
- **Các bước:**
  - **B1:** Nếu `k < 0` báo `ValueError("k không được âm")`. Nếu `records` rỗng/`None` hoặc `k == 0`, trả `None`.
  - **B2:** Duyệt `j` từ `0` đến `n - 1`, tính `kj = key_of(records[j])`.
  - **B3:** Với mỗi `j`, duyệt ngược `i` từ `j - 1` đến `max(0, j - k)`. Nếu `key_of(records[i]) == kj`, trả ngay `(i, j)`.
  - **B4:** Hết vòng lặp không gặp thì trả `None`.

**Chạy tay trên 9 bản ghi kịch bản với `k = 2` (`first_repeat_brute`):**

| j | Khóa bản ghi `j` | Các `i` dò ngược (`[max(0, j-2), j-1]`) | Khớp đầu tiên | Kết quả |
|---|---|---|---|---|
| 0 | `('KH07', 'P204', '12/03')` | — | Không | Tiếp tục |
| 1 | `('KH11', 'P101', '12/03')` | `0` | Không | Tiếp tục |
| 2 | `('KH07', 'P204', '12/03')` | `1`, `0` | `i = 0` (`2 - 0 = 2 <= 2`) | Trả `(0, 2)` |

*(Nếu dùng vét cạn tìm mọi lượt lặp với `k = 2`: `j = 3..7` không khớp trong 2 ô trước; đến `j = 8` dò `7, 6` khớp `i = 7`, kết quả lặp ở `j = 2, 8` tức dòng 3 và dòng 9.)*

## 3. Giải pháp 2: từ điển khóa → vị trí gần nhất (các bước, chạy tay k = 2)

- **Ý tưởng:** Duyệt một lượt, dùng từ điển `last_seen` lưu chỉ số xuất hiện gần nhất của từng khóa để kiểm tra khoảng cách trong $O(1)$.
- **Các bước:**
  - **B1:** Nếu `k < 0` báo `ValueError("k không được âm")`. Nếu `records` rỗng/`None` hoặc `k == 0`, trả `None` (hoặc `[]`).
  - **B2:** Khởi tạo `last_seen = {}` (và `repeats = []` nếu tìm tất cả).
  - **B3:** Duyệt từng `(j, record)`: tính `key = key_of(record)`. Nếu `key` có trong `last_seen` và `j - last_seen[key] <= k` thì đánh dấu `j` là bấm lặp (với `first_repeat` thì trả `(last_seen[key], j)` ngay).
  - **B4:** Luôn cập nhật `last_seen[key] = j` rồi sang bản ghi tiếp theo.

**Chạy tay trên 9 bản ghi kịch bản với `k = 2` (`repeats_within`):**

| j | Khóa | `last_seen[khóa]` trước khi xét | `j - vị trí` | Bấm lặp? |
|---|---|---|---|---|
| 0 | `('KH07', 'P204', '12/03')` | — | — | Không |
| 1 | `('KH11', 'P101', '12/03')` | — | — | Không |
| 2 | `('KH07', 'P204', '12/03')` | `0` | `2 - 0 = 2 <= 2` | Có (dòng 3) |
| 3 | `('KH20', 'P305', '13/03')` | — | — | Không |
| 4 | `('KH11', 'P101', '12/03')` | `1` | `4 - 1 = 3 > 2` | Không |
| 5 | `('KH07', 'P204', '14/03')` | — | — | Không |
| 6 | `('KH20', 'P305', '13/03')` | `3` | `6 - 3 = 3 > 2` | Không |
| 7 | `('KH07', 'P204', '12/03')` | `2` | `7 - 2 = 5 > 2` | Không |
| 8 | `('KH07', 'P204', '12/03')` | `7` | `8 - 7 = 1 <= 2` | Có (dòng 9) |

## 4. Phần việc lặp thừa; vì sao luôn cập nhật vị trí

- **Phần việc lặp thừa của vét cạn:** Với mỗi bản ghi `j`, vét cạn liên tục tính lại `key_of` và so sánh tuần tự với tối đa `k` phần tử đứng trước, dù lịch sử vị trí gần nhất của mỗi khóa có thể cập nhật tăng dần chỉ qua một phép gán.
- **Thông tin cần ghi nhớ:** Chỉ cần lưu một giá trị duy nhất cho mỗi khóa là **chỉ số xuất hiện gần nhất** (`last_seen[key]`).
- **Vì sao phải cập nhật sau mỗi bản ghi (kể cả khi bản ghi đó là bấm lặp):**
  1. Nếu chỉ giữ vị trí đầu tiên: chuỗi vị trí `(0, 5, 7)` với `k = 3` sẽ tính `7 - 0 = 7 > 3` và bỏ sót lượt lặp tại `7` (thực tế `7 - 5 = 2 <= 3`).
  2. Nếu không cập nhật tại bản ghi lặp: bấm 4 lần liên tiếp tại `(0, 1, 2, 3)` với `k = 1`, bản ghi `1` lặp nên không cập nhật thì `last_seen` vẫn là `0`, dẫn tới `2 - 0 = 2 > 1` bị nhận nhầm là đặt thật.

## 5. Bảng so sánh

| Tiêu chí | Vét cạn | Từ điển |
|---|---|---|
| Thời gian | $O(n \cdot k)$ | $O(n)$ trung bình |
| Bộ nhớ phụ | $O(1)$ | $O(U)$ với $U \le n$ là số khóa khác nhau |
| Dễ đọc | Rất trực quan (2 vòng lặp lồng nhau) | Gọn, rõ (1 vòng lặp + 1 dict) |
| Dễ kiểm thử | Rất dễ, ít nhánh phụ thuộc cấu trúc | Dễ, đối chiếu trực tiếp với vét cạn |
| Phù hợp 200.000 bản ghi | Không đạt (quá chậm khi `k` lớn) | Đạt (xong dưới 2 giây) |

- **Ước lượng vét cạn với `n = 200.000`, `k = 150.000`:** Trường hợp xấu nhất (không có lượt lặp), `k` phần tử đầu tốn $\frac{k(k-1)}{2}$ phép so, `n - k` phần tử sau tốn $(n - k) \cdot k$ phép so; tổng khoảng $1{,}875 \times 10^{10}$ (~18,75 tỷ) phép so, vượt xa ngưỡng 2 giây.
- **Lựa chọn và lý do:** Dùng **từ điển** cho bản chạy thật vì đạt $O(n)$, xử lý 200.000 bản ghi dưới 2 giây. Giải pháp **vét cạn** giữ vai trò bản đối chiếu (oracle) để kiểm thử tính đúng đắn trên bộ dữ liệu nhỏ và ngẫu nhiên.

## 6. Bộ dữ liệu thử

| Đầu vào (`records`, `k`) | Mong đợi | Vét cạn (`first_repeat_brute`) | Từ điển (`first_repeat` / `repeats_within`) |
|---|---|---|---|
| Bẫy 1 — Vị trí 0, 5, 7 cùng khóa, `k = 3` | `(5, 7)` / `[7]` | `(5, 7)` | `(5, 7)` / `[7]` |
| Bẫy 2 — Khác ngày & khác hoa/thường (`'12/03'`, `'14/03'`, `' kh07'`), `k = 2` | `(0, 2)` / `[2]` | `(0, 2)` | `(0, 2)` / `[2]` |
| Bẫy 3a — `k = 0` trên 3 bản ghi giống nhau | `None` / `[]` | `None` | `None` / `[]` |
| Bẫy 3b — Nhật ký rỗng `[]` hoặc `None`, `k = 3` | `None` / `[]` | `None` | `None` / `[]` |
| Bẫy 3c — `k = -1` | Báo `ValueError("k không được âm")` | `ValueError` | `ValueError` |
| Bẫy 4 — `clean([('A','P','1'), ('A','P','1'), ('B','P','1')], 1)` | Giữ `[('A','P','1'), ('B','P','1')]`, list gốc không đổi | `(0, 1)` | `(0, 1)` / `[1]`, `clean` giữ đúng 2 bản ghi, gốc giữ nguyên |
| Bẫy 5 — 200.000 bản ghi, `k = 150.000` | `repeats_within` trả 50.000 vị trí trong ≤ 2 giây | Quá giờ (không dùng cho dữ liệu lớn) | 50.000 vị trí, `pytest` xanh trong ~0,80s |
