# PHÂN VAI DỰ ÁN — Game thẻ bài sinh vật (Card Beasts Kingdom, tên làm việc)

> Nguyen chốt 2026-12-07. Áp dụng khi bắt đầu code sâu về cơ chế game.

## Phân vai

| Vai | Người phụ trách | Phạm vi |
|---|---|---|
| Chủ dự án / duyệt cuối | **Nguyen** | Duyệt concept, duyệt cân bằng, quyết định mọi ngoại lệ |
| Thiết kế nhân vật | **Loc Jr. (Muse)** — duy nhất | Art direction, concept sheet từng sinh vật, model 3D dựng bằng code, art bible, hồ sơ kỹ năng/hình dáng của từng nhân vật |
| Code backend + cơ chế chơi | **OpenCode** | Engine trận đấu, luật chơi, hệ thống thẻ bài/lane/địa hình, backend (nếu có), triển khai đúng hồ sơ thiết kế được giao |

## Quy tắc bất di bất dịch

1. **Không model/AI khác được tự thiết kế nhân vật.** Nguyen không tin tưởng giao thiết kế
   cho các model khác vì dễ lệch phong cách đã chốt trong `ART_BIBLE.md`. Mọi nhân vật mới
   đều qua tay Loc Jr. và được Nguyen duyệt concept trước khi vào code.
2. OpenCode **chỉ triển khai đúng hồ sơ thiết kế** (concept sheet + thông số trong art bible +
   hồ sơ nhân vật Loc Jr. bàn giao): không tự đổi tỉ lệ, màu, đặc điểm nhận diện, kích thước cánh…
   Chỗ nào hồ sơ chưa rõ hoặc không khả thi kỹ thuật thì **báo lại để Loc Jr./Nguyen quyết**,
   không tự ý sửa thiết kế.
3. Loc Jr. giữ vai **kiểm tra độ khớp thiết kế** sau khi OpenCode tích hợp: model vào game
   phải so khớp concept đã duyệt (màu, tỉ lệ, 3 đặc điểm nhận diện) mới coi là xong phần hình ảnh.
4. Cân bằng kỹ năng (chỉ số, Floop, spell, tương tác địa hình) do Nguyen + Loc Jr. soạn trong
   hồ sơ nhân vật; OpenCode triển khai và phản hồi số liệu thực chiến để vòng chỉnh cân bằng chạy tiếp.
