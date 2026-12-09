# ART BIBLE — Game thẻ bài sinh vật (tên làm việc: Card Beasts Kingdom)

> Tài liệu chuẩn tạo hình v0.1 — soạn 2026-12-07 theo hướng Nguyen chốt:
> nhân vật đơn giản, dễ gần, thân thiện, KHÔNG hầm hố / KHÔNG tả thực.
> Mẫu tham chiếu cảm giác: avatar 3D gốc của Muse (chibi 3D dễ thương, hình khối rõ).
> Cơ chế tham chiếu: Card Wars Kingdom (Adventure Time) — sinh vật có chỉ số + kỹ năng
> Floop riêng + bộ spell riêng, địa hình/lane quyết định tính thực dụng của lá bài.

---

## 1. Nguyên tắc cốt lõi (4 dòng bất di bất dịch)

1. **Chibi đầu to, thân tròn** — tỉ lệ đầu : thân khoảng 1 : 1 đến 1 : 1,2. Mọi sinh vật
   trông như đồ chơi vinyl / thú bông 3D, không như quái vật.
2. **Tối đa 3 đặc điểm nhận diện mỗi sinh vật** — nhìn 1 giây ở cỡ nhỏ phải nhận ra là con gì.
   Mọi chi tiết ngoài 3 đặc điểm đó đều bị cắt.
3. **Một màu chủ đạo cho mỗi sinh vật** — màu gắn với địa hình/hệ của nó (xem §4),
   vừa là nhận diện vừa là thông tin gameplay.
4. **Không chi tiết mảnh** — cấm: sừng nhọn dài, vảy, lông dày/xù chi tiết, cánh màng mỏng,
   nanh/răng sắc, móng vuốt dài, đuôi ngoằn ngoèo nhiều khúc. Lý do kỹ thuật: AI 3D
   (Meshy/Tripo) dựng các chi tiết mảnh rất dễ lỗi lưới, khó rig, animation dễ gãy hình.

## 2. Ngôn ngữ hình khối

- Mọi khối đều **tròn hoặc bo góc lớn**: đầu tròn/trứng, bụng tròn, chân ngắn mập, đuôi ngắn.
- Bề mặt **trơn, màu phẳng (flat) + bóng đổ mềm** kiểu 3D hoạt hình; không texture da/vảy/lông tả thực.
- Mắt to, tròn, sáng; biểu cảm mặc định **hiền / hơi ngơ / vui** — không mắt dữ, không trợn.
- "Oai" thể hiện bằng **kích thước tương đối và màu sắc**, không bằng vẻ đáng sợ
  (thần thú to hơn sinh vật thường khoảng 1,4–1,6 lần, thêm vòng hào quang hoặc phụ kiện đơn giản).

## 3. Ngân sách chi tiết & kỹ thuật (cho pipeline AI 3D)

| Hạng mục | Chuẩn |
|---|---|
| Đặc điểm nhận diện | ≤ 3 / sinh vật |
| Màu chính trên 1 sinh vật | 1 màu chủ đạo + 1 màu phụ (bụng/mặt) + tối đa 1 màu điểm nhấn |
| Mặt lưới mục tiêu khi vào game | < 10–15k faces / sinh vật (sân có 8 sinh vật cùng lúc, chạy web/mobile) |
| Dáng thân (rig dùng chung) | 4 chân · 2 chân · bay · rắn/thủy · thân nặng (rùa/voi) |
| Animation dùng chung mỗi dáng thân | idle (đứng chờ) · walk (bước) · attack (tấn công) · hit (trúng đòn) · defeat (bị tiêu diệt) · cast (tung kỹ năng/Floop) |
| Animation riêng | tối đa 1 / sinh vật (cho kỹ năng đặc trưng nhất) |
| Đầu vào cho AI 3D | concept sheet 2D (trước + bên + 3/4) → image-to-3D (Meshy/Tripo), KHÔNG sinh 3D từ text trực tiếp để giữ đồng nhất phong cách |

## 4. Màu chủ đạo theo địa hình / hệ (đề xuất v0.1)

| Địa hình / hệ | Màu chủ đạo | Cảm giác |
|---|---|---|
| Sông / Nước | Xanh dương nhạt | mát, trơn tròn |
| Rừng / Cỏ | Xanh lá tươi | mềm, nhiều khối lá tròn |
| Lửa / Núi lửa | Cam ấm | tròn, ấm — không đỏ dữ |
| Băng / Tuyết | Xanh băng + trắng | khối băng bo tròn như kẹo |
| Đất / Đồng bằng | Vàng nâu nhạt | mộc, chắc, bụng tròn |
| Tế Đàn / Huyền thoại | Tím nhạt + vàng kim điểm nhấn | thần thú, hào quang mềm |

## 5. Sinh vật mẫu số 1 — RỒNG CHIBI (con khó nhất, dùng để test hướng)

**3 đặc điểm nhận diện (chỉ 3):**
1. Hai sừng **cụt, tròn** màu kem trên đầu to.
2. Đôi cánh **rất nhỏ, dày, bo tròn** (không màng mỏng) sau lưng — Nguyen chốt 2026-12-07:
   cánh chỉ khoảng **25–30% bề ngang đầu**; tương phản "thân to – cánh nhỏ" chính là yếu tố
   tạo độ dễ thương cao nhất của thiết kế, không được phóng to cánh khi dựng 3D/animation.
3. **Bụng tròn** màu kem tương phản với thân.

**Thông số tạo hình:**
- Thân: xanh ngọc (teal) — hệ Nước/Tế Đàn tuỳ cân bằng sau; bụng kem; má hồng nhẹ.
- Chân tay ngắn mập, bàn chân tròn, không móng sắc (3 ngón tròn như thú bông).
- Đuôi ngắn, đầu đuôi là một khối tròn/chuỳ mềm — không gai dọc sống lưng chi tiết,
  tối đa 3 khối tròn nhỏ dần sau gáy nếu cần.
- Biểu cảm: mắt to tròn, miệng cười nhỏ; khi cast kỹ năng phun một **quả bong bóng lửa tròn**
  thay vì tia lửa dữ (giữ đúng chất thân thiện, vẫn đọc rõ là đòn lửa).
- Dáng mặc định (Nguyen chốt 2026-12-07): **BAY LƠ LỬNG, vẫy cánh liên tục** — không đứng đất.
  Kiểu bay như Dragonite (Pokémon): thân hơi ngả, chân buông lơ lửng, cánh vẫy đều,
  thân nhún nhẹ theo nhịp cánh, đuôi đung đưa, có bóng mềm trên mặt đất bên dưới để đọc độ cao.
  Bộ animation riêng cho nhóm bay: hover (vẫy cánh + nhún) · glide (lướt tới khi di chuyển)
  · attack (lao tới + quật đuôi/vỗ cánh) · hit (giật lùi trên không) · defeat (xoáy rơi xuống)
  · cast (vỗ cánh mạnh, bay vọt lên một nhịp).
- Phân biệt với Dragonite để giữ bản quyền riêng (bắt buộc): KHÔNG râu/ăng-ten dài cong,
  KHÔNG bụng vạch sọc phân đoạn, KHÔNG cánh màng xanh lá, KHÔNG màu cam — rồng của mình:
  hồng pastel, sừng cụt tròn, cánh dày bo tròn màu kem không màng, bụng một mảng oval trơn,
  đầu đuôi khối tròn.

**Tiêu chí duyệt mẫu:** (a) nhìn ở cỡ 90px vẫn nhận ra rồng; (b) không chi tiết mảnh nào
lọt vào; (c) đưa qua Meshy image-to-3D không lỗi lưới ở sừng/cánh/đuôi; (d) rig biped
gắn được 6 animation dùng chung.

## 6. Rủi ro giữ đúng thiết kế (Nguyen nêu 2026-12-07)

- Nguyen lo ngại Meshy image-to-3D **không giữ đúng 100% bản thiết kế đã duyệt** — lo ngại có cơ sở:
  các tool image-to-3D hiện nay thường giữ được khoảng 70–85% tạo hình; hay lệch ở mặt (mắt thành
  texture vẽ thay vì khối), cánh/sừng dính vào thân, mặt sau do AI tự suy đoán, màu trôi nhẹ.
  Dùng ảnh đa góc (multi-view) giảm được một phần nhưng không triệt tiêu.
- Phương án dự phòng giữ thiết kế **đúng tuyệt đối**: vì phong cách chibi của game được cấu thành
  từ các khối tròn cơ bản (cầu, trứng, trụ bo), có thể **tự dựng model 3D bằng code** (khối nguyên
  thuỷ trong Three.js/Blender script) theo đúng concept sheet — kiểm soát 100% tỉ lệ/màu/đặc điểm,
  animation làm bằng chuyển động biến đổi (nhún idle, lao tấn công, rung khi trúng đòn, ngã tan khi
  bị tiêu diệt) nên không cần rig xương phức tạp. Đánh đổi: bề mặt "đồ chơi khối" hơn, kém mềm hữu cơ
  hơn model AI/sculpt.
- Tiêu chí chọn đường: dựng thử Rồng hồng bằng cả tiêu chí mắt của Nguyen — bản nào anh nhìn nhận
  "đây đúng là con rồng đã duyệt" thì khoá pipeline theo bản đó.

## 7. Diễn biến kiểm chứng pipeline

- Bản code thử 3D (Three.js, Space `rong-chibi-3d-code-thu`): qua 2 vòng sửa theo đối chiếu
  concept, Nguyen vẫn phán **CHƯA SÁT** (2026-12-07) → quyết định **thử Meshy trước**.
- Bộ ảnh đầu vào cho Meshy đã chuẩn bị sẵn tại `meshy-test-kit/` (cắt riêng 3 góc
  front / side / three-quarter từ concept sheet hồng, nền sạch, không chữ).

- Nguyen đã tự trải nghiệm Meshy (2026-12-07): đánh giá kết quả thiết kế **khá phù hợp**;
  khó khăn duy nhất là **chi phí** hoàn thiện toàn bộ dàn nhân vật. Chiến lược chi phí chốt hướng:
  (1) concept do Loc Jr. duyệt sát trước khi nạp Meshy → mỗi nhân vật gần như chỉ tốn 1 lần tạo,
  không đốt credits vào tạo thử–sai; (2) test vòng đầu bằng Meshy 6 Lite trên gói free;
  (3) nếu Rồng Hồng qua được trọn pipeline (texture → rig → animation → xuất GLB → chạy thử
  trong sân test) thì mới cân nhắc mua gói trả phí, và dồn toàn bộ đợt sản xuất nhân vật vào
  **một tháng trả phí duy nhất** rồi huỷ gia hạn. Không dùng nhiều email để lách credits —
  rủi ro khoá tài khoản/mất model và làm bẩn giấy phép sử dụng asset về sau.

- **CHỐT PIPELINE (Nguyen xác nhận 2026-12-07):** nhân vật trong game chính thức là
  **asset xuất ra từ nền tảng AI 3D (Meshy)** — concept duyệt → Meshy tạo model + texture + rig
  + animation → xuất GLB/FBX → gắn thẳng vào game; cơ chế/kỹ năng được thiết kế và cân bằng
  **xung quanh asset thật đó** (kích thước, tầm, thời lượng animation thành một phần của
  thiết kế kỹ năng). Bản dựng bằng code (khối cơ bản Three.js) đã thử 2 vòng và Nguyen phán
  **khác xa bản mẫu thiết kế, không đạt yêu cầu** → đường code chỉ còn vai trò *mẫu tạm
  (placeholder/greybox)* để thử cơ chế sớm khi asset chưa về, tuyệt đối không phải
  hình ảnh chính thức của nhân vật.

- Nguyen đã thử thêm **Tripo** (2026-12-07): kết quả thiết kế **không kém Meshy**. Nguyên nhân
  được chỉ ra: bản phác concept theo art bible này (khối tròn đơn giản, màu phẳng, ≤3 đặc điểm
  nhận diện, không chi tiết mảnh) vốn **dễ cho mọi nền tảng AI 3D** dựng lại. Hệ quả quan trọng:
  pipeline của dự án là **platform-agnostic** — concept sheet chuẩn (trước/bên/3-4, nền sạch)
  dùng chung cho Meshy, Tripo hay nền tảng khác; chọn nền tảng theo giá/loại rig của từng
  nhân vật, không bị khoá cứng vào một nhà cung cấp.

## 8. Lộ trình kiểm chứng

1. Duyệt concept sheet Rồng chibi (bước hiện tại).
2. Test Meshy bản free: image-to-3D → rig biped → gắn walk/attack → xuất GLB.
3. Dựng sân test 1 lane, đặt model vào, kiểm tra: cỡ nhỏ có đọc rõ không, animation có gãy không,
   hiệu năng web có ổn không.
4. Đạt cả 3 → khoá pipeline, áp cho sinh vật tiếp theo (Sư tử, Voi, Rùa...).
   Không đạt → đổi nền tảng (Tripo) hoặc hạ tiếp chi tiết trước khi làm cả dàn.

---
*Ghi chú: đây là game gốc lấy cảm hứng cơ chế từ Card Wars Kingdom, không sử dụng
nhân vật/hình ảnh của Adventure Time.*
