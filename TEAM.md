# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): T005
- Lớp / Level: L2
- Nhánh thực hiện: A
- Repo nhóm: https://github.com/basduy05/K5-L23-Day27-2A202603192-NguyenBaDuy-Fusion-Audit-Student

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Hoàng Nhật Anh | 2A202603183 | nhatanhhoang2905@users.noreply.github.com | P1      | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Nguyễn Bá Duy | 2A202603192 | basduy05@gmail.com | P2      | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Nguyễn Đức Cường | 2A202603040 | cuongsher@gmail.com | P3      | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt; kiêm Điều phối nếu nhóm 4) |
|   4 | Phạm Mạnh Hùng | 2A202603240 | satan22072005@gmail.com | P4      | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |

*(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)*

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 2
- Xe chạy track: 7
- Nhân chứng đang bất đồng (nếu có): tại frame 0 chưa thấy bất đồng rõ rệt giữa LiDAR, cuboid và ảnh camera ở hai xe này.

| Xe | Track | Tốc độ trung vị | Điểm LiDAR hỗ trợ | cam01 | cam03 | cam05 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Xe đỗ | 2 | 0,57 m/s | 368 | 0,87 px | 1,07 px | Tâm ngoài khung hình |
| Xe chạy | 7 | 13,05 m/s | 380 | 0,78 px | 2,95 px | 2,27 px |

Tốc độ trung vị tính trên cả sequence, ngưỡng phân biệt xe đỗ và xe chạy là 1 m/s; các số còn lại chỉ thuộc frame 0. Cột camera là khoảng cách giữa tâm hình chiếu cuboid và tâm phát hiện 2D gần nhất trong `detections_2d.json`. Điểm LiDAR đếm sau khi lọc mặt đường, với biên 10 cm quanh cuboid. Không suy rộng kết luận này sang các frame sau.

Người ghi nhận: P1. Số liệu tính từ `data/sequence_01` bằng các hàm trong `scripts/fusion_checks_l2.py`, có AI hỗ trợ tổng hợp và tính lại.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
