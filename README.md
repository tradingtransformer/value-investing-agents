# Value Investing Agents

A **value investing agent** is an AI that studies a company the way an owner would. It doesn't ask what the price will do next week. It asks what the business is worth, what could go wrong, and whether today's price makes sense.

> **On iPhone?** Search **Charlie AI** in the App Store, or [open it here](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-value-investing-agents&mt=8). Charlie is our AI app that puts investing first.

## Trading agent or value investing agent?

| | Trading agent | Value investing agent |
|---|---|---|
| Main question | Where is the price going? | What is the business worth? |
| Looks ahead | Days to months | Years |
| Reads | Prices, volume, headlines | Reports, earnings calls, rivals |
| Good result | A well-timed trade | A good business at a fair price, or a clear "no" |
| Usual answer | Buy or sell | Most of the time, wait |

## Four tests a good agent should run

1. **The business.** Does it make money, and what stops a rival from copying it?
2. **The news.** Is there trouble that could really hurt it?
3. **What comes next.** Are sales and profit likely to grow?
4. **The price.** What are you paying for those future profits?

A company should have to pass **all four**. A total can hide a failure: a wonderful business at a silly price is still a bad buy.

## Open-source projects

Star counts were read on December 30, 2026.

| Project | Stars | What it does |
|---|---|---|
| [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | 17,591 | Research skills based on Buffett, Munger, Duan Yongping and Li Lu |
| [wangzhe3224/valueinvest](https://github.com/wangzhe3224/valueinvest) | 80 | A value investing library built for coding agents |
| [danielchu97/Value-Investing-Agent](https://github.com/danielchu97/Value-Investing-Agent) | 29 | Company analysis in the style of Graham and Buffett |
| [nicdun/value-investing-ai-agent](https://github.com/nicdun/value-investing-ai-agent) | 22 | Fundamental research using Alpha Vantage data |

We have not checked the results any of these projects report.

## Prompts you can copy

These work in most AI apps. Always ask for the date of the figures.

**Understand it**
```text
Explain how [company] makes money, as if I had to run it.
What would a rival need to take its customers?
```

**Argue against it**
```text
Make the strongest case against owning [company] for ten years.
Which one fact, if it changed, would prove the bulls wrong?
```

**Check the price**
```text
What yearly profit growth does today's price of [company] assume?
If growth is half of that, what is it worth in five years?
```

**Know when to stop**
```text
Is this outside what I understand? Tell me what I would have to learn first.
```

## Example: four companies, four tests

Charlie's scores from December 28, 2026, at the December 24 closing prices. Each test is out of 10.

| Company | Business | News | Next | Price | Total | Passed all four? |
|---|---|---|---|---|---|---|
| Microsoft | 9 | 8 | 7 | 8 | 80 | Yes |
| Costco | 9 | 8 | 7 | 4 | 70 | No |
| Palantir | 8 | 8 | 8 | 3 | 68 | No |
| Tesla | 4 | 4 | 4 | 2 | 35 | No |

Costco and Palantir show why the total isn't enough. Both are strong businesses, and both failed on price. More examples are in [investing-benchmark](https://github.com/tradingtransformer/investing-benchmark).

**Read next:** [Best value investing apps](https://www.tradingtransformer.com/blog/best-value-investing-apps.html) · [How to check a stock](https://www.tradingtransformer.com/blog/how-to-check-a-stock.html)

## Try Charlie on your iPhone

Search for **Charlie AI** in the App Store, or open it here:

**[Get Charlie AI on the App Store](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-value-investing-agents&mt=8)**

Then ask about a company you already know. You'll see how it makes money, what could go wrong, and whether the price makes sense. No sign-in needed.

## Who wrote this

We are TradingTransformer Technologies. It began with an idea in New York City in 2019, and we started by scaling transformers on trading. Now we are scaling RSI (recursive self-improvement, AI that helps improve itself) on trading and investing. To us, they are two sides of the same coin: trading is about the price, investing is about the business, and good decisions need both.

We make [Charlie](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-value-investing-agents&mt=8), an iPhone AI app that puts investing first. You ask about a company, and Charlie gives you the case for it, the case against it, and a score out of 100 with the reasons. So we have a side, and we have tried to be fair to everyone else on this page. Nobody paid to be here.

Found a mistake, or a project we should add? Please open an issue.

*For education, not financial advice. Investing involves risk, and AI can make mistakes.*

**More from us:** [Vibe trading](https://github.com/tradingtransformer/vibe-trading-guide) · [Trading agents](https://github.com/tradingtransformer/trading-agents-guide) · [Investing benchmark](https://github.com/tradingtransformer/investing-benchmark) · [Trading benchmark](https://github.com/tradingtransformer/trading-benchmark) · [AI stocks 2027](https://github.com/tradingtransformer/ai-stocks-2027) · [Cybersecurity stocks 2027](https://github.com/tradingtransformer/cybersecurity-stocks-2027) · [Our blog](https://www.tradingtransformer.com/blog/)
