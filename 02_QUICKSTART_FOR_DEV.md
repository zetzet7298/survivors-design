# Quickstart For Dev

1. Đọc `20_ARCHITECTURE/system_overview.md` để nắm pipeline auth/login/payment.
2. Đọc `31_LEVEL_BIBLE/level_index_full.tsv` để xác định phạm vi level thật.
3. Đọc `40_CONFIG_SPECS/config_master_index.csv` trước khi code combat/progression.
4. Khi làm UI clone, đọc `45_SCREEN_DESIGN_BIBLE/screen_spec_cards/*.md` + `screen_parity_scorecard.csv`.
5. Check `60_APPENDIX/gap_register.csv` và `60_APPENDIX/unknowns_and_gaps.md` trước khi kết luận task xong.

## Gate dùng trong triển khai
- Không pass phase nếu còn gap `open` trong register tương ứng.
- Không coi sample bằng full coverage.
