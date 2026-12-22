# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên: Nguyễn Cao Nguyên**
- **Lớp: CNTT3**
- **Link repository: https://github.com/nguyencaonguyen135/HN-K25-CNTT3_CTDLGT_H01**
- **Hệ điều hành (Windows/macOS): Windows**
- **Phiên bản Python (gõ `python --version`): 3.14**

## 4.1. Phân tích độ phức tạp


| Hàm           | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                     |
| -------------- | --------------------------------------- | -------------------------------------- |
| tim_khach_tiem | O(n)                                    | Tìm kiếm khách tiêm qua danh sách |
| loc_trung      | O(n^2)                                  | So sánh các mã trùng               |
| goi_het        | O(n)                                    | Duyệt toàn bộ danh sách tiêm      |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X]  enqueue
- [X]  dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X]  size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X]  huy_tiem
- [X]  hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X]  hoan_tac đẩy thao tác vào _lam_lai
- [X]  lam_lai
- [X]  dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
VAAX
```

### b) Tên lỗi Python báo

```text

```

### b) Nguyên nhân
