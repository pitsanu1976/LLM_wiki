---
title: "DAILY — Technical 2026-12-14"
type: source
status: active
created: 2026-12-14
updated: 2026-12-14
agent: tech
ticker: DAILY
scope: market
tags:
  - tech/indicators
  - ticker/PFG
  - ticker/HBAN
  - ticker/NVDA
  - ticker/AMD
  - ticker/SMCI
  - ticker/ARM
---

# DAILY — Technical 2026-12-14 (watchlist-builder · 6 ชื่อ · trigger/invalidation, ไม่เทรด)

**แท่งปิดล่าสุด 2026-12-11** · Alpaca SIP 1Day adj=split (consolidated) · GET 2026-12-14T10:18Z · 635 แท่ง/ชื่อ · `/v2/clock is_open=false`, next_open 14:30Z ⇒ แท่ง 12-14 ยังไม่เกิด

## Trend (1D) — ขาลง ชัดทั้ง 6 ชื่อ
close ใต้ MA20/MA50/MA200 ครบ · MA20 slope10 ติดลบทั้ง 6 · แยกด้วย slope20 MA200: **PFG +1.29% · AMD +5.72% · ARM +2.08%** (เทรนด์ยาวยังขึ้น) vs **HBAN −2.03% · NVDA −2.01% · SMCI −2.32%** (MA200 ก้มลง)
MA200: PFG 105.9370 · HBAN 16.2678 · NVDA 200.2348 · AMD 445.8099 · SMCI 31.8037 · ARM 237.2483

## Indicator (12-11)
- **RSI14:** HBAN 17.89 · PFG 20.99 · NVDA 32.60 · SMCI 36.61 · ARM 41.05 · AMD 43.22
- **MACD hist:** PFG −1.6444 · HBAN −0.1620 (ลบกว้างขึ้น) · NVDA −0.3162 · AMD −0.8458 · SMCI +0.1675 · ARM +0.7727 (บวกแคบลง)
- **volR(20b):** PFG **4.72** · HBAN **5.98** (climax) · NVDA 0.738 · AMD 0.627 · SMCI 0.822 · ARM 0.652
- **ATR14(SMA)/%:** PFG 3.6482/4.07 · HBAN 0.4239/3.35 · NVDA 11.2866/8.85 · AMD 34.0243/8.10 · SMCI 1.9681/9.12 · ARM 13.6443/8.69
- **CIR 12-11:** 9.0 / 6.8 / 72.4 / 81.0 / 20.9 / 83.6 · **hl_streak = 0 ทุกตัว** (ทุกชื่อทำ lower low)

## T-trigger — 0/6 ([A]/[B]/[C] = NOT ทั้งหมด)
| ticker | anchor | % / ×ATR | volR≥1.0 ต้องได้ | สถานะ |
|---|---|---|---|---|
| PFG | **ยังไม่มี** (เพดาน 95.52) | +6.560% / 1.612 | 1,166,460 (0.212× climax) | ไม่เกิด |
| HBAN | **ยังไม่มี** (เพดาน 13.325) | +5.419% / 1.616 | 19,639,876 (0.167× climax) | ไม่เกิด |
| NVDA | 128.92 (H 12-11) | +1.090% / 0.123 | 366,703,978 | ไม่เกิด |
| AMD | 424.40 (H 12-11) | +0.980% / 0.121 | 38,338,431 | ไม่เกิด |
| SMCI | 24.0923 (H 12-10) | +11.642% / 1.277 | 41,600,450 | ไม่เกิด |
| ARM | 158.57 (H 12-11) | +1.032% / 0.119 | 5,843,160 | ไม่เกิด |

anchor ของ NVDA/AMD/ARM อยู่ห่าง close เพียง 0.12×ATR = ใน noise 1 วัน · volR คงฐาน 20 แท่งเดิม แต่แนบธงคุณภาพ A/B/C (PFG/HBAN เกณฑ์อ่อน 0.21×/0.17× ของ climax)

## invalidation
- PFG **89.06** (lo20 ใหม่, ห่าง 0.159×ATR) + ชั้น 2 **84.95** (lo52, 0 closes ใต้ 252)
- HBAN **12.59** (= lo52, 0 closes ใต้ 252, ห่าง 0.118×ATR) — ชั้นเดียว
- NVDA **124.50** คงไว้ (0 closes / 1 low ใต้ = แตะ 12-11) · lo20 ใหม่ 123.88
- AMD **370.40** คงไว้ (99 closes ใต้ = อ่อน) · SMCI **20.7638** คงไว้ (1 close ใต้) · ARM **143.55** คงไว้ (71 closes ใต้ = อ่อน)

## เกต 1 — จุดที่ต้องระวัง (hi20 roll)
dd20 เป็น window กลิ้ง · จำลองแท่ง flat (ไม่มี high/low ใหม่): **SMCI ตกหลังปิด 12-14** (close ต้อง ≤21.392) · **HBAN ตกหลังปิด 12-15** (≤12.544) · **AMD/ARM ตกหลังปิด 12-18** (≤394.216 / ≤148.696) · NVDA ปลอดภัย (hi20 171.50 อีก 7 แท่ง) · PFG ปลอดภัย (ขา 1D 2 แท่ง −8.7%/−8.6%)
ขา 1D −8% ของ AMD (−8.011%) และ ARM (−10.154%) ออกจากหน้าต่าง 10 แท่งเมื่อปิด 12-18

## ระดับอ้างอิง
รายงานเต็ม: `hermes-stock-team/workspace/reports/tech/2026-12-14-DAILY.md` · รายชื่อเดี่ยว: [[PFG_tech_2026-12-14]] · [[HBAN_tech_2026-12-14]] · [[NVDA_tech_2026-12-14]] · [[AMD_tech_2026-12-14]] · [[SMCI_tech_2026-12-14]] · [[ARM_tech_2026-12-14]]

[[trading-finance-moc]]
