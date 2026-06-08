### V1 API Support for Jellyclaude & JellyOS (soon)

🔮 Markets (Prediction Markets)
-	GET	/v1/markets	All markets (paginated, filterable)
-	GET	/v1/markets/:id	Single market detail
-	GET	/v1/markets/:id/history	Price / probability history
-	GET	/v1/markets/:id/orderbook	Orderbook snapshot
-	GET	/v1/markets/trending	Trending right now
-	GET	/v1/markets/ending-soon	Markets closing in 24–72h
-	GET	/v1/markets/new	Recently created markets
-	GET	/v1/markets/live	Active / live markets
-	GET	/v1/markets/search	Full-text search

🪙 Crypto (Price Data)
-	GET	/v1/crypto/prices	Multi-asset price snapshot
-	GET	/v1/crypto/:symbol/price	Single asset price + 24h change
-	GET	/v1/crypto/:symbol/chart	OHLCV candlestick data
-	GET	/v1/crypto/gainers	Top gainers (24h)
-	GET	/v1/crypto/losers	Top losers (24h)
-	GET	/v1/crypto/global	Global market cap, dominance, volume

📡 Radar (On-chain Signals)
-	GET	/v1/radar/signals	Live on-chain signal feed
-	GET	/v1/radar/whales	Whale wallet movements
-	GET	/v1/radar/sentiment	Sentiment scores by asset
-	GET	/v1/radar/alerts	Anomaly & spike alerts

🌐 Ecosystems (Chain Metrics)
-	GET	/v1/ecosystems	All tracked chains
-	GET	/v1/ecosystems/:chain	Chain stats (TVL, txns, users)
-	GET	/v1/ecosystems/:chain/tvl	TVL history
-	GET	/v1/ecosystems/:chain/activity	Daily txns & active wallets
-	GET	/v1/ecosystems/compare	Side-by-side chain comparison

⚡ DEX (Decentralized Exchange)
-	GET	/v1/dex/pools	Top liquidity pools
-	GET	/v1/dex/pools/:id	Single pool detail
-	GET	/v1/dex/swaps	Recent swap events
-	GET	/v1/dex/volume	Aggregated DEX volume (24h / 7d / 30d)
-	GET	/v1/dex/tokens	Top tokens by DEX volume

🏗️ Protocols (DeFi)
-	GET	/v1/protocols	All DeFi protocols (paginated)
-	GET	/v1/protocols/:slug	Protocol detail (TVL, fees, revenue)
-	GET	/v1/protocols/:slug/tvl	TVL history
-	GET	/v1/protocols/:slug/fees	Fee revenue history
-	GET	/v1/protocols/:slug/coins	Tokens belonging to protocol

🔍 Discover (Curated)
-	GET	/v1/discover/narratives	Hot narratives (AI, RWA, Meme…)
-	GET	/v1/discover/launches	Upcoming token launches
-	GET	/v1/discover/airdrops	Active airdrop campaigns
-	GET	/v1/discover/featured	Editorially featured picks

📊 Fundamentals (On-chain Health)
-	GET	/v1/fundamentals/:symbol	Full on-chain fundamentals snapshot
-	GET	/v1/fundamentals/:symbol/flows	Exchange inflow / outflow
-	GET	/v1/fundamentals/:symbol/holders	Holder distribution
-	GET	/v1/fundamentals/:symbol/active-addresses	Active address history

🗂️ Assets (Token Metadata)
-	GET	/v1/assets	All tracked assets
-	GET	/v1/assets/:symbol	Asset metadata (supply, links, tags)
-	GET	/v1/assets/:symbol/markets	Markets where this asset trades
-	GET	/v1/assets/search	Search by name or ticker
-	GET	/v1/assets/categories	Asset categories (L1, L2, DeFi, NFT…)
