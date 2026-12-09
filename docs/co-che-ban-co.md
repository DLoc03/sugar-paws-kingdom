# CƠ CHẾ BÀN CỜ LAI THẺ BÀI — Sugar Paws Kingdom

> **Tên game CHÍNH THỨC (Nguyen chốt 2026-12-09): Sugar Paws Kingdom**
> (tên làm việc cũ: Card Beasts Kingdom). Repo dự kiến: `sugar-paws-kingdom`
> → địa chỉ chơi thử về sau: dloc03.github.io/sugar-paws-kingdom.
> Tên giữ nguyên "Sugar Paws Kingdom", KHÔNG thêm "TCG" (Nguyen chốt 2026-12-09);
> TCG chỉ dùng ở mô tả/tagline của repo khi cần.

> Trạng thái: **ĐÃ DUYỆT v0.2 (Nguyen, 2026-12-09)** — mục 1, 2 duyệt TẠM (chỉnh khi
> chơi thử), mục 3 CHỐT, mục 4 tạm giữ và có thể thay (chi tiết §6). Soạn theo hướng
> Nguyen nêu: thẻ bài triệu hồi
> lên bàn cờ, di chuyển và giao chiến theo luật riêng từng lá; mỗi bộ bài gắn với một
> vùng đất (Landscape); người chơi sưu tập thẻ qua hành trình rồi tự xây bộ bài,
> gồm cả bộ bài hỗn hợp nhiều vùng đất theo meta.
> Mốc chuẩn chỉ số: Rồng Kẹo Bông (đã lên thẻ preview) — Cost 8 · Weight 12 ·
> HP 38 · ATK 8 · MGC 15 · CRT 10%.

---

## 1. Chỉ số cơ bản của một thẻ bài

| Chỉ số | Ý nghĩa |
|---|---|
| `cost` | Điểm triệu hồi, trả khi ra bài. Điểm tăng dần mỗi vòng (vòng 1: 2 điểm, +1/vòng, tối đa 10). |
| `weight` | Trọng lượng tính vào trần Weight của bộ bài (xem §5). |
| `hp` | Máu trên bàn. Về 0 → thẻ rời bàn vào mộ bài. |
| `atk / mgc` | Sát thương vật lý / phép. Mỗi sinh vật có một chỉ số chính và một chỉ số phụ yếu hơn; khi tấn công, người chơi chọn dùng chỉ số nào (nếu lá có cả hai). |
| `crt` | Tỉ lệ chí mạng, chí mạng = sát thương × 1,5 (làm tròn xuống). |
| `move` | Số ô di chuyển mỗi lượt + kiểu di chuyển (đi bộ / bay / bơi / nhảy) ghi trong panel chi tiết kèm sơ đồ nước đi. |
| `range` | Tầm đánh: 1 = cận chiến, 2–3 = đánh xa. |
| `floop` | Kỹ năng chủ động riêng + số lượt nạp cần thiết. |
| `terrain_affinity` | Vùng đất hợp của lá bài (xem §3). |

### Công thức ngân sách chỉ số (mọi lá đều tính từ Cost)

- **HP ≈ Cost × 4 + 6** (Cost 8 → 38, khớp Rồng Kẹo Bông).
- **Chỉ số đánh chính ≈ Cost + 7** với lá chuyên một đường đánh (Cost 8 → MGC 15);
  lá cân bằng hai đường thì mỗi đường ≈ Cost + 3.
- **Chỉ số phụ ≈ Cost** (Cost 8 → ATK 8).
- **MOVE đánh đổi với sức mạnh:** lá nặng (HP cao / sát thương cao) MOVE 2;
  lá cân bằng MOVE 3; lá nhanh nhẹn MOVE 4 nhưng trừ ngân sách HP hoặc sát thương.
  Bay/bơi/nhảy là "kiểu di chuyển" mua bằng Weight, không cộng miễn phí.
- **CRT gốc 10%**; lá nhanh nhẹn tối đa 25%; lá nặng tối thiểu 5%.
- Kỹ năng (nội tại, Floop, spell riêng) không tính vào công thức số — sức mạnh của
  kỹ năng được trả bằng **Weight**: kỹ năng càng đặc biệt, Weight càng cao so với
  mặt bằng cùng Cost. Đây là van cân bằng chính của game.

## 2. Giao chiến trên bàn cờ

**Luật gốc (theo ý Nguyen, kiểu Yu-Gi-Oh): mỗi thẻ trên bàn, mỗi lượt chỉ được
di chuyển + giao chiến MỘT lần.** Ngoại lệ chỉ đến từ chính chữ kỹ năng trên thẻ
(ví dụ: "Song Kích — được đánh 2 lần", "Lướt — sau khi đánh được di chuyển thêm
2 ô", "Đột Kích — lượt vừa ra bài được đánh ngay"). Không có ngoại lệ ngầm.

**Chi phí di chuyển — Điểm Dấu Chân (Nguyen bổ sung 2026-12-09):** để một lượt
không dời được cả đội hình cùng lúc (nhịp trận quá nhanh), di chuyển phải TRẢ PHÍ,
tấn công thì KHÔNG. Mỗi lượt, người chơi nhận một **quỹ Điểm Dấu Chân chung cho cả
đội** (bản chơi thử: **6 điểm/lượt**, hồi đầy đầu lượt; đây là thông số tạm, chỉnh
khi chơi thử). *Ghi nhận chơi thử 2026-12-09: Nguyen xác nhận quỹ 6 điểm TẠM ỔN —
đã ngăn được việc một lượt dồn toàn bộ thẻ bài tấn công; giữ nguyên hiện tại.* Sinh vật đi 1 ô tốn 1 điểm từ quỹ, tối đa vẫn bị chặn bởi `move`
của nó; bay cũng 1 điểm/ô (lợi thế của bay là bỏ qua quân chắn, không phải rẻ hơn).
Hết quỹ thì quân còn lại đứng yên lượt đó — người chơi phải chọn: dồn bước cho một
quân xông sâu, hay chia đều cho cả đội nhích lên. Tấn công và Floop không tốn Điểm
Dấu Chân (chúng đã bị giới hạn một lần mỗi lượt và bởi tầm đánh). Ngoại lệ chỉ từ
chữ kỹ năng trên thẻ (ví dụ "Nhẹ Tênh — quân này di chuyển không tốn điểm").

Trình tự một lần giao chiến:

1. **Di chuyển:** sinh vật đi tối đa `move` ô theo kiểu di chuyển của nó, mỗi ô
   trừ 1 Điểm Dấu Chân từ quỹ chung của lượt. Ô có quân (cả hai phe) chặn đường,
   trừ kiểu bay/nhảy.
2. **Chọn mục tiêu** trong `range` ô (đường thẳng/ngang dọc theo luật tầm của lá,
   chi tiết trong panel). Không có mục tiêu → sinh vật đứng yên, vẫn tính đã hành động.
3. **Chọn đường đánh:** ATK hoặc MGC (nếu có cả hai).
4. **Tính sát thương:** sát thương gốc = chỉ số đã chọn → trừ giảm sát thương từ
   địa hình/kỹ năng của bên thủ (nếu có) → tung CRT. **Không có chỉ số DEF riêng** —
   giảm sát thương chỉ đến từ địa hình và kỹ năng, để khắc chế luôn nằm trong kỹ năng
   như nguyên tắc đã chốt.
5. **Phản đòn:** bên thủ KHÔNG tự động phản đòn. Phản đòn chỉ xảy ra khi bên thủ có
   trait "Phản Đòn" và kẻ tấn công ở trong tầm của nó; kẻ tấn công đánh xa
   (range ≥ 2) không bao giờ bị phản đòn.
6. **Kết liễu:** mục tiêu về 0 HP → vào mộ bài; các hiệu ứng "khi hạ gục" /
   "khi bị hạ" kích hoạt theo chữ trên thẻ.

**Ví dụ chạy số:** Rồng Kẹo Bông (MGC 15) đứng trên ô Kẹo, đánh Viên Kem Lính
(HP 20) đang đứng trên ô Tuyết của nó (giảm 3 sát thương phép từ địa hình nhà):
15 − 3 = 12 sát thương; Viên Kem còn 8 HP. Nếu tung trúng chí mạng: 15 × 1,5 = 22
→ trừ 3 = 19, Viên Kem còn 1 HP. Nếu Viên Kem đứng lạc sang ô trung lập:
ăn đủ 15 (hoặc 22 khi chí mạng) → bị hạ ngay. Địa hình đáng giá bằng cả một đòn đánh.

**Thủ Lĩnh:** mỗi bên có một quân Thủ Lĩnh đứng trên bàn (đi 1 ô, HP 20, không có
Floop, có một kỹ năng phòng thủ nhẹ). Hạ Thủ Lĩnh đối thủ = thắng ván.
Giới hạn sinh vật trên bàn: tối đa 6 mỗi bên.

**Bàn cờ:** 5 cột × 9 hàng, đặt DỌC theo chuẩn game thẻ bài — người chơi ở phía
dưới, đối thủ ở phía trên, bàn luôn hiển thị từ phía người chơi (quân mình ở dưới
gần mình, đúng quy tắc góc nhìn bàn cờ của Nguyen). Bốn hàng phía mỗi người chơi
là vùng đất nhà của người đó; hàng giữa là đất trung lập. Hàng sau cùng mỗi phía
là hàng triệu hồi. (Hướng dọc do Nguyen chốt 2026-12-09, thay bản ngang 9 × 5
trước đó; tổng số ô không đổi.)

## 3. Vùng đất và địa hình trên bàn

- Trước ván, mỗi người chơi chọn **một Vùng Đất Nhà** — 4 hàng phía mình mang địa
  hình đó. Đây là "quê" của bộ bài, không phải khóa cứng của bộ bài.
- **Ô hợp địa hình:** sinh vật đứng trên ô đúng vùng đất hợp của nó nhận **phúc lợi
  vương quốc** (mỗi vương quốc một loại: Kẹo Bông Gòn — hồi khiên cuối lượt;
  Rừng Nấm Sữa — Ươm Mầm +chỉ số; Kem Tuyết — giảm sát thương nhận vào;
  Núi Kẹo Cay — +sát thương khi dưới nửa máu; Đồng Bắp Rang — +MOVE khi có 3+
  đồng minh trên bàn; Suối Soda — được đổi chỗ với đồng minh kề bên 1 lần/vòng).
- **Ô lạc địa hình:** sinh vật vẫn giữ nguyên chỉ số gốc và kỹ năng — chỉ mất phúc
  lợi vương quốc. Lạc địa hình là thiệt nhẹ, không phải phế bài. Đây là điều kiện để
  bộ bài hỗn hợp sống được (xem §5).
- **Thẻ tác động địa hình (nhóm thẻ riêng trong bộ bài):** mỗi vùng đất có các lá
  đổi ô đất trên bàn thành địa hình của mình (vĩnh viễn hoặc theo số lượt), tạo
  "ốc đảo quê nhà" ngay bên phần bàn đối thủ. Muốn mang quân khác vùng đi xa mà
  vẫn mạnh → phải mang theo thẻ địa hình đỡ cho chúng, và việc đó tốn Weight.

## 4. Sưu tập và hành trình

- **Có.** Người chơi đi một hành trình qua 6 vùng đất (bản đồ chương); mỗi vùng đất
  là một chương: đấu các trận theo chủ đề vùng đó, trùm cuối chương là lá Huyền
  thoại của vùng (chương Kẹo Bông Gòn → Rồng Kẹo Bông). Thắng để thu thập thẻ của
  vùng đó vào bộ sưu tập vĩnh viễn.
- Hành trình dạy cơ chế theo trình tự: mỗi chương giới thiệu phúc lợi vương quốc
  và kiểu di chuyển đặc trưng của vùng đó, nên người chơi học game bằng cách chơi
  qua đất của từng vương quốc.

### Bộ bài khởi đầu — "Bộ Khởi Hành" (24 lá, trần Weight 60)

Đất nhà: **Kẹo Bông Gòn** (dễ tha thứ nhất cho người mới: khiên + hồi máu).

| Nhóm | Số lá | Gồm |
|---|---|---|
| Sinh vật Kẹo Bông Gòn | 9 | 3× Mây Bông Vệ Binh (Cost 2, khiên dày) · 2× Thỏ Kẹo Mềm (Cost 3, nhanh) · 2× Mèo Bông Đường (Cost 3, nhảy) · 1× Gấu Bông Trưởng Đội (Cost 5, át tạm của bộ khởi đầu) · 1× Lính Kẹo Cứng (Cost 4, Phản Đòn) |
| Sinh vật khách (dạy chơi hỗn hợp) | 3 | 2× Nấm Con Ngủ Gật (Nấm Sữa, rẻ, Ươm Mầm) · 1× Cá Bọt (Soda, đẩy địch) |
| Sinh vật trung lập | 2 | 2× Slime Trong Suốt — không có đất hợp cố định, **đứng trên ô nào thì nhận phúc lợi của ô đó** (lá dạy giá trị của địa hình) |
| Spell | 5 | 2× Mưa Kẹo (hồi máu) · 1× Hơi Thở Ngọt · 1× Bong Bóng Khổng Lồ · 1× Đường Tăng Lực |
| Địa hình | 3 | 2× Trải Thảm Kẹo (đổi 1 ô thành đất Kẹo, vĩnh viễn) · 1× Mây Bông Trôi (đổi 1 ô thành đất Kẹo trong 3 lượt, ô đó quân bay +1 MOVE) |
| Công trình | 2 | 1× Lò Kẹo Bông · 1× Tháp Canh Kẹo |
| **Tổng** | **24** | Trần: tối đa 2 bản sao mỗi lá thường, Huyền thoại tối đa 1 lá mỗi loại |

## 5. Xây bộ bài hỗn hợp và meta

- Luật xây bộ: **24 lá, tổng Weight ≤ 60, tối đa 2 bản sao/lá, Huyền thoại 1 bản sao.**
  KHÔNG còn giới hạn "1 chính + 1 phụ" như đề xuất cũ — người chơi được lấy thẻ
  mọi vùng đất đã thu thập. Ràng buộc duy nhất là Weight và địa hình trên bàn.
- Ba trường phái tự hình thành:
  1. **Thuần một vùng đất:** mọi quân luôn hưởng phúc lợi khi ở nhà, ra xa vẫn có
     thẻ địa hình đông đảo đỡ theo. Ổn định, dễ đọc, dễ bị bắt bài.
  2. **Hỗn hợp có chuẩn bị:** quân nhiều vùng + thẻ địa hình tạo ốc đảo cho từng
     nhóm quân. Linh hoạt, khắc được nhiều kèo, nhưng Weight tốn vào thẻ địa hình
     nên quân yếu hơn về số lượng.
  3. **Cầu vồng (đa dạng là sức mạnh):** một dòng thẻ được thiết kế riêng cho bộ
     hỗn hợp — phúc lợi kích hoạt khi đội hình có nhiều vùng đất khác nhau
     (ví dụ: "Đại Sứ Hòa Bình — +2 sát thương với mỗi vùng đất khác nhau đang có
     quân trên bàn phe ta"). Trường phái này biến sự hỗn tạp thành cơ chế riêng,
     không chỉ là bản yếu hơn của bộ thuần.
- Meta tự cân bằng ở điểm: bộ thuần mạnh ở nhà nhưng đuối khi bị đẩy sang sân
  khách; bộ hỗn hợp yếu ở nhà nhưng không sợ sân khách. Phúc lợi vương quốc là
  lợi thế **nhẹ** (đáng giá khoảng một đòn đánh như ví dụ §2) — đủ để địa hình
  quan trọng, không đủ để định đoạt ván từ khâu chọn bộ.

## 6. Quyết định của Nguyen (2026-12-09)

1. **Công thức ngân sách chỉ số (§1): TẠM THEO** — sẽ điều chỉnh trong quá trình chơi thử.
2. **Bàn 5 × 9 đặt dọc, Thủ Lĩnh là quân trên bàn HP 20 (§2): TẠM GIỮ** — trải nghiệm thực tế mới có điều chỉnh. (Chiều bàn do Nguyen sửa thành dọc 2026-12-09 cho đúng chuẩn game thẻ bài: mình ở dưới, đối thủ ở trên.)
3. **Bỏ giới hạn "1 chính + 1 phụ", mở hẳn xây bộ hỗn hợp (§5): CHỐT.**
4. **Át tạm của Bộ Khởi Hành (Gấu Bông Trưởng Đội, §4): TẠM GIỮ, có thể thay sau.**

## 7. Danh sách vùng đất ban đầu (mở rộng về sau)

Sáu vùng đất khởi đầu — mỗi vùng một cơ chế, một phúc lợi khi đứng đúng ô hợp,
một kiểu át chủ bài khác nhau (đa dạng chiến thuật ngay từ đầu):

| # | Vùng đất | Bản sắc | Cơ chế riêng | Phúc lợi ô hợp | Át chủ bài |
|---|---|---|---|---|---|
| 1 | Kẹo Bông Gòn | Hồng pastel, mây bông, kẹo mềm | Bong Bóng Ngọt — khiên vỡ tích Đường | Hồi khiên cuối lượt | Sinh vật tối thượng: Rồng Kẹo Bông |
| 2 | Rừng Nấm Sữa | Xanh lá, nấm tròn, sương sữa | Ươm Mầm — ở lâu càng mạnh | +chỉ số cuối mỗi lượt | Công trình: Cây Mẹ Nấm Khổng Lồ |
| 3 | Đồng Bắp Rang | Vàng nắng, đồng rộng | Nổ Bầy — rẻ, đông, cộng hưởng số lượng | +MOVE khi có 3+ đồng minh trên bàn | Không có át — sức mạnh nằm ở cả bầy |
| 4 | Núi Kẹo Cay | Cam ấm, đá kẹo, mật nóng | Cay Nồng — tự trừ máu đổi sát thương lớn | +sát thương khi dưới nửa máu | Spell tối thượng: Mưa Kẹo Thiên Thạch |
| 5 | Vương quốc Kem Tuyết | Xanh băng, kem viên, tuyết mềm | Đông Mềm — chồng lớp Tuyết, đóng băng khoá nhịp | Giảm sát thương nhận vào | Sinh vật phòng thủ: Trùm Kem Bất Động |
| 6 | Suối Soda Bọt | Xanh dương, bong bóng, nước có ga | Bọt Nổi — đẩy/đổi vị trí, đổi địa hình ô | Đổi chỗ với đồng minh kề bên 1 lần/vòng | Không át cố định — át là lá Đổi Trời và tay người chơi |

Vùng đất mới chỉ thêm ở các bản mở rộng sau khi 6 vùng đầu cân bằng xong qua chơi
thử; mỗi vùng mở rộng đi kèm một chương hành trình và một đợt thẻ riêng.

## 8. Tài khoản thử nghiệm và lộ trình online

- **Tài khoản thử nghiệm riêng cho Nguyen (yêu cầu của anh, 2026-12-09):** khi bản
  chơi thử đầu tiên chạy được, tạo sẵn một tài khoản tester cho anh với **toàn bộ
  thẻ bài đã mở khoá** (đủ 6 vùng đất, đủ bản sao theo luật xây bộ), để anh trải
  nghiệm và cân bằng mà không phải đi hành trình sưu tập lại từ đầu. Tài khoản này
  nằm trong checklist nghiệm thu của bản chơi thử — bản chơi thử chưa có tài khoản
  này là chưa đạt.
- Người chơi thường vẫn đi hành trình sưu tập (§4) như thiết kế.
- **Online:** giai đoạn thử nghiệm chơi với máy / cùng máy trước; sau khi cơ chế
  cân bằng xong, Nguyen sẽ giới thiệu mọi người chơi online — chế độ online (đấu
  người thật qua mạng) là giai đoạn sau, thiết kế cơ chế hiện tại không được phụ
  thuộc vào online mới chơi được.
