# System Overview

## Thành phần chính
- Web service PHP: `baozou_web_zs/*`.
- Battle config server-side: `home/mmog/.../battle_svr/cfg/battle_data/*`.

## Luồng nghiệp vụ quan trọng
1. Auth channel:
- `auth/auth_sdk/auth.php` nhận `channel_type`, load `auth_impl_<channel>.php`, verify, ghi DB process.
2. Login token:
- `login/login.php` nhận `token`, query `accinfo`, trả `uin`.
3. Create order:
- `bi/create_order.php` validate params, insert `DbCreateChargeOrder`, trả `OrderID`.
4. Charge callback:
- `bi/charge.php` kiểm tra order, gửi UDP msg tới world msg host/port, update trạng thái order.

## Kết luận clone
- Clone backend cần đủ 4 capability: `auth`, `login`, `create_order`, `charge_confirm`.
