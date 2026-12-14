# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: T005
- Lớp / Level: L2
- Nhánh thực hiện: A
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27`: xem `ket-qua/thresholds.yaml`
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md`
- Quỹ lượt mở ảnh đã dùng (chi tiết trong `ket-qua/audit_log.csv`): ...

Trên sequence 01–04, bộ kiểm tra báo 8 cờ. Nhóm đã xem 8 và xác nhận đúng 8/8.

| Sequence | Đối tượng | Frame | Luật | Giá trị | Đúng/đã xem | Mã nguyên nhân |
| --- | --- | --- | --- | --- | ---: | --- |
| 01 | cam03 | 8–19 | `calib_step` | 1,10° | 1/1 | SNS |
| 01 | track 3 | 10–19 | `size_drift` | 25% | 1/1 | LBL |
| 03 | cam05 | 0–9 | `moving_only` | 9,7 px | 1/1 | SNS |
| 03 | track 2 | 6–9 | `yaw_flip` | đảo 180° | 1/1 | LBL |
| 03 | track 4 và 6 | 11–12 | `implied_speed` | 84 m/s | 2/2 | LBL |
| 04 | track 5 | 0–19 | `size_plausible` | dài 9,50 m | 1/1 | LBL |
| 04 | track 90 | 4–11 | `no_support` | 0 điểm LiDAR | 1/1 | MDL hoặc LBL |

**Calibration hay đồng bộ.** Số dưới đây là độ lệch trung vị (px) giữa tâm hình chiếu cuboid và tâm phát hiện 2D gần nhất.

| Đoạn | Xe đỗ | Xe chạy | Nhận định |
| --- | ---: | ---: | --- |
| seq01 cam03, frame 0–7 | 1,4 | 2,9 | Mốc trước lỗi |
| seq01 cam03, frame 8–19 | 18,7 | 20,5 | Hai nhóm cùng lệch từ frame 8 và giữ nguyên: calibration |
| seq03 cam05, frame 0–9 | 1,9 | 12,5 | Chỉ xe chạy lệch: đồng bộ |
| seq03 cam05, frame 10–19 | 2,1 | 5,0 | Xe chạy còn lệch dưới ngưỡng 6 px, không lên cờ |

**Giới hạn của bằng chứng**

- Mỗi luật chỉ có 1–2 cờ và chưa gặp cờ sai, nên mẫu chưa đủ để kết luận ngưỡng không báo nhầm.
- `yaw_flip` được xác nhận bằng dữ liệu góc xoay; ảnh cam03 chưa cho thấy rõ hướng đầu xe.
- Sequence 02 không có cờ và nhóm chưa mở ảnh của sequence này.
- Detection 2D là bản mô phỏng (hình chiếu thật cộng nhiễu khoảng 1 px), không phải detector thật.

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27`:

...

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

...

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Phần cộng điểm Xưởng tính năng CVAT: nhóm không làm.
- Sử dụng AI: hỗ trợ tính số liệu, soạn nhật ký và báo cáo. Kết luận khi nhìn ảnh do thành viên tự xem trên CVAT. Ý kiến của Coach về việc dùng AI: ...
