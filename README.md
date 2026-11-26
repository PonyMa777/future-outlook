# 展望未来 · Future Outlook

**先建立对交易的认识，再搭建适应新市场结构的交易系统。**

这是 PonyMa777 的美股选股与交易研究起点：以跨板块公司清单为基础，研究更长交易时段如何改变信息消化、流动性、买卖价差和价格跳跃，再把经过检验的认识落实到交易系统。

## 四份可打印 PDF

每个板块一页 A4 横向；打印建议 100% / 实际大小。数据快照截至 **2026-11-24**，研究说明更新于 **2026-11-26**。

| 文件 | 内容 | 页数 |
|---|---|---:|
| [医疗 50](pdf/01_医疗50.pdf) | 医疗行业市值前 50 | 1 |
| [半导体 50](pdf/02_半导体50.pdf) | 半导体及设备材料前 50 | 1 |
| [科技巨头与网络安全](pdf/03_科技巨头与网络安全.pdf) | 科技重点 20；网络安全重点 23 | 2 |
| [能源、电力、国防、消费](pdf/04_能源电力国防消费.pdf) | 四个板块各 20 | 4 |

**所有价格统一为（开盘价 + 收盘价）÷ 2，美元计价。** 这是两个时点的算术平均，不是买卖报价中点、VWAP 或全天均价。采用同口径拆股调整开盘/收盘，不使用现金分红调整后的收盘价。

取价日期：2025-01-01、06-01、10-01、12-01；2026 年 1–11 月每月 1 日；另加 **2026-11-24**。休市顺延到下一个市场交易日；尚未上市标记 IPO。PDF 表头显示实际交易日。

美国主要交易所挂牌股票，包含外国公司 ADR / 美国挂牌普通股，不含 OTC。**尚未逐只核验 IBKR 合约及个人账户交易权限**，应作为候选股票池。市值排名是 2026-11-24 的各页范围内排名，不是历史日期排名；科技与网络安全为精选名单。当前名单回溯存在幸存者偏差，不能直接作为历史可投资组合回测。

[完整数据口径与来源](methodology.txt)

## 我的出发点

> 我想重新构建自己的交易系统，也重新建立对交易的认识。
> 顺序是先理解交易，再搭建系统。
> 第一步是选股。随后研究更长的交易时间会怎样影响买卖价差、消息与情绪的释放，以及价格曲线。

我的初步预期是：交易时间扩展后，部分时段的买卖价差可能比以往更大；新闻和情绪可能在更长时段内逐步反映，减少集中在传统开盘时释放的压力，部分跳空可能缩小，价格路径可能更连续。这些是**研究假设，不是已经证实的结论**。

## 12 月 6 日：已知安排与待验证之处

截至 2026-11-26，Nasdaq 公布的计划是 **2026-12-06（周日）美东时间 21:00** 启动新增隔夜交易时段。23/5 指工作周内延长交易，**不是 24/7 无间断交易**。官方说明保留传统 09:30–16:00 核心交易时段及开收盘竞价，并安排每日维护间隔；周末、节假日和停牌仍可能造成价格不连续。

11 月 20 日技术通知列明新增隔夜时段 **21:00–03:55 ET**，03:55 撤销所有未成交订单，后续交易需要重新提交；细节以交易所后续通知、监管进度和券商实际支持为准。延长交易所开放时间不等于每个 IBKR 账户、每种证券和订单类型自动获得相同支持。

来源：[Nasdaq 23/5 官方说明](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading) · [Nasdaq 2026-11-20 技术通知](https://www.nasdaqtrader.com/TraderNews.aspx?id=ETA2026-72) · [官方进展页](https://www.nasdaq.com/23-5-trading)

## 接下来怎么研究

| 假设 | 应观察什么 | 为什么可能不成立 |
|---|---|---|
| 部分时段买卖价差扩大 | 各时段报价价差、有效价差、盘口深度、成交量 | 不同股票和时段差异很大，新增参与者也可能改善流动性 |
| 新闻更快进入价格 | 新闻发生后收益、成交量与价格发现速度 | 隔夜参与者少，价格可能反应过度或延迟 |
| 传统开盘跳空缩小 | 核心收盘至隔夜首笔、维护前后、核心开盘的分段收益 | 维护、周末、停牌仍在；突发消息也能瞬间跳价 |
| 曲线更平滑 | 分时波动率、跳跃频率、极端收益和报价离散程度 | 薄盘口可能放大跳跃，连续交易不保证连续价格 |

这里的“买卖价差”首先指 ask − bid；策略可捕捉的买卖价格差，还必须扣除价差、滑点、佣金和其他成本。

1. **选股：** 建立候选池，逐只确认 IBKR 合约、交易权限与隔夜支持。
2. **理解市场：** 收集分时行情和报价，比较核心、盘前盘后及新增隔夜时段。
3. **检验假设：** 控制财报、新闻、公司行动、宏观事件与市场波动，比较上线前后和不同证券。
4. **搭建系统：** 建模实际成交成本、订单撤销重报、交易日切换、维护与异常行情处理。
5. **模拟验证：** 先做事件回放和模拟交易，再决定哪些结论足以支持真实执行。

这些 PDF 是选股和研究基线，日线开收盘均价本身无法验证盘口价差或隔夜价格发现。

## English

**Understand trading first. Build the system on evidence.**

Future Outlook starts with four printable US-listed equity research packs, including foreign ADRs. Every displayed price is the arithmetic mean of the split-adjusted daily open and close. The snapshot ends on November 24, 2026.

The research asks how Nasdaq's planned extended trading schedule may affect spreads, liquidity, information absorption and price jumps. Wider off-hours spreads, smaller traditional opening gaps and smoother price paths are hypotheses to test, not promised outcomes. A longer trading day does not eliminate maintenance breaks, weekends, halts or sudden repricing.

The roadmap is stock selection → session-level market research → cost-aware testing → system design → simulated execution. Historical constituent selection, brokerage eligibility and execution costs must be checked before interpreting the tables as an investable strategy.
