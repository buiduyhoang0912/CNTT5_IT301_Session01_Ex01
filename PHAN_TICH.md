# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
Với danh sách 4 đơn, điều kiện i < len(orders) - 1 thành i < 3 nên i chỉ chạy qua 0, 1, 2.
Đơn không bao giờ được xét là đơn cuối cùng ở vị trí 3 (mã DH1004).

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | DH0901 (Đã giao) | Không phải đơn hủy, tăng checked, chưa khớp mã nên i tăng lên 1 |
| 2 | 1 | 1 | DH0902 (Đã hủy) | Gặp continue nên nhảy thẳng về đầu vòng lặp |
| 3 | 1 | 1 | DH0902 (Đã hủy) | i vẫn là 1, lại gặp continue như lượt 2 |

Từ lượt 2 trở đi, giá trị của i không đổi nữa (đứng yên ở 1).

Vì sao vòng lặp không dừng: Khi gặp đơn Đã hủy, lệnh continue bỏ qua i += 1 và nhảy lên đầu vòng while luôn. i kẹt mãi ở 1 < 2 nên lặp vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
Dòng lệnh bỏ qua i += 1 là lệnh continue trong nhánh kiểm tra đơn Đã hủy.

Viết lại thân vòng lặp để lượt nào i cũng tăng:
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1

## 4. Đơn đã hủy có được cộng vào checked không
Trong code cũ là không, vì lệnh continue chạy trước dòng checked += 1. Theo quy ước thì đơn nào đọc qua cũng phải tính là 1 nên phải đưa checked += 1 lên đầu vòng lặp.

## 5. Tra mã DH0902 phải trả về gì
Phải trả về (None, 3). Không được trả về vị trí 1 vì đơn Đã hủy coi như không có, hàm phải bỏ qua DH0902 rồi xét tiếp DH0903 ở cuối mới kết thúc với None và tổng 3 đơn đã xét.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Khi khách có n đơn (n >= 1):
Tốt nhất: 1 đơn (đơn cần tìm nằm ngay ở vị trí đầu tiên và chưa bị hủy).
Xấu nhất: n đơn (khi mã nằm ở đơn cuối, không có trong danh sách, hoặc mã thuộc đơn đã hủy nên phải duyệt hết n đơn).

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | today, tìm DH1004 | (3, 4) | (3, 4) |
| Mã không có | today, tìm DH9999 | (None, 4) | (None, 4) |
| Danh sách rỗng | [], tìm DH1001 | (None, 0) | (None, 0) |
