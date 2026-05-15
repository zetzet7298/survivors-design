# Progression Economy

## Evidence có sẵn
- Luồng order/charge trong `bi/create_order.php`, `bi/charge.php`.
- Trạng thái đơn hàng trong DB `DbCreateChargeOrder`.

## Mapping ban đầu
- Purchase event -> cập nhật `Status/RetCode/SuccTime`.
- Economy sink/source chi tiết trong gameplay config: chưa đủ evidence.
