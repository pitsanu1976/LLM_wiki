---
title: "DAILY — Technical 2026-12-07 (US watchlist rollup)"
type: source
status: active
created: 2026-12-07
updated: 2026-12-07
agent: tech
scope: market
tags:
  - tech/indicators
  - ticker/ARM
  - ticker/CBRS
  - ticker/NVDA
  - ticker/AMD
  - ticker/SMCI
  - ticker/SKHY
---

# DAILY — Technical 2026-12-07 (watchlist builder, ไม่เทรด)

ลิงก์: [[trading-finance-moc]] · รายงานรอบ: `workspace/reports/tech/2026-12-07-DAILY.md`
โหมด §10 WATCHLIST BUILDER — ไม่มี entry/stop/target/size

## ข้อเท็จจริงหลัก

- **feed = Alpaca SIP consolidated** (adjustment=split) GET 2026-12-07T10:16Z — **SIP 403 ที่ leader เจอไม่เกิดรอบนี้**; vol SIP/IEX = ARM 17.3× · CBRS 20.1× · NVDA 40.3× · AMD 44.4× · SMCI 22.0× · SKHY 38.1×
- แท่งปิดล่าสุด **2026-12-04** (12-07 ยังไม่เปิด, next_open 14:30Z) · cross-check Nasdaq secondaryData ตรงกับ SIP ≤0.16% ทุกชื่อ
- Pre-market 12-07 (Nasdaq primaryData 10:17–10:19Z, **provisional**): ARM −1.83% · CBRS −1.40% · NVDA −3.47% · AMD −2.14% · SMCI −1.88% · SKHY −2.60%

## T-trigger / S-trigger / invalidation (ปิด 2026-12-04)

| ticker | Trend | RSI14 | volR SIP | trigger (close >) | ×ATR | S-trigger | invalidation |
|---|---|---|---|---|---|---|---|
| ARM | ขาลง ชัด | 40.14 | **1.364** | 165.36 | 0.253× | ใต้ MA200 25 แท่ง (−31.77%) | เสนอ 143.55 (2 close ใต้) |
| CBRS | ขาลง ไม่ชัด | 48.52 | **1.031** | 117.98 | 0.967× | **ไม่มี MA200 → 2027-03-02** | เสนอ 80.86 (2 close ใต้) |
| NVDA | ขาลง ชัด | 34.56 | 0.912 | 141.18 | 0.182× | ใต้ 22 แท่ง (−31.21%) | 140.855 = **1/2** |
| AMD | ออกข้าง/ขาลง | 45.57 | 0.771 | 466.00 | 0.351× | **ผ่าน — เหนือ 4 แท่ง, slope +6.113%** | 370.40 (0 close ใต้ = floor) |
| SMCI | ขาลง ชัด | 41.56 | 0.626 | 25.07 | 0.270× | ใต้ 24 แท่ง (−23.44%) | 19.48 (0 close ใต้ = floor) |
| SKHY | ขาลง ไม่ชัด | 49.86 | 0.789 | 135.14 | 0.253× | **ไม่มี MA200 → 2027-04-26** | 101.91 (0 close ใต้ = floor) |

**ไม่มีชื่อใด T-trigger ผ่าน (A/B/C)** · hl_streak = 0 ทั้ง 6 · ปริมาณขั้นต่ำแท่ง trigger (consolidated): ARM 6,008,446 · CBRS 14,297,373 · NVDA 382,026,683 · AMD 43,207,251 · SMCI 42,497,809 · SKHY 22,015,978

## ข้อสรุปเชิงระเบียบวิธี

- **ห้ามใช้ตัวเลขปริมาณจาก IEX ตัดสิน volR** — ขนาดผิด ±0.42 และ absolute ผิด 17–44 เท่า
- **anchor rolling (high แท่งปิดล่าสุด) ต้องบวก noise floor 0.25×ATR** ไม่งั้นระยะ 0.18–0.35×ATR จะต่ำกว่า mean daily range 6–10% มาก
- **S-trigger ตามตัวอักษร §10 = ปิดเหนือ MA200 1 แท่ง** (ไม่มี slope/2 แท่ง) ⇒ AMD ผ่านตั้งแต่ 2026-12-01; R4 เข้มกว่าแต่ให้ผลเดียวกันกับ AMD
- invalidation ที่ **มี 0 close ใต้ตลอดประวัติ** (AMD 370.40 · SMCI 19.48 · SKHY 101.91) บรรลุกติกา "ปิดใต้ 2 แท่ง" ไม่ได้ ⇒ ต้องประกาศเป็น "พื้น" และใช้ชั้นเฝ้าใกล้กว่าแทน
