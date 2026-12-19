# Celo LP Range Monitor

_Last checked: 2026-12-19T03:00:44.763Z_

_Incident update — USD₮/WETH volatile_swing_

## ⚠️ Pool health — 5 pools flagged: CELO/stCELO, USD₮/cNGN, USD₮/WETH, USD₮/USAT, USDm/EURm

| Pool | TVL | Internal | Price | Balance split | Range | 24h Δ | Status |
|------|-----|----------|-------|---------------|-------|-------|--------|
| USD₮/USDm | $643,725 | $627,069 | $0.9990 | 92.17% USD₮ / 7.83% USDm | in range | +0.0% | OK |
| CELO/stCELO | $434,543 | $449,306 | $0.04519 | 95.16% CELO / 4.84% stCELO | 2 of 3 out | +1.0% | 🔴 out of range |
| USD₮/USDC | $201,301 | $130,425 | $0.9990 | 53.75% USD₮ / 46.25% USDC | in range | -0.2% | OK |
| USD₮/cNGN | $164,368 | $152,511 | $0.9990 | 19.31% USD₮ / 80.69% cNGN | 1 of 4 out | +0.1% | 🔴 out of range |
| CELO/USD₮ | $150,124 | $124,713 | $0.04996 | 71.57% CELO / 28.43% USD₮ | in range | +3.3% | OK |
| USD₮/WETH | $148,283 | $136,699 | $0.9990 | 25.29% USD₮ / 74.71% WETH | in range | +6.3% | ⚠️ volatile swing |
| USD₮/USAT | $144,005 | $104,829 | $0.9990 | 64.63% USD₮ / 35.37% USAT | 1 of 2 out | +0.0% | 🔴 out of range |
| USD₮/WBTC | $136,570 | $124,672 | $0.9990 | 16.80% USD₮ / 83.20% WBTC | in range | +4.0% | OK |
| USD₮/GBPm | $105,751 | $104,715 | $0.9990 | 23.26% USD₮ / 76.74% GBPm | in range | +0.0% | OK |
| USD₮/AUDm | $100,448 | $88,187 | $0.9990 | 88.24% USD₮ / 11.76% AUDm | in range | +0.0% | OK |
| USD₮/NGNm | $65,059 | $64,969 | $0.9990 | 52.73% USD₮ / 47.27% NGNm | in range | +0.0% | OK |
| USDm/EURm | $45,473 | $45,323 | $1.0000 | 0.13% USDm / 99.87% EURm | out of range | +0.2% | 🔴 out of range |
| PHPm/USD₮ | $42,022 | $34,818 | $0.01562 | 52.34% PHPm / 47.66% USD₮ | in range | +0.0% | OK |
| USD₮/BRLA | $29,453 | $14,697 | $0.9990 | 49.94% USD₮ / 50.06% BRLA | in range | +0.0% | OK |
| USD₮/wBRL | $27,632 | $25,629 | $0.9990 | 0.06% USD₮ / 99.94% wBRL | in range | +0.0% | OK |
| KESm/USD₮ | $11,515 | $1,016 | $0.007723 | 95.10% KESm / 4.90% USD₮ | in range | +0.1% | OK |
| USD₮/CELO (shallow) | $0.7854 | — | $0.04633 | 46.07% CELO / 53.93% USD₮ | — | +0.0% | OK |
| USD₮/USAT(no liq) | $0.0001 | — | $0.9990 | 46.03% USD₮ / 53.97% USAT | — | -0.0% | OK |

**CELO/stCELO**: 2 of our 3 positions here are out of range(earning no fees) -- pool:
`0x60Ac25Da2ADA3be14a2a8C04e45b072BEd965966` · out of range: LP - stabila, positionNFT(s) - 198286, 198350

**USD₮/cNGN**: 1 of our 4 positions here is out of range(earning no fees) -- pool:
`0x6519d56Eb0A69FC0338657784c783B169b8f7d32` · out of range: LP - CCC, positionNFT - 201639

**USD₮/WETH**: 24h price +9.3% (threshold ±8%)

**USD₮/USAT**: 1 of our 2 positions here is out of range(earning no fees) -- pool:
`0x070D575a713EaF5025462D0865Fb0Dac4B14bC38` · out of range: LP - CCC, positionNFT - 202877

**USDm/EURm**: our only position here is out of range(earning no fees) -- pool:
`0x1c8DafD358d308b880F71eDB5170B010b106Ca60` · out of range: LP - APF, positionNFT - 201506

---
23 open positions checked · 5 out of range · 0 error(s) · pools ≥ $100 (16 tracked, 3 dust skipped)
Pool health: 18 pools listed, 5 flagged
