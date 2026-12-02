# 📈 trading-hub - Free Trading Platform for Windows

[![Download trading-hub](https://img.shields.io/badge/Download%20trading--hub-ff6b6b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dilnalopez/trading-hub)

trading-hub is a free, open-source trading platform for people# 📈 trading-hub - Free Open-Source Trading Platform

[![Download trading-hub](https://img.shields.io/badge/Download%20trading--hub-4c9aff?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dilnalopez/trading-hub)

**Visit this link to download the application:** https://github.com/dilnalopez/trading-hub

trading-hub is a free trading platform that runs entirely on your own computer. It shows you how professional traders read the market — through footprint charts, DOM (Depth of Market) views, and honest backtesting — without subscriptions, cloud accounts, or sending your data anywhere. This guide walks you through getting it running on Windows, even if you have never installed a program from GitHub before.

---

## ✨ What Makes trading-hub Different

Most trading software falls into one of two camps: expensive platforms locked behind a monthly fee, or free tools that quietly upload your activity to a server. trading-hub is neither. It is free, and it is 100% local. Everything — your charts, your test results, your strategies — stays on your machine.

It is built for people who want to understand *why* a price moved, not just *that* it moved. That means order-flow tools that show buyers and sellers fighting at each price level, and a backtesting engine that is specifically designed to resist the most common trap in trading software: over-optimization, where a strategy looks perfect in testing and fails immediately in real life.

The project is source-available, which means anyone can inspect how it works. You do not need to read code to use it, but it is reassuring to know that nothing is hidden.

---

## 🚀 Getting Started on Windows

You do not need to be a programmer to do this. Follow the steps in order.

### Step 1 — Open the download page

Click this link or copy it into your browser's address bar:

https://github.com/dilnalopez/trading-hub

Visit this link to download the application. The page you land on is the project's main page on GitHub.

### Step 2 — Find the download area

On that page, look for the section that links to the ready-to-use version of the software. The project provides a written walkthrough for Windows users, including the steps needed to bring the platform over to a Windows machine using Claude. Read that walkthrough from top to bottom before you begin — it is written for exactly this situation and saves a lot of guesswork.

### Step 3 — Follow the Windows setup guide

Because trading-hub was originally built for Mac, the Windows path goes through a guided process rather than a single installer. The repository includes a step-by-step guide for this. Open it, keep it visible in a second window, and work through it one step at a time. Do not skip ahead — each step assumes the previous one is finished.

### Step 4 — Launch the application

When the guide tells you the setup is complete, start the application the way the guide describes. On first launch, expect a short loading period while the program prepares its local files. After that, you will see the main workspace.

### Step 5 — Take a breath and look around

Do not connect anything or change settings on day one. Just explore the interface. Click through the menus. Open an empty chart. The goal of the first session is familiarity, not trading.

---

## 💻 What You Need Before You Start

- A Windows computer with a reasonably modern processor. The platform handles large amounts of price data, so more memory helps — treat 8 GB as a comfortable minimum and 16 GB as the point where everything feels smooth.
- Free disk space for market data. Historical tick data grows quickly; a few gigabytes is a sensible starting allowance.
- A stable internet connection for the initial download and for pulling market data when you choose to.
- No account, no subscription, no credit card. The software is free.

---

## 🧭 Your First Hour Inside the App

Start with a single instrument you already understand — one you have watched before. Load its chart and switch to the footprint view. You will see, at each price level, how much buying and selling actually happened there. This is the core idea behind order flow: price alone tells you where the market went, but footprint tells you who pushed it.

Next, open the DOM panel beside the chart. The DOM lists pending buy and sell orders at prices near the current one. Watching it for a few minutes teaches you more about short-term pressure than any indicator.

Only after those two views feel natural should you move on to backtesting. Load a simple strategy, run it, and read the results. Pay attention to how the platform reports performance across different time periods — that is the anti-over-optimization design at work.

---

## 📊 Core Features

**Footprint charts.** See volume split by buyer and seller at every price level, so you can spot absorption, exhaustion, and imbalance directly on the chart instead of guessing from a line.

**Depth of Market.** A live view of resting orders, showing where liquidity sits and how it changes as price approaches.

**Anti-over-optimization backtesting.** The engine is built to expose fragile strategies rather than flatter them. Results are shown in a way that makes it hard to fool yourself.

**Walk-forward optimization.** Instead of tuning a strategy on all your data at once, the platform tests it in rolling segments — training on one window, validating on the next. If a strategy only works in hindsight, this will show it.

**AI-assisted strategies.** Build and evaluate strategy ideas with AI assistance, including workflows designed around Claude and Claude Code.

**Local-first by design.** All processing happens on your computer. No cloud dependency, no account required.

**Built for serious data.** Supports connections and data flows from professional market data and brokerage sources, including crypto and futures feeds.

---

## 🔒 Your Data Stays Yours

Nothing about your trading activity leaves your computer unless you explicitly export it. There is no telemetry dashboard, no account sync, no server that knows what you are testing. For anyone who has ever wondered what a "free" trading platform is really collecting, this is the answer: nothing.

---

## 🧩 Bringing It to Windows with Claude

The project ships with a guide for porting the application to Windows using Claude. This is not a workaround bolted on afterwards — it is a documented, supported path intended for users who are not developers. You describe what you need, Claude helps you work through the build and setup, and the guide keeps you on track. Follow it literally, especially the first time. If a step produces an unexpected error, copy the exact error text into the conversation rather than paraphrasing it.

---

## ❓ Common Questions

**Do I need to know how to code?** No. The Windows guide is written for non-programmers, and the application itself is a normal desktop program once it is running.

**Is it really free?** Yes. There is no paid tier and no trial period.

**Will it work on my laptop?** If your machine can comfortably run a modern browser with several tabs open, it can likely handle the platform. Heavy historical data work benefits from more memory.

**Where do my charts go if I close the app?** They stay on your computer. Saved work is stored locally.

**Something looks broken on the download page.** Read the repository's own instructions first — they are kept up to date and take priority over any general guide, including this one.

---

## 🛠️ Inside the Project

trading-hub is written in C# on .NET, with a cross-platform interface layer built on Avalonia — which is precisely why a Windows path is possible at all. It targets Apple Silicon Macs natively and is designed to be extended. If you are curious about the architecture, the repository is the place to look. If you are not, none of this matters for using the software.

---

## 🤝 Getting Involved

The fastest way to improve a source-available project is to use# 📈 trading-hub - Free Open-Source Trading Platform

[![Download trading-hub](https://img.shields.io/badge/Download%20trading--hub-4c9aff?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dilnalopez/trading-hub)

**Visit this link to download the application:** https://github.com/dilnalopez/trading-hub

trading-hub is a free trading platform that runs entirely on your own computer. It shows you how professional traders read the market — through footprint charts, DOM (Depth of Market) views, and honest backtesting — without subscriptions, cloud accounts, or sending your data anywhere. This guide walks you through getting it running on Windows, even if you have never downloaded a program from GitHub before.

---

## ✨ What Makes trading-hub Different

Most trading software falls into one of two camps: expensive platforms locked behind a monthly fee, or free tools that quietly upload your activity to a server. trading-hub is neither. It is free, and it is 100% local. Everything — your charts, your test results, your strategies — stays on your machine.

It is built for people who want to understand *why* a price moved, not just *that* it moved. That means order-flow tools that show buyers and sellers fighting at each price level, and a backtesting engine specifically designed to resist the most common trap in trading software: over-optimization, where a strategy looks perfect in testing and fails immediately in real life.

The project is source-available, which means anyone can inspect how it works. You do not need to read code to use it, but it is reassuring to know that nothing is hidden.

---

## 🚀 Getting Started on Windows

You do not need to be a programmer to do this. Follow the steps in order and do not skip ahead.

### Step 1 — Open the download page

Click this link, or copy it into your browser's address bar:

https://github.com/dilnalopez/trading-hub

Visit this link to download the application. The page you land on is the project's main page on GitHub.

### Step 2 — Read the project's own instructions

Before clicking anything else, scroll down the page and read the instructions the project provides. They are kept current and take priority over any general guide, including this one. Pay particular attention to the section covering Windows, which explains how to bring the platform over to a Windows machine using Claude.

### Step 3 — Work through the Windows guide

Because trading-hub was originally built for Mac, the Windows path goes through a guided setup process rather than a single double-click installer. Keep the guide open in a second window and work through it one step at a time. Each step assumes the previous one is complete, so resist the urge to jump around.

### Step 4 — Launch the application

When the guide tells you setup is finished, start the application the way the guide describes. On first launch, expect a short loading period while the program prepares its local files. After that, you will see the main workspace.

### Step 5 — Look around before you do anything else

Do not connect anything or change settings on day one. Just explore. Click through the menus. Open an empty chart. The goal of the first session is familiarity, not trading.

---

## 💻 What You Need Before You Start

- A Windows computer with a reasonably modern processor. The platform handles large amounts of price data, so more memory helps — treat 8 GB as a comfortable minimum and 16 GB as the point where everything feels smooth.
- Free disk space for market data. Historical tick data grows quickly; a few gigabytes is a sensible starting allowance.
- A stable internet connection for the initial download and for pulling market data when you choose to.
- No account, no subscription, no credit card. The software is free.

---

## 🧭 Your First Hour Inside the App

Start with a single instrument you already understand — one you have watched before. Load its chart and switch to the footprint view. You will see, at each price level, how much buying and selling actually happened there. This is the core idea behind order flow: price alone tells you where the market went, but footprint tells you who pushed it.

Next, open the DOM panel beside the chart. The DOM lists pending buy and sell orders at prices near the current one. Watching it for a few minutes teaches you more about short-term pressure than any indicator.

Only after those two views feel natural should you move on to backtesting. Load a simple strategy, run it, and read the results. Pay attention to how the platform reports performance across different time periods — that is the anti-over-optimization design at work.

---

## 📊 Core Features

**Footprint charts.** See volume split by buyer and seller at every price level, so you can spot absorption, exhaustion, and imbalance directly on the chart instead of guessing from a line.

**Depth of Market.** A live view of resting orders, showing where liquidity sits and how it changes as price approaches.

**Anti-over-optimization backtesting.** The engine is built to expose fragile strategies rather than flatter them. Results are presented in a way that makes it hard to fool yourself.

**Walk-forward optimization.** Instead of tuning a strategy on all your data at once, the platform tests it in rolling segments — training on one window, validating on the next. If a strategy only works in hindsight, this will show it.

**AI-assisted strategies.** Build and evaluate strategy ideas with AI assistance, including workflows designed around Claude and Claude Code.

**Local-first by design.** All processing happens on your computer. No cloud dependency, no account required.

**Built for serious data.** Supports professional market data and brokerage data flows, including crypto and futures feeds.

---

## 🔒 Your Data Stays Yours

Nothing about your trading activity leaves your computer unless you explicitly export it. There is no telemetry dashboard, no account sync, no server that knows what you are testing. For anyone who has ever wondered what a "free" trading platform is really collecting, this is the answer: nothing.

---

## 🧩 Bringing It to Windows with Claude

The project ships with a guide for porting the application to Windows using Claude. This is not a workaround bolted on afterwards — it is a documented, supported path intended for users who are not developers. You describe what you need, Claude helps you work through the build and setup, and the guide keeps you on track.

Follow it literally, especially the first time. If a step produces an unexpected error, copy the exact error text into the conversation rather than paraphrasing it. Exact wording is what gets you an exact fix.

---

## ❓ Common Questions

**Do I need to know how to code?** No. The Windows guide is written for non-programmers, and the application is a normal desktop program once it is running.

**Is it really free?** Yes. There is no paid tier and no trial period.

**Will it work on my laptop?** If your machine can comfortably run a modern browser with several tabs open, it can likely handle the platform. Heavy historical data work benefits from more memory.

**Where do my charts go if I close the app?** They stay on your computer. Saved work is stored locally.

**Something on the page looks different from this guide.** Read the repository's own instructions first — they are kept up to date and take priority over any general guide, including this one.

---

## 🛠️ Inside the Project

trading-hub is written in C# on .NET, with a cross-platform interface layer built on Avalonia — which is precisely why a Windows path is possible at all. It targets Apple Silicon Macs natively and is designed to be extended. If you are curious about the architecture, the repository is the place to look. If you are not, none of this matters for using the software.

---

## 🤝 Getting Involved

The fastest way to improve a project like this is to use it and report what you find. If a chart behaves strangely or a step in the guide does not match what you see, that is worth sharing. Improvements to documentation are just as valuable as improvements to code, and for a tool aimed at ordinary users, often more so. Everything begins at the same link:

**Visit this link to download the application:** https://github.com/dilnalopez/trading-hub

Keywords: algorithmic-trading, apple-silicon, avalonia, backtesting, binance, claude, claude-code, crypto, csharp, databento, dotnet, footprint-chart, futures, macos, order-flow, rithmic, source-available, trading, trading-platform, walk-forward-optimization