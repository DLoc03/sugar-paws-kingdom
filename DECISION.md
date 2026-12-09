# Sugar Paws Kingdom — Quyết định đã chốt

Mọi quyết định dưới đây đều do Nguyen chốt (ngày trong ngoặc). Model nào mở repo
cũng phải theo đúng các quyết định này; muốn đổi thì hỏi Nguyen trước, không tự sửa.

## DEC-001 — Tên game và repo (2026-12-09)

**Sugar Paws Kingdom**, repo `sugar-paws-kingdom`, địa chỉ chơi thử
`dloc03.github.io/sugar-paws-kingdom`. Tên phải nghe ngọt ngào vì art theo hướng cute.

## DEC-002 — Không thêm "TCG" vào tên (2026-12-09)

TCG = Trading Card Game — game hiện chỉ sưu tập qua hành trình, chưa có tính năng
trao đổi thẻ giữa người chơi. TCG chỉ xuất hiện ở mô tả/tagline repo khi cần.
Nếu sau này mở tính năng trao đổi thẻ thật thì mới thêm TCG.

## DEC-003 — Bàn cờ đặt DỌC 5 cột × 9 hàng (2026-12-09)

Bản ngang 9×5 bị Nguyen bác vì không đúng chuẩn game thẻ bài. Bàn dọc: người chơi
ở dưới, đối thủ ở trên, bàn luôn hiển thị từ phía người chơi. 4 hàng mỗi phía là
đất nhà, hàng giữa trung lập, hàng sau cùng mỗi phía là hàng triệu hồi.

## DEC-004 — Điểm Dấu Chân: quỹ di chuyển chung 6 điểm/lượt (2026-12-09)

Nguyen phát hiện nhịp trận quá nhanh — gần như một lượt di chuyển được tất cả quân.
Cơ chế trả phí: quỹ chung cả đội **6 điểm mỗi lượt**, hồi đầy đầu lượt, không tích
lũy. Đi 1 ô tốn 1 điểm, bay cũng 1 điểm/ô (lợi thế của bay là bỏ qua quân chắn).
**Tấn công và Floop miễn phí.** Ngoại lệ chỉ từ chữ kỹ năng trên thẻ.
Chơi thử 2026-12-09: Nguyen xác nhận quỹ 6 điểm **tạm ổn** — đã ngăn được việc một
lượt dồn toàn bộ thẻ bài tấn công. Giữ nguyên hiện tại, chỉnh khi chơi thử thêm.

## DEC-005 — Bỏ giới hạn "1 chính + 1 phụ", mở hẳn bộ hỗn hợp (2026-12-09)

Người chơi được lấy thẻ mọi vùng đất đã thu thập. Luật xây bộ: 24 lá, tổng Weight
≤ 60, tối đa 2 bản sao/lá thường, Huyền thoại 1 bản sao. Lạc vùng đất chỉ mất
phúc lợi vương quốc, chỉ số và kỹ năng giữ nguyên.

## DEC-006 — Sáu vùng đất ban đầu (2026-12-09)

Kẹo Bông Gòn · Rừng Nấm Sữa · Đồng Bắp Rang · Núi Kẹo Cay · Vương quốc Kem Tuyết ·
Suối Soda Bọt. Mỗi vùng một cơ chế + một phúc lợi + một kiểu át khác nhau
(sinh vật / công trình / bầy đàn / spell / sinh vật phòng thủ / không át cố định).
Vùng mới chỉ thêm ở bản mở rộng, sau khi 6 vùng đầu cân bằng xong qua chơi thử.

## DEC-007 — Chỉ làm mẫu thẻ bài, không làm nhân vật 3D (2026-12-09)

Hướng 3D từng nhân vật (Meshy/Tripo) bị Nguyen đánh giá chưa đạt → pivot sang
thiết kế **mẫu thẻ bài**: mỗi sinh vật chỉ cần 1 ảnh tĩnh trên mặt thẻ, hiệu ứng
chung dùng cho mọi lá (ra bài, dùng bài, tấn công, trúng đòn, Floop, bị tiêu diệt),
hiệu ứng riêng chỉ cho 1–2 lá át mỗi vương quốc. Hướng 3D trong `docs/art-bible.md`
tạm gác theo pivot này; chuẩn tạo hình cute (chibi đầu to thân tròn, ≤ 3 đặc điểm
nhận diện, cánh nhỏ) vẫn giữ nguyên.

## DEC-008 — Thẻ bài 2 lớp (2026-12-09)

Nguyen: mật độ chữ trên thẻ v1 quá nhiều, trên bàn không đọc được. **Lớp 1 (trên
bàn):** ảnh + tên + Cost, ATK/MGC thành 2 số to ở góc dưới ảnh, thanh HP dưới tên.
**Lớp 2 (bấm vào thẻ):** panel chi tiết đầy đủ (Weight, nội tại, Floop, địa hình,
spell pool, điểm mù), panel giới hạn chiều cao và cuộn bên trong.

## DEC-009 — Tài khoản thử nghiệm mở khoá toàn bộ thẻ cho Nguyen (2026-12-09)

Khi bản chơi thử đầu tiên chạy được, tạo sẵn một tài khoản tester cho Nguyen với
toàn bộ thẻ của cả 6 vùng đã mở khoá, để anh xây bộ tự do và cân bằng mà không phải
cày sưu tập lại. Nằm trong checklist nghiệm thu — bản chơi thử chưa có tài khoản
này là chưa đạt.

## DEC-010 — Online là giai đoạn sau (2026-12-09)

Giai đoạn thử nghiệm chơi với máy / cùng máy trước để cân bằng. Khi Nguyen giới
thiệu mọi người vào chơi thì mở chế độ đấu online. Thiết kế cơ chế không được phụ
thuộc vào online mới chơi được.

## DEC-011 — Công thức ngân sách chỉ số: TẠM THEO (2026-12-09)

HP ≈ Cost × 4 + 6 · đánh chính ≈ Cost + 7 · đánh phụ ≈ Cost · CRT gốc 10% ·
MOVE đánh đổi với sức mạnh (nặng 2 ô, cân bằng 3 ô, nhanh nhẹn 4 ô). Sẽ điều chỉnh
trong quá trình chơi thử.

## DEC-012 — Bàn 5×9 dọc + Thủ Lĩnh HP 20: TẠM GIỮ (2026-12-09)

Trải nghiệm thực tế mới có điều chỉnh.
