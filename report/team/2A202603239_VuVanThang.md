# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Vũ Văn Thắng
- **MSSV:** `2A202603239`
- **Nhóm / Ca:** Nhóm 15 — Ca chiều (`class-b`)
- **Vai trò:** **Vai D — Annotator gán độc lập lần 2 (R2)**

## Phần việc phụ trách

1. **Calibration (không nộp XML):** Kiểm tra 4 ảnh `d22_c01.jpg`–`d22_c04.jpg` (bao gồm kiểm tra bản tăng sáng/gamma vùng tối), thống nhất quy ước seat map `zoe_rear_v1`, nhãn `child_seat` trống, cờ `can_review` cho `age=child` và quy ước Pose 17 theo ảnh.
2. **Gán nhãn độc lập lần 2 (R2) từ ảnh gốc (tuyệt đối không xem nhãn R1 và `work_noisy.xml`):**
   - **OMS R2 (5 ảnh):** `d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg` → xuất bản sạch tại `exports/r2/oms.xml` (14 box).
   - **Pose 17 R2 (3 ảnh):** `d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg` → xuất bản sạch tại `exports/r2/pose.xml` (4 skeleton, mỗi skeleton đủ 17 ID `1..17`).
3. **Báo cáo nhóm:** Phụ trách hoàn thiện **Mục 1 (`## Seat map và bộ dữ liệu`)** trong [group_report.md](group_report.md) kèm bảng ghi chú calibration.

## Đóng góp và kiểm chéo

### 1. Tổng hợp kết quả gán độc lập R2
**OMS R2 (5 ảnh — 14 bounding box):**

| Ảnh | Lớp | Seat | Age | Belt | `can_review` | `occluded` | Ghi chú trực quan |
|---|---|---|---|---|---|---|---|
| `d22_wb08.jpg` | `child_seat` | `S3` | — | — | — | `1` | Ghế trẻ xanh họa tiết bị che bởi trẻ và chạm cạnh dưới. |
| `d22_wb08.jpg` | `person` | `S3` | `child` | `not_fastened` | `true` | `0` | Trẻ ngồi rõ toàn thân; không thấy dây đai chéo vai–hông. |
| `d22_wb08.jpg` | `person` | `S5` | `adult` | `not_fastened` | `false` | `1` | Người lớn áo đỏ; dây an toàn treo dọc cột C, chân cắt cạnh dưới. |
| `d22_wb11.jpg` | `person` | `S3` | `adult` | `not_fastened` | `false` | `1` | Người lớn áo xanh; chân cắt cạnh dưới, không thắt dây. |
| `d22_wb11.jpg` | `person` | `S5` | `adult` | `not_fastened` | `false` | `1` | Người lớn áo sọc; chân cắt cạnh dưới, không thắt dây. |
| `d22_wb13.jpg` | `child_seat` | `S3` | — | — | — | `1` | Nôi trẻ sơ sinh quay ngược, chạm mép dưới-trái và có trẻ nằm trong. |
| `d22_wb13.jpg` | `person` | `S3` | `child` | `unknown` | `true` | `1` | Vùng đầu/thân trên rất tối và bị thành nôi che một phần → đặt `belt=unknown`. |
| `d22_wb13.jpg` | `item` | `S5` | — | — | — | `0` | Thùng hộp đặt hoàn toàn trên ghế `S5`, thấy rõ toàn bộ. |
| `d22_wb15.jpg` | `person` | `S3` | `adult` | `not_fastened` | `false` | `1` | Người lớn áo trắng cúi sát mép trái (`x=0`), cắt đầu và chân ở cạnh ảnh. |
| `d22_wb15.jpg` | `child_seat` | `S5` | — | — | — | `1` | Ghế trẻ xanh bị che bởi trẻ và chạm cạnh dưới. |
| `d22_wb15.jpg` | `person` | `S5` | `child` | `not_fastened` | `true` | `0` | Trẻ ngồi trên ghế trẻ, thấy rõ toàn bộ cơ thể và giày. |
| `d22_wb17.jpg` | `child_seat` | `S3` | — | — | — | `1` | Ghế trẻ đỏ/xám bị che bởi trẻ và chạm cạnh dưới. |
| `d22_wb17.jpg` | `person` | `S3` | `child` | `not_fastened` | `true` | `0` | Trẻ mặc áo trắng ngồi trong ghế `S3`, thấy rõ toàn thân. |
| `d22_wb17.jpg` | `child_seat` | `S5` | — | — | — | `0` | **Ghế trẻ trống** — chỉ gán `child_seat`, không gán `person`. |

**Pose 17 R2 (3 ảnh — 4 skeleton):**

| Ảnh | Seat | Số điểm `visible` | Điểm `occluded` | Điểm `outside` | Scope |
|---|---|---|---|---|---|
| `d22_wb08.jpg` | `S3` | 16 | — | `5` (tai trái ảnh bị che sau mặt quay nghiêng) | `IN_SCOPE` |
| `d22_wb08.jpg` | `S5` | 13 | — | `3` (mắt trái ảnh khuất sau tóc mái), `5` (tai trái ảnh), `16, 17` (cổ chân dưới khung) | `IN_SCOPE` |
| `d22_wb13.jpg` | `S3` | 8 | — | `1, 2, 3, 4, 5` (vùng đầu tối/quay đi), `8, 9, 10, 11` (khuỷu & cổ tay lẫn bóng tối/thành nôi) | `OUT_OF_SCOPE` (8 khớp vai–hông–gối–cổ chân `visible`, thiếu mốc đầu rõ ràng) |
| `d22_wb20.jpg` | `S5` | 16 | — | `4` (tai phải ảnh khuất sau mặt quay phải) | `IN_SCOPE` |

### 2. Ca khó đã giải quyết & Kiểm chéo
- **Ca khó nổi bật (`d22_wb13.jpg` — cảnh cực tối & trẻ sơ sinh quay ngược):** Trên ảnh gốc vùng ghế `S3` gần như tối đen, chỉ thấy hai tất trắng. Sau khi tăng sáng cục bộ (gamma boost) để kiểm tra trực quan, xác định rõ trẻ sơ sinh nằm quay đầu xuống mép dưới-trái với 8 điểm vai–hông–gối–cổ chân `visible` (`6, 7, 12..17`), còn các mốc mặt (`1..5`) và hai tay (`8..11`) không đủ căn cứ định vị rõ nên đặt đúng quy tắc **`outside`** (`outside=1`, không đoán tọa độ), đồng thời đặt `belt=unknown`, `age=child`, `can_review=true`, tuân thủ quy tắc **ID chẵn = bên phải ảnh, ID lẻ = bên trái ảnh**. Ở ghế `S5` xác nhận rõ thùng hộp `item` không bị che (`occluded=0`).
- **Xử lý chân ngoài khung & tay vắt chéo (`d22_wb08.jpg`):** Người lớn ở `S5` có hai đầu gối và cổ chân nằm ngoài cạnh dưới khung (`y > 639`) nên đặt `14, 15, 16, 17` ở trạng thái `outside` (`outside=1`, không đặt tọa độ visible giả). Trẻ ở `S3` giơ cẳng tay phải ảnh vắt ngang ngực nên giữ đúng chuỗi `6 → 8 → 10` ở phía phải ảnh thay vì nhầm sang tay trái ảnh.
- **Ghế trẻ trống (`d22_wb17.jpg` & `d22_wb20.jpg`):** Ghế trẻ ở `S5` (`d22_wb17`) và `S3` (`d22_wb20`) đều trống nên chỉ có `child_seat`, không gán nhầm `person` hay skeleton giả.
- **Kiểm chéo & công cụ hỗ trợ:** Bản R2 (`exports/r2/oms.xml`, `exports/r2/pose.xml`) đã được kiểm tra tự động bằng `oms_lab normalize` + `oms_lab check` với kết quả **0 ERROR** và đối chiếu trực quan từng ảnh qua overlay; sẵn sàng bàn giao reviewer (Trí Anh — Vai E) đối chiếu với lượt R1 (Dũng, Vương) ở CP3 và cập nhật vào `qc/review_log.csv`. Theo [RULES.md](../../RULES.md), quá trình gán có sử dụng trợ lý AI và script Python (Pillow/NumPy) tạo lưới tọa độ, ảnh tăng sáng và overlay kiểm duyệt; toàn bộ box, thuộc tính và 17 khớp đều được kiểm tra bằng mắt trên từng ảnh.

## Bằng chứng

- **Ảnh bài làm R2 (`class-b-student`):** `d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`, `d22_wb20.jpg` (cùng 4 ảnh calibration `d22_c01.jpg`–`d22_c04.jpg`).
- **Tệp xuất R2 chuẩn CVAT 1.1 (đã bỏ `<meta>`):** [exports/r2/oms.xml](../../exports/r2/oms.xml) (5 ảnh, 14 box) và [exports/r2/pose.xml](../../exports/r2/pose.xml) (3 ảnh, 4 skeleton).
- **Kết quả chạy checker `oms_lab` trên bản R2:**
  - Lệnh: `python -m oms_lab normalize --input exports/r2 --manifest work/images.jsonl --out work/r2` và `python -m oms_lab check --input work/r2 --out reports/r2 --config config/lab.yaml --fail-on-confirmed-errors`
  - Kết quả (`reports/r2/summary.json`): `n_images=6`, `n_boxes=14`, `n_poses=4`, `n_error=0`, `n_review=4` (4 cảnh báo `R_PENDING` đúng với 4 box trẻ em đã bật `can_review=true`, không có `R_CHILD_REVIEW_FLAG`, `R_BELT_OCC`, `R_DUP_SEAT` hay `R_SCOPE`).
- **Báo cáo nhóm:** Mục `## Seat map và bộ dữ liệu` trong [report/team/group_report.md](group_report.md).
