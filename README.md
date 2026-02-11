# NexoraX - AI-Powered Hybrid Crypto Exchange

An investor-ready DEX + Market Intelligence + AI Trading Platform combining CoinMarketCap-style analytics with Binance-style trading and transparent AI explanations.

## 🚀 Features

- **📊 Market Intelligence Module** - Real-time prices from Binance API, top 100 cryptos, live updates
- **📈 Trading Module** - Binance-style interface with order book, TradingView charts, paper trading
- **🤖 AI Trading Bot** - Transparent AI strategy engine with technical analysis & trade explanations
- **💼 Wallet Module** - Virtual wallet, transaction history, PnL tracking
- **⛓️ DEX Module** - Mock liquidity pools, swap interface, smart contract integration
- **📱 Responsive Design** - Desktop, tablet, and mobile optimized

## 🏗️ Project Structure

```
dex-ai-platform/
├── frontend/              → Next.js + TypeScript + TailwindCSS
├── backend/               → Node.js + Express + Socket.io
├── ai-bot/                → Python FastAPI + TA library
├── smart-contract/        → Solidity + Hardhat
├── .gitignore
└── README.md
```

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Frontend | Next.js 14, TypeScript, TailwindCSS, Socket.io |
| Backend | Node.js, Express, Socket.io, Axios |
| AI | Python, FastAPI, Pandas, TA-Lib |
| Smart Contract | Solidity, Hardhat, OpenZeppelin |
| Market Data | Binance Public API (Free) |
| Deployment | Vercel, Render, Hardhat Local |

## 📋 MVP Features

### ✅ Phase 1 (Current)
- [ ] Live market feed (top 100 coins)
- [ ] Coin detail pages with charts
- [ ] Paper trading engine
- [ ] AI rule-based strategy (RSI, EMA, Trend)
- [ ] Trade explanation module
- [ ] Mock DEX interface
- [ ] Wallet dashboard
- [ ] Order book display
- [ ] Portfolio tracker

### 🔄 Phase 2
- [ ] Real exchange integration
- [ ] KYC authentication
- [ ] On-chain liquidity
- [ ] ML-based AI model
- [ ] Futures trading

### 🚀 Phase 3
- [ ] Copy trading
- [ ] Margin trading
- [ ] Staking rewards
- [ ] Mobile app (React Native)

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Python 3.9+
- npm/yarn

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
# Open http://localhost:3000
```

### Backend Setup
```bash
cd backend
npm install
node server.js
# Runs on http://localhost:5000
```

### AI Bot Setup
```bash
cd ai-bot
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### Smart Contract Setup
```bash
cd smart-contract
npm install
npx hardhat node
# Runs local blockchain on http://localhost:8545
```

## 🎨 UI Preview

### Market Dashboard
- Real-time crypto rankings
- Price, 24h change, volume, market cap
- Mini sparkline charts
- Search & filter
- Watchlist feature

### Trading Page
- Live TradingView chart
- Order book (asks/bids)
- AI signal panel with confidence
- Buy/Sell order forms
- Trade history

### AI Bot Panel
- Trade signal (BUY/SELL/HOLD)
- Confidence percentage
- Detailed reasoning
- Technical indicators used
- Risk/Reward ratio
- Stop loss & take profit levels

### Wallet Dashboard
- Total balance (USDT, BTC, etc.)
- Deposit/Withdraw simulation
- Transaction history
- Realized PnL

### DEX Page
- Liquidity pools list
- Add/Remove liquidity
- Swap tokens (mock)
- APY display
- Smart contract interaction demo

## 💡 Use Cases

### For Traders
- Learn why AI makes trades
- Paper trade risk-free
- Understand technical analysis
- Track performance metrics

### For Investors
- See live market data
- Test trading algorithms
- Demo DeFi integration
- Evaluate platform potential

### For Educators
- Use as teaching tool
- Explain technical analysis
- Demonstrate DeFi concepts
- Show blockchain integration

## 🔐 Security Notes

**Current MVP Stage:**
- Paper trading only (no real funds)
- No KYC/authentication
- Binance public API (no trading keys)
- Smart contract on local Hardhat

**Production Roadmap:**
- Add authentication layer
- Implement real wallet integration
- Mainnet deployment
- Security audits

## 📊 AI Strategy Explanation

The AI bot analyzes:
1. **RSI (Relative Strength Index)** - Overbought/oversold conditions
2. **EMA Crossover** - Trend changes (9/21 periods)
3. **Volume Spikes** - Confirmation of moves
4. **Support/Resistance** - Zone breakouts
5. **Trend Structure** - Bullish/bearish patterns

**Example Output:**
```
Trade: BUY BTCUSDT
Confidence: 78%

Reason:
- RSI oversold (28)
- EMA 9 crossed above EMA 21
- Bullish candle confirmed
- Support level tested

Stop Loss: 42,850
Take Profit: 44,200
Risk/Reward: 1:2.3
```

## 🌐 Deployment

### Frontend
```bash
# Deploy to Vercel
npm install -g vercel
vercel
```

### Backend & AI
```bash
# Deploy to Render
# Push to GitHub → Connect Render → Auto-deploy
```

### Smart Contract
```bash
# For testnet
npx hardhat run scripts/deploy.js --network goerli
```

## 📈 Performance Targets

| Metric | Target |
|--------|--------|
| Price update latency | < 2 seconds |
| Market page load | < 3 seconds |
| Order execution | < 200ms |
| Chart render | < 1 second |
| Mobile responsive | 100% coverage |

## 🤝 Contributing

1. Fork repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add feature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## 📝 License

MIT License - See LICENSE file

## 🎯 Investor Pitch

*"We are building the first AI-transparent hybrid crypto exchange that combines centralized UX with decentralized infrastructure and educational trade intelligence."*

### Competitive Advantage

| Feature | CoinMarketCap | Binance | Uniswap | NexoraX |
|---------|--------|---------|---------|---------|
| Market Data | ✅ | ❌ | ❌ | ✅ |
| Trading | ❌ | ✅ | Limited | ✅ |
| AI Bot | ❌ | Limited | ❌ | ✅ |
| DEX | ❌ | ❌ | ✅ | ✅ |
| Explanations | ❌ | ❌ | ❌ | ✅ |

## 📞 Support

For issues, questions, or feature requests:
- GitHub Issues
- Twitter: [@NexoraX](https://twitter.com)
- Email: support@nexorax.io

---

**Status:** MVP Ready for Investor Demo 🚀

Last Updated: February 11, 2026
