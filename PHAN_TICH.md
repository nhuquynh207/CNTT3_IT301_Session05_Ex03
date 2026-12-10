# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | Nội dung hàng sau thao tác | Kết quả trả về |
|---|---|---|
| join YC01..YC04 |YC01, YC02, YC03, YC04|Không có |
|serve()|YC01, YC02, YC03|YC04
|serve()|YC01, YC02|YC03
|position("YC04")| YC01, YC02| ValueErrror
Thao tác làm sai thứ tự:là pop() vì lấy phần tử cuối hàng, khiến người đặt sau được phục vụ trước.

## 2. serve đúng; Big-O; hàng 300 và 200.000 người
Sửa pop() thành pop(0) để lấy người đứng đầu hàng.
Big-O: O(n).
Hàng 300 người: dịch chuyển tối đa 299 phần tử.
Hàng 200.000 người: dịch chuyển tối đa 199.999 phần tử.
## 3. position: vì sao nhỏ hơn một; mã không có
index() trả về vị trí bắt đầu từ 0 nên cần cộng thêm 1.

Nếu không tìm thấy mã, index() báo lỗi ValueError. Cần bắt lỗi và trả về None.
## 4. cancel
remove() báo lỗi ValueError khi mã không có trong hàng.
Cần bắt lỗi:
Có mã: xóa và trả về True.
Không có mã: trả về False.
## 5. Số phần tử phải xét trong trường hợp xấu nhất
Thao tác-position:Tối đa n phần tử
Thao tác-cancel:Tối đa n phần tử
## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|Hàng rỗng, serve() | none|đúng  |
|Hủy YC09 khi không có trong hàng|False|Đúng
|YC01 đứng đầu hàng|1|Đúng
|YC03 đứng cuối hàng gồm YC01, YC02, YC03|3|Đúng
