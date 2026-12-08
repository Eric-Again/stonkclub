# Stonk Club

A Meme and Community Economies entry for Base Stocks Maxxing Season.

## What it is

Stonk Club is a free club NFT for each tokenized stock on Base. You pick a
stock, NVDA, AAPL, TSLA and six more, and mint a free club NFT to join that
stock's fan club. The page shows each club's member count, read live from
Base, next to the stock's live price.

The member count is the leaderboard. Minting costs gas, even though the NFT
itself is free, so the count is a costly signal of which stock communities
are biggest. A like costs nothing. A mint costs something.

## How the member count works

One thirdweb Edition Drop (ERC-1155) contract on Base mainnet holds 9 token
IDs, one per club:

| Token ID | Club |
|----------|------|
| 0 | NVDA |
| 1 | AAPL |
| 2 | TSLA |
| 3 | MSFT |
| 4 | GOOGL |
| 5 | AMZN |
| 6 | META |
| 7 | SPY |
| 8 | AMD |

The page calls `totalSupply(tokenId)` on the contract through the public
Base RPC (`https://mainnet.base.org`) and shows the result as the club's
member count. Minting is free apart from gas.

## Prices

Each card shows the live price of the stock's xStock version, from CoinGecko,
using the verified IDs from Same Stock (`verified-ids.md` in
`~/workspace/hackathon-base-samestock/samestock/`). One
`/coins/markets` call fetches all 9. If the price fetch fails, the card shows
"price unavailable" and the page keeps working.

## What is still needed

1. Eric deploys the Edition Drop from his phone. The step-by-step guide is
   in `../deploy-guide.md`.
2. Eric sends back the deployed contract address.
3. The address goes into the one clearly marked constant at the top of the
   page script (`CONTRACT_ADDRESS` in `index.html`). One-line change.
4. Until then the page shows member counts as 0 with a "Mint opens soon"
   note, and the Join buttons are disabled. Nothing breaks.

## Rules the page follows

- Single static page. No wallet, no backend, no trading. Informational only.
- The club NFT gives no rights in the underlying company: no voting rights,
  no dividends, no ownership. The explainer on the page says so.
- No em dashes in the copy.
- Colours are the reel palette Eric picked for Same Stock: Charcoal Black
  #21232E, Royal Blue #105BFF, Tangerine Orange #FE8500.
