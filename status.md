# Celo LP Range Monitor

_Last checked: 2026-12-15T07:00:39.677Z_

_Incident update — USD₮/WETH volatile_swing_

## ⚠️ Pool health — 6 pools flagged: CELO/stCELO, USD₮/cNGN, USD₮/WETH, USD₮/USDC, USD₮/USAT, USDm/EURm

| Pool | TVL | Internal | Price | Balance split | Range | 24h Δ | Status |
|------|-----|----------|-------|---------------|-------|-------|--------|
| USD₮/USDm | $644,007 | $627,465 | $0.9994 | 79.46% USD₮ / 20.54% USDm | in range | +0.0% | OK |
| CELO/stCELO | $438,633 | $457,776 | $0.04561 | 95.16% CELO / 4.84% stCELO | 2 of 3 out | -5.4% | 🔴 out of range |
| USD₮/USDC | $201,332 | $130,474 | $0.9994 | 45.01% USD₮ / 54.99% USDC | 1 of 2 out | -0.3% | 🔴 out of range |
| USD₮/cNGN | $165,063 | $153,792 | $0.9994 | 21.99% USD₮ / 78.01% cNGN | 1 of 4 out | -0.3% | 🔴 out of range |
| USD₮/USAT | $144,078 | $104,907 | $0.9994 | 66.98% USD₮ / 33.02% USAT | 1 of 2 out | +0.0% | 🔴 out of range |
| CELO/USD₮ | $138,463 | $126,541 | $0.04493 | 78.45% CELO / 21.55% USD₮ | in range | -5.3% | OK |
| USD₮/WETH | $132,925 | $139,750 | $0.9994 | 16.73% USD₮ / 83.27% WETH | in range | -6.2% | ⚠️ volatile swing |
| USD₮/WBTC | $128,823 | $130,596 | $0.9994 | 11.92% USD₮ / 88.08% WBTC | in range | -6.9% | OK |
| USD₮/GBPm | $105,793 | $104,733 | $0.9994 | 23.26% USD₮ / 76.74% GBPm | in range | +0.0% | OK |
| USD₮/AUDm | $100,487 | $88,250 | $0.9994 | 88.24% USD₮ / 11.76% AUDm | in range | +0.0% | OK |
| USD₮/NGNm | $65,085 | $65,010 | $0.9994 | 52.73% USD₮ / 47.27% NGNm | in range | -0.1% | OK |
| USDm/EURm | $45,720 | $45,561 | $1.0004 | 0.13% USDm / 99.87% EURm | out of range | -0.1% | 🔴 out of range |
| PHPm/USD₮ | $41,996 | $34,804 | $0.01560 | 52.34% PHPm / 47.66% USD₮ | in range | +0.0% | OK |
| USD₮/BRLA | $29,300 | $14,644 | $0.9994 | 47.26% USD₮ / 52.74% BRLA | in range | +0.0% | OK |
| USD₮/wBRL | $27,643 | $25,555 | $0.9994 | 0.06% USD₮ / 99.94% wBRL | in range | +0.0% | OK |
| KESm/USD₮ | $11,340 | $1,013 | $0.007600 | 95.15% KESm / 4.85% USD₮ | in range | -0.5% | OK |
| USD₮/CELO (shallow) | $0.8025 | — | $0.04851 | 46.96% CELO / 53.04% USD₮ | — | -0.4% | OK |
| USD₮/USAT(no liq) | $0.0001 | — | $0.9994 | 46.02% USD₮ / 53.98% USAT | — | +0.0% | OK |

**CELO/stCELO**: 2 of our 3 positions here are out of range(earning no fees) -- pool:
`0x60Ac25Da2ADA3be14a2a8C04e45b072BEd965966` · out of range: LP - stabila, positionNFT(s) - 198286, 198350

**USD₮/cNGN**: 1 of our 4 positions here is out of range(earning no fees) -- pool:
`0x6519d56Eb0A69FC0338657784c783B169b8f7d32` · out of range: LP - CCC, positionNFT - 201639

**USD₮/WETH**: 24h price -8.5% (threshold ±8%)

**USD₮/USDC**: 1 of our 2 positions here is out of range(earning no fees) -- pool:
`0x1a810e0B6c2dd5629AFa2f0c898b9512C6F78846` · out of range: LP - APF, positionNFT - 203993

**USD₮/USAT**: 1 of our 2 positions here is out of range(earning no fees) -- pool:
`0x070D575a713EaF5025462D0865Fb0Dac4B14bC38` · out of range: LP - CCC, positionNFT - 202877

**USDm/EURm**: our only position here is out of range(earning no fees) -- pool:
`0x1c8DafD358d308b880F71eDB5170B010b106Ca60` · out of range: LP - APF, positionNFT - 201506

---
23 open positions checked · 6 out of range · 0 error(s) · pools ≥ $100 (16 tracked, 3 dust skipped)
Pool health: 18 pools listed, 6 flagged
