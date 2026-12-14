# Kế hoạch nhóm 4 người · Lab Day 27 Camera–LiDAR Fusion Audit

Mục tiêu của nhóm là kiểm định sequence 01–04, khóa ngưỡng ở phút 80, chạy sequence 05 đúng một lần và bàn giao hồ sơ có thể truy ngược từng kết luận về dữ liệu kiểm tra. Kế hoạch dưới đây dùng nhánh A làm phần nền. Cường điền mã nhóm, level và nhánh A/B/C vào [TEAM.md](TEAM.md) theo thông tin Coach công bố.

## 1. Ai làm gì và dùng máy nào

| Bí danh | Thành viên | Vai trò | Task CVAT trên máy cá nhân | Báo cáo cá nhân |
| --- | --- | --- | --- | --- |
| P1 | Hoàng Nhật Anh · 2A202603183 | Chọn ngưỡng, viết báo cáo kiểm tra | `sequence_01` | `report/team/2A202603183_HoangNhatAnh.md` |
| P2 | Nguyễn Bá Duy · 2A202603192 | Chạy công cụ, quản lý Git và kết quả holdout | `sequence_02`; `sequence_05` nếu cần xem | `report/team/2A202603192_NguyenBaDuy.md` |
| P3 | Nguyễn Đức Cường · 2A202603040 | Điều phối, giữ nhật ký và ngân sách, tổng hợp báo cáo và slide | `sequence_03` | `report/team/2A202603040_NguyenDucCuong.md` |
| P4 | Phạm Mạnh Hùng · 2A202603240 | Kiểm bằng chứng, lập QC và quyết định | `sequence_04` | `report/team/2A202603240_PhamManhHung.md` |

Mỗi sequence 01–04 chỉ tạo task trên máy được phân công. Khi cần xem sequence khác, đến máy đang giữ task. Duy giải nén đủ 01–04 trên máy mình để chạy thống kê và bộ luật cho cả nhóm; phân máy CVAT áp dụng cho việc tạo và xem task. Dùng tài khoản CVAT local của từng người.

## 2. Chuẩn bị trước buổi lab

1. Duy xác nhận tên repo với Coach, chuẩn bị một fork nhóm công khai theo mẫu `K5-<Level>-DAY27-<TenNhom>-FusionAudit`, mời ba thành viên làm collaborator và gửi URL HTTPS vào kênh chung. Nếu checkout hiện tại đã là fork nhóm được Coach chấp nhận thì dùng chung fork đó. Cả nhóm xác nhận nhận được quyền trước khi làm bài.
2. Từng người clone fork nhóm và cài phụ thuộc. Thay URL minh họa bằng URL Duy gửi.

```powershell
git clone 'https://github.com/OWNER/REPO.git'
Set-Location REPO
python -m pip install -r requirements.txt
```

3. Mọi người nhận `day27_practice.zip` từ Coach, giải nén vào `data/` sao cho có `data/sequence_01` đến `data/sequence_04`. Khởi động CVAT local theo [README.md](README.md). Nếu gói có thư mục `coach/`, dừng và báo Coach.
4. Mỗi người tạo task cho sequence của mình. Ví dụ cho Nhật Anh, thay giá trị `$s`, `$group` và `$cvatUser` theo máy. Script hỏi mật khẩu khi chạy.

```powershell
$s = '01'
$group = 'MA_NHOM'
$cvatUser = 'TAI_KHOAN_CVAT'
python check_setup.py --data data --cvat-url http://localhost:8080
New-Item -ItemType Directory -Force ../d27-cvat | Out-Null
python scripts/build_cvat_task.py --seq "data/sequence_$s" --out "../d27-cvat/seq$s.zip"
python scripts/push_cvat_labels.py create --seq "data/sequence_$s" --zip "../d27-cvat/seq$s.zip" --group $group --host http://localhost:8080 --user $cvatUser
```

5. Trao đổi tệp kết quả trong kênh chung kèm tên tệp, phiên bản hoặc mã commit, mốc cần dùng và người nhận. Duy tập hợp tệp chính thức trên nhánh nộp. Người giữ tệp sửa bản chính của mình, gửi lại phiên bản mới và báo người nhận làm mới bản đang dùng. Dữ liệu, zip, ảnh và mật khẩu giữ local theo [RULES.md](RULES.md). Bằng chứng bàn giao dùng mã sequence, camera, track, frame và số đo.

## 3. Việc của từng người

### P1 · Hoàng Nhật Anh

| Khi nào | Đầu vào và người gửi | Việc thực hiện | Đầu ra và người nhận |
| --- | --- | --- | --- |
| 0–15′ | Task CVAT seq01, frame 0 | Mời nhóm xem LiDAR, ảnh và cuboid; chỉ ra track xe đỗ, track xe chạy và nhân chứng bất đồng nếu có. Lượt làm quen này miễn phí. | Gửi ghi nhận T1 cho Cường điền `TEAM.md`. |
| 15–40′ | Bốn `track_health_0N.csv` từ Duy, [mẫu ngưỡng](templates/thresholds.yaml) | So sánh phân bố bốn sequence, tìm đuôi phân bố và chọn sáu ngưỡng. Giữ `calib_deg` ở 0,5; ghi `# lý do:` cùng dòng từng ngưỡng, có số liệu thật. | Gửi `ket-qua/thresholds.yaml` cho Duy để chạy cờ, cho Hùng để đối chiếu. |
| 40–75′ | Cờ từ Duy, log và kết luận xem từ Cường, số px từ Hùng | Đếm cờ đúng/đã xem theo luật, ghi các sequence không có cờ và đánh giá ngưỡng. Nếu điều chỉnh trước khóa, ghi giá trị cũ/mới và lý do, báo Duy để đồng bộ bộ cờ, giữ nguyên lịch sử lượt đã mở. | Gửi `ket-qua/check_report.md` cho Duy trước khóa và gửi bằng chứng calibration/đồng bộ cho Hùng, Cường. |
| 95–130′ | Bảng QC và quyết định từ Hùng | Rà lại cách diễn giải ngưỡng và số px, đối chiếu về dòng cờ. Viết báo cáo cá nhân và ba câu Exit ticket. | Gửi tệp cá nhân cho Duy, gửi nội dung slide ngưỡng cho Cường. Khi trình bày, giải thích cách chọn ngưỡng. |

### P2 · Nguyễn Bá Duy

| Khi nào | Đầu vào và người gửi | Việc thực hiện | Đầu ra và người nhận |
| --- | --- | --- | --- |
| 0–15′ | Dữ liệu Coach, thông tin fork, `TEAM.md` từ Cường | Kiểm tra môi trường, quyền push và task seq02. Chạy checkpoint `team`. | Báo kết quả kiểm và URL fork cho cả nhóm. |
| 15–40′ | Seq01–04 từ Coach; ngưỡng từ Nhật Anh | Chạy lệnh health bên dưới, gửi CSV ngay khi có. Nhận file ngưỡng và chạy checkpoint `thresholds`. | `ket-qua/track_health_01.csv` đến `track_health_04.csv` cho Nhật Anh; báo chốt ngưỡng cho cả nhóm. |
| 40–80′ | Ngưỡng từ Nhật Anh; kết quả từng lượt từ Cường | Chạy bộ luật cho 01–04. Gửi bản cờ cho Cường phân lượt và Hùng soát. Chỉ Duy cập nhật `checked=yes`, `correct=yes\|no` cho cờ được xác minh, ghép bằng luật, seq, track, camera và khoảng frame. Nếu chạy lại trước khóa, giữ kết quả xem chỉ khi bằng chứng vẫn khớp dòng cờ mới. Tập hợp hồ sơ T1–T3, kiểm, commit và push tag. | `ket-qua/flags_01.csv` đến `flags_04.csv`; gửi mã commit `lock-d27` và xác nhận push cho cả nhóm. |
| 80–95′ | Tag đã push, gói holdout do Coach phát | Kiểm tra ngưỡng khớp tag, chạy seq05 đúng một lần như mục 5, ghi giờ và mã commit. Nếu lệnh lỗi, giữ thông báo và hỏi Coach cách xử lý trước khi thử lại. | `ket-qua/flags_holdout.csv` cho Hùng và Cường, kèm giờ chạy và commit khóa. |
| 95–135′ | QC/decision từ Hùng, PDF/báo cáo nhóm từ Cường, báo cáo cá nhân từ từng người | Viết báo cáo cá nhân và Exit ticket, gom đủ tệp, chạy checkpoint `submit`, commit/push và xác nhận commit trên fork. | Gửi URL fork và mã commit cuối cho cả nhóm. Khi trình bày, nói về lần chạy seq05 và số cờ. |

### P3 · Nguyễn Đức Cường

| Khi nào | Đầu vào và người gửi | Việc thực hiện | Đầu ra và người nhận |
| --- | --- | --- | --- |
| 0–15′ | Thông tin Coach, danh sách nhóm, ghi nhận từ Nhật Anh | Điền `TEAM.md` với tên, MSSV, bí danh, vai trò và T1. Nhắc các mốc 15/40/80/95/135/180′. | `TEAM.md` cho Duy chạy checkpoint và đưa vào commit khóa. |
| 40–80′ | Bốn file cờ từ Duy, yêu cầu xem từ cả nhóm | Tạo log từ [mẫu CSV](templates/audit_log.csv). Lập hàng đợi theo luật, cố gắng xem ít nhất ba cờ mỗi luật hoặc tất cả nếu có ít hơn. Cho phép mở ảnh sau khi kiểm quỹ. Đối chiếu mỗi lượt theo seq/track/frame/camera; một mình ghi log, ghi `reason` trước khi xem và `finding` ngay sau khi xem. | Gửi từng kết quả xác minh cho Duy điền cờ, gửi log và tổng lượt cho Nhật Anh/Hùng. Bàn giao `ket-qua/audit_log.csv` cho Duy trước khóa. |
| 80–110′ | Cờ holdout từ Duy, quỹ còn lại | Điều phối lượt xác minh 05 nếu cần; tiếp tục ghi vào log và gửi phiên bản cuối cho Duy. Ghi rõ những phần chưa kiểm để Hùng xử lý QC. | Log cập nhật và danh sách phần chưa kiểm cho Hùng, Duy. |
| 95–135′ | Bảng kiểm từ Nhật Anh, holdout từ Duy, QC/decision từ Hùng, đóng góp từ cả nhóm | Điền [mẫu báo cáo nhóm](report/team/group_report.md). Làm 5 slide theo mục 6, đối chiếu số liệu với tệp gốc, xuất PDF trước khóa bài. Viết báo cáo cá nhân và Exit ticket. | `report/team/group_report.md`, `ket-qua/present.pdf` và tệp cá nhân cho Duy. |
| 135–180′ | Commit cuối và URL từ Duy | Chia phần nói theo vai trò, tập trình bày, rà liên kết bằng cửa sổ ẩn danh. | Xác nhận với cả nhóm URL cần nộp. Mỗi người tự nộp LMS. |

### P4 · Phạm Mạnh Hùng

| Khi nào | Đầu vào và người gửi | Việc thực hiện | Đầu ra và người nhận |
| --- | --- | --- | --- |
| 0–40′ | Task CVAT seq04, kết quả health từ Duy | Kiểm tra task, đánh dấu track xe đỗ/xe chạy có thể dùng để so sánh. Chuẩn bị [mẫu QC](templates/qc6.csv) và [mẫu quyết định](templates/decision.md). | Gửi track đề xuất cho Cường xếp lượt và Nhật Anh chuẩn bị đối chiếu. |
| 40–80′ | Cờ từ Duy, lượt đã duyệt từ Cường | Xem hình chiếu trên camera được báo, ghi số px trung vị của xe đỗ và xe chạy, camera, track và khoảng frame. Đối chiếu việc lệch từ một frame rồi giữ hay lệch theo chuyển động. Với lỗi cuboid, ghi dấu hiệu quan sát được như trôi kích thước, nhảy ID/yaw hoặc thiếu điểm đỡ. | Gửi kết quả xem cho Cường và Duy; gửi bảng số px, khoảng frame và kết luận cho Nhật Anh. |
| 95–125′ | Cờ 01–04 và holdout từ Duy, audit log từ Cường, `check_report.md` từ Nhật Anh | Điền một dòng QC cho mỗi camera × sequence theo mẫu. Chọn Release/Hold/Rework ở phạm vi nhỏ nhất có bằng chứng; ghi mã nguyên nhân và điều kiện mở lại cho Hold/Rework. Với phần chưa kiểm, ghi `sync_signature=chua_kiem`, chọn Hold và nêu cần kiểm gì. | `ket-qua/qc6.csv` và `ket-qua/decision.md` cho Duy, Cường. Gắn từng kết luận với dòng bằng chứng và ít nhất một số đo. |
| 125–135′ | QC/decision đã rà, [mẫu cá nhân](report/team/MSSV_HoTen.md) | Kiểm lại các quyết định với Nhật Anh và Cường. Viết báo cáo cá nhân và Exit ticket. | Gửi tệp cá nhân cho Duy. Khi trình bày, bảo vệ phạm vi quyết định và điều kiện mở lại. |

## 4. Quy trình mở ảnh và bàn giao một cờ

1. Người xem gửi Cường yêu cầu gồm `sequence`, `track_id`, camera, frame, luật và lý do cần mở. Cường kiểm **tối đa 30 lượt cả nhóm, 3 lượt mỗi track, 10 lượt mỗi sequence**. Xem lại ảnh đã mở không trừ thêm; dùng lại bằng chứng cho các cờ cùng ảnh nếu phù hợp. Có thể chừa một phần quỹ cho seq05.
2. Người giữ task mở ảnh sau khi Cường duyệt. Người xem trả kết quả gồm bí danh P1–P4, vị trí, `finding`, số đo nếu có, cờ đúng/sai hoặc chưa đủ căn cứ. Cường ghi một dòng theo [header audit log](templates/audit_log.csv) và chuyển kết quả cho Duy. Duy giữ trạng thái theo bằng chứng cho mỗi dòng cờ. Nhật Anh tính precision dạng `đúng/đã xem`; ghi rõ luật thiếu mẫu hoặc chưa có cờ.
3. Khi gửi bằng chứng cho báo cáo, đính kèm tên tệp và khóa truy vết. Mẫu nội dung có thể sao chép: `flags_03.csv | luật [..] | track [..] | cam [..] | frame [..–..] | đúng/sai [..] | số đo [..] | audit_log.csv dòng [..]`. Gửi dữ liệu đã đo thay cho các ô mẫu.

## 5. Các lệnh và điểm kiểm của Duy

Chạy từ gốc repo. Mỗi checkpoint phải qua rồi mới coi mốc đã xong.

**T1 và T2 · 15′ và 40′**

```powershell
python -m labkit --checkpoint team
foreach ($s in '01','02','03','04') {
    python -m labkit --health "sequence_$s"
}
# Sau khi nhận ket-qua/thresholds.yaml từ Nhật Anh
python -m labkit --checkpoint thresholds
```

**T3 · Chạy cờ sau khi nhận ngưỡng**

```powershell
foreach ($s in '01','02','03','04') {
    python scripts/fusion_checks_l2.py --seq "data/sequence_$s" --thresholds ket-qua/thresholds.yaml --out "ket-qua/flags_$s.csv"
}
```

Nhật Anh lấy `templates/thresholds.yaml`, `templates/check_report.md`; Cường lấy `templates/audit_log.csv`; Hùng lấy `templates/qc6.csv` và `templates/decision.md`. Mỗi người chép mẫu sang `ket-qua/` trước khi điền.

**T3 · 80′, khóa và push**

Kiểm checkpoint, danh sách tệp staged và commit, rồi mới tạo tag. Chạy từng dòng và dừng nếu lệnh báo lỗi.

```powershell
python -m labkit --checkpoint flags
git add TEAM.md ket-qua/thresholds.yaml ket-qua/track_health_0*.csv ket-qua/flags_0*.csv ket-qua/audit_log.csv ket-qua/check_report.md
git diff --cached --name-only
git commit -m "Khoa nguong Fusion Audit Day 27"
git tag lock-d27
git push origin HEAD
git push origin lock-d27
git ls-remote origin refs/tags/lock-d27
```

**T4 · 80–95′, holdout**

Sau khi Coach thấy tag và phát gói, giải nén vào `data/sequence_05`. Lệnh kiểm ngưỡng phải trả về danh sách diff trống. Chạy lệnh sinh CSV một lần với ngưỡng tại tag. Gửi thông tin chạy và giữ CSV để tổng hợp.

```powershell
git diff --exit-code lock-d27 -- ket-qua/thresholds.yaml
python scripts/fusion_checks_l2.py --seq data/sequence_05 --thresholds ket-qua/thresholds.yaml --out ket-qua/flags_holdout.csv
python -m labkit --checkpoint holdout
```

## 6. Khóa bài, trình bày và nộp

1. **Trước 135′:** Cường xuất PDF 5 slide. Slide 1 trình bày ngưỡng và phân bố; slide 2 có một cờ đúng và một cờ sai kèm số nếu quan sát được; slide 3 đối chiếu xe đỗ và xe chạy bằng px; slide 4 tóm tắt seq05; slide 5 ghi quyết định và điều kiện. Mỗi nhận định trỏ đến tệp và dòng/khóa bằng chứng. Dùng bảng, biểu đồ hoặc sơ đồ trong PDF. Nếu thiếu cờ sai đã xác minh thì ghi phạm vi mẫu đã kiểm.
2. **135′:** Duy kiểm đủ tệp T1–T4, `ket-qua/qc6.csv`, `ket-qua/decision.md`, `ket-qua/present.pdf`, báo cáo nhóm và bốn báo cáo cá nhân đúng tên ở mục 1. Mỗi báo cáo cá nhân có Họ tên, MSSV và đủ ba câu trong [phiếu cá nhân](ngay-27/phieu-ca-nhan.md). Chạy `python -m labkit --checkpoint submit`; xem danh sách staged để loại dữ liệu, ảnh, zip và thông tin đăng nhập, rồi commit và push nhánh nộp.
3. **135–180′:** Cả nhóm trình bày theo vai trò. Mở URL fork công khai ở cửa sổ ẩn danh và kiểm tra PDF, hồ sơ cuối và tag. Mỗi thành viên tự nộp cùng URL fork lên LMS theo [hạn GMT+7](SUBMISSION.md). Cường kiểm tra cả bốn người đã xác nhận nộp.

Nếu Coach giao **nhánh B**, Duy viết hai luật mới theo `rule_template()`; Nhật Anh và Hùng thêm bảng px trung vị xe đỗ/xe chạy theo camera. Nếu giao **nhánh C**, Duy chuẩn bị CUSUM và hồi quy độ lệch theo tốc độ, Hùng kiểm đúng camera và khoảng frame, Nhật Anh ghi recall theo số lỗi nhóm đã xác nhận và nêu mẫu số. Xem [đặc tả các nhánh](ngay-27/lab-27.md#mở-rộng) để chốt phạm vi trước T3.
