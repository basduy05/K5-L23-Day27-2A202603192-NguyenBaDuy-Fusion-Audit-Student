# Báo cáo cá nhân · Nguyễn Đức Cường · 2A202603040

## 1. Thông tin thành viên

- Họ tên: Nguyễn Đức Cường
- MSSV: 2A202603040
- Email: cuongsher@gmail.com
- Bí danh & vai trò trong nhóm: P3 của nhóm T005, trưởng nhật ký kiêm điều phối

## 2. Phần việc phụ trách và đóng góp cụ thể

Em chia lượt mở ảnh cho cả nhóm, ghi `audit_log.csv`, kiểm các cờ của sequence 03 và tổng hợp báo cáo nhóm, slide.

### Ngưỡng

Nhật Anh (P1) là người chọn ngưỡng, em không đề xuất con số nào. Em dùng các ngưỡng đó để xếp lượt xem. Bộ kiểm tra báo 8 cờ trên sequence 01–04, mỗi luật chỉ có 1–2 cờ, nên nhóm xem hết cả 8.

### Một cờ em đã xem trên CVAT

Cờ `implied_speed` của track 4 và track 6, sequence 03, cam03, frame 11 và 12.

| | Frame 11 | Frame 12 |
| --- | --- | --- |
| Track 4 | x = 23,03 m, hộp dài 4,42 m | x = 31,48 m, hộp dài 4,48 m |
| Track 6 | x = 31,54 m, hộp dài 4,48 m | x = 23,09 m, hộp dài 4,42 m |

Ở frame 11, xe gần mang ID 4 và xe xa mang ID 6. Sang frame 12, hai ID đổi chỗ trong khi hai xe gần như đứng yên. Vị trí và kích thước hộp cũng hoán đổi theo. Tốc độ 84 m/s là do ID nhảy khoảng 8,4 m trong 0,1 giây, không phải xe chạy nhanh. Em kết luận cả hai cờ **đúng**, nguyên nhân là đổi ID (`LBL`).

### Một lần em đổi ý

Ban đầu em định mở bốn frame 5, 6, 11 và 12 của sequence 03. Khi Nhật Anh báo CVAT tự hiện cả ba camera, em tính lại: bốn frame có thể thành 12 ảnh, vượt mức 10 lượt mỗi sequence. Em đổi sang frame 9, 11 và 12, vì frame 9 nằm trong cả hai khoảng cờ `moving_only` và `yaw_flip`. Lúc xem em mở nhầm frame 5, nên số ảnh đã hiện ra ở sequence 03 ít nhất là 12. Em vẫn ghi frame 5 vào nhật ký và không dùng nó để xác nhận cờ. Lần sau em sẽ kiểm số frame và đóng bớt khung camera trước khi mở.

### Dấu hiệu em tin nhất để phân biệt calibration và đồng bộ

Em nhìn xe đỗ trước. Trên cam05 của sequence 03, frame 0–9, xe đỗ lệch trung vị 1,9 px còn xe chạy lệch 12,5 px, nên em nghiêng về lệch đồng bộ. Ở frame 9, em thấy hộp track 8 trượt khỏi thân xe trong khi track 3 vẫn ôm sát. Trên cam03 của sequence 01, frame 8–19, xe đỗ lệch 18,7 px và xe chạy 20,5 px. Hai nhóm lệch gần như nhau nên đó là calibration.

### Điều em chưa chắc

Với cờ `yaw_flip` của track 2, ảnh cam03 không cho em thấy rõ hướng đầu xe. Em xác nhận cờ dựa vào dữ liệu: góc xoay là −180° ở frame 5, 0° ở frame 6–9 rồi về −180° ở frame 10, trong khi xe gần như đứng yên.

## 3. Bằng chứng

| Phần việc | Tệp và vị trí đối chiếu |
| --- | --- |
| Nhật ký lượt mở ảnh của cả nhóm | [audit_log.csv](../../ket-qua/audit_log.csv) |
| Cờ em xác minh trên sequence 03 | [flags_03.csv, dòng 2–5](../../ket-qua/flags_03.csv#L2-L5), các dòng `sequence_03` trong `audit_log.csv` |
| Thông tin nhóm và ghi nhận T1 (số liệu do Nhật Anh gửi) | [TEAM.md](../../TEAM.md) |
| Tổng hợp kết quả nhóm | [group_report.md](group_report.md), `ket-qua/present.pdf` |

AI hỗ trợ em tính số liệu, soạn nhật ký, báo cáo và slide. Em tự mở CVAT để xem các cờ của sequence 03.

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**

   Nhiều khả năng ảnh và LiDAR không cùng thời điểm, mã `SNS`. Nếu camera bị xoay thì xe đỗ cũng phải lệch, mà ở đây xe đỗ vẫn khớp. Nếu tìm ra lỗi nằm ở bước ghép frame khi xử lý dữ liệu thì em ghi `PRC`. Em sẽ xem thêm vài xe có tốc độ khác nhau: nếu xe càng nhanh càng lệch thì nghi ngờ này chắc hơn.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**

   Sequence 05 dùng để thử xem ngưỡng có còn đúng trên dữ liệu nhóm chưa thấy hay không. Nếu chạy xong rồi sửa ngưỡng cho đẹp thì kết quả không còn nói lên điều đó. Tag `lock-d27` chứng minh ngưỡng đã có trước lần chạy.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**

   Hai khả năng là hai xe bị đổi ID cho nhau, hoặc hộp của một xe bị đặt sai vị trí ở một frame. Em mở frame ngay sau bước nhảy, trên camera thấy được cả vị trí cũ và vị trí mới. Nếu mỗi vị trí đều có xe, hộp vẫn ôm xe và chỉ có ID đổi chỗ thì đó là đổi ID. Nếu hộp nằm ở chỗ không có xe thì đó là sai vị trí hộp. Track 4 và 6 của sequence 03 thuộc trường hợp đầu.
