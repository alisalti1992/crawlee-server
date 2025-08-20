# Crawlee Server API Documentation

## Overview

The Crawlee Server API provides comprehensive web scraping and crawling capabilities through RESTful endpoints. The API supports single page scraping, batch processing, and full website crawling with advanced features like browser automation, proxy support, and real-time notifications.

**Base URL**: `http://localhost:3000/api`

## Authentication

All API endpoints require authentication using Bearer tokens.

```http
Authorization: Bearer your_api_token_here
```

## Core API Functions

### 1. Single Page Scraping

#### POST /scrape

Extract content from a single webpage with advanced browser automation capabilities.

**Request Body:**
```json
{
  "url": "https://example.com",
  "formats": ["markdown", "html", "screenshot", "json"],
  "onlyMainContent": true,
  "includeTags": ["article", "main", "content"],
  "excludeTags": ["nav", "footer", "sidebar"],
  "maxAge": 172800000,
  "headers": {
    "User-Agent": "Custom Bot 1.0",
    "Cookie": "session=abc123"
  },
  "waitFor": 2000,
  "mobile": false,
  "skipTlsVerification": true,
  "timeout": 30000,
  "parsers": ["pdf"],
  "actions": [
    {
      "type": "wait",
      "milliseconds": 1000,
      "selector": "#content"
    },
    {
      "type": "click",
      "selector": "#load-more-button",
      "all": false
    },
    {
      "type": "scroll",
      "direction": "down"
    },
    {
      "type": "screenshot",
      "fullPage": true,
      "quality": 90
    },
    {
      "type": "executeJavascript",
      "script": "document.querySelector('.hidden').style.display = 'block';"
    }
  ],
  "location": {
    "country": "US",
    "languages": ["en-US"]
  },
  "removeBase64Images": true,
  "blockAds": true,
  "proxy": "auto",
  "storeInCache": true,
  "zeroDataRetention": false
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "markdown": "# Page Title\n\nContent extracted in markdown format...",
    "html": "<html><head>...</head><body>...</body></html>",
    "rawHtml": "<!DOCTYPE html><html>...",
    "screenshot": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
    "links": [
      "https://example.com/page1",
      "https://example.com/page2"
    ],
    "actions": {
      "screenshots": [
        "https://storage.example.com/screenshot_123.png"
      ],
      "javascriptReturns": [
        {
          "type": "string",
          "value": "Success"
        }
      ]
    },
    "metadata": {
      "title": "Example Page Title",
      "description": "Page description from meta tags",
      "language": "en",
      "sourceURL": "https://example.com",
      "statusCode": 200,
      "error": null
    },
    "warning": null
  }
}
```

**Status Codes:**
- `200` - Success
- `400` - Bad Request (invalid URL or parameters)
- `402` - Payment Required
- `429` - Too Many Requests
- `500` - Server Error

---

### 2. Batch Scraping

#### POST /batch/scrape

Scrape multiple URLs concurrently with the same options.

**Request Body:**
```json
{
  "urls": [
    "https://example.com/page1",
    "https://example.com/page2",
    "https://example.com/page3"
  ],
  "webhook": {
    "url": "https://your-app.com/webhook",
    "headers": {
      "Authorization": "Bearer webhook_token"
    },
    "metadata": {
      "jobId": "batch_001",
      "userId": "user_123"
    },
    "events": ["started", "page", "completed", "failed"]
  },
  "maxConcurrency": 5,
  "ignoreInvalidURLs": true,
  "formats": ["markdown"],
  "onlyMainContent": true,
  "timeout": 30000,
  "proxy": "auto",
  "blockAds": true
}
```

**Response:**
```json
{
  "success": true,
  "id": "batch_abc123",
  "url": "https://api.example.com/batch/scrape/batch_abc123",
  "invalidURLs": [
    "invalid-url-example"
  ]
}
```

#### GET /batch/scrape/{id}

Get the status and results of a batch scrape job.

**Response:**
```json
{
  "status": "completed",
  "total": 3,
  "completed": 3,
  "creditsUsed": 15,
  "expiresAt": "2024-01-15T10:30:00Z",
  "next": null,
  "data": [
    {
      "markdown": "# Page 1 Content...",
      "metadata": {
        "title": "Page 1",
        "sourceURL": "https://example.com/page1",
        "statusCode": 200
      }
    },
    {
      "markdown": "# Page 2 Content...",
      "metadata": {
        "title": "Page 2",
        "sourceURL": "https://example.com/page2",
        "statusCode": 200
      }
    }
  ]
}
```

#### DELETE /batch/scrape/{id}

Cancel a running batch scrape job.

**Response:**
```json
{
  "success": true,
  "message": "Batch scrape job successfully cancelled."
}
```

#### GET /batch/scrape/{id}/errors

Get errors from a batch scrape job.

**Response:**
```json
{
  "errors": [
    {
      "id": "error_001",
      "timestamp": "2024-01-15T10:25:00Z",
      "url": "https://example.com/failed-page",
      "error": "Timeout after 30000ms"
    }
  ],
  "robotsBlocked": [
    "https://example.com/blocked-by-robots"
  ]
}
```

---

### 3. Website Crawling

#### POST /crawl

Discover and scrape multiple pages from a website systematically.

**Request Body:**
```json
{
  "url": "https://example.com",
  "prompt": "Crawl all blog posts and documentation pages",
  "excludePaths": ["admin/.*", "private/.*", "api/.*"],
  "includePaths": ["blog/.*", "docs/.*", "help/.*"],
  "maxDiscoveryDepth": 3,
  "sitemap": "include",
  "ignoreQueryParameters": false,
  "limit": 1000,
  "crawlEntireDomain": false,
  "allowExternalLinks": false,
  "allowSubdomains": false,
  "delay": 1000,
  "maxConcurrency": 5,
  "webhook": {
    "url": "https://your-app.com/crawl-webhook",
    "events": ["started", "page", "completed", "failed"]
  },
  "scrapeOptions": {
    "formats": ["markdown"],
    "onlyMainContent": true,
    "blockAds": true,
    "removeBase64Images": true,
    "proxy": "auto"
  },
  "zeroDataRetention": false
}
```

**Response:**
```json
{
  "success": true,
  "id": "crawl_xyz789",
  "url": "https://api.example.com/crawl/crawl_xyz789"
}
```

#### GET /crawl/{id}

Get the status and results of a crawl job.

**Response:**
```json
{
  "status": "scraping",
  "total": 150,
  "completed": 45,
  "creditsUsed": 225,
  "expiresAt": "2024-01-15T12:00:00Z",
  "next": "https://api.example.com/crawl/crawl_xyz789?offset=50",
  "data": [
    {
      "markdown": "# Homepage Content...",
      "metadata": {
        "title": "Example Homepage",
        "sourceURL": "https://example.com",
        "statusCode": 200
      }
    },
    {
      "markdown": "# About Page Content...",
      "metadata": {
        "title": "About Us",
        "sourceURL": "https://example.com/about",
        "statusCode": 200
      }
    }
  ]
}
```

#### POST /crawl/params-preview

Preview crawl parameters generated from natural language prompt.

**Request Body:**
```json
{
  "url": "https://example.com",
  "prompt": "I want to crawl all blog posts and documentation, but skip admin pages and API endpoints. Go 3 levels deep and don't follow external links."
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "url": "https://example.com",
    "includePaths": ["blog/.*", "docs/.*", "documentation/.*"],
    "excludePaths": ["admin/.*", "api/.*", "private/.*"],
    "maxDepth": 3,
    "maxDiscoveryDepth": 3,
    "crawlEntireDomain": false,
    "allowExternalLinks": false,
    "allowSubdomains": false,
    "sitemap": "include",
    "ignoreQueryParameters": true,
    "limit": 1000,
    "delay": 1000
  }
}
```

#### DELETE /crawl/{id}

Cancel an ongoing crawl job.

**Response:**
```json
{
  "status": "cancelled"
}
```

#### GET /crawl/{id}/errors

Get errors from a crawl job.

**Response:**
```json
{
  "errors": [
    {
      "id": "crawl_error_001",
      "timestamp": "2024-01-15T11:15:00Z",
      "url": "https://example.com/broken-page",
      "error": "404 Not Found"
    }
  ],
  "robotsBlocked": [
    "https://example.com/blocked-page"
  ]
}
```

#### GET /crawl/active

List all currently active crawl jobs.

**Response:**
```json
{
  "success": true,
  "crawls": [
    {
      "id": "crawl_active_001",
      "teamId": "team_123",
      "url": "https://example.com",
      "status": "scraping",
      "options": {
        "limit": 1000,
        "maxDiscoveryDepth": 3,
        "scrapeOptions": {
          "formats": ["markdown"],
          "onlyMainContent": true
        }
      }
    }
  ]
}
```

---

## Action Types Reference

### Wait Action
```json
{
  "type": "wait",
  "milliseconds": 2000,
  "selector": "#element-to-wait-for"
}
```

### Click Action
```json
{
  "type": "click",
  "selector": "#button-to-click",
  "all": false
}
```

### Write Text Action
```json
{
  "type": "write",
  "text": "Hello, world!",
  "selector": "#input-field"
}
```

### Press Key Action
```json
{
  "type": "press",
  "key": "Enter"
}
```

### Scroll Action
```json
{
  "type": "scroll",
  "direction": "down",
  "selector": "#scrollable-element"
}
```

### Screenshot Action
```json
{
  "type": "screenshot",
  "fullPage": true,
  "quality": 90,
  "viewport": {
    "width": 1920,
    "height": 1080
  }
}
```

### Execute JavaScript Action
```json
{
  "type": "executeJavascript",
  "script": "document.querySelector('.button').click();"
}
```

### Generate PDF Action
```json
{
  "type": "pdf",
  "format": "A4",
  "landscape": false,
  "scale": 1.0
}
```

### Scrape Action
```json
{
  "type": "scrape"
}
```

---

## Format Types

### Available Formats
- `markdown` - Clean markdown content
- `html` - Processed HTML content
- `rawHtml` - Raw HTML source
- `links` - Extracted links array
- `screenshot` - Page screenshot
- `json` - Structured JSON extraction
- `summary` - AI-generated summary
- `changeTracking` - Change detection

### JSON Format with Schema
```json
{
  "type": "json",
  "schema": {
    "type": "object",
    "properties": {
      "title": {"type": "string"},
      "price": {"type": "number"},
      "description": {"type": "string"}
    },
    "required": ["title", "price"]
  },
  "prompt": "Extract product information from this e-commerce page"
}
```

---

## Job Management

#### POST /jobs

Create a new scrape or crawl job.

**Request Body:**
```json
{
  "type": "scrape",
  "name": "Daily News Scrape",
  "schedule": "0 9 * * *",
  "config": {
    "url": "https://news.example.com",
    "formats": ["markdown"],
    "onlyMainContent": true
  },
  "webhook": {
    "url": "https://your-app.com/job-webhook"
  }
}
```

#### GET /jobs

List all jobs with optional filtering.

**Query Parameters:**
- `status` - Filter by job status
- `type` - Filter by job type (scrape, crawl)
- `limit` - Number of results (default: 50)
- `offset` - Pagination offset

#### GET /jobs/{id}

Get details of a specific job.

#### PUT /jobs/{id}

Update job configuration.

#### DELETE /jobs/{id}

Delete a job.

---

## System Endpoints

#### GET /health

Health check endpoint.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:00:00Z",
  "version": "1.0.0",
  "services": {
    "database": "healthy",
    "redis": "healthy",
    "crawler": "healthy"
  }
}
```

---

## Webhook Events

### Event Types
- `started` - Job has started
- `page` - Individual page completed
- `completed` - Job completed successfully
- `failed` - Job failed

### Webhook Payload Format
```json
{
  "event": "page",
  "jobId": "job_123",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "url": "https://example.com/page",
    "status": "completed",
    "markdown": "Page content...",
    "metadata": {
      "title": "Page Title",
      "statusCode": 200
    }
  },
  "metadata": {
    "custom": "data"
  }
}
```

---

## Error Handling

### Error Response Format
```json
{
  "success": false,
  "error": "Detailed error message",
  "code": "ERROR_CODE",
  "details": {
    "url": "https://problematic-url.com",
    "statusCode": 404
  }
}
```

### Common Error Codes
- `INVALID_URL` - Malformed URL provided
- `TIMEOUT` - Request timeout exceeded
- `RATE_LIMITED` - Rate limit exceeded
- `INVALID_SELECTOR` - CSS selector is invalid
- `SCRIPT_ERROR` - JavaScript execution failed
- `PROXY_ERROR` - Proxy connection failed

---

## Rate Limiting

The API implements rate limiting based on:
- **Requests per minute**: 100 requests
- **Concurrent jobs**: 5 active jobs
- **Pages per hour**: 1000 pages

Rate limit headers are included in responses:
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1642248000
```

---

## Proxy Configuration

### Proxy Types
- `basic` - Fast proxies for simple sites
- `stealth` - Advanced proxies for anti-bot protection
- `auto` - Automatic selection with fallback

### Custom Proxy
```json
{
  "proxy": {
    "server": "proxy.example.com:8080",
    "username": "user",
    "password": "pass",
    "type": "http"
  }
}
```

---

## Best Practices

### Performance Optimization
1. Use caching with appropriate `maxAge` values
2. Set reasonable `timeout` values
3. Limit concurrent requests with `maxConcurrency`
4. Use `onlyMainContent: true` for faster processing

### Respectful Crawling
1. Set appropriate `delay` between requests
2. Respect robots.txt (enabled by default)
3. Use rate limiting to avoid overwhelming servers
4. Monitor for 429 responses and back off

### Error Handling
1. Always check the `success` field in responses
2. Handle rate limiting with exponential backoff
3. Use webhooks for long-running jobs
4. Monitor error logs for patterns

### Security
1. Never expose API tokens in client-side code
2. Use HTTPS for all webhook endpoints
3. Validate webhook signatures
4. Implement proper authentication and authorization

---

## SDKs and Examples

### cURL Examples

**Simple Scrape:**
```bash
curl -X POST https://api.example.com/scrape \
  -H "Authorization: Bearer your_token" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "formats": ["markdown"]
  }'
```

**Batch Scrape:**
```bash
curl -X POST https://api.example.com/batch/scrape \
  -H "Authorization: Bearer your_token" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://example.com/1", "https://example.com/2"],
    "formats": ["markdown"]
  }'
```

**Start Crawl:**
```bash
curl -X POST https://api.example.com/crawl \
  -H "Authorization: Bearer your_token" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "limit": 100,
    "scrapeOptions": {
      "formats": ["markdown"]
    }
  }'
```

### JavaScript/Node.js Example
```javascript
const axios = require('axios');

const client = axios.create({
  baseURL: 'https://api.example.com',
  headers: {
    'Authorization': 'Bearer your_token',
    'Content-Type': 'application/json'
  }
});

// Scrape a single page
async function scrapePage(url) {
  try {
    const response = await client.post('/scrape', {
      url: url,
      formats: ['markdown'],
      onlyMainContent: true
    });
    return response.data;
  } catch (error) {
    console.error('Scrape failed:', error.response.data);
  }
}

// Start a crawl
async function startCrawl(url, options = {}) {
  try {
    const response = await client.post('/crawl', {
      url: url,
      limit: 100,
      scrapeOptions: {
        formats: ['markdown'],
        onlyMainContent: true
      },
      ...options
    });
    return response.data;
  } catch (error) {
    console.error('Crawl failed:', error.response.data);
  }
}
```

### Python Example
```python
import requests

class CrawleeClient:
    def __init__(self, api_token, base_url="https://api.example.com"):
        self.session = requests.Session()
        self.session.headers.update({
            'Authorization': f'Bearer {api_token}',
            'Content-Type': 'application/json'
        })
        self.base_url = base_url
    
    def scrape(self, url, **options):
        data = {'url': url, **options}
        response = self.session.post(f'{self.base_url}/scrape', json=data)
        return response.json()
    
    def crawl(self, url, **options):
        data = {'url': url, **options}
        response = self.session.post(f'{self.base_url}/crawl', json=data)
        return response.json()
    
    def get_crawl_status(self, crawl_id):
        response = self.session.get(f'{self.base_url}/crawl/{crawl_id}')
        return response.json()

# Usage
client = CrawleeClient('your_token')
result = client.scrape('https://example.com', formats=['markdown'])
print(result['data']['markdown'])
```

---

This documentation provides comprehensive coverage of all API endpoints, parameters, and usage examples for the Crawlee Server API.