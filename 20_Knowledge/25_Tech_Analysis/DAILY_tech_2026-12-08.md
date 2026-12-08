---
title: "DAILY — Technical 2026-12-08 (US watchlist rollup)"
type: source
status: active
created: 2026-12-08
updated: 2026-12-08
agent: tech
scope: market
tags:
  - tech/indicators
  - ticker/NVDA
  - ticker/AMD
  - ticker/SMCI
  - ticker/SKHY
  - ticker/ARM
---

# DAILY — Technical 2026-12-08 (watchlist builder, ไม่เทรด)

ลิงก์: [[trading-finance-moc]] · รายงานรอบ: `workspace/reports/tech/2026-12-08-DAILY.md`
โหมด §10 WATCHLIST BUILDER — ไม่มี entry/stop/target/size

## ข้อเท็จจริงหลัก

- **feed = Alpaca SIP consolidated** (adjustment=split, GET 2026-12-08T10:16Z) · 382 แท่ง/ชื่อ (SKHY 105) · SIP ตอบได้ปกติ
- **แท่งปิดล่าสุด = 2026-12-07 (จันทร์)** · 12-08 ยังไม่เปิด (`is_open=false`, next_open 14:30Z)
- **Cross-check: `stockanalysis.com/api/quotes/s/<T>` (td = 2026-12-07 ทุกชื่อ) ตรงกับ SIP ถึงหลักสุดท้าย 5/5** · IEX ต่ำกว่า ≤0.09% แต่ volume เป็น 2.0–6.3% ของ SIP ⇒ IEX ใช้ตัดสิน volR ไม่ได้
- Pre-market 12-08 (stockanalysis extended-hours 04:54–05:15 ET, **provisional**): NVDA +1.45% · AMD +2.57% · SMCI +0.61% · SKHY +3.97% · ARM +2.70%

## T-trigger / S-trigger / invalidation (ปิด 2026-12-07)

| ticker | Trend | RSI14 | volR SIP | trigger (close >) | ×ATR | ปริมาณขั้นต่ำ | S-trigger | invalidation |
|---|---|---|---|---|---|---|---|---|
| NVDA | ขาลง ชัด | 31.81 | 0.8662 | 141.18 | 0.774× | 382,026,683 | ใต้ MA200 23 แท่ง (−35.05%), +5.303×ATR | **140.855 = 2/2 ⇒ INVALIDATED** |
| AMD | ขาลง ชัด (สั้น) | 42.88 | 0.5106 | 466.00 | 0.881× | 43,207,251 | **รีเซ็ต — ใต้ 1 แท่ง (−2.904%, MA200 +6.14%/20 แท่ง)** | 370.40 (ไม่แตะ, 1.376×ATR) |
| SMCI | ขาลง ชัด | 38.03 | 0.6811 | 25.07 | 1.000× | 42,497,809 | ใต้ 25 แท่ง (−27.86%), +4.477×ATR | 21.02 (ไม่แตะ) / 19.48 floor |
| SKHY | ขาลง ไม่ชัด | 46.16 | 0.6146 | 135.1399 | 0.954× | 22,015,978 | **ไม่มี MA200 → 2027-04-26** | 101.91 (ไม่แตะ) · ชั้นจริง 122.20 |
| ARM | ขาลง ชัด | 37.96 | 0.8183 | 165.36 | 0.751× | 6,008,446 | ใต้ 26 แท่ง (−35.00%), +5.403×ATR | **เสนอ 143.55** (ไม่มีคำตัดสินเดิม) |

**ไม่มีชื่อใด T-trigger ผ่าน (A/B/C) และ hl_streak = 0 ทั้ง 5** · **แท่ง 12-07 ไม่ใช่แท่งกลับตัวทุกชื่อ** (ทำ lower low ทั้งหมด ⇒ ล้ม §5(2)) ⇒ anchor ยังเป็น high 12-04 ไม่ใช่ high 12-07

## ข้อสรุปเชิงระเบียบวิธี (รอบนี้)

- **นิยามแท่งกลับตัวที่วัดได้ (tech ประกาศใช้):** close > high แท่งก่อน + low ≥ low แท่งก่อน + CIR ≥ 60% + body > 0 (+ volR ≥ 1.0 ที่แท่ง trigger) — ใช้ย้อนกับ 12-03 ได้: AMD/SKHY ผ่านเกตโครงสร้าง 12-03 แต่อ่านตัวอักษรสุดแล้ว anchor จะเป็น 492.77/142.18 (ผมไม่รับ เพราะถูกทำลายด้วย lower low 2 แท่ง)
- **volR ฐาน = mean 20 แท่งก่อนแท่ง trigger (ตัดแท่ง trigger ออก)** — ตรงกับ leader ทุกช่อง (ต่าง ≤0.0002) · ฐาน incl ให้ค่าต่ำกว่า 0.017–0.024 (definitional ไม่ใช่ data)
- **S-trigger ที่ต้องขึ้น 4.5–5.4×ATR ไม่ใช่ "เหตุผลให้รอ"** — ตาม §10 บรรทัด 93 เกต 4/5 ขัดกันเชิงคณิต ⇒ สถานะที่ถูกต้องคือ "arm ไม่ได้" ไม่ใช่ "รอ trigger"
- **MA200 ของ SKHY พิมพ์ครั้งแรก 2027-04-26** (แท่งที่ 200; 199th = 04-23) นับจาก Alpaca `/v2/calendar` · ประวัติ 105 แท่งครบไม่มีรู
