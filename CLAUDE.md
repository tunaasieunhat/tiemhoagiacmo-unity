# CLAUDE.md — Tiệm Hoa Giấc Mơ (bản Unity)

Bản **Unity** của game "Tiệm Hoa Giấc Mơ" (game gốc chạy web, Three.js — kho `tunaasieunhat/Tiemhoagiacmo`, trang
https://tiem-hoa-giac-mo.netlify.app). Bản Unity là **một bản nhỏ mới, phiên bản 1.0.0**, KHÔNG thay game web.
Mục tiêu người dùng: **đồ họa đẹp hơn** và **chạy mượt hơn trên điện thoại** (Android).

## Người dùng & cách làm việc (quan trọng)

- Chủ dự án **không biết lập trình**. Luôn trả lời **bằng tiếng Việt**, ngắn gọn, hướng dẫn từng bước khi họ cần thao tác.
- Giao diện, thông báo, chú thích code, commit message: **tiếng Việt**.
- Số liệu cân bằng để trong `Assets/Scripts/Data/*.cs` (có chú thích tiếng Việt từng dòng) để người dùng tự chỉnh.
- Người dùng chọn **làm gọn 1 lần** cho bản 1.0.0: làm hết cả 3 hệ thống bên dưới, tự kiểm thử, rồi mới DỪNG gửi kết quả
  (ảnh chụp, video ngắn nếu được, file APK) và đợi góp ý. Không dừng hỏi giữa chừng trừ khi thật sự bị chặn.
- Commit & push lên nhánh `main` của kho này. Không tạo Pull Request. Không đụng kho game web.
- Claude chạy **ngay trên máy người dùng** (Windows, đã cài Unity) ⇒ tự chạy Unity ở chế độ dòng lệnh (batchmode) để kiểm lỗi,
  chạy bài thử, chụp ảnh, xuất APK. Người dùng chỉ cần xem kết quả.

## Phạm vi bản 1.0.0

Chép số liệu & công thức từ game gốc — bản sao nguyên văn ở `docs/goc/` (JS), tóm tắt ở `docs/SO_LIEU_GOC.md`.

1. **Trồng cây**: lô đất 3×3 (lô đầu có sẵn, mua thêm tới 4 lô), xới → gieo → tưới → bón phân → thu hoạch.
   Cây lớn theo 4 giai đoạn (hạt, mầm, nụ, nở), khát nước / héo / chết khô, chất lượng 1–3⭐, độ tươi (giờ vàng, để lâu bị héo mất sao).
   11 loài hoa thường của game gốc (bỏ lan hồ điệp vì cần nhà kính), mỗi loài 1 màu mặc định (chưa có màu biến thể).
2. **Ngày đêm, mùa, thời tiết**: 1 giây thật = 1 phút game, 1 ngày = 24 phút thật; lịch 365 ngày, bắt đầu 1/2; 4 mùa theo tháng.
   Đúng mùa lớn nhanh, trái mùa lớn chậm + trừ chất lượng. Thời tiết quyết định trước 1 ngày (luôn có dự báo ngày mai):
   nắng, mưa (tự tưới), tuyết, nắng nóng, bão 14:00, sương giá 4:00, mưa đá 15:00, gió lớn 11:00, sương mù, cầu vồng, sao băng 22:00.
   Bạt che bảo vệ 1 lô tới hết ngày mai. **Chưa làm** dịch bệnh / sâu / nhà kính ở 1.0.0.
3. **Mua bán**: Chợ (hạt giống mở theo cấp, phân bón, bạt che, mở thêm lô), bán sỉ (40% giá), khách tới quầy tiệm mua hoa
   (1 cành / nhiều cành, có khi đòi 2⭐/3⭐, có kiên nhẫn, uy tín tăng/giảm), tiền bo, cấp & XP (bảng `LEVEL_XP` gốc) mở khóa loài.
- Lưu game: JSON trong `Application.persistentDataPath`, có trường `version` (=1). Tắt game mở lại: mô phỏng thời gian vắng mặt
  tối đa 24 giờ game, nhẹ tay (cây khô mất máu 35%, thiên tai gây hại 50%, không sinh khách) — như game gốc. Tự lưu mỗi 10 giây + khi thoát/tạm dừng.
- Không có online, đăng nhập, cốt truyện, làng… ở 1.0.0.

## Đồ họa & hiệu năng

- **URP** (Universal Render Pipeline). Phong cách **chibi như game gốc nhưng đẹp hơn**, dựng hoàn toàn bằng khối hình trong code
  (không dùng asset mua/tải ngoài). Tham khảo hình dạng/màu ở `docs/goc/models/*.js`, ánh sáng theo giờ ở `docs/goc/render/dayNight.js`.
- Camera trực giao nhìn nghiêng như gốc (hướng (1, 1.15, 1)), kéo để di chuyển, chụm 2 ngón / lăn chuột để phóng to.
- Đẹp hơn: mặt trời xoay theo giờ + màu trời bình minh/hoàng hôn/đêm (bảng KEYS ở dayNight.js), đèn đường & cửa sổ sáng ban đêm,
  bóng mềm, hậu kỳ (bloom nhẹ, chỉnh màu, vignette), biển có sóng, cỏ/lá đổi màu theo mùa (bảng `SEASONS`), mây 3D trôi,
  mưa/tuyết/mưa đá bằng ParticleSystem rơi trong thế giới thật (không phải lớp phủ màn hình), sương mù, sét khi bão, cầu vồng,
  sao băng, đom đóm ban đêm mùa hè. Hoa lắc nhẹ theo gió.
- Mượt trên điện thoại: `Application.targetFrameRate = 60`, 3 mức đồ họa (Cao/Vừa/Thấp, tự chọn theo máy), tự giảm `renderScale` khi giật,
  gộp khối tĩnh (static batching / `Mesh.CombineMeshes`), GPU instancing cho cây/cỏ, hạn chế đèn điểm (đèn đêm dùng emissive + ít point light).
- Chỉ **màn hình ngang**. Ưu tiên Android; chạy được trên Windows để thử.
- Chữ tiếng Việt: font trong `Assets/Fonts/` — **Baloo 2 ExtraBold** (tiêu đề, số) và **Be Vietnam Pro** Medium/Bold (chữ thường),
  giấy phép OFL (kèm file OFL-*.txt). Dùng TextMeshPro (tạo font asset động từ TTF, bật fallback), không dùng emoji trong TMP
  trừ khi đã có sprite — thay bằng icon vẽ bằng UI/hình đơn giản. Icon app: `Assets/Art/icon-*.png` (đã được người dùng duyệt).

## Cấu trúc gợi ý

```
Assets/Scripts/Data/      Số liệu (C#, chú thích tiếng Việt): Flowers, Seasons/Weather, Config(Time/Care/Farm/Starter/Fresh), Market, Shop, Levels
Assets/Scripts/Core/      Logic thuần C# — asmdef `noEngineReferences: true` (dùng lại & test được): Calendar, Clock, Farming, WeatherSys,
                          MarketSys, ShopSys, Progression, GameState.Advance(phút) chia bước ≤ 30 phút (không bỏ sót mốc giờ), SaveData
Assets/Scripts/Game/      MonoBehaviour: GameRoot (vòng thời gian, tự lưu, mô phỏng vắng mặt), dựng thế giới, FarmView, nhân vật, khách, thời tiết, camera
Assets/Scripts/UI/        HUD (đồng hồ, ngày/tháng, mùa, thời tiết, tiền, cấp/XP, uy tín), thanh công cụ (Xem/Xới/Gieo/Tưới/Bón/Thu), thanh hạt,
                          bảng Chợ, bảng Dự báo, bảng phục vụ khách, thông báo nổi
Assets/Editor/            BuildScript (Android/Windows), ChupThu (chụp ảnh thử), thiết lập dự án (URP, PlayerSettings)
Assets/Tests/EditMode/    Bài thử NUnit cho Core
```
- Save dùng List thay Dictionary nếu serialize bằng `JsonUtility`. Mã vật phẩm giữ kiểu gốc: hạt `"rose"`, hoa trong kho `"rose|3"` (loài|sao).
- PlayerSettings: Company `DreamerGames`, Product `Tiệm Hoa Giấc Mơ`, version `1.0.0`, bundle code 1, package id
  `com.dreamergames.tiemhoagiacmo.unity` (khác app web để cài song song), Landscape Left/Right, IL2CPP + ARM64, min API 24.

## Lệnh (Windows, PowerShell)

Tìm Unity: `C:\Program Files\Unity\Hub\Editor\<phiên bản>\Editor\Unity.exe` (xem bản nào có sẵn; ưu tiên Unity 6, cần module Android
Build Support — nếu thiếu, hướng dẫn người dùng cài trong Unity Hub › Installs › ⚙ › Add modules). Luôn đóng Unity Editor trước khi chạy batchmode
trên cùng dự án.
```powershell
& $U -batchmode -quit -projectPath . -logFile Logs\compile.log                      # mở/biên dịch, xem lỗi trong log
& $U -batchmode -projectPath . -runTests -testPlatform EditMode -testResults Logs\tests.xml -logFile Logs\tests.log
& $U -batchmode -quit -projectPath . -executeMethod ChupThu.Run -logFile Logs\chup.log   # chụp ảnh thử vào ChupThu\ (KHÔNG dùng -nographics)
& $U -batchmode -quit -projectPath . -buildTarget Android -executeMethod BuildScript.Android -logFile Logs\build.log  # ra Builds\TiemHoaGiacMo-1.0.0.apk
```
- Ảnh thử phải gồm: sáng / trưa / hoàng hôn / đêm, 4 mùa, mưa, tuyết, bão, sương mù; lô đất đủ giai đoạn cây; bảng Chợ; khách ở quầy; khổ 1280×720 và 844×390.
- Bài thử Core: so với số liệu game gốc (vd tính bằng Node từ `docs/goc/` nếu máy có Node): lịch (ngày 1 = 1/2, Xuân; ngày 29 = 1/3),
  thời gian lớn (hồng 8 giờ tưới đủ = 480 phút × hệ số mùa), chất lượng (sức khỏe 100 + đủ phân = 3⭐), thời tiết chọn theo tỉ trọng mùa,
  bão 14:00 trừ 45 máu, mưa tự tưới, bán sỉ 40% giá, giá theo sao ×1 / ×1,3 / ×1,6, lên cấp theo `LEVEL_XP`.

## Tiến độ

- (12/12/2026) Kho mới: đã có font, icon, bản sao code gốc tham khảo (`docs/goc/`), tài liệu này. **Chưa có code Unity.**
- Việc tiếp theo: làm toàn bộ bản 1.0.0 theo phạm vi trên, kiểm thử, xuất APK, cập nhật mục Tiến độ + README, commit/push, gửi kết quả cho người dùng.
