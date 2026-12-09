# Celo LP Range Monitor

_Last checked: 2026-12-09T16:00:43.932Z_

_Incident update — USD₮/WBTC volatile_swing; USD₮/WETH volatile_swing_

## ⚠️ Pool health — 5 pools flagged: CELO/stCELO, USD₮/WETH, USD₮/USDC, USD₮/WBTC, USDm/EURm

| Pool | TVL | Internal | Price | Balance split | Range | 24h Δ | Status |
|------|-----|----------|-------|---------------|-------|-------|--------|
| USD₮/USDm | $643,979 | $627,414 | $0.9995 | 75.10% USD₮ / 24.90% USDm | in range | +0.0% | OK |
| CELO/stCELO | $516,389 | $476,704 | $0.05370 | 95.15% CELO / 4.85% stCELO | 2 of 3 out | +0.5% | 🔴 out of range |
| USD₮/USDC | $201,650 | $130,468 | $0.9995 | 40.63% USD₮ / 59.37% USDC | 1 of 2 out | +0.0% | 🔴 out of range |
| USD₮/cNGN | $166,389 | $154,894 | $0.9995 | 28.31% USD₮ / 71.69% cNGN | in range | -3.8% | OK |
| CELO/USD₮ | $151,929 | $130,597 | $0.05099 | 70.41% CELO / 29.59% USD₮ | in range | +3.6% | OK |
| USD₮/WETH | $145,856 | $135,830 | $0.9995 | 24.07% USD₮ / 75.93% WETH | in range | +4.5% | ⚠️ volatile swing |
| USD₮/WBTC | $144,247 | $130,454 | $0.9995 | 21.45% USD₮ / 78.55% WBTC | in range | +4.8% | ⚠️ volatile swing |
| USD₮/USAT | $143,505 | $104,909 | $0.9995 | 71.54% USD₮ / 28.46% USAT | in range | -0.6% | OK |
| USD₮/GBPm | $105,050 | $104,075 | $0.9995 | 2.87% USD₮ / 97.13% GBPm | in range | +0.1% | OK |
| USD₮/AUDm | $100,502 | $88,241 | $0.9995 | 88.24% USD₮ / 11.76% AUDm | in range | +0.0% | OK |
| USD₮/NGNm | $65,145 | $65,025 | $0.9995 | 53.75% USD₮ / 46.25% NGNm | in range | +0.0% | OK |
| USDm/EURm | $46,094 | $45,902 | $1.0001 | 0.15% USDm / 99.85% EURm | out of range | -0.1% | 🔴 out of range |
| PHPm/USD₮ | $42,001 | $34,793 | $0.01560 | 52.34% PHPm / 47.66% USD₮ | in range | +0.0% | OK |
| USD₮/BRLA | $29,351 | $14,678 | $0.9995 | 48.01% USD₮ / 51.99% BRLA | in range | -0.5% | OK |
| USD₮/wBRL | $27,647 | $25,605 | $0.9995 | 0.06% USD₮ / 99.94% wBRL | in range | +0.0% | OK |
| KESm/USD₮ | $11,521 | $1,018 | $0.007728 | 94.52% KESm / 5.48% USD₮ | in range | +0.0% | OK |
| USD₮/CELO (shallow) | $0.8056 | — | $0.04889 | 47.11% CELO / 52.89% USD₮ | — | +0.0% | OK |
| USD₮/USAT(no liq) | $0.0001 | — | $0.9995 | 46.01% USD₮ / 53.99% USAT | — | +0.0% | OK |

**CELO/stCELO**: 2 of our 3 positions here are out of range(earning no fees) -- pool:
`0x60Ac25Da2ADA3be14a2a8C04e45b072BEd965966` · out of range: LP - stabila, positionNFT(s) - 198286, 198350

**USD₮/WETH**: 24h price +8.1% (threshold ±8%)

**USD₮/USDC**: 1 of our 2 positions here is out of range(earning no fees) -- pool:
`0x1a810e0B6c2dd5629AFa2f0c898b9512C6F78846` · out of range: LP - APF, positionNFT - 203993

**USD₮/WBTC**: 24h price +8.4% (threshold ±8%)

**USDm/EURm**: our only position here is out of range(earning no fees) -- pool:
`0x1c8DafD358d308b880F71eDB5170B010b106Ca60` · out of range: LP - APF, positionNFT - 201506

---
23 open positions checked · 4 out of range · 0 error(s) · pools ≥ $100 (16 tracked, 3 dust skipped)
Pool health: 18 pools listed, 5 flagged
