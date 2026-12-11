[English](README.md) | [简体中文](README.zh-CN.md)

# TdxQuant Skill — Tongdaxin Quantitative Trading Assistant

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude](https://img.shields.io/badge/Claude-Skill-green.svg)](https://claude.ai)
[![Python](https://img.shields.io/badge/Python-3.7+-yellow.svg)](https://www.python.org)

> A Claude AI skill for Tongdaxin's TdxQuant platform, covering data access through strategy execution.

## 📖 Introduction

This skill packages a TdxQuant usage guide for Claude AI. It helps with A-share market data, quantitative-strategy development, candlestick analysis, and technical indicators when installed and selected by the host. Activation depends on the host and its skill rules; a relevant question alone is not proof that the skill loaded or that the SDK connected.

### ✨ Core features

- 📊 **API guide:** covers 15 core TdxQuant modules.
- 🚀 **Strategy examples:** five examples covering practical workflows.
- 🇨🇳 **Chinese reference:** `SKILL.md` and the original code comments are Chinese; this README supplies complete English installation and usage instructions.
- 💡 **Best practices:** data access, performance, and error handling.
- 🎯 **Skill matching:** declares relevant A-share and TdxQuant tasks for the host to match.

This repository supplies documentation and examples, not the TdxQuant SDK, a Tongdaxin terminal, an account, or market-data rights. Available methods and trading permissions depend on your installed vendor version and entitlements. This documentation update did not connect to an account or verify live trading.

## 🎯 Use cases

The skill declares the following topics for use in Claude:

- A-share market data: real-time quotes, historical candles, financial data.
- Tongdaxin platform questions.
- Quantitative-strategy development.
- Candlestick analysis and technical indicators.
- Live quote subscriptions and monitoring.
- Stock-screening strategies.
- Backtesting frameworks.
- Financial-data queries.
- Trading API calls.
- Custom sector/block management.
- Convertible bonds, ETFs, and IPO subscription information.

## 📚 Contents

### 1. Quick start

This example initializes the SDK, requests the latest 30 daily records for Ping An Bank, prints the result, and closes the connection. The original Chinese comments and API identifiers are retained in SDK examples.

```python
from tqcenter import tq

# 初始化连接（所有策略必须调用）
tq.initialize(__file__)

# 获取平安银行最近30天日线数据
data = tq.get_market_data(
    stock_list=['000001.SZ'],
    period='1d',
    count=30,
    field_list=['Open', 'High', 'Low', 'Close', 'Volume']
)

print(data)
tq.close()
```

### 2. Core API modules — 15 modules

| Module | Purpose | Main APIs |
|------|------|----------|
| **Initialization** | Connection management | `tq.initialize()`, `tq.close()` |
| **Market data** | Candles, snapshots, adjustments | `get_market_data()`, `get_full_tick()` |
| **Live subscriptions** | Quote updates | `subscribe_hq()`, `unsubscribe_hq()` |
| **Sector lists** | Sectors and constituents | `get_sector_list()`, `get_stock_list_in_sector()` |
| **Financial data** | Guide to 200+ financial fields | `get_financial()`, `get_profitability()`, etc. |
| **Trading calendar** | Trading-day queries | `get_trading_calendar()`, `get_trading_dates()` |
| **Alerts and messages** | Warnings and message delivery | `send_warn()`, `send_message()` |
| **Custom sectors** | Sector management | `create_sector()`, `send_user_block()` |
| **Cache refresh** | Data updates | `refresh_cache()`, `refresh_kline()` |
| **Special information** | Convertible bonds, ETFs, IPOs | `get_cb_info()`, `get_ipo_info()` |
| **Trading** | Orders, cancellation, queries | `order_stock()`, `cancel_order_stock()` |
| **Data tools** | Processing and formulas | `price_df()`, `formula_zb()` |
| **Constants** | Markets, periods, order types | Market codes, period parameters, etc. |
| **Quantitative introduction** | Five-step trading workflow | From an idea to live execution |
| **Strategy examples** | Five examples | Screening, alerts, backtesting, monitoring, financial data |

### 3. Strategy examples

#### 📈 Consecutive-rise screening

Select stocks from a sector that rose for N consecutive days and add them to a custom sector.

#### 📊 Moving-average crossover alerts

Compute moving-average crossovers and send buy/sell alerts.

#### 💰 Financial-metric screening

Screen using ROE, debt ratios, growth rates, and other metrics.

#### ⚡ Live percentage-gain monitoring

Subscribe to a sector's stocks and send alerts when percentage gains cross a threshold.

#### 📉 Technical-indicator backtesting

Use VectorBT to backtest a moving-average strategy and generate a report.

## 🛠️ Installation and use

### Method 1: Claude Code users — recommended

1. **Clone this repository.**

   ```bash
   git clone https://github.com/Alervery/TdxQuant_skill.git
   ```

2. **Copy it to the skill directory.** Run from the parent directory containing the clone:

   ```bash
   cp -r TdxQuant_skill ~/.claude/skills/tdxquant
   ```

3. **Restart Claude Code** so the host can load the skill.

### Method 2: manual installation

1. Download `SKILL.md`.
2. Place it at `~/.claude/skills/tdxquant/SKILL.md`.
3. Restart Claude Code.

The commands above use shell syntax. On Windows, copy the directory/file to the equivalent path under your own user profile using PowerShell or File Explorer.

### Check the installation

Ask Claude:

> Use TdxQuant to get Ping An Bank's stock prices for the last 30 days.

A matching answer can help confirm skill availability. Separately check the host's loaded skills and run a read-only SDK example in your own environment. Generated code alone does not prove a connection worked.

### Configure the SDK, update, or remove

Skill installation does not install the SDK. Use a Tongdaxin terminal with the TQ plugin enabled and the vendor-supported Python environment that provides `tqcenter`. Download the historical data needed for your query. Run examples as script files so `tq.initialize(__file__)` receives a real file path. `SKILL.md` contains the longer Chinese API reference; the initialization, quote, subscription, and financial examples below are explained here in English.

There is no application build step for this documentation repository. To update, pull the repository's latest changes and copy the updated skill into your host's skill directory, keeping personal credentials and local notes separate. Restart the host. To remove the skill, remove its installed directory; the Tongdaxin terminal and SDK remain separate.

## 📖 Usage examples

### Example 1: historical stock data

Requests 2024 daily data for two stocks, using front-adjusted prices and filled data, then closes the connection.

```python
from tqcenter import tq

tq.initialize(__file__)

# 获取多只股票的历史K线
data = tq.get_market_data(
    stock_list=['600519.SH', '000001.SZ'],
    period='1d',
    start_time='20240101',
    end_time='20241231',
    field_list=['Open', 'High', 'Low', 'Close', 'Volume'],
    dividend_type='front',
    fill_data=True
)

tq.close()
```

### Example 2: live monitoring and alerts

Parses callback JSON, compares the latest price with the previous close, and sends an alert when the gain exceeds 5%. The Chinese alert text is example content. Subscription/process lifetime must be managed in your own script and SDK environment.

```python
import json
from tqcenter import tq

def price_callback(data_str):
    quote = json.loads(data_str)
    code = quote.get('Code')
    latest = float(quote['Now'])
    pre_close = float(quote['LastClose'])

    rise_rate = ((latest - pre_close) / pre_close) * 100
    if rise_rate > 5:
        # 发送预警
        tq.send_warn(
            stock_list=[code],
            price_list=[str(latest)],
            reason_list=[f'涨幅突破{rise_rate:.2f}%'],
            count=1
        )

tq.initialize(__file__)
tq.subscribe_hq(['600519.SH'], callback=price_callback)
```

### Example 3: financial screening

Gets the market-code `23` stock list and financial data, selects ROE above 15% and debt/assets below 60%, and writes the results to the custom sector `QUALITY`. `优质股` is its example display name. This changes a local custom sector; it does not place orders.

```python
from tqcenter import tq

tq.initialize(__file__)

# 获取沪深300成分股
stock_list = tq.get_stock_list(market='23')

# 获取财务数据
financial = tq.get_financial(
    stock_list=stock_list,
    start_time='20230101',
    end_time='20241231'
)

# 筛选：ROE>15%，负债率<60%
filtered = []
for stock in stock_list:
    if stock in financial:
        roe = float(financial[stock][-1].get('ROE', 0))
        debt = float(financial[stock][-1].get('DebtToAssetRatio', 100))
        if roe > 15 and debt < 60:
            filtered.append(stock)

# 创建自定义板块
tq.create_sector('QUALITY', '优质股')
tq.send_user_block('QUALITY', filtered)

tq.close()
```

## 🔧 Requirements

- **Python:** 3.7+ as documented by this guide; use the version supported by your installed SDK.
- **Tongdaxin terminal:** a version supporting the TQ plugin.
- **Operating system:** Windows.
- **Claude Code:** a version with local skill support.

## 📚 Full documentation

The Chinese `SKILL.md` covers:

- **Platform overview:** TdxQuant capabilities.
- **Environment setup:** installation and configuration.
- **API reference:** function descriptions.
- **Examples:** strategy code.
- **Best practices:** performance and error handling.
- **Common questions:** FAQ and code lookup.

Read `SKILL.md` for that extended reference. Coverage describes the documentation, not a guarantee that every API works in every provider version.

## 🤝 Contributing

Issues and pull requests are welcome.

### Workflow

1. Fork this repository.
2. Create a feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push the branch (`git push origin feature/AmazingFeature`).
5. Open a pull request.

### Suggested contributions

- 🐛 Bug fixes.
- ✨ Strategy examples.
- 📖 Documentation improvements.
- 🌐 Translations.
- ⚡ Performance improvements.

## 📜 License

Repository materials use MIT; see [LICENSE](LICENSE). This does not grant a license to third-party SDKs, terminal software, market data, or trading services.

## 🙏 Acknowledgments

- [TdxQuant documentation](https://github.com/xxx111ooo/TdxQuant_Docs) — reference for the Tongdaxin quantitative platform. This repository organizes a skill/guide; it does not claim to implement the platform or SDK.
- [Claude Code](https://claude.ai/code) — Claude AI coding assistant.
- All contributors and users.

## 📞 Contact

- **Issues:** [GitHub Issues](https://github.com/Alervery/TdxQuant_skill/issues).
- **Discussions:** not enabled for this repository; use Issues for questions.

## 🌟 Star History

If this project helps you, a star is appreciated. ⭐️

---

<div align="center">

**Made with ❤️ for Chinese Quantitative Traders**

[⬆ Back to top](#tdxquant-skill--tongdaxin-quantitative-trading-assistant)

</div>
