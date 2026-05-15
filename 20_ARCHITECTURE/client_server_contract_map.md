# Client Server Contract Map

| Endpoint/File | Input chính | Output chính | Notes |
|---|---|---|---|
| auth/auth_sdk/auth.php | `device_id,channel_type,statistics_name` | auth_err hoặc process tiếp | dynamic auth impl theo channel |
| login/login.php | `token` | `{ret,info,uin}` | token lookup từ `accinfo` |
| bi/create_order.php | `uin,roleid,goodid,platformid,worldid,channel,device_id,ver` | `{ret,OrderID,...}` | insert order record |
| bi/charge.php | params từ SDK impl | success/error response | update order + notify world via UDP |
