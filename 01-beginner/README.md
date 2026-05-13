# 🟢 Beginner - အခြေခံအဆင့်

> Puppeteer ကို စတင်လေ့လာသူများအတွက် အခြေခံ concept များနှင့် installation မှ စတင်ပါသည်။

---

## 📖 Table of Contents

1. [Puppeteer ဆိုတာဘာလဲ](#1-puppeteer-ဆိုတာဘာလဲ)
2. [Installation နှင့် Setup](#2-installation-နင့-setup)
3. [ပထမဆုံး Script ရေးခြင်း](#3-ပထမဆုံး-script-ရေးခြင်း)
4. [Browser Launch Options](#4-browser-launch-options)
5. [Page Navigation](#5-page-navigation)
6. [Basic Waiting Strategies](#6-basic-waiting-strategies)
7. [Practice Exercises](#7-practice-exercises)

---

## 1. Puppeteer ဆိုတာဘာလဲ

Puppeteer သည် **Node.js library** တစ်ခုဖြစ်ပြီး Chrome သို့မဟုတ် Firefox browser ကို **programmatically** control လုပ်နိုင်ပါသည်။

### Key Concepts

| Term | Description |
|------|-------------|
| **Headless Mode** | Browser UI မပါဘဲ background မှာ run ခြင်း။ Default ဖြစ်ပါသည်။ |
| **Headful Mode** | Browser UI ပြပြီး run ခြင်း။ Debug လုပ်ရန် အသုံးဝင်ပါသည်။ |
| **DevTools Protocol** | Chrome ရဲ့ internal debugging protocol။ Puppeteer က ဒီ protocol ကတဆင့် browser ကို control လုပ်ပါသည်။ |
| **WebDriver BiDi** | Browser automation အတွက် standard protocol အသစ်။ |

### ဘာတွေလုပ်လို့ရလဲ

- ✅ Form submission အလိုအလျောက် လုပ်ခြင်း
- ✅ UI Testing (End-to-End Testing)
- ✅ Screenshot နှင့် PDF generation
- ✅ Web scraping / crawling
- ✅ Performance analysis
- ✅ Chrome Extension testing

---

## 2. Installation နှင့် Setup

### Option A: puppeteer (Chrome အလိုအလျောက် download)

```bash
mkdir puppeteer-project && cd puppeteer-project
npm init -y
npm i puppeteer
```

> Installation အတွင်း compatible Chrome version ကို automatic download လုပ်ပေးပါသည်။

### Option B: puppeteer-core (Chrome မပါ)

```bash
npm i puppeteer-core
```

> Browser ကိုယ်တိုင် install ထားပြီးသားရှိရင် ဒီ option ကို သုံးပါ။

### Project Structure

```
puppeteer-project/
├── node_modules/
├── package.json
├── index.js          ← သင့် script ရေးရန်
└── screenshots/      ← screenshot သိမ်းရန်
```

---

## 3. ပထမဆုံး Script ရေးခြင်း

### index.js

```js
import puppeteer from 'puppeteer';

// Browser ကို launch လုပ်ပါ
const browser = await puppeteer.launch();

// စာမျက်နှာအသစ်တစ်ခုဖွင့်ပါ
const page = await browser.newPage();

// URL သို့ navigate လုပ်ပါ
await page.goto('https://example.com');

// Page title ကိုယူပါ
const title = await page.title();
console.log('Page title:', title);

// Screenshot ရိုက်ပါ
await page.screenshot({ path: 'example.png' });

// Browser ကိုပိတ်ပါ
await browser.close();
```

### Run ရန်

```bash
node index.js
```

### package.json setup

```json
{
  "name": "puppeteer-project",
  "type": "module",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "puppeteer": "^25.0.0"
  }
}
```

> `"type": "module"` ထည့်ထားမှ `import` syntax သုံးနိုင်ပါသည်။

---

## 4. Browser Launch Options

```js
// Headful mode (browser UI ပြရန်)
const browser = await puppeteer.launch({
  headless: false,
});

// Custom viewport size
const browser = await puppeteer.launch({
  defaultViewport: { width: 1280, height: 720 },
});

// Specific executable path
import puppeteer from 'puppeteer-core';
const browser = await puppeteer.launch({
  executablePath: '/usr/bin/google-chrome',
  headless: true,
});

// Slow down actions (debugging အတွက်)
const browser = await puppeteer.launch({
  headless: false,
  slowMo: 250, // 250ms delay per action
});
```

### Common Launch Options

| Option | Type | Description |
|--------|------|-------------|
| `headless` | boolean | `'new'` or `true` = headless, `false` = headful |
| `slowMo` | number | Action delay (ms) - debug အတွက် |
| `defaultViewport` | object | Page viewport size |
| `executablePath` | string | Chrome executable path |
| `args` | string[] | Chrome launch arguments |

---

## 5. Page Navigation

```js
// Basic navigation
await page.goto('https://example.com');

// Wait until network idle
await page.goto('https://example.com', {
  waitUntil: 'networkidle0',
});

// Wait until DOMContentLoaded
await page.goto('https://example.com', {
  waitUntil: 'domcontentloaded',
});

// Navigation timeout
await page.goto('https://example.com', {
  timeout: 30000, // 30 seconds
});
```

### waitUntil Options

| Value | Description |
|-------|-------------|
| `'load'` | Page အပြည့်အစုံ load ပြီးသည်အထိ |
| `'domcontentloaded'` | DOM ပြီးသည်အထိ |
| `'networkidle0'` | Network requests 0 ခု ကျန်သည်အထိ |
| `'networkidle2'` | Network requests 2 ခု ကျန်သည်အထိ |

### Navigation Helper Methods

```js
// Back / Forward
await page.goBack();
await page.goForward();

// Reload
await page.reload();

// Current URL
console.log(page.url());
```

---

## 6. Basic Waiting Strategies

```js
// Wait for specific time (not recommended)
await new Promise(r => setTimeout(r, 2000));

// Wait for selector
await page.waitForSelector('.my-element');

// Wait for function
await page.waitForFunction(() => document.title === 'New Title');

// Wait for navigation
await page.waitForNavigation();
```

> ⚠️ `setTimeout` ကို avoid လုပ်ပါ။ Selector သို့မဟုတ် function-based waiting ကို သုံးပါ။

---

## 7. Practice Exercises

### Exercise 1: Screenshot Capture
```js
// Wikipedia main page ရဲ့ screenshot ရိုက်ပါ
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto('https://www.wikipedia.org');
await page.screenshot({ path: 'wikipedia.png', fullPage: true });
await browser.close();
console.log('Screenshot saved!');
```

### Exercise 2: Get Page Title
```js
// ကိုယ့် blog သို့မဟုတ် website ရဲ့ title ကိုယူပါ
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto('https://news.ycombinator.com');
const title = await page.title();
console.log('Title:', title);
await browser.close();
```

### Exercise 3: Extract Text Content
```js
// Page ရဲ့ heading text အားလုံးကို extract လုပ်ပါ
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto('https://example.com');

const headings = await page.$$eval('h1, h2, h3', elements =>
  elements.map(el => el.textContent)
);
console.log('Headings:', headings);
await browser.close();
```

---

## 📝 Summary

| Concept | What You Learned |
|---------|-----------------|
| Installation | `puppeteer` vs `puppeteer-core` |
| Launch | Headless vs Headful mode |
| Navigation | `goto()`, `waitUntil` options |
| Waiting | Selector-based, function-based |
| Output | Screenshot, text extraction |

---

**Next Level →** [Intermediate (02-intermediate)](../02-intermediate/README.md)
