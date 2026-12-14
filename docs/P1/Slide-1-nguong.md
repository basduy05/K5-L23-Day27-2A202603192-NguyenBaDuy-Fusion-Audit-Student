# Cách nhóm T005 chọn sáu ngưỡng kiểm tra

Nhóm phân tích 41 track từ sequence 01–04 và giữ mức sai lệch góc 0,5° theo tiêu chí của lô.

| Dấu hiệu | Ngưỡng | Bằng chứng từ dữ liệu |
| --- | --- | --- |
| Sai lệch góc trên 0,5° | 3 frame liên tiếp | 12/240 cặp camera–frame vượt mức, đều ở cam03 của seq01. |
| Xe chạy lệch hơn xe đỗ | 6 px | 230/240 cặp dưới 5,82 px. 10 cặp còn lại từ 6,28 đến 13,79 px. |
| Biến động kích thước | CV 5% | 40/41 track có CV ≤ 2,1%. Track 3 của seq01 đạt 11,11%. |
| Thay đổi hướng | 120° | 40/41 track giữ nguyên hướng. Track 2 của seq03 đảo 180°. |
| Tốc độ giữa hai frame | 50 m/s | 765/767 bước dưới 14,07 m/s. Hai bước còn lại trên 84 m/s. |
| Thiếu điểm LiDAR | 3 frame liên tiếp | 800/808 hộp có ít nhất 10 điểm. Track 90 mất hết điểm ở 8 frame. |

## Lời trình bày của Hoàng Nhật Anh (P1)

Nhóm em so sánh 41 track trên bốn sequence. Với lỗi đồng bộ, em dùng mốc 1 m/s để tách xe đỗ và xe chạy. Trên cùng camera và cùng frame, em lấy trung vị sai số của xe chạy trừ trung vị của xe đỗ.

Có 230 trường hợp dưới 5,82 px. Mười trường hợp còn lại đều từ 6,28 px trở lên và tập trung ở cam05 của sequence 03. Vì vậy em chọn 6 px.

Với kích thước, nhóm đặt hệ số biến thiên ở mức 5%. Luật báo khi kích thước thay đổi trên 10% so với trung vị ba frame đầu. Ở sequence 01, hộp xe số 3 dài thêm 25% tại frame 10, còn cụm điểm thân xe vẫn giữ nguyên chiều dài.

## Căn cứ để đối chiếu

- [Ngưỡng và lý do chọn, dòng 4–11](../../ket-qua/thresholds.yaml#L4-L11). Mốc ba frame giúp bỏ qua dao động ngắn một đến hai frame, đồng thời có thể bỏ sót lỗi ngắn.
- Các cột `speed_ms`, `size_cv` và `max_yaw_jump_deg` trong bảng sức khỏe [01](../../ket-qua/track_health_01.csv), [02](../../ket-qua/track_health_02.csv), [03](../../ket-qua/track_health_03.csv) và [04](../../ket-qua/track_health_04.csv).
- [Cờ tại seq01](../../ket-qua/flags_01.csv#L2-L3), [seq03](../../ket-qua/flags_03.csv#L2-L5) và [seq04](../../ket-qua/flags_04.csv#L3). Luật thiếu điểm xét hộp có dưới 10 điểm sau khi lọc mặt đường.
- [Cách tính từng luật](../../scripts/fusion_checks_l2.py) và [báo cáo cá nhân của Nhật Anh](../../report/team/2A202603183_HoangNhatAnh.md).
