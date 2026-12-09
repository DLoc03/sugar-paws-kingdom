# ĐỀ XUẤT: THẺ BÀI & PHÂN CHIA LANDSCAPE — Card Beasts Kingdom (tên làm việc)

> Trạng thái: **ĐỀ XUẤT v0.1 (2026-12-07) — chờ Nguyen duyệt / sửa.**
> Nguyên tắc xuyên suốt theo ý Nguyen: mỗi Landscape (vương quốc) có **bản sắc + cơ chế
> chơi bài riêng**; **KHÔNG nhất thiết vương quốc nào cũng có sinh vật tối thượng làm
> át chủ bài** — có nơi át là một lá spell, một công trình, hoặc không có át nào mà
> thắng bằng số lượng/nhịp độ. Sự đa dạng át chủ bài = đa dạng chiến thuật.

---

## 1. Cấu trúc hồ sơ một lá bài (dùng chung toàn game)

Mỗi lá bài trong tài liệu dữ liệu thẻ (`cards`) phải có đủ các trường sau —
đây là khung để Loc Jr. thiết kế nhân vật và OpenCode triển khai cơ chế:

| Trường | Ý nghĩa |
|---|---|
| `id`, `name` | Mã và tên lá bài |
| `landscape` | Thuộc vương quốc nào (1 chính; một số lá trung lập) |
| `type` | Creature / Spell / Building / Landscape |
| `cost` | Điểm (Points) cần để ra bài — tăng dần mỗi lượt như Card Wars Kingdom |
| `weight` | Trọng lượng tính vào trần Weight của bộ bài (cân bằng sức mạnh deck) |
| `hp / atk / mgc / crt` | Chỉ số sinh vật: Máu / Công vật lý / Công phép / Tỉ lệ chí mạng |
| `floop` | Kỹ năng chủ động riêng của sinh vật (kích hoạt khi thanh Floop đầy) |
| `spell_pool` | (chỉ Creature) Bộ spell riêng gắn theo sinh vật — rút 1 lá khi nó tấn công |
| `terrain_affinity` | Địa hình lane hợp / khắc của lá bài (tăng/giảm hiệu quả theo lane) |
| `rarity` | Thường / Hiếm / Huyền thoại |
| `design_status` | Chưa vẽ / Đã duyệt concept / Đã có model — chỉ Loc Jr. cập nhật mục này |

**Luật xây bộ bài (đề xuất):** một bộ bài thuộc **1 Landscape chính + tối đa 1 Landscape phụ**
(không quá 1/3 số lá), tổng `weight` không vượt trần theo cấp người chơi.

---

## 2. Sáu Landscape đề xuất — mỗi nơi một bản sắc, một cơ chế, một kiểu "át"

### 2.1. Vương quốc Kẹo Bông Gòn — mây hồng, kẹo mềm ☁️🍬
- **Bản sắc:** hồng pastel, mây bông, kẹo tròn — vương quốc của **Rồng Hồng**.
- **Cơ chế riêng — "Bong Bóng Ngọt":** sinh vật được bọc bong bóng khiên; khiên vỡ thì tích
  1 điểm **Đường**. Càng nhiều Đường, Floop nạp càng nhanh và hồi máu càng mạnh.
- **Lối chơi:** phòng thủ – tích lũy – bùng nổ cuối trận. Đầu trận yếu, sống càng lâu càng mạnh.
- **Át chủ bài: SINH VẬT TỐI THƯỢNG** — Rồng Hồng (xem hồ sơ mẫu §3), đúng vai
  "vũ khí tối thượng dễ thương nhất" của vương quốc này.
- **Điểm yếu:** sợ sát thương bùng nổ phá khiên sớm và các lá cấm hồi máu.
- **Thẻ mẫu:** Mây Bông Vệ Binh (Creature, khiên dày, công thấp) · Mưa Kẹo (Spell, hồi máu
  theo số Đường) · Lò Kẹo Bông (Building, mỗi lượt +1 Đường nếu có sinh vật còn khiên).

### 2.2. Rừng Nấm Sữa — xanh lá, nấm tròn, sương sữa 🍄
- **Bản sắc:** xanh lá tươi, nấm đội mũ tròn, đom đóm — vương quốc của sự lớn lên.
- **Cơ chế riêng — "Ươm Mầm":** sinh vật ở trên sân càng lâu càng **+chỉ số cuối mỗi lượt**
  (mọc thêm 1 vòng nấm); bị tiêu diệt thì để lại 1 Mầm giúp sinh vật ra sau rẻ hơn 1 điểm.
- **Lối chơi:** tăng trưởng chậm mà chắc; ép đối thủ phải dọn sân sớm, nếu để yên 4–5 lượt
  thì sinh vật thường cũng thành "trùm".
- **Át chủ bài: CÔNG TRÌNH** — *Cây Mẹ Nấm Khổng Lồ* (Building vĩnh viễn, không tấn công được):
  mọi sinh vật phe ta Ươm Mầm nhanh gấp đôi. Phá được Cây Mẹ là cắt đứt cả chiến thuật.
- **Điểm yếu:** sợ bộ bài nhanh (aggro) dồn ép trước khi kịp lớn; sợ lá phá công trình.
- **Thẻ mẫu:** Nấm Con Ngủ Gật (Creature rẻ, lớn chậm) · Bào Tử Sữa (Spell, +Ươm Mầm cho 1 lane) ·
  Thảm Rêu Mềm (Landscape phụ, lane này Ươm Mầm +1).

### 2.3. Đồng Bắp Rang — vàng nắng, đồng rộng, gió ấm 🌽
- **Bản sắc:** vàng nâu nhạt, bắp rang nổ tí tách, nhà tranh tròn — vương quốc của số đông.
- **Cơ chế riêng — "Nổ Bầy":** sinh vật ở đây **rẻ và yếu**, nhưng khi có đủ 3+ sinh vật trên sân,
  tất cả cùng +công; ra thêm sinh vật mới có thể kích hoạt hiệu ứng "nổ" nhỏ diện rộng.
- **Lối chơi:** bầy đàn (swarm) — tràn sân nhanh, hy sinh từng con nhỏ để bào mòn đối thủ,
  thắng bằng số lượng và nhịp độ, không cần con nào sống tới cuối.
- **Át chủ bài: KHÔNG CÓ — cố ý.** Lá đắt nhất của vương quốc này chỉ ở mức trung bình;
  "át" của Đồng Bắp Rang là *cả bầy cùng lúc*. Đây là vương quốc cân bằng ngược với
  Kẹo Bông Gòn: một bên dồn hết vào 1 linh thú, một bên chia đều cho 10 sinh vật nhỏ.
- **Điểm yếu:** sợ sát thương diện rộng và các lá dọn sân hàng loạt.
- **Thẻ mẫu:** Bắp Con Tí Hon (Creature cost 1) · Nồi Rang Lớn (Building, mỗi lượt sinh 1 Bắp Con
  nếu còn lane trống) · Mùa Thu Hoạch (Spell, rút bài theo số sinh vật phe ta trên sân).

### 2.4. Núi Kẹo Cay — cam ấm, đá kẹo, suối mật nóng 🌋
- **Bản sắc:** cam/đỏ ấm nhưng vẫn tròn trịa dễ thương — kẹo cay, ớt kẹo, dung nham mật ong.
- **Cơ chế riêng — "Cay Nồng":** sinh vật tự trừ một phần máu để đổi sát thương lớn
  (đánh đổi máu lấy công); sinh vật chết vì Cay Nồng vẫn gây 1 đòn nổ cuối.
- **Lối chơi:** bùng nổ (burst) — dồn sát thương cực nhanh trong 1–2 lượt, chấp nhận tự hại;
  trận đấu với vương quốc này luôn ngắn và căng.
- **Át chủ bài: MỘT LÁ SPELL TỐI THƯỢNG** — *Mưa Kẹo Thiên Thạch* (Spell huyền thoại,
  weight rất nặng): gây sát thương lớn lên mọi lane, kể cả phe mình. Vương quốc này
  **không có sinh vật tối thượng** — sinh vật chỉ là "ngòi nổ", át nằm ở lá phép dùng một lần.
- **Điểm yếu:** tự trừ máu nên sợ bộ bài hồi máu/khiên kéo dài trận (điển hình: Kẹo Bông Gòn).
- **Thẻ mẫu:** Ớt Kẹo Lính (Creature, Cay Nồng mạnh) · Mật Ong Nóng (Spell, hồi máu cho 1 con,
  con đó mất Cay Nồng lượt này) · Miệng Núi Nhỏ (Building, tăng nổ cuối cho cả sân).

### 2.5. Vương quốc Kem Tuyết — xanh băng, kem viên, tuyết mềm ❄️
- **Bản sắc:** xanh băng + trắng, khối băng bo tròn như kẹo, gấu/trùm mặc khăn len.
- **Cơ chế riêng — "Đông Mềm":** đặt lớp **Tuyết** lên sinh vật địch: đủ 2 lớp thì sinh vật đó
  bị đóng băng 1 lượt (không tấn công, không nạp Floop); sinh vật phe ta đứng trên lane băng
  được +phòng thủ.
- **Lối chơi:** khống chế – làm chậm; không giết nhanh mà khoá nhịp đối thủ, thắng khi đối thủ
  hết bài/hết nhịp trong khi sân mình vẫn nguyên.
- **Át chủ bài: SINH VẬT PHÒNG THỦ** — *Trùm Kem Bất Động* (Creature huyền thoại):
  máu và phòng thủ cực cao, công gần như bằng 0, nhưng mọi sinh vật địch kề lane của nó
  tự dính 1 lớp Tuyết mỗi lượt. Át ở đây là một "bức tường sống", không phải vũ khí.
- **Điểm yếu:** sợ Cay Nồng/burst trước khi khoá được nhịp, và các lá giải đóng băng.
- **Thẻ mẫu:** Viên Kem Lính (Creature, tấn công kèm 1 lớp Tuyết) · Gió Lạnh Ngọt (Spell,
  +1 lớp Tuyết mọi lane) · Đồi Tuyết Mềm (Landscape phụ, lane này sinh vật phe ta +phòng thủ).

### 2.6. Suối Soda Bọt — xanh dương, bong bóng, nước có ga 🫧
- **Bản sắc:** xanh dương nhạt, bong bóng tròn khắp nơi, sinh vật hệ nước tròn trơn.
- **Cơ chế riêng — "Bọt Nổi":** đẩy/hoán đổi vị trí sinh vật giữa các lane, thậm chí
  **đổi Landscape của một lane trong 2 lượt**; sinh vật bị đẩy đi sẽ được rút 1 spell của chính nó.
- **Lối chơi:** quấy rối – thích ứng (control/trick): không mạnh nhất ở bất kỳ chỉ số nào,
  nhưng luôn phá được thế trận đối thủ vừa dựng — đẩy át chủ bài của địch sang lane khắc,
  đổi địa hình dưới chân sinh vật địch.
- **Át chủ bài: KHÔNG CÓ ÁT CỐ ĐỊNH** — "át" của Suối Soda là lá *Đổi Trời* (Spell hiếm):
  hoán đổi Landscape của cả hai hàng lane với nhau trong 1 lượt. Sức mạnh của vương quốc
  nằm ở tay người chơi đọc trận, không nằm ở một lá bài.
- **Điểm yếu:** thiếu sát thương kết liễu; gặp bộ bài không phụ thuộc vị trí/địa hình thì yếu đi hẳn.
- **Thẻ mẫu:** Cá Bọt (Creature, khi ra sân đẩy 1 sinh vật kề) · Bong Bóng Khổng Lồ (Spell,
  nhốt 1 sinh vật, nó không tấn công được tới khi bong bóng vỡ) · Dòng Chảy Ngược (Spell, đổi vị trí 2 lane).

---

## 3. Hồ sơ mẫu — RỒNG HỒNG, linh thú tối thượng của Kẹo Bông Gòn

| Trường | Giá trị đề xuất |
|---|---|
| `name` | Rồng Hồng Bông Gòn (tên tạm) |
| `landscape / type` | Kẹo Bông Gòn / Creature — Huyền thoại |
| `cost / weight` | 8 / rất nặng (mỗi deck tối đa 1 lá huyền thoại dạng này) |
| `hp / atk / mgc / crt` | HP cao · ATK trung bình · **MGC rất cao** · CRT thấp |
| `floop` | **Bong Bóng Lửa Hồng:** phun bong bóng lửa tròn lên 1 lane — sát thương phép lớn + bọc khiên bong bóng cho mọi sinh vật phe ta; nếu lane đó đang có địa hình Lửa/Núi Kẹo Cay, sát thương tăng thêm (tương tác địa hình) |
| `spell_pool` (5 lá) | Hơi Thở Kẹo (phép nhỏ ổn định) · Mây Hồng Che Chở (khiên) · Mưa Đường (hồi máu theo Đường) · Cánh Nhỏ Vỗ Mạnh (đẩy 1 sinh vật địch sang lane kề) · Ngủ Trưa Trên Mây (bất động 1 lượt, hồi nhiều máu + nạp đầy Floop — lá "đánh đổi nhịp" rất hợp để chơi thử cân bằng) |
| `terrain_affinity` | Hợp: lane Mây/Kẹo (+khiên). Khắc: lane Băng (khiên mỏng hơn) |
| Điểm cân bằng phải chơi thử | Floop nạp có quá nhanh khi đi cùng Lò Kẹo Bông không? Lá Ngủ Trưa có bị lạm dụng để "câu giờ tích Đường" không? |

---

## 4. Vòng khắc chế mềm (đề xuất — khắc chế bằng cơ chế, không phải +sát thương cứng)

Kẹo Bông Gòn **>** Kem Tuyết (khiên + hồi máu chịu được nhịp khoá chậm) ·
Kem Tuyết **>** Núi Kẹo Cay (đóng băng chặn được lượt burst) ·
Núi Kẹo Cay **>** Kẹo Bông Gòn (burst phá khiên trước khi kịp tích Đường) ·
Rừng Nấm Sữa **>** Suối Soda (đẩy đi đâu cũng vẫn Ươm Mầm tiếp) ·
Suối Soda **>** Đồng Bắp Rang (đổi địa hình/phá đội hình bầy đàn) ·
Đồng Bắp Rang **>** Rừng Nấm Sữa (tràn sân trước khi nấm kịp lớn).

Vòng này chỉ là **lợi thế nhẹ theo cơ chế** — bộ bài dưới cơ vẫn thắng được nếu đọc trận tốt;
đây chính là phần sẽ phải kiểm chứng bằng chơi thử thực chiến và chỉnh lại, như cách
đã làm với thần thú Beastmorph.

## 5. Khắc chế ngầm trong kỹ năng (BẢN DỰ THẢO — chờ duyệt)

> Soạn 2026-12-07 sau câu hỏi của Nguyen: có nên thêm cơ chế khắc chế để chiến thuật cao hơn,
> với khắc chế ngầm nằm trong kỹ năng. Đề xuất: **CÓ, nhưng chỉ dạng ngầm** — không bảng khắc hệ cứng.
> Bài học giữ lại từ Beastmorph: anh đã bỏ hẳn khắc chế hệ + Uy lực (v0.2), vì khắc hệ kiểu
> "+sát thương lên hệ B" quá nông — thuộc bảng là xong, không còn gì để khám phá.

### 5.1. Ba nguyên tắc

1. **Khắc chế nằm trong cách kỹ năng vận hành, không nằm trong con số hệ.**
   Không ghi "+30% sát thương lên hệ X" trên lá bài. Khắc chế sinh ra từ: số hit của đòn
   (một hit lớn vs nhiều hit nhỏ), thời điểm (cần tích lũy thì sợ bị khoá nhịp),
   vị trí/lane (chỉ mạnh khi đúng lane hoặc khi địch đứng cạnh nhau), địa hình
   (chỉ phát huy trên địa hình nhà).
2. **Mỗi kỹ năng mạnh bắt buộc có một "điểm mù" tự nhiên** — ghi vào hồ sơ nhân vật
   ngay khi thiết kế kỹ năng. Điểm mù là chỗ đối thủ dùng để khắc, và là chỗ
   chơi thử để kiểm chứng nó có thật sự mù không. (Trường hồ sơ bổ sung: `diem_mu`.)
3. **Khắc chế không bao giờ tuyệt đối — luôn có đường phản đòn trong cùng trận.**
   Khắc chỉ làm đối thủ giảm hiệu quả, không làm lá bài thành phế. Nếu một khắc chế
   khiến trận đấu định đoạt ngay từ khâu chọn bộ bài thì đó là khắc chế hỏng.

### 5.2. Bảng ví dụ — khắc chế ẩn trong chính dàn thẻ đã soạn

| Kỹ năng / cơ chế | Mạnh trước... (khắc) | Yếu trước... (bị khắc) | Đường phản đòn |
|---|---|---|---|
| Khiên Bong Bóng (Kẹo Bông Gòn) — chặn trọn 1 đòn | Đòn burst một hit của Núi Kẹo Cay | Bầy Bắp Rang đánh nhiều hit nhỏ: khiên vỡ ngay hit đầu, các hit sau ăn đủ | Khiên vỡ vẫn còn máu; sinh vật khiên được hồi bằng Mưa Kẹo |
| Bay lơ lửng (Rồng Hồng) — miễn nhiễm hiệu ứng mặt đất | Ô lửa, đầm lầy, bẫy trên lane | *Bong Bóng Khổng Lồ* (Suối Soda): nhốt và kéo bay xuống đất 2 lượt | Còn spell trong bộ riêng để tự giải / rút về |
| Ươm Mầm (Rừng Nấm Sữa) — càng ở lâu càng mạnh | Trận kéo dài, đối thủ không dọn sân | Đóng băng (Kem Tuyết): đang đóng băng thì không mọc | Chết vẫn để lại Mầm giúp sinh vật ra sau rẻ hơn |
| Cay Nồng (Núi Kẹo Cay) — trừ máu đổi sát thương lớn | Khiên/bộ bài chậm chưa kịp tích lũy | Hồi máu + khiên kéo dài (Kẹo Bông Gòn) làm Cay Nồng tự bào mòn chính mình | Dừng Cay Nồng bằng Mật Ong Nóng để giữ mạng |
| Đông Mềm / đóng băng (Kem Tuyết) — khoá nhịp | Sinh vật cần tích lũy (Rồng chờ Floop, Nấm Ươm Mầm) | Burst trước khi khoá được nhịp; lá giải đóng băng | Đóng băng 1 lượt, không khoá vĩnh viễn — nhịp chỉ bị lùi, không bị huỷ |
| Bọt Nổi / đổi địa hình (Suối Soda) — phá thế trận | Bộ bài phụ thuộc vị trí/địa hình của đối thủ | Bộ bài không phụ thuộc vị trí (Bắp Rang tràn mọi lane như nhau) | Đổi địa hình là tạm thời (2 lượt), thế trận tự hồi |

### 5.3. Việc cần duyệt ở mục này

- Chốt dạng khắc chế ngầm theo 3 nguyên tắc trên (thay vì bảng hệ cứng).
- Có cần thêm trường `diem_mu` vào hồ sơ mọi lá bài ngay từ đầu không?

## 6. Việc cần Nguyen duyệt ở bản đề xuất này

1. Số lượng Landscape khởi điểm: 6 như trên, hay gọn trước 4 cho MVP?
2. Tên và bản sắc từng vương quốc (đặc biệt: tên chính thức của Rồng Hồng và Kẹo Bông Gòn).
3. Kiểu "át chủ bài" của từng nơi: sinh vật (Kẹo) / công trình (Nấm) / không át (Bắp Rang) /
   spell (Kẹo Cay) / sinh vật phòng thủ (Kem Tuyết) / không át cố định (Soda) — có đúng ý
   đa dạng chiến thuật anh muốn không?
