# Level Examples Decoded

## Sample: Level_10000101.xml
- `m_levelId = 10000101`
- Collider set quan sát: `Right`, `Left`, `Top`, `Bottom`
- Mỗi collider có vertices serialized (`TSVector2`) + `m_loop=true` + `layer=9`

Ý nghĩa clone:
- Runtime level boundary có thể tái dựng bằng 4 collider biên.
- Dữ liệu đang ở dạng fixed-point serialized values, cần hàm decode chuẩn khi implement clone runtime.
