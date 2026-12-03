# Pools na Base

Personal page to view and manage Uniswap v3 ETH/USDC positions on Base. Three static files, no server, no third-party code, nothing stored.

Every transaction is built in the page and confirmed by the owner in MetaMask. Before that, the page:

- only targets four contracts (Uniswap v3 NonfungiblePositionManager, SwapRouter02, WETH, USDC), taken from the official Uniswap and Circle docs;
- refuses unlimited approvals and approvals to any other spender;
- checks that the chain is Base (8453) and that the connected wallet is the recipient;
- simulates the transaction on a public Base node and stops if it reverts;
- blocks actions if the pool price is more than 1.5% away from the Coinbase price;
- uses 0.5% slippage on swaps, 1% on liquidity, and a 10-minute deadline.

Read-only preview: `?conta=<address>`.

Publishing: bump the `v=` number on `app.js` and `estilo.css` in `index.html` (and the version note in the footer) so browsers load the new files.
