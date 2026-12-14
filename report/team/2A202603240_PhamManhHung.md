# Báo cáo cá nhân — PhamManhHung-2A202603240

## 1. Thông tin thành viên

- Họ tên: Phạm Mạnh Hùng
- MSSV: 2A202603240
- Email: satan22072005@gmail.com
- Bí danh & vai trò trong nhóm: P4 · Trưởng QC (kiểm bằng chứng CVAT `sequence_04`, lập `ket-qua/qc6.csv` và `ket-qua/decision.md`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất đối chiếu phân bố trên `sequence_04` từ `ket-qua/track_health_04.csv`: 3 track xe đỗ chuẩn (`track 3, 4, 6`) có `median_residual_px` chỉ `1,7–1,8 px`, 4 track xe chạy (`track 7, 8, 9, 10`) có tốc độ `8,37–13,14 m/s` và độ lệch `1,5–4,4 px`; phát hiện sớm 2 bất thường là `track 5` (`l_mean = 9,50 m`, `median_residual_px = 8,5 px`) và `track 90` (chỉ 8 frame, không có độ lệch 2D khớp) để nhóm kiểm tra bằng `size_plausible` và `no_support`.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):
  - `sequence_04 / frame 5 / track 5 / cam01` (luật `size_plausible`, `l=9.50 w=1.77 h=1.50`): **Cờ ĐÚNG (`correct=yes`)**, vì trên ảnh `cam01` là xe con bình thường nhưng cuboid vẽ quá dài (`9,50 m`) vượt xa thân xe (mã nguyên nhân `LBL`).
  - `sequence_04 / frame 6 / track 90 / cam01` (luật `no_support`, `< 10 pts`): **Cờ ĐÚNG (`correct=yes`)**, vì trên ảnh `cam01` trong hộp không có xe thật và LiDAR không có cụm điểm thân xe — là box ma / `ghost` (mã nguyên nhân `MDL`/`LBL`).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu nhìn `track_health_04.csv` thấy `track 5` có `l_mean = 9,50 m` và `median_residual_px = 8,5 px`, mình dự đoán đây có thể là xe tải/xe buýt dài thật (dễ là báo động giả của luật `size_plausible`); nhưng khi kiểm tra số đo chiều rộng/cao (`w=1,77 m, h=1,50 m`) và mở ảnh `cam01` frame 5 trên CVAT thì thấy thực tế là xe con bị gán nhãn hộp quá dài → đổi sang kết luận cờ **ĐÚNG** (lỗi `LBL`).
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu (`px`) giữa **xe đỗ** và **xe chạy** trên cùng camera. Nếu **xe đỗ và xe chạy lệch giống nhau** (thường thành bước nhảy từ một frame rồi giữ nguyên — như `seq01 cam03` frame 8–19: xe đỗ `18,71 px`, xe chạy `20,53 px`) thì là lỗi **calibration**; nếu **xe đỗ khớp khít, chỉ xe chạy bị lệch và lệch tăng theo vận tốc** (như `seq03 cam05` frame 0–9: xe đỗ `1,93 px`, xe chạy `12,48 px`) thì là lỗi **đồng bộ thời gian**.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/flags_04.csv` (dòng 2–3): xác minh 2 cờ `size_plausible` (`track 5`, frame `0–19`) và `no_support` (`track 90`, frame `4–11`), cả hai `checked=yes, correct=yes`.
  - `ket-qua/audit_log.csv` (dòng 12–13): 2 lượt xem của `P4` tại `sequence_04`, `cam01`, frame `5` (`track 5`) và frame `6` (`track 90`).
  - `ket-qua/qc6.csv` (dòng 2–16): lập phiếu QC 6 cho đủ 15 cặp `camera × sequence` (`sequence_01`–`04` dựa trên 8/8 cờ đã xác nhận; `sequence_05` cập nhật theo 3 cờ trong `flags_holdout.csv`, đặt `Hold / chua_kiem` do chưa mở ảnh CVAT).
  - `ket-qua/decision.md`: lập bảng quyết định bàn giao theo đơn vị nhỏ nhất có bằng chứng (`Rework` cho từng camera/track lỗi đã xác minh ở `01–04`; `Hold` kèm điều kiện mở ảnh xác minh cho 3 cờ `sequence_05` và các camera chưa kiểm).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng ở **đồng bộ thời gian (time synchronization)** giữa camera và LiDAR (`moving_only`). Vì xe đỗ không di chuyển nên lệch thời điểm không làm hộp trượt khỏi thân xe, trong khi xe đang chạy đã đi thêm một quãng đường trong khoảng lệch thời gian khiến hình chiếu hộp 3D lệch `10 px`. Mã nguyên nhân: **`SNS`** (cảm biến) hoặc **`PRC`** (quy trình/xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ `sequence_05` là tập kiểm tra độc lập (**holdout**), tránh việc nhìn kết quả của `sequence_05` rồi chỉnh lại ngưỡng cho khớp (gây rò rỉ dữ liệu / quá khớp). Nhờ khóa ngưỡng tại tag `lock-d27`, nhóm đánh giá trung thực được độ tin cậy của bộ ngưỡng và bộ luật trên dữ liệu mới chưa từng thấy.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - Hai nguyên nhân có thể: (1) **Nhảy `track_id` (`ID swap`)** — mã track của xe này nhảy sang một xe khác ở vị trí xa hơn giữa hai frame liên tiếp; (2) **Gán nhãn nhảy vị trí sai đột ngột** (hộp của cùng một track bị đặt lệch hẳn sang vị trí trống/sai vật thể ở một frame, hoặc bị mất frame làm khoảng thời gian thực tế lớn hơn `0,1 s`).
     - Một lượt mở ảnh để phân biệt: Mở ảnh camera tại **frame xảy ra bước nhảy** để kiểm tra xem cuboid mang `track_id` đó đang **ôm một chiếc xe khác** (dấu hiệu `ID swap`, nhất là khi có một `track_id` khác cũng báo `implied_speed` tương tự ở cùng cặp frame) hay **bị đặt lệch ra khoảng trống / sai vị trí** trong khi không có xe thứ hai đổi chỗ.
