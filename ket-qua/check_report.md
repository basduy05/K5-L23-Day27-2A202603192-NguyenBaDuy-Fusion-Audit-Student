# Kiểm tra cờ trên sequence 01–04 · T005

**Hoàng Nhật Anh (P1) · L2 · Nhánh A**

Đối chiếu [nhật ký xác minh](audit_log.csv) với [bốn tệp cờ tại commit 29a472e](https://github.com/basduy05/K5-L23-Day27-2A202603192-NguyenBaDuy-Fusion-Audit-Student/tree/29a472eafca2bc6e2504a8e6d4d045db5271f783/ket-qua), nhóm xác nhận đúng **8/8 cờ**. Mỗi loại chỉ có một hoặc hai cờ. Kết quả này chưa cho biết bộ kiểm tra bỏ sót bao nhiêu lỗi hoặc sẽ báo nhầm bao nhiêu lần trên dữ liệu mới.

## 1. Precision theo luật

Mỗi dòng cờ được tính một lần. Nhóm ghép cờ với nhật ký theo sequence, luật, camera hoặc track và khoảng frame. Ảnh trước thời điểm xảy ra lỗi dùng làm mốc so sánh. Cột cuối dẫn tới dòng cờ và các lượt kiểm liên quan, tính tiêu đề CSV là dòng 1.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Bằng chứng |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| `calib_step` | 01 | 1 | 1 | 1 | 0 | 1/1 | [cam03, frame 8–19](flags_01.csv#L2) · [Lượt kiểm](audit_log.csv#L8-L9). Xe đỗ 2 và xe chạy 9 cùng lệch trái từ frame 8. Sai lệch góc trung vị quy đổi là 1,10°. |
| `moving_only` | 03 | 1 | 1 | 1 | 0 | 1/1 | [cam05, frame 0–9](flags_03.csv#L2) · [Lượt kiểm](audit_log.csv#L4). Ở frame 9, hộp xe chạy 8 trượt khỏi thân xe, hộp xe đỗ 3 vẫn khớp. |
| `size_plausible` | 04 | 1 | 1 | 1 | 0 | 1/1 | [Track 5, frame 0–19](flags_04.csv#L2) · [Lượt kiểm](audit_log.csv#L12). Ở frame 5 trên cam01, hộp dài 9,50 m vượt thân xe con và vượt mức tối đa 6 m. |
| `size_drift` | 01 | 1 | 1 | 1 | 0 | 1/1 | [Track 3, frame 10–19](flags_01.csv#L3) · [Lượt kiểm](audit_log.csv#L10-L11). Từ frame 9 sang 10, hộp dài từ 4,35 lên 5,44 m, tăng 25% trong khi cụm điểm vẫn dài khoảng 4,35 m. |
| `yaw_flip` | 03 | 1 | 1 | 1 | 0 | 1/1 | [Track 2, frame 6–9](flags_03.csv#L3) · [Lượt kiểm](audit_log.csv#L5). Góc yaw từ −180° ở frame 5 chuyển sang 0° ở frame 6–9 rồi về −180° ở frame 10. Ảnh chưa rõ đầu xe, nhóm xác nhận bước nhảy bằng dữ liệu góc. |
| `implied_speed` | 03 | 2 | 2 | 2 | 0 | 2/2 | [Track 4 và 6, frame 11–12](flags_03.csv#L4-L5) · [Lượt kiểm](audit_log.csv#L6-L7). Xe gần đổi ID 4 sang 6, xe xa đổi 6 sang 4. Hai xe gần như đứng yên nhưng mỗi ID có tốc độ suy ra khoảng 84 m/s. |
| `no_support` | 04 | 1 | 1 | 1 | 0 | 1/1 | [Track 90, frame 4–11](flags_04.csv#L3) · [Lượt kiểm](audit_log.csv#L13). Tám frame liên tiếp có 0 điểm hỗ trợ. Ở frame 6 trên cam01 không thấy xe trong hộp. Nhóm chưa chốt mã MDL hay LBL. |
| **Tổng** | **01–04** | **8** | **8** | **8** | **0** | **8/8** | Một lần đổi ID sinh hai dòng cờ, mỗi track một dòng. |

Sáu luật trong [cấu hình](thresholds.yaml#L15) sinh bảy loại cờ vì [hàm `size_drift`](../scripts/fusion_checks_l2.py) cũng kiểm tra hướng. Cả tám dòng đều có `checked=yes` và `correct=yes`, khớp với các kết luận trong nhật ký. Nhóm đã kiểm hết các cờ của từng loại.

## 2. Phân biệt lỗi hiệu chuẩn và lệch đồng bộ

Nhóm dùng tốc độ trung vị của track để tách xe đỗ (≤ 1 m/s) và xe chạy (> 1 m/s). Bảng ghi trung vị khoảng cách giữa tâm hình chiếu hộp và tâm phát hiện 2D gần nhất của từng nhóm trong cả đoạn, theo [cách tính của bộ kiểm tra](../scripts/fusion_checks_l2.py).

| Sequence | Camera | Frame | Xe đỗ (px) | Xe chạy (px) | Nhận định |
| --- | --- | --- | ---: | ---: | --- |
| 01 | cam03 | 0–7 | 1,37 | 2,89 | Mốc trước khi lệch. |
| 01 | cam03 | 8–19 | 18,71 | 20,53 | Hai nhóm cùng lệch từ frame 8 và duy trì đến frame 19. Ưu tiên kiểm tra hiệu chuẩn cam03. |
| 03 | cam05 | 0–9 | 1,93 | 12,48 | Xe đỗ vẫn khớp, xe chạy lệch nhiều hơn. Ưu tiên kiểm tra đồng bộ camera và LiDAR. |
| 03 | cam05 | 10–19 | 2,13 | 4,98 | Chênh lệch theo từng frame cao nhất là 5,82 px, dưới mốc 6 px. |

- **Hiệu chuẩn.** Trên cam03 của sequence 01, trung vị sai số của track 2 tăng từ 1,54 lên 16,25 px và track 9 từ 3,19 lên 20,55 px giữa hai đoạn. Nhật ký ghi hai hình chiếu cùng lệch trái ở frame 8.
- **Đồng bộ.** Trên cam05 của sequence 03, frame 0–9, trung vị của xe đỗ 3 là 1,65 px và xe chạy 8 là 20,08 px. Luật `moving_only` lấy chênh lệch giữa hai nhóm ở từng frame rồi mới lấy trung vị của các chênh lệch. Vì vậy giá trị cờ là 9,7 px, còn phép trừ hai trung vị gộp trong bảng cho 10,55 px.

## 3. Sequence 02 và quyết định về ngưỡng

[Sequence 02](flags_02.csv) có **0 cờ**. Cả [10 track](track_health_02.csv) đều có hệ số biến thiên kích thước và bước nhảy yaw lớn nhất bằng 0. Trong ba camera, sai lệch góc quy đổi lớn nhất là 0,24° và chênh lệch xe chạy với xe đỗ lớn nhất là 4,48 px. Hai giá trị đều dưới ngưỡng tương ứng 0,5° và 6 px.

Nhóm **giữ nguyên [các ngưỡng đã chọn](thresholds.yaml#L4-L11)**. Chưa có bằng chứng về lỗi bị bỏ sót để hạ ngưỡng. Nhật ký chưa ghi lượt kiểm nào trên sequence 02 nên chưa thể kết luận sequence này sạch. Điều kiện kéo dài ba frame có thể bỏ qua lỗi chỉ xuất hiện một hoặc hai frame.

## 4. Đối chiếu lượt mở ảnh

[Nhật ký tại thời điểm tính](https://github.com/basduy05/K5-L23-Day27-2A202603192-NguyenBaDuy-Fusion-Audit-Student/blob/456e8227c174bc92d2517da42f78660dbae4b3fc/ket-qua/audit_log.csv) có 12 dòng, gồm 4 ở sequence 01, 0 ở 02, 6 ở 03 và 2 ở 04. Hai lượt mở nhầm frame 5 của sequence 03 vẫn được ghi vào quỹ và không dùng để xác nhận cờ.

**Cần đối chiếu lại số ảnh thực tế trước khi khóa.** [P3 ghi nhận](../report/team/2A202603040_NguyenDucCuong.md#L31) CVAT đã hiển thị ít nhất 12 ảnh ở sequence 03. Nếu mỗi ảnh tự hiện đều tính lượt, sequence này vượt mức 10 lượt theo [quy định](../RULES.md). Sequence 01 cũng cần rà các camera tự hiện ở frame 7–9. Số dòng CSV hiện tại chưa đủ để xác nhận nhóm tuân thủ quỹ ảnh.
