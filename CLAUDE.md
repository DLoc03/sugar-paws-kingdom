# CLAUDE.md — Quy tắc làm việc cho Sugar Paws Kingdom

Tài liệu này dành cho mọi model AI mở repo. Đọc kỹ trước khi làm bất cứ việc gì.
Nguyen là chủ dự án và người duyệt cuối mọi thứ.

## Phân vai (Nguyen chốt 2026-12-07)

| Vai | Người phụ trách | Phạm vi |
|---|---|---|
| Chủ dự án / duyệt cuối | **Nguyen** | Duyệt concept, duyệt cân bằng, quyết định mọi ngoại lệ |
| Thiết kế nhân vật | **Loc Jr. (Muse) — duy nhất** | Art direction, concept từng sinh vật, art bible, hồ sơ kỹ năng/hình dáng |
| Code backend + cơ chế chơi | **OpenCode** | Engine trận đấu, luật chơi, hệ thống thẻ bài/địa hình, triển khai đúng hồ sơ thiết kế được giao |

**Không model/AI khác được tự thiết kế nhân vật.** Mọi nhân vật mới đều qua tay
Loc Jr. và được Nguyen duyệt concept trước khi vào code. OpenCode chỉ triển khai
đúng hồ sơ thiết kế — chỗ nào hồ sơ chưa rõ hoặc không khả thi thì báo lại để
Loc Jr./Nguyen quyết, không tự ý sửa thiết kế.

## Luật bất di bất dịch

1. **Bàn cờ luôn hiển thị từ phía người chơi** — quân mình ở dưới gần mình, đối
   thủ ở trên. Online cũng vậy: mỗi người thấy phía mình ở dưới.
2. **Mọi dialog/panel trong game phải GIỚI HẠN CHIỀU CAO** — nội dung cuộn bên
   trong, không để lựa chọn bị cắt trên màn hình thấp (quy ước từ Beastmorph).
3. **Thẻ bài 2 lớp** — trên bàn chỉ ảnh + tên + số to; chi tiết đầy đủ chỉ nằm
   trong panel khi bấm vào (DEC-008).
4. **Chuẩn tạo hình cute** — chibi đầu to thân tròn, tối đa 3 đặc điểm nhận diện
   mỗi sinh vật, không chi tiết mảnh, không hầm hố/tả thực (`docs/art-bible.md`).
   Rồng Kẹo Bông: cánh chỉ khoảng 25–30% bề ngang đầu — không phóng to cánh.
5. **Tên game là "Sugar Paws Kingdom", không thêm "TCG"** (DEC-002).
6. **Không tự chốt quyết định thiết kế.** Chưa quyết thì hỏi Nguyen; đã chốt thì
   ghi vào `DECISION.md` kèm ngày. Không bịa dữ liệu hiển thị như thật — chỗ nào
   thiếu dữ liệu thì ghi rõ vào báo cáo để Nguyen quyết.
7. **Cân bằng theo chơi thử thật.** Mọi thông số tạm (công thức chỉ số, quỹ
   Điểm Dấu Chân 6) chỉ được chỉnh sau khi Nguyen chơi thử và cho cảm nhận.

## Tài liệu chuẩn

- `DECISION.md` — quyết định đã chốt (đọc trước khi đề xuất thay đổi).
- `docs/co-che-ban-co.md` — cơ chế v0.2 đã duyệt (luật chơi chính thức).
- `docs/the-bai-va-landscape.md` — hồ sơ lá bài + 6 Landscape (v0.1, đang chờ
  cập nhật theo v0.2 — luật xây bộ trong đó đã bị DEC-005 thay thế).
- `docs/art-bible.md` — chuẩn tạo hình (hướng 3D Meshy trong đó đã tạm gác
  theo pivot thẻ bài DEC-007; chuẩn cute vẫn giữ nguyên).
- `docs/phan-vai.md` — phân vai đầy đủ.

## Quy trình làm việc

- Việc mới ghi vào `TASK.md` trước khi làm; xong việc cập nhật trạng thái + ghi
  vào `CHANGELOG.md`.
- Thay đổi cơ chế/luật: sửa `docs/co-che-ban-co.md` + ghi quyết định vào
  `DECISION.md`, chờ Nguyen duyệt trước khi code theo.
- Art mới: Loc Jr. vẽ concept → Nguyen duyệt bằng mắt → mới đưa vào game.
