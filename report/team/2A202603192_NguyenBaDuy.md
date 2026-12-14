# Báo cáo cá nhân · Nguyễn Bá Duy · 2A202603192

## 1. Thông tin thành viên

- Họ tên và MSSV: Nguyễn Bá Duy · 2A202603192
- Bí danh: P2
- Vai trò: Chạy công cụ kiểm định, cập nhật kết quả xác minh cờ từ P3 và quản lý các mốc Git của nhóm.

## 2. Phần việc phụ trách và đóng góp

- Đã chuẩn bị [kế hoạch Day 27](../../KE-HOACH-NHOM-DAY27.md), gồm phân vai, tệp bàn giao và lệnh chạy cho các mốc của nhóm.
- Đã kiểm tra Python và giao diện dòng lệnh của các script bằng `python -X utf8 check_setup.py`.
- Ngưỡng đề xuất và con số làm căn cứ: chờ thống kê track của sequence 01–04 và đối chiếu với Nhật Anh.
- Cờ đã xem trên CVAT: chờ dữ liệu thực hành và lượt kiểm do Cường điều phối. Khi xem, ghi sequence, camera, track, khoảng frame, đúng/sai và dấu hiệu quan sát.
- Lần đổi ý khi thấy số liệu mới: chờ kết quả kiểm thực tế để ghi nhận định ban đầu, số liệu mới và quyết định sau đối chiếu.
- Dấu hiệu phân biệt calibration và đồng bộ: so sánh độ lệch trên cùng camera và khoảng frame của xe đỗ với xe chạy. Nếu cả hai cùng lệch và độ lệch duy trì từ một frame, ưu tiên kiểm calibration. Nếu xe đỗ khớp còn xe chạy lệch theo tốc độ, ưu tiên kiểm đồng bộ.

## 3. Bằng chứng và trạng thái

| Hồ sơ P2 | Trạng thái khi chuẩn bị báo cáo |
| --- | --- |
| `ket-qua/track_health_01.csv` đến `track_health_04.csv` | Chờ gói thực hành của Coach. |
| `ket-qua/flags_01.csv` đến `flags_04.csv` | Chờ dữ liệu và ngưỡng P1. Cập nhật `checked` và `correct` sau khi P3 bàn giao kết quả xác minh. |
| Tag `lock-d27` | Tạo khi hồ sơ T1–T3 qua checkpoint `flags`. |
| `ket-qua/flags_holdout.csv` | Chờ Coach phát seq05 sau khi tag đã push. Chạy đúng một lần với ngưỡng đã khóa. |

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?** Nghi lệch đồng bộ thời gian giữa camera và LiDAR. Nếu timestamp lệch, vật đang chạy đổi vị trí giữa hai thời điểm đo, còn xe đỗ gần như giữ nguyên vị trí. Dùng `SNS` nếu lệch từ đồng hồ hoặc trigger cảm biến, hoặc `PRC` nếu bằng chứng chỉ ra bước ghép frame/timestamp. Đối chiếu thêm xe đỗ và xe chạy trên cùng camera.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?** Seq05 đo khả năng phát hiện lỗi trên dữ liệu giữ riêng. Khóa trước khi xem kết quả giữ cho phép đánh giá độc lập với việc chọn ngưỡng. Tag `lock-d27` lưu chính xác phiên bản để Coach đối chiếu với lần chạy duy nhất.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.** Có thể track bị đổi ID sang xe khác, hoặc cuboid của cùng xe bị đặt lệch mạnh ở một frame. Xin một lượt mở ảnh tại frame ngay sau bước nhảy, trên camera thấy rõ vùng hai xe. So danh tính và vị trí xe trong ảnh với cuboid chiếu lên ảnh, cụm LiDAR và trạng thái track ở frame trước nếu ảnh đó đã có trong quỹ. Nếu ID chuyển sang xe khác, ghi nghi đổi ID. Nếu vẫn là cùng xe nhưng cuboid lệch khỏi cụm điểm và thân xe, ghi nghi lỗi vị trí cuboid. Nếu bằng chứng thiếu thì ghi chưa đủ căn cứ.
