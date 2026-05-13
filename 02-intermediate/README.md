# 🟡 Intermediate - အလယ်အလတ်အဆင့်

> Puppeteer ရဲ့ core features များဖြစ်သော page interactions, selectors, screenshots, PDF generation နှင့် data extraction ကို လေ့လာပါသည်။

---

## 📖 Table of Contents

1. [Locators - Element Selection](#1-locators---element-selection)
2. [Custom Selectors](#2-custom-selectors)
3. [Page Interactions](#3-page-interactions)
4. [Screenshots နှင့် PDF](#4-screenshots-နင့-pdf)
5. [JavaScript Evaluation](#5-javascript-evaluation)
6. [Data Extraction](#6-data-extraction)
7. [Dialog Handling](#7-dialog-handling)
8. [Request Interception](#8-request-interception)
9. [Practice Projects](#9-practice-projects)

---

## 1. Locators - Element Selection

Locators သည် element ရွေးချယ်ပြီး interact လုပ်ရန် **recommended approach** ဖြစ်ပါသည်။ Element ကို DOM ထဲမှာ ရှာဖွေပြီး သင့်လျော်သော state ရောက်သည်အထိ automatically wait လုပ်ပေးပါသည်။

### Basic Locator Usage

```js
// Button ကို click လုပ်ခြင်း
await page.locator('button').click();

// Input field ကို fill လုပ်ခြင်း
await page.locator('input').fill('Hello World');

// Element ပေါ်မှာ hover လုပ်ခြင်း
await page.locator('div.menu').hover();

// Element ကို scroll လုပ်ခြင်း
await page.locator('div.content').scroll({
  scrollLeft: 10,
  scrollTop: 20,
});
```

### Locator Auto-Checks

Locators က အောက်ပါ conditions များကို action မလုပ်ခင် automatically check လုပ်ပေးပါသည်

- ✅ Element သည် viewport ထဲမှာ ရှိမရှိ
- ✅ Element သည် visible ဖြစ်မဖြစ်
- ✅ Element သည် enabled ဖြစ်မဖြစ်
- ✅ Element ရဲ့ bounding box သည် stable ဖြစ်မဖြစ် (animation frames ၂ ခုဆက်တိုက်)

### Waiting with Locators

```js
// Element visible ဖြစ်လာသည်အထိ စောင့်ပါ
await page.locator('.loading-spinner').wait();

// Timeout သတ်မှတ်ပါ
await page.locator('button').setTimeout(3000).click();
```

### Locator Filtering

```js
// Text content အပေါ် မူတည်၍ filter လုပ်ခြင်း
await page
  .locator('button')
  .filter(button => button.textContent === 'Submit')
  .click();

// Variable ထည့်သုံးခြင်း
const buttonName = 'Submit';
await page
  .locator('button')
  .filter(`button => button.textContent === ${JSON.stringify(buttonName)}`)
  .click();
```

### Locator Mapping

```js
// Element မှ value ထုတ်ယူခြင်း
const isEnabled = await page
  .locator('button')
  .map(button => !button.disabled)
  .wait();

// ElementHandle ရယူခြင်း
const buttonHandle = await page.locator('button').waitHandle();
await buttonHandle.click();
```

---

## 2. Custom Selectors

Puppeteer သည် CSS selector အပြင် custom selector syntax ကို support လုပ်ပါသည်။

### Selector Types

| Prefix | Example | Description |
|--------|---------|-------------|
| (none) | `'button'` | CSS selector (default) |
| `::-p-xpath` | `'::-p-xpath(//button)'` | XPath selector |
| `::-p-text` | `'::-p-text(Submit)'` | Text content selector |
| `::-p-aria` | `'::-p-aria(Search)'` | Accessibility label selector |

### Examples

```js
// XPath selector
await page.locator('::-p-xpath(//div[@class="content"])').click();

// Text selector
await page.locator('::-p-text(Submit)').click();

// Accessibility selector
await page.locator('::-p-aria(Search)').fill('puppeteer');

// Shadow DOM selector
await page.locator('::-p-shadow(>>> .inner)').click();
```

### Legacy Selector Methods

```js
// Single element - page.$()
const element = await page.$('.my-class');

// Multiple elements - page.$$()
const elements = await page.$$('li');

// With evaluate - page.$$eval()
const texts = await page.$$eval('li', els => els.map(el => el.textContent));
```

---

## 3. Page Interactions

### Keyboard Input

```js
// Key press
await page.keyboard.press('Enter');
await page.keyboard.press('Tab');

// Type text
await page.keyboard.type('Hello World', { delay: 100 });

// Key combinations
await page.keyboard.down('Control');
await page.keyboard.press('a');
await page.keyboard.up('Control');
```

### Mouse Actions

```js
// Click at coordinates
await page.mouse.click(100, 200);

// Double click
await page.mouse.click(100, 200, { button: 'left', clickCount: 2 });

// Drag and drop
await page.mouse.move(100, 200);
await page.mouse.down();
await page.mouse.move(300, 400, { steps: 10 });
await page.mouse.up();
```

### Touch Screen

```js
// Tap at coordinates
await page.touchscreen.tap(100, 200);
```

### Form Interactions

```js
// Select dropdown
await page.select('select#country', 'US');

// Checkbox
await page.click('input[type="checkbox"]');

// File upload
const input = await page.$('input[type="file"]');
await input.uploadFile('./file.pdf');

// Type into input with delay
await page.type('#search', 'puppeteer', { delay: 50 });
```

---

## 4. Screenshots နှင့် PDF

### Screenshot Options

```js
// Full page screenshot
await page.screenshot({
  path: 'full-page.png',
  fullPage: true,
});

// Clipped screenshot
await page.screenshot({
  path: 'clipped.png',
  clip: { x: 0, y: 0, width: 800, height: 600 },
});

// JPEG with quality
await page.screenshot({
  path: 'screenshot.jpg',
  type: 'jpeg',
  quality: 80,
});

// Base64 encoding
const screenshot = await page.screenshot({ encoding: 'base64' });

// Element screenshot
const element = await page.$('.my-element');
await element.screenshot({ path: 'element.png' });
```

### PDF Generation

```js
// Basic PDF
await page.pdf({ path: 'page.pdf' });

// Custom options
await page.pdf({
  path: 'page.pdf',
  format: 'A4',
  margin: { top: '20mm', right: '20mm', bottom: '20mm', left: '20mm' },
  printBackground: true,
  displayHeaderFooter: true,
  headerTemplate: '<div style="font-size:10px">Page <span class="pageNumber"></span></div>',
  footerTemplate: '<div style="font-size:10px"><span class="date"></span></div>',
});
```

> ⚠️ PDF generation သည် Chrome မှာပဲ support ပါသည်။ Headless mode မှာပဲ အလုပ်လုပ်ပါသည်။

---

## 5. JavaScript Evaluation

### page.evaluate()

```js
// Simple evaluation
const title = await page.evaluate(() => document.title);

// With arguments
const text = await page.evaluate(
  (selector) => document.querySelector(selector).textContent,
  'h1'
);

// Complex evaluation
const data = await page.evaluate(() => {
  return {
    url: window.location.href,
    title: document.title,
    links: Array.from(document.querySelectorAll('a')).map(a => a.href),
  };
});
```

### page.evaluateHandle()

```js
// DOM node reference ရယူခြင်း
const bodyHandle = await page.evaluateHandle(() => document.body);
console.log(await bodyHandle.jsonValue());
await bodyHandle.dispose();
```

### Expose Function

```js
// Node.js function ကို browser context ထဲမှာ ခေါ်သုံးနိုင်အောင် လုပ်ခြင်း
await page.exposeFunction('nodeCallback', (msg) => {
  console.log('From browser:', msg);
});

// Browser ထဲကနေ call ခြင်း
await page.evaluate(() => {
  window.nodeCallback('Hello from browser!');
});
```

---

## 6. Data Extraction

### Extract Text

```js
// Single element text
const heading = await page.$eval('h1', el => el.textContent);

// Multiple elements text
const items = await page.$$eval('li', elements =>
  elements.map(el => ({
    text: el.textContent.trim(),
    href: el.querySelector('a')?.href || '',
  }))
);
```

### Extract Attributes

```js
const links = await page.$$eval('a', anchors =>
  anchors.map(a => ({
    text: a.textContent.trim(),
    href: a.href,
    target: a.target,
  }))
);
```

### Extract Table Data

```js
const tableData = await page.$$eval('table tr', rows =>
  rows.map(row =>
    Array.from(row.querySelectorAll('td, th')).map(cell => cell.textContent.trim())
  )
);
```

### Extract with JSON

```js
// JSON-LD structured data
const jsonLd = await page.evaluate(() => {
  const script = document.querySelector('script[type="application/ld+json"]');
  return script ? JSON.parse(script.textContent) : null;
});
```

---

## 7. Dialog Handling

```js
// Dialog event listener
page.on('dialog', async (dialog) => {
  console.log(`Dialog type: ${dialog.type()}`);
  console.log(`Dialog message: ${dialog.message()}`);
  await dialog.accept(); // or dialog.dismiss()
});

// Trigger dialog
await page.evaluate(() => alert('Hello!'));
```

### Dialog Types

| Type | Method |
|------|--------|
| `alert` | `dialog.accept()` |
| `confirm` | `dialog.accept()` or `dialog.dismiss()` |
| `prompt` | `dialog.accept('input text')` or `dialog.dismiss()` |
| `beforeunload` | `dialog.accept()` |

---

## 8. Request Interception

```js
// Enable request interception
await page.setRequestInterception(true);

page.on('request', (request) => {
  // Block images
  if (request.resourceType() === 'image') {
    request.abort();
  } else {
    request.continue();
  }
});

// Modify request headers
page.on('request', (request) => {
  const headers = Object.assign({}, request.headers(), {
    'Custom-Header': 'value',
  });
  request.continue({ headers });
});
```

### Response Monitoring

```js
page.on('response', async (response) => {
  const url = response.url();
  const status = response.status();
  console.log(`${status}: ${url}`);
});

// Wait for specific response
const response = await page.waitForResponse(
  response => response.url().includes('/api/data')
);
const data = await response.json();
```

---

## 9. Practice Projects

### Project 1: Web Scraper

```js
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto('https://news.ycombinator.com');

const articles = await page.$$eval('.titleline > a', links =>
  links.map(link => ({
    title: link.textContent,
    url: link.href,
  }))
);

console.log(JSON.stringify(articles, null, 2));
await browser.close();
```

### Project 2: Form Automation

```js
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch({ headless: false });
const page = await browser.newPage();
await page.goto('https://example.com/login');

await page.locator('#username').fill('myuser');
await page.locator('#password').fill('mypass');
await page.locator('button[type="submit"]').click();

await page.waitForNavigation();
console.log('Logged in! Current URL:', page.url());
await browser.close();
```

### Project 3: Screenshot Service

```js
import puppeteer from 'puppeteer';
import { writeFile } from 'fs/promises';

async function captureWebsite(url, outputPath) {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  await page.setViewport({ width: 1440, height: 900 });
  await page.goto(url, { waitUntil: 'networkidle0' });
  const screenshot = await page.screenshot({ fullPage: true, type: 'png' });
  await writeFile(outputPath, screenshot);
  await browser.close();
  console.log(`Screenshot saved to ${outputPath}`);
}

await captureWebsite('https://github.com', 'github.png');
```

---

## 📝 Summary

| Concept | What You Learned |
|---------|-----------------|
| Locators | Modern element selection with auto-wait |
| Custom Selectors | XPath, Text, Aria, Shadow DOM |
| Interactions | Keyboard, Mouse, Touch, Forms |
| Screenshots/PDF | Full page, clipped, element capture |
| Evaluation | `evaluate()`, `evaluateHandle()`, `exposeFunction` |
| Data Extraction | Text, attributes, tables, JSON |
| Dialogs | Alert, confirm, prompt handling |
| Interception | Request/response modification |

---

**← Previous** [Beginner (01-beginner)](../01-beginner/README.md) | **Next →** [Advanced (03-advanced)](../03-advanced/README.md)
