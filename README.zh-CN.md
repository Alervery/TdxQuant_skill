[English](README.md) | [简体中文](README.zh-CN.md)

# TdxQuant 技能 - 通达信量化交易助手

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude](https://img.shields.io/badge/Claude-Skill-green.svg)](https://claude.ai)
[![Python](https://img.shields.io/badge/Python-3.7+-yellow.svg)](https://www.python.org)

> 完整的通达信 TdxQuant 量化交易平台 Claude AI 技能 - 涵盖从数据获取到策略执行的全流程指南

## 📖 简介

本技能为 Claude AI 整理通达信 TdxQuant 使用指南，适用于 A 股市场数据、量化策略、K 线分析和技术指标等任务。实际加载与选择由宿主及其技能规则决定；提出相关问题不等于技能已加载或 SDK 已连接。

### ✨ 核心特性

- 📊 **全面的 API 覆盖** - 涵盖所有 15 个 TdxQuant 核心模块
- 🚀 **实战策略示例** - 5 个完整的量化交易策略代码
- 🇨🇳 **中文参考与双语入口** - SKILL.md 和原有示例注释为中文，README 提供完整中英文安装与使用说明
- 💡 **最佳实践指导** - 数据获取、性能优化、错误处理技巧
- 🎯 **技能匹配** - 向宿主声明相关 A 股及 TdxQuant 任务，由宿主匹配使用

本仓库提供文档和示例，不附 TdxQuant SDK、通达信终端、账户或行情数据授权。方法可用性与交易权限取决于使用者安装的供应商版本及授权。本次文档更新没有连接真实账户或验收实盘交易。

## 🎯 适用场景

技能向 Claude 宿主声明以下适用主题：

- 获取 A 股市场数据（实时行情、历史 K 线、财务数据）
- 通达信平台使用问题
- 量化交易策略开发
- K 线分析、技术指标计算
- 实时行情订阅与监控
- 股票选股策略
- 回测框架搭建
- 财务数据查询
- 交易接口调用
- 自定义板块管理
- 可转债、ETF、新股申购信息

## 📚 内容概览

### 1. 快速开始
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

### 2. 核心 API 模块（15 个完整模块）

| 模块 | 功能 | 主要 API |
|------|------|----------|
| **初始化** | 连接管理 | `tq.initialize()`, `tq.close()` |
| **行情数据** | K线、快照、除权 | `get_market_data()`, `get_full_tick()` |
| **实时订阅** | 行情推送 | `subscribe_hq()`, `unsubscribe_hq()` |
| **板块列表** | 板块、成分股查询 | `get_sector_list()`, `get_stock_list_in_sector()` |
| **财务数据** | 200+ 财务字段 | `get_financial()`, `get_profitability()` 等 |
| **交易日历** | 交易日查询 | `get_trading_calendar()`, `get_trading_dates()` |
| **消息预警** | 预警、消息推送 | `send_warn()`, `send_message()` |
| **自定义板块** | 板块管理 | `create_sector()`, `send_user_block()` |
| **缓存刷新** | 数据更新 | `refresh_cache()`, `refresh_kline()` |
| **特殊信息** | 可转债、ETF、IPO | `get_cb_info()`, `get_ipo_info()` |
| **交易接口** | 下单、撤单、查询 | `order_stock()`, `cancel_order_stock()` |
| **数据工具** | 数据处理、公式 | `price_df()`, `formula_zb()` |
| **常量定义** | 市场、周期、订单类型 | 市场代码、周期参数等 |
| **量化入门** | 5步交易流程 | 从想法到实盘 |
| **策略示例** | 5个完整策略 | 选股、预警、回测、监控、财务 |

### 3. 实战策略示例

#### 📈 连续上涨选股策略
从板块中筛选连续上涨 N 天的股票并添加到自定义板块

#### 📊 均线金叉预警策略
计算均线交叉信号并发送买卖预警

#### 💰 财务指标选股策略
基于 ROE、负债率、增长率等指标筛选优质股票

#### ⚡ 实时涨幅监控策略
订阅板块股票，实时监控涨幅突破并发送预警

#### 📉 技术指标回测策略
使用 VectorBT 进行均线策略回测并生成报告

## 🛠️ 安装使用

### 方式 1：Claude Code 用户（推荐）

1. **克隆本仓库**
   ```bash
   git clone https://github.com/Alervery/TdxQuant_skill.git
   ```

2. **复制到技能目录**
   ```bash
   cp -r TdxQuant_skill ~/.claude/skills/tdxquant
   ```

3. **重启 Claude Code** - 技能会自动加载

### 方式 2：手动安装

1. 下载 `SKILL.md` 文件
2. 放置到 `~/.claude/skills/tdxquant/SKILL.md`
3. 重启 Claude Code

### 验证安装

在 Claude 中询问：
> "帮我用 TdxQuant 获取平安银行最近 30 天的股价数据"

相关回答可用于辅助确认技能可用性。还应检查宿主已加载的技能，并在自己的环境运行只读 SDK 示例；生成代码本身不能证明连接成功。

上述安装命令使用 shell 语法；Windows 用户也可用 PowerShell 或文件资源管理器，将文件复制到自己用户目录下的对应位置。

### SDK 配置、升级与移除

安装技能不会安装 SDK。请使用支持 TQ 插件的通达信终端，开启插件，并使用供应商支持、能够导入 tqcenter 的 Python 环境。按查询需求下载历史数据。示例应保存为脚本后执行，确保 tq.initialize(__file__) 接收到实际文件路径。SKILL.md 提供较长的中文参考；英文 README 也说明了初始化、行情、订阅与财务示例。

此文档仓库没有应用构建步骤。升级时拉取仓库新版本，再复制更新后的技能到宿主目录，保留个人凭据及本地笔记，重启宿主。移除时删除已安装的技能目录；通达信终端与 SDK 独立保留。

## 📖 使用示例

### 示例 1：获取股票数据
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

### 示例 2：实时监控预警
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

### 示例 3：财务选股策略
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

## 🔧 系统要求

- **Python**: 本指南记录 3.7+，实际使用所安装 SDK 支持的版本
- **通达信终端**: 支持 TQ 插件版本
- **操作系统**: Windows
- **Claude Code**: 支持本地技能的版本

## 📚 完整文档

本技能包含以下完整文档：

- **平台介绍** - TdxQuant 功能特性
- **环境配置** - 安装和设置步骤
- **API 参考** - 所有函数的详细说明
- **实战示例** - 可直接运行的策略代码
- **最佳实践** - 性能优化和错误处理
- **常见问题** - FAQ 和代码速查表

查看 `SKILL.md` 获取扩展参考。上述覆盖范围描述文档内容，不保证每个供应商版本都能使用所有 API。

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

### 贡献方式

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 贡献内容建议

- 🐛 Bug 修复
- ✨ 新增策略示例
- 📖 文档改进
- 🌐 国际化翻译
- ⚡ 性能优化

## 📜 许可证

本仓库材料采用 MIT 许可证，详见 [LICENSE](LICENSE)。它不额外授予第三方 SDK、终端软件、行情数据或交易服务的权利。

## 🙏 致谢

- [TdxQuant 文档](https://github.com/xxx111ooo/TdxQuant_Docs) - 通达信量化平台的参考来源；本仓库整理技能与指南，不声称实现平台或 SDK
- [Claude Code](https://claude.ai/code) - Claude AI 代码助手
- 所有贡献者和使用者

## 📞 联系方式

- **Issues**: [GitHub Issues](https://github.com/Alervery/TdxQuant_skill/issues)
- **Discussions**: 本仓库尚未开启，请通过 Issues 提问

## 🌟 Star History

如果这个项目对您有帮助，请给一个 Star ⭐️

---

<div align="center">

**Made with ❤️ for Chinese Quantitative Traders**

[⬆ 返回顶部](#tdxquant-技能---通达信量化交易助手)

</div>
