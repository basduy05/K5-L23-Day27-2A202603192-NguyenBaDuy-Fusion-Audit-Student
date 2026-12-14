# Báo cáo cá nhân · Hoàng Nhật Anh · 2A202603183

## 1. Thông tin thành viên

Em là **Hoàng Nhật Anh**, MSSV **2A202603183**, thành viên **P1** của nhóm **T005**. Em phụ trách chọn ngưỡng kiểm tra, đối chiếu cờ trên sequence 01 và tổng hợp kết quả kiểm theo từng luật.

## 2. Phần việc phụ trách và đóng góp cụ thể

### Chọn ngưỡng từ sequence 01–04

Em đối chiếu 41 track trong bốn bảng `track_health` với số đo từng frame. Để tách xe đỗ và xe chạy, em dùng tốc độ trung vị 1 m/s làm mốc. Có 25 track ở mức 0,75 m/s trở xuống và 16 track còn lại từ 6,77 m/s trở lên.

Với mỗi camera ở từng frame, em lấy trung vị sai số chiếu của xe chạy trừ trung vị của xe đỗ. Trong 240 cặp camera–frame, 230 cặp có chênh lệch dưới 5,82 px. Mười cặp còn lại đều thuộc cam05 của sequence 03, từ frame 0 đến 9, với chênh lệch 6,28–13,79 px. Em chọn **6 px** vì mốc này nằm giữa hai nhóm. Khoảng cách giữa hai nhóm khá hẹp nên vẫn cần kiểm tra các trường hợp sát ngưỡng.

### Hai cờ em kiểm trên CVAT

| Vị trí kiểm tra trên sequence 01 | Quan sát và số đo | Nhận định của em |
| --- | --- | --- |
| cam03, frame 7 và 8, xe đỗ 2 và xe chạy 9 | Ở frame 7, hai hộp còn bám xe. Sang frame 8, cả hai cùng lệch về một phía. Trung vị sai số của cả nhóm xe đỗ tăng từ 1,46 lên 19,09 px, của nhóm xe chạy tăng từ 3,49 lên 22,17 px. | Cờ `calib_step` **đúng** tại mốc chuyển. Hai nhóm tăng gần bằng nhau, lần lượt 17,63 và 18,68 px. Em ưu tiên kiểm tra hiệu chuẩn cam03. |
| cam01, frame 9 và 10, track 3 | Hộp dài 4,35 m ở frame 9 và 5,44 m ở frame 10. Chiều rộng vẫn là 1,92 m và chiều cao vẫn là 1,54 m. Ở góc nhìn ngang, hai đầu hộp vượt khỏi cụm điểm LiDAR. | Cờ `size_drift` **đúng** tại frame 10. Chiều dài tăng 1,09 m, khoảng 25%, trong khi cụm điểm thân xe vẫn dài khoảng 4,35 m. Em xếp đây là lỗi nhãn (`LBL`). |

Em kiểm trực tiếp các mốc chuyển trong bảng. Khoảng frame 8–19 và 10–19 là phạm vi do script báo. Em đã đối chiếu từng dòng cờ với nhật ký của Cường và trạng thái xác minh do Duy cập nhật. Bốn lượt xem trên sequence 01 xác minh hai cờ. Trên cả bốn sequence, nhóm xác nhận đúng 8/8 cờ. Mỗi loại chỉ có một hoặc hai cờ nên em chưa thể kết luận bộ kiểm tra sẽ giữ được kết quả này trên dữ liệu mới.

### Một lần em đổi nhận định

Khi nhìn mặt trước của track 7 ở frame 2, em định ghi lỗi vì thấy một dải điểm nằm ngoài cạnh hộp. Đo lại theo phương ngang, độ lệch ở ba frame 1, 2 và 3 lần lượt khoảng 5,4 cm, 8,6 cm và 5,1 cm. Độ lệch giảm ngay ở frame kế tiếp nên em giữ ghi nhận này ở mức **chưa đủ căn cứ**. Biên 10 cm trong phép đếm điểm chỉ dùng để tìm điểm hỗ trợ, không phải tiêu chuẩn nghiệm thu nhãn.

### Dấu hiệu em dùng để phân biệt hiệu chuẩn và đồng bộ

Em so xe đỗ với xe chạy trên cùng camera, cùng thời điểm. Nếu cả hai nhóm cùng lệch từ một frame và tiếp tục lệch, em kiểm tra hiệu chuẩn trước. Nếu xe đỗ vẫn khớp và xe chạy lệch nhiều hơn, em kiểm tra thời gian chụp và cách ghép frame. Ví dụ, trên cam05 của sequence 03 ở frame 9, sai số của xe đỗ 3 khoảng 0,19 px, còn xe chạy 8 khoảng 38,35 px. Đây là số đo của hai xe riêng lẻ. Chênh lệch 9,7 px trong dòng cờ là số tổng hợp cho cả khoảng frame 0–9.

## 3. Bằng chứng

| Phần việc | Tệp và vị trí đối chiếu |
| --- | --- |
| Em chọn ngưỡng và ghi lý do | [thresholds.yaml, dòng 4–11](../../ket-qua/thresholds.yaml#L4-L11), gồm ngưỡng cố định 0,5°, sáu ngưỡng kiểm tra và mốc phân loại xe chạy. |
| Em đối chiếu phân bố từ bảng của Duy | [Sequence 01](../../ket-qua/track_health_01.csv), [02](../../ket-qua/track_health_02.csv), [03](../../ket-qua/track_health_03.csv) và [04](../../ket-qua/track_health_04.csv). |
| Em xác minh hai mốc trên sequence 01 | [flags_01.csv, dòng 2–3](../../ket-qua/flags_01.csv#L2-L3), đối chiếu với task `D27-T005-seq01`. |
| Em đối chiếu dấu hiệu lệch đồng bộ và đổi ID | [flags_03.csv, dòng 2 và 4–5](../../ket-qua/flags_03.csv#L2-L5), xem thêm [cách tính của script](../../scripts/fusion_checks_l2.py). |
| Em tính precision, so sánh hai nhóm xe và đánh giá ngưỡng trên sequence 02 | [Bảng kiểm tra của P1](../../ket-qua/check_report.md) và [bốn lượt P1 trong nhật ký](../../ket-qua/audit_log.csv#L8-L11). Số lượt ghi trong nhật ký còn cần đối chiếu với số ảnh CVAT tự hiển thị. |

AI hỗ trợ em tổng hợp số liệu và soạn báo cáo. Em kiểm lại trường hợp track 3 bằng cách đọc chiều dài hộp ở hai frame liên tiếp trên CVAT và so hai đầu hộp với cụm điểm LiDAR.

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**

   Em nghi camera và LiDAR lệch thời gian. Trong khoảng lệch đó xe chạy đã đổi vị trí, còn xe đỗ vẫn ở chỗ cũ. Em ưu tiên kiểm tra đồng hồ hoặc tín hiệu kích chụp của cảm biến (`SNS`). Nếu dấu thời gian gốc đúng nhưng quy trình ghép nhầm frame thì dùng `PRC`. Chỉ một xe lệch 10 px chưa đủ để kết luận nguyên nhân.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**

   Nhóm dùng sequence 05 để kiểm tra các ngưỡng đã chọn trên dữ liệu mới. Nếu xem kết quả rồi điều chỉnh ngưỡng, nhóm đã dùng chính dữ liệu đánh giá để chọn ngưỡng. Tag `lock-d27` ghi lại phiên bản dùng cho lần chạy duy nhất để người chấm có thể đối chiếu.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**

   Em nghi hai xe bị đổi ID hoặc tâm hộp của một xe bị đặt sai. Trước khi dùng lượt, em so tọa độ và cụm điểm 3D hai bên bước nhảy. Sau đó em mở đúng một ảnh ở frame sau bước nhảy, trên camera thấy cả hai vị trí. Ví dụ với track 4 và 6 của sequence 03, em chọn cam03 ở frame 12 và so với dữ liệu 3D của frame 11. Nếu hai hộp vẫn ôm hai xe đứng yên nhưng ID gần và xa hoán đổi, em kết luận đổi ID. Nếu một hộp rời cả thân xe lẫn cụm điểm và xe còn lại giữ ID, em nghi sai vị trí hộp.
