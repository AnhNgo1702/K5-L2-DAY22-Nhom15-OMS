# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Nguyễn Thái Dương
- **MSSV:** `2A202603207`
- **Nhóm / Ca:** Nhóm 15, ca chiều (`class-b`)
- **Vai trò:** **Vai A: annotator ảnh trống 1** (OMS `wb01`–`wb05`, Pose `wb01`, `wb03`, `wb04`, `wb05`), phụ trách mục 2 *Before/after và ca khó* của báo cáo nhóm

## Phần việc phụ trách

1. **Quy ước gán (calibration của nhóm):** áp dụng ghi chú calibration trên 4 ảnh `d22_c01.jpg`–`d22_c04.jpg` do Thắng tổng hợp (mục 1 [group_report.md](group_report.md)): seat map `zoe_rear_v1` (S3 trái ảnh, S4 giữa, S5 phải ảnh, không dùng S1/S2), `child_seat` trống vẫn gán, `can_review` cho trẻ, ID pose theo phía ảnh.
2. **Gán OMS lượt 1 từ ảnh trống (5 ảnh, 8 box):** `d22_wb01.jpg`–`d22_wb05.jpg`, gồm 6 `person` (2 trẻ) và 2 `child_seat`, không có `item`. Gán trên CVAT local, task `class-b-Nhom15-OMS-Duong-v2`. Bàn giao `duong_oms_wb01-05.zip` (CVAT for images 1.1) cho trưởng nhóm gộp vào `exports/before/oms.xml`.
3. **Gán Pose 17 lượt 1 (4 ảnh, 5 skeleton):** `d22_wb01`, `d22_wb03` (2 người), `d22_wb04`, `d22_wb05`. Gán trên task `class-b-Nhom15-Pose-Duong`, bàn giao `duong_pose.zip` để gộp vào `exports/before/pose.xml`. Mỗi skeleton có đủ 17 ID và thuộc tính `seat` trùng box OMS.
4. **Báo cáo nhóm:** viết mục 2 *Before/after và ca khó* trong [group_report.md](group_report.md), tổng hợp từ review log, kết quả `compare` và ghi chú ca khó của cả nhóm.

## Đóng góp và kiểm chéo

### 1. Kết quả gán OMS (`wb01`–`wb05`)

| Ảnh | Lớp | Seat | Age | Belt | `can_review` | `occluded` | Ghi chú |
|---|---|---|---|---|---|---|---|
| `d22_wb01.jpg` | `person` | `S3` | `adult` | `not_fastened` | `false` | `0` | Ảnh rất tối, người cúi đầu. Thân áo sọc nhìn thấy, không có dây chéo vai–hông. Ghế S5 trống, dây treo dọc. |
| `d22_wb02.jpg` | `person` | `S5` | `adult` | `not_fastened` | `false` | `0` | Dây S5 treo dọc sau vai. Khối đỏ/xám ở đáy ảnh là đệm ghế bị nắng chiếu, không gán `item`. |
| `d22_wb03.jpg` | `person` | `S3` | `adult` | `not_fastened` | `false` | `1` | Quai yếm không phải dây an toàn. Cẳng tay bị tay người S5 che. |
| `d22_wb03.jpg` | `person` | `S5` | `adult` | `not_fastened` | `false` | `0` | Bàn tay ở giữa ảnh thuộc người này nên box ôm cả bàn tay. |
| `d22_wb04.jpg` | `child_seat` | `S3` | — | — | — | `1` | Ghế trẻ tựa lưng cao, bị trẻ che. |
| `d22_wb04.jpg` | `person` | `S3` | `child` | `not_fastened` | `true` | `0` | Người nhỏ trên ghế trẻ. Thân thấy rõ, không có dây. |
| `d22_wb05.jpg` | `child_seat` | `S3` | — | — | — | `1` | Nôi sơ sinh, quai xách tính vào box. |
| `d22_wb05.jpg` | `person` | `S3` | `child` | `unknown` | `true` | `1` | Quai nôi và bóng che thân nên chưa đủ căn cứ về dây. |

### 2. Kết quả gán Pose 17

| Ảnh | Seat | Điểm `visible` | Điểm `occluded` | Điểm `outside` | Scope |
|---|---|---:|---|---|---|
| `d22_wb01.jpg` | `S3` | 4 (`6, 7, 8, 10`) | `1–5, 9, 11, 12, 13` | `14–17` (chân chìm trong bóng tối, không suy được) | **`UNCERTAIN_SCOPE`**: có mốc đầu (occluded) nhưng dưới 6 điểm visible. Giữ skeleton và box OMS, ghi vào review log. |
| `d22_wb03.jpg` | `S3` | 7 | `5, 9–15` | `16, 17` (dưới khung) | `IN_SCOPE` |
| `d22_wb03.jpg` | `S5` | 9 | `4, 10, 12–15` | `16, 17` (dưới khung) | `IN_SCOPE` |
| `d22_wb04.jpg` | `S3` | 12 | `3, 4, 5, 12, 13` | — | `IN_SCOPE` |
| `d22_wb05.jpg` | `S3` | 7 (`6, 7, 10, 14–17`) | `1–5, 8, 9, 11, 12, 13` | — | `IN_SCOPE` (mặt bé bị quai nôi che, mốc đầu occluded) |

Quy ước áp dụng: ID chẵn là bên phải ảnh, ID lẻ là bên trái ảnh. Ví dụ ở người S5 của `wb03`, vai gần cửa sổ phải ảnh là ID 6.

### 3. Ca khó đã giải quyết: `d22_wb03.jpg`

Hai người trông trẻ nhưng ngồi thẳng trên băng ghế, không có ghế trẻ. Guideline chỉ gán `child` khi có căn cứ (người nhỏ trên ghế trẻ hoặc ghế sơ sinh) và không cho đoán tuổi theo kích thước, nên tôi gán cả hai là `adult`. Ảnh này còn hai điểm dễ nhầm:
- Quai yếm của người S3 chạy dọc hai vai. Đây không phải dây xe chéo vai–hông, nên `belt=not_fastened`.
- Bàn tay lớn ở giữa ảnh thuộc người S5. Box S5 kéo sang trái để ôm bàn tay đó. Box S3 bật `occluded` vì cẳng tay bị che, và điểm pose 10 (cổ tay phải ảnh) của người S3 đặt `occluded`.

Các ca khó khác (`wb01` tối và người cúi đầu, `wb05` trẻ sơ sinh có `belt=unknown`) được ghi trong `qc/review_log.csv` để reviewer chốt.

### 4. Kiểm chéo cho thành viên khác

- **Prelabel của Vương (`wb11`–`wb20`):** chạy `normalize` và `check` trên `work_noisy.xml`, báo 4 vấn đề cần sửa:
  - `d22_wb11`: `E_SEAT_LAYOUT`, person bị gán S1;
  - `d22_wb12`, `d22_wb19`: `E_SCHEMA`, thiếu `belt`;
  - `d22_wb14`: `R_DUP_SEAT`, hai box person gần trùng nhau ở S3.

  Ngoài ra, box `item` ở `wb13` có tọa độ trùng y hệt box người ở `wb12`, nên đã nhắc Vương xem lại bằng mắt.
- **Repo nhóm:** đối chiếu fork với SUBMISSION.md và báo trưởng nhóm các phần còn thiếu: `exports/before`/`after`, `qc/*`, `TEAM.md`, các mục báo cáo. Kèm hai lưu ý: tên repo cần theo Level của lớp trên LMS, và bản R2 đã push trước khi lượt 1 export xong.

### 5. Sử dụng AI

Theo [RULES.md](../../RULES.md): tôi dùng Claude để đọc yêu cầu lab, giải thích lệnh checker, soạn khung báo cáo, và dựng bản nhãn nháp (box và skeleton) cho `wb01`–`wb05` từ ảnh đã tăng sáng, nạp vào CVAT local. Tôi đã kiểm và chỉnh bản nháp trên từng ảnh trong CVAT trước khi export, và chịu trách nhiệm về các nhãn trên.

## Bằng chứng

**Mã annotation** (theo `normalize`, thứ tự box trong từng ảnh giữ nguyên khi gộp; đối chiếu lại với `work/after/boxes.jsonl` sau khi chốt bản cuối):

| Ảnh | Box | Pose |
|---|---|---|
| `d22_wb01.jpg` | `e8e680bd647e83b3-b1` (person S3) | `e8e680bd647e83b3-p1` |
| `d22_wb02.jpg` | `ec4606aa0b22007a-b1` (person S5) | — (không yêu cầu pose) |
| `d22_wb03.jpg` | `736df97a23bc2eb4-b1` (person S3), `736df97a23bc2eb4-b2` (person S5) | `736df97a23bc2eb4-p1` (S3), `736df97a23bc2eb4-p2` (S5) |
| `d22_wb04.jpg` | `92258c17549c4aac-b1` (child_seat), `92258c17549c4aac-b2` (child) | `92258c17549c4aac-p1` |
| `d22_wb05.jpg` | `34a27eb5dca8b327-b1` (child_seat), `34a27eb5dca8b327-b2` (child) | `34a27eb5dca8b327-p1` |

**Kết quả checker trên phần của tôi:** `n_images=5`, `n_boxes=8`, `n_poses=5`, `n_error=0`, `n_review=3`:
- `R_PENDING` ×2: `92258c17549c4aac-b2`, `34a27eb5dca8b327-b2`, đúng hai box trẻ đã bật `can_review`;
- `R_SCOPE` ×1: `e8e680bd647e83b3-p1` (`wb01`), đã ghi lý do vào review log.

Không có `R_CHILD_REVIEW_FLAG` hay `E_SEAT_LAYOUT`.

**Lệnh chạy lại** (từ gốc fork, sau khi giải nén hai zip vào `exports/duong/`):

```text
python -m oms_lab normalize --input exports/duong --manifest work/images.jsonl --out work/duong
python -m oms_lab check --input work/duong --out reports/duong --config config/lab.yaml
```

**Tệp liên quan:** `duong_oms_wb01-05.zip` và `duong_pose.zip` (bàn giao trong nhóm), [exports/before/oms.xml](../../exports/before/oms.xml), [exports/before/pose.xml](../../exports/before/pose.xml), `exports/after/`, [qc/review_log.csv](../../qc/review_log.csv) (các dòng `d22_wb01`–`d22_wb05`), mục 2 của [group_report.md](group_report.md).
