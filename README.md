# Sugar Paws Kingdom

> **Tên chính thức (Nguyen chốt 2026-12-09): Sugar Paws Kingdom**
> Repo: `sugar-paws-kingdom` · Địa chỉ chơi thử về sau: `dloc03.github.io/sugar-paws-kingdom`
> Tên giữ nguyên, **KHÔNG thêm "TCG"** — TCG chỉ dùng ở mô tả/tagline của repo khi cần
> (TCG = Trading Card Game, mà game hiện chỉ sưu tập qua hành trình, chưa có tính năng
> trao đổi thẻ giữa người chơi).

Game thẻ bài sưu tập lai bàn cờ chiến thuật, phong cách cute. Lấy cảm hứng cơ chế từ
Card Wars Kingdom, không sử dụng nhân vật/hình ảnh của Adventure Time.

**Ý tưởng gốc:** trong Beastmorph, quân thường chỉ khác nhau ở cấp bậc nên càng thêm
thần thú có kỹ năng riêng, quân thường càng thành "nền". Sang game này, **không còn
quân thường** — mỗi lá bài là một "thần thú mini": có luật di chuyển riêng, tầm đánh
riêng, kỹ năng riêng. Thẻ bài quyết định bạn có quân gì, bàn cờ quyết định quân đó
sống chết ra sao.

## Luật chơi tóm tắt (cơ chế v0.2 đã duyệt)

- **Bàn cờ 5 cột × 9 hàng, đặt DỌC** — người chơi ở dưới, đối thủ ở trên, bàn luôn
  hiển thị từ phía người chơi (đúng quy tắc góc nhìn bàn cờ của Nguyen).
- **Thủ Lĩnh là một quân thật trên bàn** (đi 1 ô, HP 20) — hạ Thủ Lĩnh đối thủ là thắng.
- Mỗi lá mỗi lượt **đi + đánh một lần** (ngoại lệ chỉ từ chữ kỹ năng trên thẻ).
- **Điểm Dấu Chân:** quỹ di chuyển chung cả đội **6 điểm/lượt** — đi 1 ô tốn 1 điểm,
  bay cũng 1 điểm/ô; **tấn công và Floop miễn phí**.
- **Chỉ số tính từ Cost:** HP ≈ Cost × 4 + 6 · đánh chính ≈ Cost + 7 · đánh phụ ≈ Cost ·
  CRT gốc 10%. Sức mạnh kỹ năng trả bằng **Weight** — van cân bằng chính.
- **6 vùng đất** (Kẹo Bông Gòn, Rừng Nấm Sữa, Đồng Bắp Rang, Núi Kẹo Cay, Vương quốc
  Kem Tuyết, Suối Soda Bọt), mỗi vùng một cơ chế + một phúc lợi khi đứng đúng ô hợp.
  Lạc vùng đất chỉ mất phúc lợi, không phế bài — **không còn giới hạn "1 chính +
  1 phụ"**, bộ hỗn hợp được xây tự do (24 lá, Weight ≤ 60).
- **Sưu tập qua hành trình 6 chương**, trùm mỗi chương là lá Huyền thoại của vùng đó.
  Bộ khởi đầu 24 lá "Bộ Khởi Hành", đất nhà Kẹo Bông Gòn.
- **Thẻ bài 2 lớp:** trên bàn chỉ còn ảnh + tên + số to (ATK/MGC/HP), bấm vào mới mở
  panel chi tiết đầy đủ (panel giới hạn chiều cao, cuộn bên trong).

Chi tiết đầy đủ: `docs/co-che-ban-co.md` (v0.2 đã duyệt), `docs/the-bai-va-landscape.md`,
`docs/art-bible.md`.

## Trạng thái

- **v0.1.0 — 2026-12-09:** khung repo + tài liệu thiết kế đã chốt (tên, cơ chế v0.2,
  6 vùng đất, art Rồng Kẹo Bông v2). Chưa có code game.
- Bàn chơi thử (Space "Bàn Cờ Thử Card Beasts Kingdom"): đã chạy đúng cơ chế v0.2 +
  Điểm Dấu Chân, Nguyen chơi thử và chốt quỹ 6 điểm tạm ổn.
- Việc tiếp theo: 6 lá Kẹo Bông Gòn + 2 lá Kem Tuyết để đối chiếu, rồi vòng chơi thử
  cân bằng. Xem `TASK.md`.

## Tài liệu

| File | Nội dung |
|---|---|
| `DECISION.md` | Các quyết định đã chốt của Nguyen |
| `TASK.md` | Việc đã xong / đang mở / chờ quyết |
| `CHANGELOG.md` | Nhật ký thay đổi theo phiên bản |
| `VERSION` | Phiên bản hiện tại (`0.1.0`) |
| `CLAUDE.md` | Quy tắc làm việc cho mọi model AI mở repo này |
| `docs/co-che-ban-co.md` | Cơ chế bàn cờ lai thẻ bài v0.2 (đã duyệt) |
| `docs/the-bai-va-landscape.md` | Hồ sơ lá bài + 6 Landscape (v0.1 — cần cập nhật theo v0.2, xem TASK) |
| `docs/art-bible.md` | Chuẩn tạo hình cute chibi (hướng 3D Meshy đã tạm gác theo pivot thẻ bài) |
| `docs/phan-vai.md` | Phân vai: Nguyen duyệt cuối · Loc Jr. thiết kế nhân vật · OpenCode code cơ chế |
| `assets/` | Art đã duyệt (ảnh nhị phân up qua giao diện web GitHub, xem `assets/README.md`) |
