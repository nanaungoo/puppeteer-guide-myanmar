# 🔴 Advanced - အဆင့်မြင့်အဆင့်

> Puppeteer ရဲ့ advanced features များဖြစ်သော performance optimization, Chrome Extensions testing, Server-Side Rendering, CI/CD integration နှင့် architecture deep-dive ကို လေ့လာပါသည်။

---

## 📖 Table of Contents

1. [Performance Analysis](#1-performance-analysis)
2. [Chrome Extension Testing](#2-chrome-extension-testing)
3. [Server-Side Rendering (SSR)](#3-server-side-rendering-ssr)
4. [Multi-Browser Support](#4-multi-browser-support)
5. [Error Handling နှင့် Debugging](#5-error-handling-နင့-debugging)
6. [CI/CD Integration](#6-cicd-integration)
7. [Architecture Deep Dive](#7-architecture-deep-dive)
8. [WebMCP (Model Context Protocol)](#8-webmcp-model-context-protocol)
9. [Performance Optimization](#9-performance-optimization)
10. [Real-World Patterns](#10-real-world-patterns)

---

## 1. Performance Analysis

### Timeline Trace

```js
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch();
const page = await browser.newPage();

// Start tracing
await page.tracing.start({
  path: 'trace.json',
  screenshots: true,
  categories: ['devtools.timeline'],
});

await page.goto('https://example.com');

// Stop tracing
await page.tracing.end();
await browser.close();
```

> ထုတ်လုပ်ထားသော `trace.json` ကို `chrome://tracing` ထဲမှာ ဖွင့်ကြည့်နိုင်ပါသည်။

### Performance Metrics

```js
// Chrome DevTools Protocol မှ performance metrics ရယူခြင်း
const client = await page.createCDPSession();
await client.send('Performance.enable');
const performanceMetrics = await client.send('Performance.getMetrics');
console.log(performanceMetrics.metrics);

// Custom performance timing
const perfTimings = await page.evaluate(() => {
  const timing = performance.getEntriesByType('navigation')[0];
  return {
    dnsLookup: timing.domainLookupEnd - timing.domainLookupStart,
    tcpConnect: timing.connectEnd - timing.connectStart,
    ttfb: timing.responseStart - timing.requestStart,
    domInteractive: timing.domInteractive,
    domComplete: timing.domComplete,
    loadEvent: timing.loadEventEnd,
  };
});
console.log(perfTimings);
```

### Lighthouse Integration

```js
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch();
const page = await browser.newPage();

// Navigate and collect metrics
await page.goto('https://example.com', { waitUntil: 'networkidle0' });

// Web Vitals
const webVitals = await page.evaluate(() => {
  return new Promise((resolve) => {
    const observer = new PerformanceObserver((list) => {
      const entries = list.getEntries();
      resolve(entries.map(e => ({
        name: e.name,
        value: e.startTime || e.value,
        rating: e.rating,
      })));
    });
    observer.observe({ type: 'largest-contentful-paint', buffered: true });
  });
});

console.log(webVitals);
await browser.close();
```

---

## 2. Chrome Extension Testing

```js
import puppeteer from 'puppeteer';
import path from 'path';

const pathToExtension = path.resolve('./my-extension');

const browser = await puppeteer.launch({
  headless: 'new',
  args: [
    `--disable-extensions-except=${pathToExtension}`,
    `--load-extension=${pathToExtension}`,
  ],
});

// Background service worker ကို ရယူခြင်း
const workerTarget = await browser.waitForTarget(
  target => target.type() === 'service_worker'
);
const worker = await workerTarget.worker();

// Extension page ကို ဖွင့်ခြင်း
const extPage = await browser.newPage();
await extPage.goto(`chrome-extension://${extensionId}/popup.html`);

// Extension popup ကို test လုပ်ခြင်း
const title = await extPage.title();
console.log('Extension popup title:', title);

await browser.close();
```

### Extension Testing Patterns

```js
// Extension ID ရယူခြင်း
const targets = browser.targets();
const extensionTarget = targets.find(
  t => t.type() === 'service_worker' && t.url().includes('chrome-extension://')
);
const extensionId = new URL(extensionTarget.url()).hostname;

// Extension storage ကို test လုပ်ခြင်း
await page.evaluate(async (id) => {
  await chrome.storage.local.set({ key: 'value' });
}, extensionId);
```

---

## 3. Server-Side Rendering (SSR)

### SPA Crawling နှင့် Pre-rendering

```js
import puppeteer from 'puppeteer';
import { writeFile } from 'fs/promises';

async function renderSPA(url, outputPath) {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();

  // JavaScript execution ပြီးသည်အထိ စောင့်ပါ
  await page.goto(url, { waitUntil: 'networkidle0' });

  // DOM content ကို HTML အနေနှင့် ထုတ်ယူပါ
  const html = await page.content();

  // Dynamic content ပါဝင်ပြီးသား HTML ကို သိမ်းပါ
  await writeFile(outputPath, html);

  await browser.close();
  console.log(`Pre-rendered HTML saved to ${outputPath}`);
}

await renderSPA('https://my-react-app.com', 'index.html');
```

### Crawl SPA Routes

```js
async function crawlSPA(baseUrl, routes) {
  const browser = await puppeteer.launch();
  const results = [];

  for (const route of routes) {
    const page = await browser.newPage();
    await page.goto(`${baseUrl}${route}`, { waitUntil: 'networkidle0' });

    const data = await page.evaluate(() => ({
      title: document.title,
      metaDescription: document.querySelector('meta[name="description"]')?.content,
      h1: document.querySelector('h1')?.textContent,
      content: document.querySelector('main')?.innerHTML,
    }));

    results.push({ route, ...data });
    await page.close();
  }

  await browser.close();
  return results;
}

const pages = await crawlSPA('https://my-spa.com', [
  '/',
  '/about',
  '/products',
  '/contact',
]);
```

---

## 4. Multi-Browser Support

### Firefox Support

```js
import puppeteer from 'puppeteer';

// Firefox ဖြင့် launch ခြင်း
const browser = await puppeteer.launch({
  product: 'firefox',
});

const page = await browser.newPage();
await page.goto('https://example.com');
console.log(await page.title());
await browser.close();
```

### puppeteer-core with Custom Browser

```js
import puppeteer from 'puppeteer-core';

// Custom Chrome path
const browser = await puppeteer.launch({
  executablePath: '/usr/bin/chromium-browser',
  headless: true,
  args: ['--no-sandbox', '--disable-setuid-sandbox'],
});

// Remote browser
const browser = await puppeteer.connect({
  browserWSEndpoint: 'ws://localhost:3000',
});
```

---

## 5. Error Handling နှင့် Debugging

### Custom Error Handling

```js
import puppeteer from 'puppeteer';

async function safeGoto(page, url, options = {}) {
  const maxRetries = options.retries || 3;

  for (let i = 0; i < maxRetries; i++) {
    try {
      await page.goto(url, {
        timeout: options.timeout || 30000,
        waitUntil: options.waitUntil || 'networkidle0',
      });
      return;
    } catch (error) {
      console.error(`Attempt ${i + 1} failed: ${error.message}`);
      if (i === maxRetries - 1) throw error;
      await new Promise(r => setTimeout(r, 1000 * (i + 1)));
    }
  }
}
```

### Debug Mode

```js
// Headful + slowMo
const browser = await puppeteer.launch({
  headless: false,
  slowMo: 100,
  devtools: true, // DevTools auto-open
});

// Console output ဖမ်းခြင်း
page.on('console', msg => console.log('PAGE LOG:', msg.text()));

// Page error ဖမ်းခြင်း
page.on('pageerror', error => console.error('PAGE ERROR:', error.message));

// Request failure ဖမ်းခြင်း
page.on('requestfailed', request => {
  console.error(`FAILED: ${request.url()} ${request.failure().errorText}`);
});
```

### Screenshot on Error

```js
async function runWithErrorCapture(url) {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();

  try {
    await page.goto(url, { timeout: 10000 });
    // ... your logic
  } catch (error) {
    await page.screenshot({ path: 'error-screenshot.png' });
    console.error('Error captured, screenshot saved');
    throw error;
  } finally {
    await browser.close();
  }
}
```

---

## 6. CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/e2e.yml
name: E2E Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install dependencies
        run: npm ci

      - name: Run Puppeteer tests
        run: npm test
        env:
          CI: true
```

### Docker Setup

```dockerfile
FROM node:20-slim

# Puppeteer dependencies
RUN apt-get update && apt-get install -y \
    chromium \
    fonts-ipafont-gothic \
    fonts-freefont-ttf \
    --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

ENV PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true
ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .

CMD ["npm", "test"]
```

### Test Framework Integration

```js
// jest-puppeteer.config.js
module.exports = {
  launch: {
    headless: true,
    args: ['--no-sandbox', '--disable-setuid-sandbox'],
  },
  server: {
    command: 'npm run dev',
    port: 3000,
    launchTimeout: 10000,
  },
};

// __tests__/app.test.js
import puppeteer from 'puppeteer';

let browser;
let page;

beforeAll(async () => {
  browser = await puppeteer.launch();
  page = await browser.newPage();
});

afterAll(async () => {
  await browser.close();
});

test('homepage loads correctly', async () => {
  await page.goto('http://localhost:3000');
  const title = await page.title();
  expect(title).toBe('My App');
});

test('login form works', async () => {
  await page.goto('http://localhost:3000/login');
  await page.locator('#username').fill('testuser');
  await page.locator('#password').fill('password');
  await page.locator('button[type="submit"]').click();
  await page.waitForNavigation();
  expect(page.url()).toContain('/dashboard');
});
```

---

## 7. Architecture Deep Dive

### DevTools Protocol Communication

```
┌─────────────┐     WebSocket      ┌─────────────┐
│  Puppeteer  │ ◄──────────────► │   Chrome     │
│  (Node.js)  │   DevTools Protocol│  Browser     │
└─────────────┘                    └─────────────┘
```

### Browser, Page, Frame Hierarchy

```
Browser
├── BrowserContext (incognito)
│   ├── Page
│   │   ├── MainFrame
│   │   │   ├── ChildFrame (iframe)
│   │   │   └── ChildFrame
│   │   └── Worker (service worker / web worker)
│   └── Page
└── BrowserContext
```

### Connection Modes

```js
// 1. Launch - browser process အသစ်ဖန်တီးခြင်း
const browser = await puppeteer.launch();

// 2. Connect - existing browser သို့ ချိတ်ဆက်ခြင်း
const browser = await puppeteer.connect({
  browserWSEndpoint: 'ws://...',
});

// 3. Connect via CDP URL
const browser = await puppeteer.connect({
  browserURL: 'http://localhost:9222',
});
```

---

## 8. WebMCP (Model Context Protocol)

Puppeteer သည် experimental **WebMCP** API ကို support လုပ်ပါသည်။ Browser automation ကို MCP server အနေနှင့် expose လုပ်ပေးပါသည်။

### chrome-devtools-mcp

```bash
npm install chrome-devtools-mcp
```

> AI agents များက browser ကို control လုပ်နိုင်ရန် MCP server အဖြစ် အသုံးပြုနိုင်ပါသည်။

---

## 9. Performance Optimization

### Connection Reuse

```js
// Browser instance ကို reuse လုပ်ခြင်း (pool pattern)
class BrowserPool {
  constructor(maxBrowsers = 3) {
    this.browsers = [];
    this.maxBrowsers = maxBrowsers;
  }

  async getBrowser() {
    if (this.browsers.length < this.maxBrowsers) {
      const browser = await puppeteer.launch();
      this.browsers.push(browser);
      return browser;
    }
    return this.browsers[Math.floor(Math.random() * this.browsers.length)];
  }

  async closeAll() {
    await Promise.all(this.browsers.map(b => b.close()));
    this.browsers = [];
  }
}
```

### Resource Blocking

```js
// Unnecessary resources ကို block လုပ်ခြင်း
await page.setRequestInterception(true);
page.on('request', (request) => {
  const resourceType = request.resourceType();
  if (['image', 'stylesheet', 'font', 'media'].includes(resourceType)) {
    request.abort();
  } else {
    request.continue();
  }
});
```

### Page Reuse

```js
// Page ကို reuse လုပ်ခြင်း (new page မဖန်တီးဘဲ)
async function reusePage(page, url) {
  await page.goto(url, { waitUntil: 'domcontentloaded' });
  // ... do work
  // Page ကို close မလုပ်ဘဲ နောက် URL အတွက် ပြန်သုံးပါ
}
```

### Memory Management

```js
// ElementHandle များကို dispose လုပ်ပါ
const handle = await page.$('.element');
// ... use handle
await handle.dispose();

// Page context ကိုသန့်ရှင်းပါ
await page.evaluate(() => {
  // Event listeners ဖယ်ရှားခြင်း
  // Cache ရှင်းလင်းခြင်း
});
```

---

## 10. Real-World Patterns

### Pattern 1: Retry with Backoff

```js
async function retryWithBackoff(fn, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      const delay = Math.pow(2, i) * 1000;
      console.log(`Retry ${i + 1} after ${delay}ms`);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}

// အသုံးပြုခြင်း
await retryWithBackoff(async () => {
  const page = await browser.newPage();
  await page.goto('https://unstable-site.com');
  const data = await page.evaluate(() => document.body.innerText);
  await page.close();
  return data;
});
```

### Pattern 2: Queue-based Crawler

```js
class Crawler {
  constructor(concurrency = 5) {
    this.queue = [];
    this.results = [];
    this.concurrency = concurrency;
    this.active = 0;
  }

  add(url) {
    this.queue.push(url);
    this.process();
  }

  async process() {
    while (this.active < this.concurrency && this.queue.length > 0) {
      const url = this.queue.shift();
      this.active++;
      this.crawl(url).finally(() => {
        this.active--;
        this.process();
      });
    }
  }

  async crawl(url) {
    const browser = await this.getBrowser();
    const page = await browser.newPage();
    try {
      await page.goto(url, { timeout: 15000 });
      const title = await page.title();
      this.results.push({ url, title });
      console.log(`Crawled: ${url} - ${title}`);
    } catch (error) {
      console.error(`Failed: ${url}`);
    } finally {
      await page.close();
    }
  }
}
```

### Pattern 3: PDF Report Generator

```js
async function generateReport(data, templatePath, outputPath) {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();

  // HTML template ကို load လုပ်ပါ
  const html = readFileSync(templatePath, 'utf-8');
  const renderedHtml = html.replace('{{DATA}}', JSON.stringify(data));
  await page.setContent(renderedHtml, { waitUntil: 'networkidle0' });

  // PDF ထုတ်ပါ
  await page.pdf({
    path: outputPath,
    format: 'A4',
    margin: { top: '20mm', bottom: '20mm', left: '15mm', right: '15mm' },
    printBackground: true,
  });

  await browser.close();
}
```

### Pattern 4: Visual Regression Testing

```js
import pixelmatch from 'pixelmatch';
import { PNG } from 'pngjs';
import { readFileSync, writeFileSync } from 'fs';

async function visualRegressionTest(url, baselinePath, diffPath) {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  await page.setViewport({ width: 1280, height: 720 });
  await page.goto(url, { waitUntil: 'networkidle0' });

  const screenshot = await page.screenshot({ type: 'png' });
  await browser.close();

  const baseline = PNG.sync.read(readFileSync(baselinePath));
  const current = PNG.sync.read(screenshot);
  const diff = new PNG({ width: baseline.width, height: baseline.height });

  const mismatch = pixelmatch(
    baseline.data, current.data, diff.data,
    baseline.width, baseline.height,
    { threshold: 0.1 }
  );

  writeFileSync(diffPath, PNG.sync.write(diff));

  console.log(`Mismatch pixels: ${mismatch}`);
  return mismatch;
}
```

---

## 📝 Summary

| Concept | What You Learned |
|---------|-----------------|
| Performance | Tracing, metrics, Web Vitals |
| Extensions | Loading, testing Chrome extensions |
| SSR | SPA crawling, pre-rendering |
| Multi-Browser | Firefox, custom browsers, remote |
| Debugging | Error handling, debug mode, screenshots |
| CI/CD | GitHub Actions, Docker, test frameworks |
| Architecture | CDP, connection modes, hierarchy |
| WebMCP | Model Context Protocol integration |
| Optimization | Pooling, resource blocking, memory |
| Patterns | Retry, queue, PDF reports, visual testing |

---

**← Previous** [Intermediate (02-intermediate)](../02-intermediate/README.md)
