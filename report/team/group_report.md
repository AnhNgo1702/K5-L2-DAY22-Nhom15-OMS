# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

### 1. Thông tin ca học và phạm vi bộ ảnh

- **Nhóm / Repo hiện tại:** Nhóm 15 — `K5-L23-DAY22-Nhom15-OMS`. Level đã xác nhận là L2; tên repo theo quy định cần đổi thành `K5-L2-DAY22-Nhom15-OMS` trước khi nộp, sau đó cập nhật URL trong TEAM.md.
- **Ca học & Mã gói đề:** Ca chiều (`class-b`), gói `class-b-student` (đã xác thực toàn bộ 20 checksum SHA-256 qua `oms_lab install-pack` và lưu manifest đối chiếu tại `qc/pack_manifest.jsonl`).
- **Kích thước & Đặc tính:** Toàn bộ ảnh định dạng RGB JPEG, kích thước `960×640`, ảnh tổng hợp (`capture_kind=synthetic`, `modality=RGB`, `camera_id=sviro_zoe_rear`).
- **Phân bổ phạm vi ảnh trong gói `class-b-student`:**
  - **20 ảnh bài làm (`work`):** `d22_wb01.jpg` – `d22_wb20.jpg` (dùng cho `oms.xml`).
    - 10 ảnh trống (`prelabel=none`): `d22_wb01`–`d22_wb10`.
    - 10 ảnh có prelabel khởi tạo có lỗi (`prelabel=noisy`, sửa theo ảnh thực tế): `d22_wb11`–`d22_wb20`.
    - **8 ảnh yêu cầu Pose 17 (`pose_required=true`):** `d22_wb01`, `d22_wb03`, `d22_wb04`, `d22_wb05`, `d22_wb08`, `d22_wb09`, `d22_wb13`, `d22_wb20` (dùng cho `pose.xml`).
    - **Tập gán độc lập lần 2 (R2 — Vai D phụ trách):** 5 ảnh OMS (`d22_wb08`, `d22_wb11`, `d22_wb13`, `d22_wb15`, `d22_wb17`) và 3 ảnh Pose 17 (`d22_wb08`, `d22_wb13`, `d22_wb20`).
  - **6 ảnh Demo & 4 ảnh Calibration (`starter`):** `d22_d01`–`d22_d06` (demo) và `d22_c01`–`d22_c04` (calibration chung của nhóm, không nộp XML calibration lên fork).

### 2. Seat map áp dụng (`zoe_rear_v1`)

Áp dụng cấu hình `config/seat_maps/zoe_rear.json` cho xe **Renault Zoe** với camera quan sát hàng ghế sau (`camera_id: sviro_zoe_rear`, `view: looking_rear_bench`):

| Mã ghế              | Vị trí trên ảnh                        | Trạng thái (`zoe_rear_v1`) | Quy tắc gán nhãn                                                                                                        |
| --------------------- | ------------------------------------------ | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| `S1`                | Ghế lái (hàng trước)                  | `not_present`                | Không nhìn thấy trên camera này — **cấm gán** (nếu gán sẽ báo lỗi `E_SEAT_LAYOUT`).                   |
| `S2`                | Ghế phụ (hàng trước)                  | `not_present`                | Không nhìn thấy trên camera này — **cấm gán** (`E_SEAT_LAYOUT`).                                           |
| `S3`                | Ghế bên **trái ảnh** (hàng sau) | `observable`                 | Gán cho `person`, `child_seat`, `item` có vị trí hông/đặt tại ghế trái ảnh.                               |
| `S4`                | Ghế **giữa** băng sau             | `observable`                 | Ghế hợp lệ trên xe; trong bộ ảnh đã chọn thường trống nhưng vẫn hợp lệ nếu hông nằm ở giữa băng sau. |
| `S5`                | Ghế bên **phải ảnh** (hàng sau) | `observable`                 | Gán cho `person`, `child_seat`, `item` có vị trí hông/đặt tại ghế phải ảnh.                               |
| `floor` / `other` | Sàn xe / vị trí khác                   | Chỉ cho `item`              | Chỉ dùng cho lớp `item`, không dùng cho `person` hay `child_seat`.                                              |

**Quy ước trọng tâm:** Thuộc tính `seat` xác định theo **vị trí hông đặt lên bệ ghế** (không suy theo vị trí đầu/tay hay tọa độ x đơn thuần). Với `pose.xml`, mỗi skeleton mang thuộc tính `seat` trùng khớp với box `person` tương ứng trong `oms.xml`.

### 3. Nguồn dữ liệu, Giấy phép SVIRO và Quy định sử dụng

- **Nguồn & Trích dẫn:** Bộ dữ liệu **SVIRO** (*Synthetic Vehicle Interior Rear Seat Occupancy Dataset and Benchmark*, Dias da Cruz, Wasenmüller, Beise, Stifter, Stricker — DFKI, WACV 2020; nguồn `https://sviro.kl.dfki.de/`, biến thể `zoe_RGB_wholeImage`).
- **Giấy phép:** **CC BY-NC-SA 4.0** — ghi công DFKI / SVIRO, chỉ sử dụng cho mục đích học tập/nghiên cứu phi thương mại; nếu chỉnh sửa hoặc phân phối lại phải giữ cùng giấy phép.
- **Quyền dữ liệu & Bảo mật fork public:** Không commit ảnh JPEG gói lớp (`d22_wb*.jpg`), file ZIP, `work_noisy.xml`, nhãn calibration làm thêm hay thông tin tài khoản/mật khẩu lên fork public; chạy `oms_lab strip-metadata` để xóa khối `<meta>` khỏi XML trước khi nộp.
- **Giới hạn kỹ thuật của bộ dữ liệu:** Ảnh là người/cảnh render tổng hợp (`subject_kind=synthetic_person`, `real_child_support=0`); gold gốc không có nhãn dây an toàn được duyệt từng ảnh (`belt_adjudicated=false`) nên học viên vẫn gán `belt` theo bằng chứng trực quan (`fastened` / `not_fastened` / `unknown`) và lưu bằng chứng trong phiếu QC.

### 4. Ghi chú Calibration (4 ảnh `d22_c01`–`d22_c04`, không nộp)

Nhóm đã rà soát 4 ảnh calibration ở độ sáng gốc và ảnh tăng gamma tạm thời (nhằm tránh sót đối tượng trong các cảnh cabin tối) và thống nhất quy ước:

| Ảnh            | Yêu cầu Pose | Quan sát & Quy ước thống nhất                                                                                                                                                                                                                                                                                    |
| --------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `d22_c01.jpg` | Có            | `child_seat` (`S3`, `occluded=1`) + `person` trẻ sơ sinh (`S3`, `age=child`, `can_review=true`, `belt=not_fastened` hoặc `unknown` tùy vùng đai ghế). Trẻ nằm ngửa quay đầu: kiểm kỹ mốc đầu ID 1–5 và quy ước **ID chẵn = bên phải ảnh, ID lẻ = bên trái ảnh**. |
| `d22_c02.jpg` | Không         | **Cảnh tối:** `person` người lớn ngồi ở `S3` (`age=adult`, `belt=not_fastened`) + `item` góc dưới phải (`floor`/`S5` theo điểm đặt). Cắt ở biên ảnh không tự là occlusion; chỉ bật `occluded` nếu có vật che. Cần kiểm tra kỹ vùng tối `S4`/`S5`.           |
| `d22_c03.jpg` | Không         | **Cảnh tối:** 1 `child_seat` có quai xách **trống** ở `S3` → gán `child_seat`, tuyệt đối **không** thêm `person` giả. Vùng `S4`/`S5` trống sau khi tăng sáng.                                                                                                         |
| `d22_c04.jpg` | Có            | **Cảnh rất tối:** `child_seat` + `person` trẻ em ngồi ở `S5` (`age=child`, `can_review=true`, đủ điều kiện pose 17 điểm). Phía `S3` trong vùng tối có chi tiết vật thể nằm thấp (`item`/`child_seat` thấp) cần tăng sáng khi kiểm tra để không bỏ sót nhãn.    |

## Before/after và ca khó

### Kết quả checker

| Bản               | Ảnh | Box | Skeleton | ERROR | REVIEW                                                       |
| ------------------ | ---: | --: | -------: | ----: | ------------------------------------------------------------ |
| `exports/before` |   20 |  41 |       10 |     0 | 9: 6 `R_CHILD_REVIEW_FLAG`, 2 `R_PENDING`, 1 `R_SCOPE` |
| `exports/after`  |   20 |  41 |       10 |     0 | 9: 8 `R_PENDING`, 1 `R_SCOPE`                            |

### Thay đổi giữa hai bản

| Ảnh                                                       | Annotation                       | Thay đổi                                                                                                                                                         |
| ---------------------------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `wb08`, `wb13`, `wb15`, `wb17`, `wb18`, `wb20` | box `person` trẻ              | bật `can_review`                                                                                                                                                |
| `wb13`                                                   | box `person` trẻ              | `belt`: `not_fastened` → `unknown` (thân tối)                                                                                                             |
| `wb20`                                                   | box `person`                   | Cả before và after đều có `seat=S5`; bản after bật `can_review`. Sửa S3 → S5 là thay đổi của skeleton, không phải box trong cặp XML đã nộp. |
| `wb08`, `wb09`, `wb20`                               | skeleton người bên phải ảnh | `seat`: `S3` → `S5`, khớp box OMS                                                                                                                          |
| `wb13`                                                   | `b3c031e8f6ed0651-p1`          | chỉnh một số điểm, chuyển điểm không rõ sang `occluded`; đổi chỗ 8 cặp ID bị đảo trái/phải                                                    |
| `wb08`, `wb13`, `wb15`, `wb17`, `wb18`, `wb20` | box `child_seat` có trẻ      | bật `occluded`                                                                                                                                                  |
| `wb09`                                                   | `5adaf6423f2118eb-p1`          | điểm ID 6 đang nằm trên má: chuyển xuống vai (ước lượng), đặt `occluded`                                                                           |

Ba nhóm sửa cuối (đảo ID `wb13`, cờ `occluded`, vai `wb09`) được sửa trực tiếp trên XML trong `exports/after/`, không qua CVAT, nên task CVAT chưa phản ánh các sửa này.

### Bất đồng giữa lượt một và lượt hai (R2)

- **OMS** (`wb08`, `wb11`, `wb13`, `wb15`, `wb17`): bản before và R2 cùng số box, lớp, ghế và tuổi; khác tọa độ, `occluded` và `can_review`. Ở wb13, before ghi `belt=not_fastened`, R2 ghi `unknown`; after đã đổi thành `unknown`.
  - Ghế trẻ có trẻ ngồi: theo R2, đã bật `occluded`.
  - Người chỉ bị mép ảnh cắt (`wb08`, `wb11`, `wb15`): giữ tắt vì không có vật che.
  - Box trẻ ở `wb13` lệch nhau (IoU 0,84) và khác cờ `occluded`; giữ bản lượt một.
- **Pose `wb13`:** 12/17 điểm khác trạng thái. R2 để `outside` cho đầu và tay; bản cuối giữ ước lượng `occluded` hoặc `visible`. Sau khi sửa lỗi đảo trái/phải, không còn điểm nào lệch quá 20 px.
- **Pose `wb08`, `wb20`:** khác 1–2 điểm về trạng thái; `wb08` lệch vị trí hơn 20 px ở ID 12, 14 (trẻ) và ID 6, 13 (người lớn).

### Ca khó và pose chưa đủ căn cứ

- **`wb01` (`e8e680bd647e83b3-p1`), `UNCERTAIN_SCOPE`:** ảnh rất tối, người cúi đầu. Chỉ 4 điểm `visible` (6, 7, 8, 10), mốc đầu `occluded`. Giữ skeleton và box OMS.
- **`wb13`:** trẻ sơ sinh nằm quay đầu về phía camera trong vùng tối. ID pose tính theo phía ảnh, nhưng bản trước đó đặt ID chẵn ở bên trái ảnh cho cả 8 cặp. Đã sửa ở bản cuối.
- **`wb03`:** hai người trông trẻ nhưng không ngồi ghế trẻ nên gán `adult`; quai yếm không phải dây an toàn.
- **`wb05`:** quai nôi che thân trẻ nên `belt=unknown`.
- **`wb18`:** phần sáng bên trái bàn chân em bé là viền đệm ghế trẻ, không mở rộng box.

## QC và quyết định bàn giao

- Phiếu QC: [qc/qc_form.csv](../../qc/qc_form.csv): 8 mục `yes`.
- Review log: [qc/review_log.csv](../../qc/review_log.csv): không còn dòng `open`.

Phiếu QC và một số dòng review vẫn ghi “chờ Trí Anh xác nhận”. Trạng thái fixed/confirmed trong log phản ánh kết quả xử lý của thành viên; chưa thay thế xác nhận bàn giao của trưởng nhóm.

**Quyết định đề xuất: Release**

Căn cứ:

- Bản cuối qua schema với 0 `ERROR`; `verify-submission` đạt.
- Đối chiếu 20 ảnh không thấy người hoặc ghế trẻ bị sót.
- Mọi box trẻ đã bật `can_review`; 8 `R_PENDING` còn lại là do cờ này.
- Ghế của mọi skeleton khớp box OMS; ID pose đúng phía ảnh.
- Cờ `occluded` của ghế trẻ đã thống nhất.
- `R_SCOPE` còn lại ở `wb01` đã ghi lý do.

Giới hạn: nhóm không có gold nên chưa tính được tỷ lệ lỗi box hay độ đúng thuộc tính. Phần đối chiếu ảnh cần trưởng nhóm xác nhận. Chưa phát hành tag nộp khi phần xác nhận này và việc đổi tên repo chưa hoàn tất.

## Phân công và lệnh chạy lại

Danh sách thành viên và MSSV: [TEAM.md](../../TEAM.md).

| Vai | Thành viên          | Phần việc                                                                                                       |
| --- | --------------------- | ----------------------------------------------------------------------------------------------------------------- |
| A   | Nguyễn Thái Dương | OMS `wb01`–`wb05`; pose `wb01`, `wb03`, `wb04`, `wb05`                                               |
| B   | Nguyễn Tuấn Dũng   | OMS `wb06`–`wb10`; pose `wb08`, `wb09`, `wb13`, `wb20`                                               |
| C   | Nguyễn Quốc Vương | Sửa box OMS `wb11`–`wb20` từ nhãn khởi tạo                                                              |
| D   | Vũ Văn Thắng       | Gán độc lập lần hai: OMS `wb08`, `wb11`, `wb13`, `wb15`, `wb17`; pose `wb08`, `wb13`, `wb20` |
| E   | Ngô Trí Anh         | Review, phiếu QC, review log, quyết định bàn giao                                                            |

Chạy từ gốc repo, dùng Python 3.10 trở lên.

Cài môi trường (PowerShell; trên macOS/Linux kích hoạt bằng `source .venv/bin/activate`):

```text
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -q
python -m oms_lab preflight --config config/lab.yaml
```

Cài gói ảnh ca chiều, giải nén ngoài repo:

```text
python -m oms_lab install-pack --pack "../class-b-student"
```

Chuẩn hóa và chạy checker cho bản trước review, bản gán lần hai và bản sau review:

```text
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/r2 --manifest work/images.jsonl --out work/r2
python -m oms_lab check --input work/r2 --out reports/r2 --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
```

Kiểm bài nộp:

```text
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
