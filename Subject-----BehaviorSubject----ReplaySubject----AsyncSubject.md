**Subject**: chỉ nhận data sau khi đã subscribe.

**BehaviorSubject**: subscriber sẽ nhận được giá trị cuối cùng mà Subject emit khi nó bắt đầu subscribe.

**ReplaySubject**: Cũng tương tự BehaviorSubject, tuy nhiên dữ liệu đã emit được lưu lại với số lượng tùy ý (được cấu hình lúc khai báo). Khi subscriber bắt đầu subscribe thì nó sẽ nhận được số lượng giá trị đã emit trước đó tương ứng.

**AsyncSubject**: Chỉ emit giá trị cuối cùng lúc nó complete bởi hàm complete().