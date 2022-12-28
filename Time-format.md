### 1. UTC : Coordinated Universal Time
- UTC không phải là múi giờ
- GIờ UTC được viết bằng bốn chữ số sau:
  + Hai số chỉ giờ từ 00 tới 23
  + Hai số chỉ phút từ 00 tới 59
  + Không có dấu giữa các số này. Ví dụ 3 giờ 8 phút chiều được viết là 1508.

**Ví dụ:**
```
Thế giới được chia thành khoảng 24 múi giờ
VietNam là UTC + 7 :  UTC đi chậm hơn so với Việt Nam 7 tiếng đồng hồ.
Giờ của Việt Nam là +7 mà giờ UTC là + 0 => khi giờ UTC là 0h30′ thì giờ Việt Nam sẽ là 7h30′.
```

### 2. GMT : Greenwich Mean Time - Giờ chuẩn Greenwich
- GMT là múi giờ


### 3. So sánh GMT vs UTC
+ Chênh lệch thời gian giữa UTC và GMT nằm trong các phân số của giây ( Do cách tính toán khách nhau)
+ Vì vậy, đối với các mục đích chung, cả hai lần được coi là như nhau.


### 4. ISO 8601 - Tiêu chuẩn định dạng thời gian
![image](https://user-images.githubusercontent.com/38683698/209826226-f3ae6d24-3ede-4d8d-bd31-d5832cc9d224.png)

Chú ý: Ngày và giờ được kết nối bằng chữ "T" và được viết. Múi giờ được biểu thị là "+09:00" dưới dạng thời gian chênh lệch so với UTC và trong trường hợp UTC, nó được biểu thị là "Z".

VD: https://dencode.com/en/date/iso8601
```
2022-12-27T06:59:18.000Z [ISO 8601] = 2022-12-27T13:59:18+07:00 [UTC]
```