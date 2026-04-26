# SkyFlipper Frontend

A React/Next.js frontend for browsing Hypixel Skyblock auctions, viewing price history, and finding flip opportunities. Can connect to either your own SkyFlipperSolo backend or the Coflnet microservice stack.

## Features

- **Item Search** — Search items and players with autocomplete
- **Price History** — Interactive charts showing average/min/max prices over time (1 Day to All Time)
- **Active Auctions** — Browse current auctions with advanced filtering (enchantments, reforges, stars, etc.)
- **Price Summary** — Lowest BIN, median, average, and volume at a glance
- **Dark Theme** — Eye-friendly dark UI designed for long sessions

## Tech Stack

- **Framework:** Next.js 16 (App Router)
- **UI:** React 19 + React Bootstrap
- **Charts:** ECharts (via echarts-for-react)
- **Real-time:** SignalR client (for flip streaming)
- **Styling:** CSS Modules + Bootstrap

## Quick Start

### 1. Clone and Install

```bash
git clone https://github.com/YOUR_USERNAME/skyflipper-frontend.git
cd skyflipper-frontend
npm install
```

### 2. Configure API

Create a `.env.local` file in the root:

```env
# Point to your backend (default: SkyFlipperSolo)
NEXT_PUBLIC_API_URL=http://localhost:5135

# For microservice stack (SkyCommands):
# NEXT_PUBLIC_API_URL=http://localhost:8008
# NEXT_PUBLIC_WS_URL=ws://localhost:8008/skyblock
```

### 3. Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Configuration

| Environment Variable | Default | Description |
|---------------------|---------|-------------|
| `NEXT_PUBLIC_API_URL` | `http://localhost:5135` | REST API base URL |
| `NEXT_PUBLIC_WS_URL` | `ws://localhost:5135/hubs/flips` | WebSocket URL for real-time flips |

## Connecting to Different Backends

### Option 1: SkyFlipperSolo (Your Standalone Backend)

```env
NEXT_PUBLIC_API_URL=http://localhost:5135
NEXT_PUBLIC_WS_URL=ws://localhost:5135/hubs/flips
```

### Option 2: Coflnet Microservices (Self-Hosted)

```env
NEXT_PUBLIC_API_URL=http://localhost:8008
NEXT_PUBLIC_WS_URL=ws://localhost:8008/skyblock
```

See [DEPLOYMENT_PLAN.md](https://github.com/YOUR_USERNAME/skyflipper-frontend/blob/main/docs/DEPLOYMENT_PLAN.md) for how to set up the microservices.

## Project Structure

```
client/
├── app/                    # Next.js App Router pages
│   ├── page.tsx           # Homepage
│   ├── search/            # Search results page
│   └── layout.tsx        # Root layout
├── components/            # React components
│   ├── ItemFilterPanel.tsx
│   ├── PriceHistoryChart.tsx
│   ├── NavBar.tsx
│   ├── AuctionCard.tsx
│   ├── RecentAuctions.tsx
│   ├── RelatedItems.tsx
│   ├── filter-elements/   # Filter UI components
│   └── ItemLoreCard/       # Item display card
├── types/                 # TypeScript type definitions
│   ├── index.ts
│   ├── filters.ts
│   ├── flip.ts
│   └── priceHistory.ts
├── utils/                 # Utility functions
│   ├── minecraftFormatter.tsx
│   ├── itemName.ts
│   ├── rarity.ts
│   └── UrlParser.ts
├── public/                # Static assets
├── package.json
├── next.config.ts
└── tsconfig.json
```

## Available Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run start` | Run production build |
| `npm run lint` | Run ESLint |

## API Endpoints Expected

The frontend expects these endpoints from the backend:

| Endpoint | Method | Returns |
|----------|--------|---------|
| `/api/items` | GET | List of all items with metadata |
| `/api/items/{tag}` | GET | Single item details |
| `/api/auctions` | GET | Query auctions with filters |
| `/api/auctions/{uuid}` | GET | Single auction with full NBT data |
| `/api/auctions/stats` | GET | Dashboard statistics |
| `/api/auctions/search?query=` | GET | Search auctions by tag |
| `/api/auctions/item/{tag}` | GET | Active auctions for item |
| `/api/auctions/history/{tag}` | GET | Price history for item |
| `/hubs/flips` | WS | Real-time flip stream |

## Deployment

### Vercel (Recommended)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Docker

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next ./ .next
COPY --from=builder /app/package.json .
RUN npm install next
CMD ["npm", "start"]
```

## License

MIT — free to use and modify.

## Related Projects

- [SkyFlipperSolo](https://github.com/YOUR_USERNAME/SkyFlipperSolo) — Standalone backend with flip detection
- [Coflnet/HypixelSkyblock](https://github.com/Coflnet/HypixelSkyblock) — Reference microservices