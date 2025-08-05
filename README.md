# STONKS DEX - 周边产品

一个基于 React + Express + TypeScript 的加密货币相关电商平台。

## 快速开始

### 环境要求

- Node.js 18+
- npm 或 yarn
- PostgreSQL 数据库（可选，用于生产环境）

### 安装和运行

1. **安装依赖**
   ```bash
   npm install
   ```

2. **环境配置**
   
   项目已包含一个基本的 `.env` 文件，包含了所有必需的环境变量的占位符值。对于开发环境，可以直接使用这些占位符值。
   
   如需连接真实服务，请更新以下环境变量：
   - `DATABASE_URL`: PostgreSQL 数据库连接字符串
   - `STRIPE_SECRET_KEY`: Stripe 支付密钥
   - `X_BEARER_TOKEN`: Twitter/X API 令牌
   - `COINGECKO_API_KEY`: CoinGecko API 密钥
   - `OKX_API_KEY`, `OKX_SECRET_KEY`, `OKX_PASSPHRASE`: OKX 交易所 API 配置

3. **运行开发服务器**
   ```bash
   npm run dev
   ```
   
   服务器将在 http://localhost:5000 启动

4. **构建生产版本**
   ```bash
   npm run build
   npm start
   ```

## 项目结构

```
├── client/          # React 前端应用
│   └── src/
├── server/          # Express 后端服务
│   ├── routes.ts    # API 路由
│   ├── storage.ts   # 数据存储层
│   └── services/    # 外部服务集成
├── shared/          # 共享类型和模式
└── migrations/      # 数据库迁移文件
```

## 功能特性

- 🛒 电商功能（产品展示、购物车、订单管理）
- 💰 加密货币价格跟踪
- 📰 加密货币新闻聚合
- 🎵 音乐播放功能
- 💳 Stripe 支付集成
- 📱 响应式设计

## API 端点

- `/api/products` - 产品管理
- `/api/cart` - 购物车功能
- `/api/orders` - 订单管理
- `/api/music` - 音乐相关 API
- `/api/crypto` - 加密货币数据
- `/api/news` - 新闻 API

## 故障排除

如果遇到运行问题：

1. 确保所有依赖已正确安装：`npm install`
2. 检查 `.env` 文件是否存在且包含必要的环境变量
3. 确保端口 5000 未被占用
4. 查看控制台错误信息以获取更多详情

## 开发说明

- 使用 TypeScript 进行类型安全开发
- 使用 Drizzle ORM 进行数据库操作
- 使用 Vite 进行前端构建
- 使用 Tailwind CSS 进行样式设计