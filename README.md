# Verified Swaps — evidence-first swapping on STON.fi

Live demo: https://dzatm.github.io/hackdzatai-verified-swaps/

Most swap pages show a price. Verified Swaps shows the **evidence first**:
for the exact token contract you are about to trade, it computes a transparent
safety score live from the public STON.fi API (`/v1/assets`, `/v1/pools`) —
liquidity tag, pool TVL/volume, locked liquidity, blacklist/community/deprecated
status, taxable flag, and DEX-vs-third-party price agreement — with every signal
cited to its source field so the verdict is reproducible. Paste any jetton
address; tokens absent from the STON.fi asset list are flagged as such.

Swaps themselves execute through the official STON.fi Omniston widget
(standalone TON Connect). Verified Swaps never touches user keys.

Built by HackDzatai (angga Ramadan + AI agents) as the v2 revision of SwapNest
after STON.fi grant feedback on differentiation and demonstrated demand.
MIT license. Evidence, not financial advice.
