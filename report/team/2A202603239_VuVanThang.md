# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Vũ Văn Thắng
- **MSSV:** `2A202603239`
- **Nhóm / Ca:** Nhóm 15, ca chiều (`class-b`)
- **Vai trò:** **Vai D: annotator gán độc lập lần 2 (R2)** (OMS `wb08`, `wb11`, `wb13`, `wb15`, `wb17`; Pose `wb08`, `wb13`, `wb20`), phụ trách mục 1 *Seat map và bộ dữ liệu* của báo cáo nhóm

## Phần việc phụ trách

1. **Calibration (không nộp XML):** cùng nhóm xem 4 ảnh `d22_c01.jpg`–`d22_c04.jpg` (kể cả bản tăng sáng vùng tối), thống nhất seat map `zoe_rear_v1` (S3 trái ảnh, S4 giữa, S5 phải ảnh, không dùng S1/S2), quy ước `child_seat` trống, `can_review` cho trẻ và ID pose theo phía ảnh.
2. **Gán OMS độc lập lần 2 từ ảnh gốc (5 ảnh, 14 box):** `d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`, gồm 8 `person` (4 `child`, 4 `adult`), 5 `child_seat` (1 ghế trống ở `wb17`) và 1 `item` ở `wb13` — tuyệt đối không mở nhãn R1 hay `work_noisy.xml`. Gán và rà soát thủ công trên CVAT local, task `class-b-Nhom15-OMS-R2`, xuất `class-b-Nhom15-OMS-R2_cvat11.zip` (CVAT for images 1.1) và làm sạch `<meta>` vào [exports/r2/oms.xml](../../exports/r2/oms.xml) để bàn giao reviewer (Vai E).
3. **Gán Pose 17 độc lập lần 2 (3 ảnh, 4 skeleton):** `d22_wb08.jpg` (2 người S3 và S5), `d22_wb13.jpg` (S3), `d22_wb20.jpg` (S5). Gán và rà soát thủ công trên task `class-b-Nhom15-Pose-R2`, xuất `class-b-Nhom15-Pose-R2_cvat11.zip` và làm sạch `<meta>` vào [exports/r2/pose.xml](../../exports/r2/pose.xml). Mỗi skeleton có đủ 17 ID `1..17` và thuộc tính `seat` trùng box OMS.
4. **Báo cáo nhóm:** hoàn thiện mục 1 *Seat map và bộ dữ liệu* trong [group_report.md](group_report.md) (thông tin ca/gói đề, bảng seat map `zoe_rear_v1`, nguồn và giấy phép SVIRO CC BY-NC-SA 4.0, ghi chú calibration 4 ảnh).

## Đóng góp và kiểm chéo

### 1. Kết quả gán OMS R2 (`wb08`, `wb11`, `wb13`, `wb15`, `wb17`)

| Ảnh | Lớp | Seat | Age | Belt | `can_review` | `occluded` | Ghi chú |
|---|---|---|---|---|---|---|---|
| `d22_wb08.jpg` | `child_seat` | `S3` | — | — | — | `1` | Ghế trẻ xanh họa tiết bị trẻ che và chạm cạnh dưới. |
| `d22_wb08.jpg` | `person` | `S3` | `child` | `not_fastened` | `true` | `0` | Trẻ ngồi rõ toàn thân trên ghế trẻ; không thấy dây đai chéo vai–hông. |
| `d22_wb08.jpg` | `person` | `S5` | `adult` | `not_fastened` | `false` | `1` | Người lớn áo đỏ; dây an toàn treo dọc cột C, chân bị cắt ở cạnh dưới. |
| `d22_wb11.jpg` | `person` | `S3` | `adult` | `not_fastened` | `false` | `1` | Người lớn áo xanh; chân cắt cạnh dưới, không thắt dây. |
| `d22_wb11.jpg` | `person` | `S5` | `adult` | `not_fastened` | `false` | `1` | Người lớn áo sọc; chân cắt cạnh dưới, không thắt dây. |
| `d22_wb13.jpg` | `child_seat` | `S3` | — | — | — | `1` | Nôi sơ sinh quay ngược, chạm mép dưới-trái và có trẻ nằm trong. |
| `d22_wb13.jpg` | `person` | `S3` | `child` | `unknown` | `true` | `1` | Vùng đầu và thân trên rất tối, bị thành nôi che một phần nên thiếu căn cứ về dây. |
| `d22_wb13.jpg` | `item` | `S5` | — | — | — | `0` | Thùng hộp đặt hoàn toàn trên ghế `S5`, thấy rõ toàn bộ. |
| `d22_wb15.jpg` | `person` | `S3` | `adult` | `not_fastened` | `false` | `1` | Người lớn áo trắng cúi sát mép trái (`x=0`), cắt đầu và chân ở cạnh ảnh. |
| `d22_wb15.jpg` | `child_seat` | `S5` | — | — | — | `1` | Ghế trẻ xanh bị trẻ che và chạm cạnh dưới. |
| `d22_wb15.jpg` | `person` | `S5` | `child` | `not_fastened` | `true` | `0` | Trẻ ngồi trên ghế trẻ, thấy rõ toàn bộ cơ thể và giày. |
| `d22_wb17.jpg` | `child_seat` | `S3` | — | — | — | `1` | Ghế trẻ đỏ/xám bị trẻ che và chạm cạnh dưới. |
| `d22_wb17.jpg` | `person` | `S3` | `child` | `not_fastened` | `true` | `0` | Trẻ mặc áo trắng ngồi trong ghế `S3`, thấy rõ toàn thân. |
| `d22_wb17.jpg` | `child_seat` | `S5` | — | — | — | `0` | Ghế trẻ trống — chỉ gán `child_seat`, không gán `person`. |

### 2. Kết quả gán Pose 17 R2 (`wb08`, `wb13`, `wb20`)

| Ảnh | Seat | Điểm `visible` | Điểm `occluded` | Điểm `outside` | Scope |
|---|---|---:|---|---|---|
| `d22_wb08.jpg` | `S5` | 13 (`1, 2, 4, 6–15`) | — | `3` (mắt trái ảnh khuất sau tóc mái), `5` (tai trái ảnh), `16, 17` (cổ chân dưới khung) | `IN_SCOPE` |
| `d22_wb08.jpg` | `S3` | 16 (`1–4, 6–17`) | — | `5` (tai trái ảnh bị che sau mặt quay nghiêng) | `IN_SCOPE` |
| `d22_wb13.jpg` | `S3` | 8 (`6, 7, 12–17`) | — | `1–5` (vùng đầu tối/quay đi), `8–11` (khuỷu và cổ tay lẫn bóng tối/thành nôi) | **`OUT_OF_SCOPE`** (có 8 khớp vai–hông–gối–cổ chân `visible`, nhưng thiếu mốc đầu rõ ràng; giữ box OMS) |
| `d22_wb20.jpg` | `S5` | 16 (`1–3, 5–17`) | — | `4` (tai phải ảnh khuất sau mặt quay phải) | `IN_SCOPE` |

Quy ước áp dụng: ID chẵn là bên phải ảnh, ID lẻ là bên trái ảnh. Ví dụ ở trẻ ngồi ghế `S3` trong `wb08`, cẳng tay phải ảnh giơ vắt ngang ngực nên giữ đúng chuỗi `6 → 8 → 10` ở phía phải ảnh.

### 3. Ca khó đã giải quyết: `d22_wb13.jpg` và các ca dễ nhầm

- **`d22_wb13.jpg` (cảnh rất tối, trẻ sơ sinh nằm quay ngược trong nôi `S3`):** Trên ảnh gốc vùng `S3` gần như tối đen, chỉ lộ hai tất trắng. Sau kiểm tra tăng sáng cục bộ xác định rõ `child_seat` + `person` (`age=child`, `can_review=true`, `occluded=1`), đặt `belt=unknown` vì vùng ngực và đai nằm trong bóng tối lẫn sau thành nôi nên chưa đủ căn cứ kết luận. Với Pose 17, 8 điểm vai–hông–gối–cổ chân (`6, 7, 12–17`) đủ rõ nên gán `visible`, còn các mốc đầu (`1–5`) và hai tay (`8–11`) không đoán tọa độ mà đặt `outside` — kết quả là `OUT_OF_SCOPE` theo checker (do thiếu mốc đầu), vẫn giữ nguyên box OMS và ghi chú để reviewer chốt khi đối chiếu R1–R2. Ở ghế `S5`, thùng hộp đặt gọn trên bệ ghế nên gán `item` (`seat=S5`, `occluded=0`).
- **`d22_wb08.jpg` (`S5`):** Sau khi rà soát lại trực tiếp trên CVAT (commit `c358cf6`), hai đầu gối (`14, 15`) vẫn nằm trong khung nên chuyển sang `visible`, chỉ hai cổ chân (`16, 17`) vượt mép dưới khung cùng mắt trái ảnh (`3`) khuất sau tóc mái và tai trái ảnh (`5`) giữ ở trạng thái `outside`.
- **Ghế trẻ trống và cắt biên (`wb17`, `wb20`, `wb15`):** Ghế trẻ trống ở `wb17` (`S5`) và `wb20` (`S3`) chỉ gán `child_seat`, tuyệt đối không thêm `person` hay skeleton giả. Ở `wb15` (`S3`), người lớn cúi sát mép trái (`x=0`) nên bật `occluded=1` và vẽ box ôm đúng phần nhìn thấy.

### 4. Quy trình độc lập và bàn giao cho reviewer

- **Giữ độc lập lượt gán R2:** Tuân thủ quy trình của Vai D, tôi chỉ gán từ ảnh gốc trên hai task R2 riêng biệt, không mở nhãn R1 của Dũng, Vương hay file `work_noisy.xml` trước khi cả hai lượt được export.
- **Tự kiểm và bàn giao:** Toàn bộ box, thuộc tính và skeleton R2 đã được rà soát thủ công trên CVAT (qua các commit `e88c273`, `a5db676`, `c358cf6`), xóa `<meta>` và kiểm tra tự động bằng `oms_lab normalize` + `oms_lab check --fail-on-confirmed-errors` đạt **0 ERROR** trước khi bàn giao `exports/r2/oms.xml` và `exports/r2/pose.xml` cho trưởng nhóm/reviewer (Trí Anh — Vai E) đối chiếu với bản R1 ở CP3 và cập nhật `qc/review_log.csv`. Lưu ý `exports/r2/` là thư mục bàn giao nội bộ phục vụ đối chiếu R1–R2, không thay thế `exports/before/` và `exports/after/`.

### 5. Sử dụng AI

Theo [RULES.md](../../RULES.md): tôi dùng trợ lý AI và script Python (Pillow/NumPy) để đọc yêu cầu lab, giải thích lệnh checker, tạo ảnh tăng sáng cục bộ/lưới tọa độ/overlay kiểm tra và soạn khung báo cáo. Toàn bộ box, thuộc tính và 17 điểm Pose đều đã được kiểm và chỉnh sửa thủ công trên từng ảnh trong CVAT local trước khi export (commit `a5db676`, `c358cf6`), và tôi chịu trách nhiệm về các nhãn trên.

## Bằng chứng

**Mã annotation** (theo `oms_lab normalize` từ `exports/r2/`, trong `d22_wb08.jpg` thứ tự skeleton trong XML là `-p1` tại `S5` và `-p2` tại `S3`):

| Ảnh | Box | Pose |
|---|---|---|
| `d22_wb08.jpg` | `845c2db7baf30990-b1` (child_seat S3), `845c2db7baf30990-b2` (child S3), `845c2db7baf30990-b3` (adult S5) | `845c2db7baf30990-p1` (S5), `845c2db7baf30990-p2` (S3) |
| `d22_wb11.jpg` | `faf3e914a3845084-b1` (adult S3), `faf3e914a3845084-b2` (adult S5) | — (không yêu cầu pose) |
| `d22_wb13.jpg` | `b3c031e8f6ed0651-b1` (child_seat S3), `b3c031e8f6ed0651-b2` (child S3), `b3c031e8f6ed0651-b3` (item S5) | `b3c031e8f6ed0651-p1` (S3) |
| `d22_wb15.jpg` | `1d68e48fb28ae4c4-b1` (adult S3), `1d68e48fb28ae4c4-b2` (child_seat S5), `1d68e48fb28ae4c4-b3` (child S5) | — (không yêu cầu pose) |
| `d22_wb17.jpg` | `6ff1d6acf6ed5832-b1` (child_seat S3), `6ff1d6acf6ed5832-b2` (child S3), `6ff1d6acf6ed5832-b3` (child_seat S5) | — (không yêu cầu pose) |
| `d22_wb20.jpg` | — (không thuộc phạm vi OMS R2) | `899305b791615060-p1` (S5) |

**Kết quả checker trên phần của tôi:** `n_images=6`, `n_boxes=14`, `n_poses=4`, `n_error=0`, `n_review=4`:
- `R_PENDING` ×4: `845c2db7baf30990-b2` (`wb08`), `b3c031e8f6ed0651-b2` (`wb13`), `1d68e48fb28ae4c4-b3` (`wb15`), `6ff1d6acf6ed5832-b2` (`wb17`), khớp đúng bốn box trẻ đã bật `can_review=true`.

Không có `R_CHILD_REVIEW_FLAG`, `E_SEAT_LAYOUT`, `R_DUP_SEAT`, `R_BELT_OCC` hay `R_SCOPE`.

**Lệnh chạy lại** (từ gốc fork, sử dụng `exports/r2/` đã làm sạch `<meta>`):

```text
python -m oms_lab normalize --input exports/r2 --manifest work/images.jsonl --out work/r2
python -m oms_lab check --input work/r2 --out reports/r2 --config config/lab.yaml --fail-on-confirmed-errors
```

**Tệp liên quan:** `class-b-Nhom15-OMS-R2_cvat11.zip` và `class-b-Nhom15-Pose-R2_cvat11.zip` (export gốc trên máy trước khi xóa `<meta>`), [exports/r2/oms.xml](../../exports/r2/oms.xml), [exports/r2/pose.xml](../../exports/r2/pose.xml), `work/r2/`, `reports/r2/summary.json`, `reports/r2/issues.csv`, mục 1 của [group_report.md](group_report.md), các commit `e88c273`, `a5db676`, `c358cf6`.
