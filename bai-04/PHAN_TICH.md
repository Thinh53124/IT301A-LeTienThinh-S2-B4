# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ
Lệnh prices.sort(reverse=True) làm thay đổi trực tiếp list prices vì sort() sắp xếp tại chỗ.

Sửa bằng cách tạo list đã sắp xếp:
ranked = sorted(prices, reverse=True)
return ranked[:k]

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)
list.sort() sắp xếp list tại chỗ và trả về None. Vì vậy ranked nhận giá trị None; lệnh ranked[:k] gây lỗi TypeError vì không thể cắt lát giá trị None.

## 3. Bản sao trong average_price
Lệnh copy = prices[:] tạo một list mới chứa 100.000 phần tử nếu gian hàng có 100.000 sản phẩm. Hàm không cần bản sao này vì có thể duyệt trực tiếp prices mà không sửa list.

Trước khi sửa, bộ nhớ phụ là O(n) do tạo list copy. Sau khi sửa, bộ nhớ phụ là O(1) vì chỉ dùng các biến đơn như total và price.

## 4. ZeroDivisionError và cách sửa
Với prices = [], len(prices) bằng 0. Phép chia total / len(prices) trở thành phép chia cho 0 nên Python báo ZeroDivisionError.

Cần kiểm tra list rỗng trước khi tính tổng:
if not prices:
    return None
Sau đó mới duyệt list, tính tổng và chia cho số phần tử.

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết
Không. discounted = prices chỉ tạo thêm một tên tham chiếu đến cùng list; hai biến không đại diện cho hai list khác nhau.

Lệnh discounted[i] = discounted[i] * (100 - percent) // 100 ghi giá đã giảm vào từng vị trí của list gốc. Vì vậy prices cũng bị thay đổi.

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)
Duyệt trực tiếp từng giá trong prices, tính giá sau giảm vào một biến tạm rồi cập nhật biến cheapest nếu tìm thấy giá thấp hơn. Không cần tạo list giá sau giảm vì mục tiêu chỉ là tìm giá nhỏ nhất, có thể cập nhật kết quả nhỏ nhất ngay trong lúc duyệt.

Cách này chỉ dùng một số biến đơn nên bộ nhớ phụ là O(1), đồng thời không ghi dữ liệu vào prices.

## 7. Bảng độ phức tạp sau khi sửa

| Hàm                   | Thời gian | Bộ nhớ phụ |
|top_prices             | O(n log n)|   O(n)     |
|average_price          | O(n)      |   O(1)     |
|cheapest_after_discount| O(n)      |   O(1)     |
	