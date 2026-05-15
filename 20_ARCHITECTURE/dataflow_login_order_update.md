# Dataflow Login Order Update

1. Login:
- client gửi `token` -> `login.php`
- server query `accinfo` -> trả `uin`.

2. Tạo order:
- client gửi context user/good/world -> `create_order.php`
- server insert `DbCreateChargeOrder(Status=0)` -> trả `OrderID`.

3. Charge callback:
- SDK callback vào `charge.php`
- server verify order + gọi world msg UDP (`Cmd=2`) + update `Status=1`, `SuccTime`.
