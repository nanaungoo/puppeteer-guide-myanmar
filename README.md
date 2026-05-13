# 🎭 Puppeteer Learning Path

> **Puppeteer** သည် Chrome နှင့် Firefox browser များကို control လုပ်ရန် high-level API ပေးထားသော JavaScript library ဖြစ်ပါသည်။
> DevTools Protocol နှင့် WebDriver BiDi ကို အသုံးပြု၍ browser automation, testing, scraping စသည်တို့ကို ဆောင်ရွက်နိုင်ပါသည်။

---

## 📚 Learning Path Structure

| Level | Section | Description |
|-------|---------|-------------|
| 🟢 | [Beginner](./01-beginner/README.md) | Installation, basic concepts, first script |
| 🟡 | [Intermediate](./02-intermediate/README.md) | Page interactions, selectors, screenshots, PDF |
| 🔴 | [Advanced](./03-advanced/README.md) | Performance, extensions, SSR, CI/CD, architecture |

---

## 🛠 Prerequisites

- **Node.js** v18 သို့မဟုတ် နောက်ပိုင်း version
- **npm** သို့မဟုတ် **yarn**
- JavaScript နှင့် async/await အခြေခံ သိရှိထားရန်

---

## 🚀 Quick Start

```bash
npm i puppeteer
```

```js
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto('https://example.com');
await page.screenshot({ path: 'screenshot.png' });
await browser.close();
```

---

## 📖 Official Resources

- 🔗 GitHub: https://github.com/puppeteer/puppeteer
- 🔗 Documentation: https://pptr.dev
- 🔗 API Reference: https://pptr.dev/api
- 🔗 npm: https://www.npmjs.com/package/puppeteer

---

## License

This learning path is created for educational purposes based on the [Puppeteer](https://github.com/puppeteer/puppeteer) open-source project (Apache-2.0 License).
