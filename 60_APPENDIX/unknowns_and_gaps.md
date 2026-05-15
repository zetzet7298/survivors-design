# Unknowns And Gaps

## Vấn đề chính còn thiếu
- Dump hiện tại không chứa asset client UI kiểu Unity (`*.unity3d`, `*.ab`, `*.assetbundle`, `assets_resources_ui_*` đều 0 match).
- Nhiều surface mới chỉ có API backend; thiếu file frontend caller tương ứng.
- Chưa thấy bảng config tên trực tiếp cho buff/skill/task/reward.

## Hướng đóng gap
1. Bổ sung client dump chứa UI bundle/prefab.
2. Re-run Phase 6 để build inventory màn hình game gốc (không chỉ GM/web admin).
3. Re-run Phase 5 khi có config tables gameplay bổ sung.
