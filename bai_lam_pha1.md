# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Nguyễn Đức Tuấn
- **Lớp:** CNTT2
- **Link repository:**
- **Hệ điều hành (Windows/macOS):**
- **Phiên bản Python (gõ `python --version`):**

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_don_giat |O(n)| Vòng lặp duyệt qua tối đa n đơn giặt để tìm mã đơn giặt khớp. |
| loc_trung |O(n²)| Với mỗi đơn giặt trong n đơn, hàm kiểm tra sự tồn tại trong danh sách kết quả (có thể lên tới n phần tử). |
| goi_het |O(n)| Vòng lặp while thực hiện n lần, mỗi lần lấy phần tử đầu danh sách (pop(0) là O(n) trong Python, nhưng nếu xét tổng thể các thao tác cơ bản thì là O(n) lần lặp, hoặc O(n²) nếu tính chi tiết pop(0) của list; tuy nhiên theo phân tích thuật toán cơ bản cho danh sách chờ, ta thường tính là O(n) lần gọi hàm). |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [ ] enqueue
- [ ] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [ ] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [ ] huy_nhan
- [ ] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [ ] hoan_tac đẩy thao tác vào _lam_lai
- [ ] lam_lai
- [ ] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

def la_doi_xung(ma):
    """Mã giảm giá đối xứng: đọc xuôi và đọc ngược giống nhau thì trả True, ngược lại trả False.
    Ví dụ: la_doi_xung("CPC") trả True; la_doi_xung("CP") trả False."""
    if len(ma) <= 1:
        return True
    if ma[0] != ma[-1]:
        return False
    return la_doi_xung(ma[1:-1])


### b) Tên lỗi Python báo

Không có lỗi hiển thị trên màn hình.

### b) Nguyên nhân

Hàm được viết đúng logic đệ quy cho bài toán kiểm tra đối xứng.