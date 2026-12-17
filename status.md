# Celo LP Range Monitor

_Last checked: 2026-12-17T15:00:48.834Z_

_Incident update — USD₮/WETH volatile_swing_

## ⚠️ Pool health — 5 pools flagged: CELO/stCELO, USD₮/cNGN, USD₮/WETH, USD₮/USAT, USDm/EURm

| Pool | TVL | Internal | Price | Balance split | Range | 24h Δ | Status |
|------|-----|----------|-------|---------------|-------|-------|--------|
| USD₮/USDm | $643,738 | $627,107 | $0.9990 | 90.64% USD₮ / 9.36% USDm | in range | -0.0% | OK |
| CELO/stCELO | $434,407 | $441,013 | $0.04517 | 95.17% CELO / 4.83% stCELO | 2 of 3 out | +0.1% | 🔴 out of range |
| USD₮/USDC | $201,872 | $130,425 | $0.9990 | 59.50% USD₮ / 40.50% USDC | in range | +0.3% | OK |
| USD₮/cNGN | $164,497 | $152,424 | $0.9990 | 19.86% USD₮ / 80.14% cNGN | 1 of 4 out | +0.1% | 🔴 out of range |
| CELO/USD₮ | $145,880 | $122,761 | $0.04806 | 74.02% CELO / 25.98% USD₮ | in range | +4.1% | OK |
| USD₮/USAT | $144,006 | $104,834 | $0.9990 | 66.13% USD₮ / 33.87% USAT | 1 of 2 out | +0.0% | 🔴 out of range |
| USD₮/WETH | $142,502 | $133,210 | $0.9990 | 22.20% USD₮ / 77.80% WETH | in range | +5.7% | ⚠️ volatile swing |
| USD₮/WBTC | $134,311 | $124,327 | $0.9990 | 15.45% USD₮ / 84.55% WBTC | in range | +3.2% | OK |
| USD₮/GBPm | $105,751 | $104,717 | $0.9990 | 23.26% USD₮ / 76.74% GBPm | in range | +0.0% | OK |
| USD₮/AUDm | $100,447 | $88,192 | $0.9990 | 88.24% USD₮ / 11.76% AUDm | in range | +0.0% | OK |
| USD₮/NGNm | $65,059 | $64,971 | $0.9990 | 52.73% USD₮ / 47.27% NGNm | in range | +0.0% | OK |
| USDm/EURm | $45,327 | $45,202 | $1.0005 | 0.13% USDm / 99.87% EURm | out of range | -1.0% | 🔴 out of range |
| PHPm/USD₮ | $42,023 | $34,811 | $0.01562 | 52.34% PHPm / 47.66% USD₮ | in range | +0.1% | OK |
| USD₮/BRLA | $29,281 | $14,614 | $0.9990 | 47.14% USD₮ / 52.86% BRLA | in range | +0.0% | OK |
| USD₮/wBRL | $27,632 | $25,459 | $0.9990 | 0.06% USD₮ / 99.94% wBRL | in range | +0.0% | OK |
| KESm/USD₮ | $11,464 | $1,012 | $0.007688 | 95.14% KESm / 4.86% USD₮ | in range | +0.9% | OK |
| USD₮/CELO (shallow) | $0.7854 | — | $0.04633 | 46.07% CELO / 53.93% USD₮ | — | -2.1% | OK |
| USD₮/USAT(no liq) | $0.0001 | — | $0.9990 | 46.03% USD₮ / 53.97% USAT | — | +0.0% | OK |

**CELO/stCELO**: 2 of our 3 positions here are out of range(earning no fees) -- pool:
`0x60Ac25Da2ADA3be14a2a8C04e45b072BEd965966` · out of range: LP - stabila, positionNFT(s) - 198286, 198350

**USD₮/cNGN**: 1 of our 4 positions here is out of range(earning no fees) -- pool:
`0x6519d56Eb0A69FC0338657784c783B169b8f7d32` · out of range: LP - CCC, positionNFT - 201639

**USD₮/WETH**: 24h price +10.6% (threshold ±8%)

**USD₮/USAT**: 1 of our 2 positions here is out of range(earning no fees) -- pool:
`0x070D575a713EaF5025462D0865Fb0Dac4B14bC38` · out of range: LP - CCC, positionNFT - 202877

**USDm/EURm**: our only position here is out of range(earning no fees) -- pool:
`0x1c8DafD358d308b880F71eDB5170B010b106Ca60` · out of range: LP - APF, positionNFT - 201506

---
23 open positions checked · 5 out of range · 0 error(s) · pools ≥ $100 (16 tracked, 3 dust skipped)
Pool health: 18 pools listed, 5 flagged
