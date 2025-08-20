# Crawlee Server Project

## Project Overview
A Node.js web scraping server built with Express.js that provides API access to Crawlee scraping capabilities. The server manages crawl jobs, stores results in a database using Prisma ORM, and provides RESTful endpoints for job management.

## Tech Stack
- **Runtime**: Node.js
- **Framework**: Express.js
- **Web Scraping**: Crawlee
- **Database ORM**: Prisma
- **Database**: PostgreSQL (recommended) / SQLite (development)

## Project Structure
```
crawlee-server/
├── src/
│   ├── controllers/          # Express route controllers
│   ├── services/            # Business logic and crawlee services
│   ├── models/              # Prisma schema and types
│   ├── middleware/          # Express middleware
│   ├── routes/              # API route definitions
│   └── utils/               # Helper utilities
├── prisma/
│   ├── schema.prisma        # Database schema
│   └── migrations/          # Database migrations
├── tests/                   # Test files
├── package.json
├── tsconfig.json
├── .env                     # Environment variables
└── README.md
```

## Development Commands
```bash
# Install dependencies
npm install

# Setup database
npx prisma migrate dev
npx prisma generate

# Development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run tests
npm test

# Database operations
npm run db:reset     # Reset database
npm run db:seed      # Seed database
npm run db:studio    # Open Prisma Studio

# Linting and type checking
npm run lint
npm run typecheck
```

## API Endpoints

### Core Functions

#### 1. Scrape - Single Page Scraping
**Main endpoint for extracting content from individual web pages**

- `POST /api/scrape` - Scrape a single URL
  - **Purpose**: Extract content from a single webpage
  - **Features**: 
    - Multiple output formats (markdown, HTML, screenshot, JSON)
    - Browser actions (click, scroll, wait, type)
    - Mobile device emulation
    - Proxy support (basic, stealth, auto)
    - Custom headers and cookies
    - PDF generation and parsing
    - JavaScript execution
    - Screenshot capture
    - Caching with configurable max age

- `POST /api/batch/scrape` - Batch scrape multiple URLs
  - **Purpose**: Scrape multiple URLs in parallel
  - **Features**:
    - Concurrent processing with configurable limits
    - Webhook notifications for progress tracking
    - Same scraping options as single scrape
    - Invalid URL handling

- `GET /api/batch/scrape/:id` - Get batch scrape status
- `DELETE /api/batch/scrape/:id` - Cancel batch scrape
- `GET /api/batch/scrape/:id/errors` - Get batch scrape errors

#### 2. Crawl - Website Discovery and Crawling
**Main endpoint for discovering and scraping entire websites systematically**

- `POST /api/crawl` - Start website crawl
  - **Purpose**: Discover and scrape multiple pages from a website
  - **Features**:
    - Smart URL discovery via links and sitemaps
    - Configurable crawl depth and limits
    - Include/exclude path patterns
    - Domain and subdomain control
    - Rate limiting and delays
    - Webhook progress notifications
    - All scraping options from single scrape

- `GET /api/crawl/:id` - Get crawl status and results
- `DELETE /api/crawl/:id` - Cancel ongoing crawl
- `GET /api/crawl/:id/errors` - Get crawl errors
- `GET /api/crawl/active` - List all active crawls
- `POST /api/crawl/params-preview` - Preview crawl parameters from natural language

### Job Management
- `POST /api/jobs` - Create new crawl/scrape job
- `GET /api/jobs` - List all jobs
- `GET /api/jobs/:id` - Get job details
- `PUT /api/jobs/:id` - Update job
- `DELETE /api/jobs/:id` - Delete job

### System
- `GET /api/health` - Health check

## Environment Variables
```env
DATABASE_URL="postgresql://user:password@localhost:5432/crawlee_db"
PORT=3000
NODE_ENV=development
JWT_SECRET=your_jwt_secret
REDIS_URL=redis://localhost:6379
```

## Database Schema (Prisma)
Key models:
- **Job**: Crawl job configuration and metadata
- **CrawlResult**: Individual page crawl results
- **User**: User management (if authentication needed)

## Crawlee Configuration
- Support for Playwright, Puppeteer, and Cheerio crawlers
- Configurable request handling and retry logic
- Session management and proxy support
- Data extraction and storage pipelines

## API Request/Response Specifications

### Scrape Request Body
```json
{
  "url": "https://example.com",
  "formats": ["markdown", "html", "screenshot"],
  "onlyMainContent": true,
  "includeTags": ["article", "main"],
  "excludeTags": ["nav", "footer"],
  "headers": {
    "User-Agent": "Custom Bot"
  },
  "waitFor": 2000,
  "mobile": false,
  "timeout": 30000,
  "actions": [
    {
      "type": "wait",
      "milliseconds": 1000
    },
    {
      "type": "click",
      "selector": "#load-more"
    },
    {
      "type": "screenshot",
      "fullPage": true
    }
  ],
  "proxy": "auto",
  "blockAds": true
}
```

### Crawl Request Body
```json
{
  "url": "https://example.com",
  "includePaths": ["blog/.*", "docs/.*"],
  "excludePaths": ["admin/.*", "private/.*"],
  "maxDiscoveryDepth": 3,
  "limit": 1000,
  "crawlEntireDomain": false,
  "allowSubdomains": false,
  "delay": 1000,
  "webhook": {
    "url": "https://your-webhook.com/callback",
    "events": ["page", "completed"]
  },
  "scrapeOptions": {
    "formats": ["markdown"],
    "onlyMainContent": true
  }
}
```

### Response Formats
```json
{
  "success": true,
  "data": {
    "markdown": "# Page Title\n\nContent...",
    "html": "<html>...</html>",
    "screenshot": "data:image/png;base64,...",
    "metadata": {
      "title": "Page Title",
      "description": "Page description",
      "sourceURL": "https://example.com",
      "statusCode": 200
    },
    "actions": {
      "screenshots": ["https://storage.com/screenshot1.png"]
    }
  }
}
```

## Key Features to Implement

### Core Scraping Features
1. **Single Page Scraping**: Extract content from individual web pages
2. **Batch Scraping**: Process multiple URLs concurrently
3. **Website Crawling**: Discover and scrape entire websites
4. **Format Support**: Markdown, HTML, raw HTML, JSON, screenshots, PDFs
5. **Browser Actions**: Click, type, scroll, wait, JavaScript execution
6. **Mobile Emulation**: Mobile device viewport and user agent
7. **Proxy Support**: Basic, stealth, and auto proxy modes

### Advanced Features
8. **Caching System**: Configurable page caching with TTL
9. **Change Tracking**: Monitor page changes over time
10. **Location Targeting**: Geographic proxy and language settings
11. **Ad Blocking**: Built-in ad and popup blocking
12. **PDF Processing**: Extract and convert PDF content
13. **Custom Actions**: Screenshot capture, form filling
14. **Webhook Integration**: Real-time progress notifications

### System Features
15. **Job Management**: CRUD operations for crawl jobs
16. **Queue System**: Job scheduling and processing
17. **Real-time Status**: WebSocket updates for job progress
18. **Result Storage**: Efficient data storage and retrieval
19. **Error Handling**: Comprehensive error tracking and reporting
20. **Rate Limiting**: Request throttling and respect for robots.txt
21. **Authentication**: API key or JWT-based auth
22. **Monitoring**: Logging and performance metrics
23. **Data Export**: Multiple export formats and delivery methods

## Dependencies to Install
```json
{
  "dependencies": {
    "express": "^4.18.0",
    "crawlee": "^3.5.0",
    "prisma": "^5.0.0",
    "@prisma/client": "^5.0.0",
    "playwright": "^1.40.0",
    "dotenv": "^16.0.0",
    "cors": "^2.8.5",
    "helmet": "^7.0.0",
    "express-rate-limit": "^7.0.0"
  },
  "devDependencies": {
    "@types/express": "^4.17.0",
    "@types/node": "^20.0.0",
    "typescript": "^5.0.0",
    "ts-node": "^10.9.0",
    "nodemon": "^3.0.0",
    "jest": "^29.0.0",
    "@types/jest": "^29.0.0"
  }
}
```

## Getting Started
1. Initialize npm project: `npm init -y`
2. Install dependencies
3. Setup TypeScript configuration
4. Configure Prisma with database
5. Create basic Express server structure
6. Implement crawlee integration
7. Add API endpoints for job management

## Testing Strategy
- Unit tests for services and utilities
- Integration tests for API endpoints
- End-to-end tests for crawling workflows
- Mock external dependencies in tests

## Production Considerations
- Container deployment (Docker)
- Environment-specific configurations
- Database connection pooling
- Graceful shutdown handling
- Performance monitoring
- Log aggregation
- Backup strategies