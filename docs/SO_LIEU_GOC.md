# Số liệu gốc cho bản Unity 1.0.0

Lấy tự động từ game web (`data/*.js`, 12/12/2026). Bản đầy đủ + công thức: `docs/goc/`. Mùa: xuan=Xuân, ha=Hạ, thu=Thu, dong=Đông.

## Hoa (11 loài)

| id | Tên | Lớn (giờ) | Tưới/ngày | Phân cần | Mùa hợp | Giá 1⭐ | Giá hạt | Mở ở cấp | Cao | Màu cánh / đậm / thân / lá / nhụy |
|---|---|---|---|---|---|---|---|---|---|---|
| rose | Hoa hồng | 8 | 3 | 2 | xuan, thu | 30 | 17 | 1 |  | #f47a93 / #d9506f / #5fae63 / #76c27a |
| tulip | Tulip | 5 | 2 | 1 | xuan | 18 | 8 | 1 |  | #c79cf2 / #a674dc / #63b06a / #86cc84 |
| sunflower | Hướng dương | 10 | 2 | 1 | ha, thu | 35 | 20 | 1 | có | #ffd34e / #f4b42a / #8a5a3b / #5aa55e / #6dbd6f |
| daisy | Cúc họa mi | 4 | 2 | 1 | thu, dong | 16 | 8 | 2 |  | #ffffff / #f1ece2 / #ffd34e / #62ad66 / #7cc47e |
| lavender | Oải hương | 7 | 1 | 1 | ha | 32 | 18 | 4 |  | #b49be8 / #8f74d1 / #7fae8a / #9cc7a4 |
| hydrangea | Cẩm tú cầu | 12 | 4 | 2 | xuan, ha | 55 | 31 | 6 |  | #9cc7f2 / #b9a3ef / #5fa565 / #6fbb72 |
| cosmos | Sao nhái | 3 | 2 | 1 | ha, thu | 12 | 6 | 2 |  | #f78fb3 / #e5679a / #ffd34e / #6fb66f / #8fd18b |
| carnation | Cẩm chướng | 6 | 2 | 1 | xuan, dong | 26 | 14 | 3 |  | #f7a1b8 / #e47995 / #6aa98a / #8cbfa6 |
| marigold | Cúc vạn thọ | 6 | 2 | 1 | thu, dong | 22 | 11 | 3 |  | #ff9f2e / #f27f12 / #5f9e57 / #77b86a |
| lily | Hoa ly | 11 | 2 | 2 | ha, thu | 60 | 34 | 6 | có | #ffffff / #f3e7f0 / #f2b33d / #5ea765 / #74bd76 |
| peony | Mẫu đơn | 14 | 3 | 2 | xuan | 75 | 42 | 7 |  | #f9a8c9 / #ec7fab / #5c9f62 / #71b672 |

Ý nghĩa (hiện trong bảng thông tin): Hoa hồng: Tình yêu, sự trân trọng · Tulip: Tình cảm chân thành · Hướng dương: Niềm tin, hướng về tương lai · Cúc họa mi: Sự trong sáng, tình yêu thầm lặng · Oải hương: Sự chờ đợi, lòng thủy chung · Cẩm tú cầu: Lòng biết ơn, sự chân thành · Sao nhái: Sự hồn nhiên, niềm vui giản dị · Cẩm chướng: Tình mẹ, lòng biết ơn · Cúc vạn thọ: Sống lâu, bình an · Hoa ly: Sự cao quý, thuần khiết · Mẫu đơn: Phú quý, hạnh phúc viên mãn

## Thời gian & chăm sóc

```js
TIME = {"realSecondsPerGameMinute":1,"startHour":6,"offlineMaxHours":24}
CARE = {"dryHealthLossPerHour":20,"offlineDryFactor":0.35,"wiltBelow":55,"growWhenDry":false,"fertilizerSpeedBonus":0.12,"thirstyBelow":0.25,"quality3Stars":0.85,"quality2Stars":0.55}
FARM = {"plotCols":3,"plotRows":3,"tileSize":1.25,"tileGap":0.14}
STARTER = {"coins":100,"seeds":{"rose":4,"tulip":6,"sunflower":3},"items":{"fertilizer":8,"cover":2,"medicine":3},"tools":{"shovel":1,"wateringCan":1},"freeSeedsPack":{"rose":2,"tulip":3,"sunflower":2}}
FRESH = {"goldenHours":2,"goldenStarChance":0.3,"freshHours":6,"losePerHours":6,"offlineFactor":0.25}
```

## Lịch & mùa

```js
CALENDAR = {"monthDays":[31,28,31,30,31,30,31,31,30,31,30,31],"seasonOfMonth":[3,0,0,0,1,1,1,2,2,2,3,3],"start":{"m":2,"d":1},"firstWeekday":3}
{"id":"xuan","name":"Mùa Xuân","icon":"🌸","grass":"#b5e39a","leaf":"#8fd18b","leaf2":"#a6dd94","farm":"#a5d98a"}
{"id":"ha","name":"Mùa Hạ","icon":"☀️","grass":"#a8de86","leaf":"#76c46f","leaf2":"#93d47f","farm":"#9cd57e"}
{"id":"thu","name":"Mùa Thu","icon":"🍁","grass":"#d8d98e","leaf":"#f0b96a","leaf2":"#e9a25a","farm":"#c9cf86"}
{"id":"dong","name":"Mùa Đông","icon":"❄️","grass":"#dfeee6","leaf":"#b9d8c4","leaf2":"#cfe6d8","farm":"#cfe3d4"}
SEASON_EFFECT = {"inSeasonSpeed":1.15,"outSeasonSpeed":0.7,"outSeasonQualityPenalty":0.12,"coldHardy":["daisy","lavender","marigold","carnation"]}
```

## Thời tiết (chance = tỉ trọng theo mùa [Xuân, Hạ, Thu, Đông])

```js
sunny: {"name":"Nắng đẹp","icon":"☀️","chance":[0.55,0.45,0.5,0.4]}
rain: {"name":"Mưa rào","icon":"🌧️","chance":[0.3,0.25,0.3,0.1],"waters":true,"desc":"Mưa tự tưới cho các lô không có nhà kính"}
snow: {"name":"Tuyết rơi","icon":"🌨️","chance":[0,0,0,0.25],"desc":"Tuyết đẹp, không hại gì"}
heat: {"name":"Nắng nóng","icon":"🥵","chance":[0.05,0.2,0,0],"disaster":true,"desc":"Đất khô nhanh gấp đôi","waterMult":2.2}
storm: {"name":"Bão","icon":"🌀","chance":[0.05,0.1,0.15,0],"disaster":true,"desc":"Lúc 14:00 bão quét qua, làm dập hoa","hour":14,"damage":45,"destroyChance":0.25}
frost: {"name":"Sương giá","icon":"🥶","chance":[0.05,0,0.05,0.25],"disaster":true,"desc":"Lúc 4:00 sương giá làm hại hoa không chịu lạnh","hour":4,"damage":40}
hail: {"name":"Mưa đá","icon":"🧊","chance":[0.04,0.06,0.03,0],"disaster":true,"waters":true,"desc":"Lúc 15:00 mưa đá rơi làm dập hoa (vẫn tưới như mưa)","hour":15,"damage":35,"destroyChance":0.12}
wind: {"name":"Gió lớn","icon":"🌬️","chance":[0.06,0.05,0.1,0.06],"disaster":true,"desc":"Đất khô nhanh hơn. Lúc 11:00 gió quật gãy cây thân cao (hướng dương, hoa ly). Bạt che đỡ được nhưng bị thổi bay mất","hour":11,"damage":30,"destroyChance":0.15,"waterMult":1.3,"tallOnly":true,"blowsCover":true}
fog: {"name":"Sương mù","icon":"🌫️","chance":[0.06,0,0.06,0.1],"desc":"Đất lâu khô, nhưng khách ít ra đường và nấm mốc dễ lây","waterMult":0.6,"spawnMult":1.4,"fungusBoost":true}
rainbow: {"name":"Cầu vồng","icon":"🌈","chance":[0.04,0.05,0.03,0],"good":true,"desc":"Ngày may mắn: mỗi lần thu hoạch có 35% cơ hội được thêm 1⭐","bonusStarChance":0.35}
meteor: {"name":"Mưa sao băng","icon":"🌠","chance":[0.02,0.03,0.02,0.03],"good":true,"desc":"Lúc 22:00 sao băng rơi xuống vườn, tặng 1 hạt màu hiếm","giftHour":22}
PROTECTION.cover = {"name":"Bạt che","icon":"⛺","price":40,"level":2,"desc":"Che 1 lô đất đến hết ngày mai: chống bão, mưa đá, sương giá, nắng nóng, ốc sên (gió lớn: bạt đỡ được 1 lần rồi bay mất)"}  offlineDamageFactor = 0.5
```

## Chợ

```js
SUPPLIES.fertilizer = {"name":"Phân bón","icon":"🧪","price":12,"desc":"Bón cho cây để hoa đẹp hơn và lớn nhanh hơn"}
PLOT_UNLOCKS (dùng 3 cái đầu) = [{"slot":1,"price":1000,"level":2},{"slot":2,"price":3000,"level":4},{"slot":3,"price":7500,"level":6}]
```

## Tiệm & khách

```js
SHOP = {
 "openHour": 7,
 "closeHour": 21,
 "maxQueue": 3,
 "firstCustomerDelay": 15,
 "spawnEvery": [
  80,
  130
 ],
 "spawnFasterPerTier": 0.15,
 "patience": [
  150,
  240
 ],
 "patienceBonusPerTier": 0.1,
 "qualityMult": {
  "1": 1,
  "2": 1.3,
  "3": 1.6
 },
 "bouquetMult": 1.3,
 "wholesaleMult": 0.4,
 "tip": {
  "baseChance": 0.12,
  "chancePerTier": 0.08,
  "happyBonus": 0.2,
  "pct": [
   0.1,
   0.35
  ]
 },
 "rep": {
  "perfect": 5,
  "good": 3,
  "ok": 1,
  "bad": 0,
  "timeout": -2,
  "decline": -1
 },
 "satisfaction": {
  "perfect": 85,
  "good": 65,
  "ok": 40
 }
}
REP_TIERS = [{"min":0,"name":"Tiệm mới mở","icon":"🌱"},{"min":30,"name":"Hàng xóm biết tiếng","icon":"🌼"},{"min":100,"name":"Tiệm uy tín","icon":"🌷"},{"min":250,"name":"Tiệm nổi tiếng","icon":"💐"},{"min":600,"name":"Huyền thoại phố hoa","icon":"👑"}]
REQUEST_MIX [1 cành, nhiều cành, bó] = [[0.45,0.35,0.2],[0.3,0.35,0.35],[0.2,0.3,0.5],[0.15,0.25,0.6],[0.1,0.2,0.7]]   // 1.0.0: bó hoa tính như nhiều cành
REQUEST_SIZE = {"multi":[[2,3],[2,4],[3,5],[3,6],[4,8]],"bouquet":[[3,4],[3,5],[4,6],[5,8],[6,10]]}
QUALITY_DEMAND [≥2⭐, ≥3⭐] = [[0.05,0],[0.15,0.03],[0.25,0.08],[0.3,0.15],[0.3,0.25]]
```

## Cấp & XP

```js
LEVEL_XP = [0,40,110,220,380,600,900,1300,1800,2450,3250,4200]  LEVEL_XP_AFTER = 1100
XP = {"till":0,"plant":1,"water":0,"fertilize":1,"harvestPerStar":1,"sellPer10Coins":0.2,"bouquet":3,"perfect":3}
levelReward(lv) = { coins: 20*lv, fertilizer: 2 + floor(lv/3) }
```

## Công thức chính (từ `docs/goc/systems/farming.js`, `weather.js`, `calendar.js`)

- Ô đất: `untilled → tilled → growing → ready`, chết khô ⇒ `dead` (xới lại để dọn). Nước 0..1, sức khỏe 0..100, `fert` số lần bón.
- Mỗi bước ≤ 20 phút: nước giảm `waterPerDay/1440 × waterMult` mỗi phút; cây chỉ lớn trong phút còn ẩm:
  `growth += phútẩm × (1 + fert × 0.12) × hệsốmùa`; đủ `growHours×60` ⇒ nở. Phút khô: mất `20 máu/giờ` (vắng mặt × 0,35). Máu 0 ⇒ chết.
  Đất xới để trống khô hết sau 12 giờ.
- Hệ số mùa: loài có mùa hiện tại trong `seasons` ⇒ ×1,15; không ⇒ ×0,7 và đánh dấu `offSeason` lúc gieo (trừ 0,12 điểm chất lượng).
- Chất lượng: `điểm = máu/100 × 0,6 + min(1, fert/phân cần) × 0,4 − (trái mùa ? 0,12 : 0)`; ≥0,85 ⇒ 3⭐, ≥0,55 ⇒ 2⭐, còn lại 1⭐.
- Bón phân: tối đa `fertilizerNeeded` lần, mỗi giai đoạn cây chỉ bón 1 lần. Tưới: nước = 1 (bỏ qua nếu ≥ 0,9).
- Độ tươi: hái trong 2 giờ đầu sau khi nở ⇒ 30% thêm 1⭐; sau 6 giờ cứ mỗi 6 giờ mất 1⭐ (tối thiểu 1). Vắng mặt: héo × 0,25.
  Cầu vồng: mỗi lần hái 35% thêm 1⭐ (tối đa 3⭐).
- Thời tiết: hôm nay & ngày mai quyết định trước (`rollDay` chọn theo tỉ trọng mùa). Mưa/mưa đá: ô không che được tưới đầy.
  `waterMult` (nắng nóng 2,2; gió 1,3; sương mù 0,6) — nắng nóng không tác dụng với lô có bạt. Thiên tai có `hour`: lúc đó mỗi cây
  sống ở lô không có bạt mất `damage` máu, `destroyChance` chết luôn; sương giá bỏ qua loài `coldHardy`; gió chỉ hại cây `tall` và thổi bay bạt.
  Sao băng 22:00 tặng 1 hạt ngẫu nhiên đã mở khóa. Ngày 20:00 nhắc nếu mai có thiên tai.
- Lịch: ngày game 1 = 1/2 năm 1; năm 365 ngày; mùa theo tháng (Xuân T2–T4, Hạ T5–T7, Thu T8–T10, Đông T11–T1). Thứ: 1/1 năm 1 là Thứ Năm.
- Giá bán cho khách = `basePrice × qualityMult[sao]` mỗi cành; bán sỉ = × 0,4. Mở cửa 7:00–21:00; khách cách nhau 80–130 phút
  (nhanh hơn 15% mỗi bậc uy tín), kiên nhẫn 150–240 phút (+10% mỗi bậc). Hết kiên nhẫn: uy tín −2; từ chối: −1.
