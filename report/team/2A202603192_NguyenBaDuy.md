# Báo cáo cá nhân · Nguyễn Bá Duy · 2A202603192

## 1. Thông tin thành viên

- Họ tên và MSSV: Nguyễn Bá Duy · 2A202603192
- Bí danh: P2
- Vai trò: Chạy công cụ kiểm định, cập nhật kết quả xác minh cờ từ P3 và quản lý các mốc Git của nhóm.

## 2. Phần việc phụ trách và đóng góp

- Đã chuẩn bị [kế hoạch Day 27](../../KE-HOACH-NHOM-DAY27.md), gồm phân vai, tệp bàn giao và lệnh chạy cho các mốc của nhóm.
- Đã kiểm tra Python và giao diện dòng lệnh của các script bằng `python -X utf8 check_setup.py`.
- Đã chạy thống kê `track_health_01.csv` đến `track_health_04.csv` (41 track) và chạy `scripts/fusion_checks_l2.py` với ngưỡng T005 của P1 (`ket-qua/thresholds.yaml`), thu được 8 cờ trên `sequence_01`–`04`.
- Đã cập nhật trạng thái `checked=yes, correct=yes` cho đủ 8/8 cờ trong `ket-qua/flags_01..04.csv` theo bằng chứng từ `audit_log.csv` (P1, P3, P4).
- Đã khóa ngưỡng tại tag `lock-d27` (commit `fb4edb3`) sau khi đạt `labkit --checkpoint flags`, kiểm tra `git diff lock-d27 -- ket-qua/thresholds.yaml` trống, và chạy `sequence_05` đúng 1 lần lúc `2026-12-14 21:35:27 +07:00` → xuất `ket-qua/flags_holdout.csv` (3 cờ: `calib_step` 0,75° trên `cam01` frame 12–19; `implied_speed` 95 m/s trên `track 3` và 91 m/s trên `track 8` tại frame 14–15).
- Ngưỡng đề xuất và con số làm căn cứ: sử dụng bộ 6 ngưỡng của P1 dựa trên 41 track `track_health_01..04.csv` (`calib_deg=0.5`, `calib_min_frames=3`, `moving_px=6.0`, `size_cv=0.05`, `yaw_jump_deg=120`, `v_max_car_ms=50`, `no_support_frames=3`).
- Dấu hiệu phân biệt calibration và đồng bộ: so sánh độ lệch trên cùng camera và khoảng frame của xe đỗ với xe chạy. Nếu cả hai cùng lệch và độ lệch duy trì từ một frame (`seq01 cam03` frame 8–19: xe đỗ 18,71 px, xe chạy 20,53 px), ưu tiên kiểm calibration. Nếu xe đỗ khớp còn xe chạy lệch theo tốc độ (`seq03 cam05` frame 0–9: xe đỗ 1,93 px, xe chạy 12,48 px), ưu tiên kiểm đồng bộ.

## 3. Bằng chứng và trạng thái

| Hồ sơ P2 | Trạng thái hoàn thành |
| --- | --- |
| `ket-qua/track_health_01.csv` đến `track_health_04.csv` | Hoàn thành (41 track trên 4 sequence, commit `f445ec4`). |
| `ket-qua/flags_01.csv` đến `flags_04.csv` | Hoàn thành, đã cập nhật `checked=yes, correct=yes` cho đủ 8/8 cờ. |
| Tag `lock-d27` | Đã kiểm `labkit --checkpoint flags`, tạo tag `lock-d27` tại commit `fb4edb3` và push lên `origin`. |
| `ket-qua/flags_holdout.csv` | Đã chạy đúng 1 lần trên `sequence_05` lúc `2026-12-14 21:35:27 +07:00` với ngưỡng tại `lock-d27` (3 cờ, đạt `labkit --checkpoint holdout`). |

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?** Nghi lệch đồng bộ thời gian giữa camera và LiDAR. Nếu timestamp lệch, vật đang chạy đổi vị trí giữa hai thời điểm đo, còn xe đỗ gần như giữ nguyên vị trí. Dùng `SNS` nếu lệch từ đồng hồ hoặc trigger cảm biến, hoặc `PRC` nếu bằng chứng chỉ ra bước ghép frame/timestamp. Đối chiếu thêm xe đỗ và xe chạy trên cùng camera.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?** Seq05 đo khả năng phát hiện lỗi trên dữ liệu giữ riêng. Khóa trước khi xem kết quả giữ cho phép đánh giá độc lập với việc chọn ngưỡng. Tag `lock-d27` lưu chính xác phiên bản để Coach đối chiếu với lần chạy duy nhất.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.** Có thể track bị đổi ID sang xe khác, hoặc cuboid của cùng xe bị đặt lệch mạnh ở một frame. Xin một lượt mở ảnh tại frame ngay sau bước nhảy, trên camera thấy rõ vùng hai xe. So danh tính và vị trí xe trong ảnh với cuboid chiếu lên ảnh, cụm LiDAR và trạng thái track ở frame trước nếu ảnh đó đã có trong quỹ. Nếu ID chuyển sang xe khác, ghi nghi đổi ID. Nếu vẫn là cùng xe nhưng cuboid lệch khỏi cụm điểm và thân xe, ghi nghi lỗi vị trí cuboid. Nếu bằng chứng thiếu thì ghi chưa đủ căn cứ.
