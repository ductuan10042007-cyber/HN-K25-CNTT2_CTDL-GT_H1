# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** NGUYỄN ĐỨC TUẤN 
- **Lớp:** CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/6b2394bc-ffb4-83ec-af5c-0d6baca0b058

## 4.6. Đơn giặt rời hàng chờ

> Chấm trực tiếp trên file cleanpro/hang_doi.py (phương thức roi_hang).

- [ ] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file cleanpro/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

..                                                                       [100%]
2 passed in 0.0Xs

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

TH1. Hàng rỗng, gọi roi_hang("DG-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True

TH2. Hàng chỉ có DG-111, đơn giặt đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True

TH3. Hàng DG-111, DG-222, DG-333; đơn giặt cuối rời hàng, sau đó thêm DG-444
   roi_hang trả True; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm DG-444: to_list() = ['DG-111', 'DG-222', 'DG-444']; size() = 3; head is None: False; tail is None: False

TH4. Hàng DG-111, DG-222; gọi roi_hang("DG-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng |Đúng|Trả False, hàng không thay đổi|
| TH2. Hàng chỉ có 1 đơn giặt, đơn giặt đó rời hàng |Đúng|head và tail đều bằng None, size = 0|
| TH3. Đơn giặt cuối rời hàng, sau đó thêm 1 đơn giặt mới |Đúng|tail cập nhật về node đứng trước|
| TH4. Mã đơn giặt không có trong hàng |Đúng|Trả False, hàng giữ nguyên|

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value |O(n)|Có thể phải duyệt toàn bộ hàng|
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) |O(1)|Chỉ cần thay đổi liên kết giữa các node|

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không. Vì vẫn phải tìm node theo giá trị value nên thời gian tìm kiếm vẫn là O(n). Danh sách liên kết đôi chỉ giúp thao tác gỡ node thuận tiện hơn, nhưng không làm giảm độ phức tạp tổng thể.
