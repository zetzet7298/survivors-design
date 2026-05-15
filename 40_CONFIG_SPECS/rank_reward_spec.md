# Rank Reward Spec

## Evidence đã thấy
- Runtime rank server:
  - `home/mmog/center_server_900/runenv/rank_svr/bin/rank_svr`
  - `home/mmog/center_server_900/runenv/rank_svr/cfg/rank_svr.xml`
- SQL rank data:
  - `sql/global_rank_data.sql`
  - `sql/global_rank_data_*.sql`

## Spec clone tối thiểu
- Module rank service độc lập (poll/update ranking state).
- Data source ban đầu từ bảng rank data dump.
- API/query contract cụ thể cần reverse thêm từ binary hoặc config meta.

Trạng thái: partial (đã có source cụm rank, chưa đủ reward schema chi tiết).
