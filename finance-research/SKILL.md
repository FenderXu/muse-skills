---
name: finance-research
description: 金融投研四件套（AKShare 取数、Backtesting.py 回测、QuantStats 体检、EdgarTools 查 SEC 文件）与多 Agent 投研机制。用户提投资观点、问策略胜率/回测、查 A 股/美股数据、查 13F 持仓或高管增减持时使用。默认不接实盘、不给买卖建议。
---

# 金融投研（finance-research）

## 环境

- 独立 venv：`~/workspace/finance-tools/venv`，所有命令用 `~/workspace/finance-tools/venv/bin/python`
- 数据缓存：`~/workspace/finance-tools/data/`（拉过的数据存 CSV，重复用先查缓存，注明数据日期）
- 四件套：akshare（A股/期货/基金/宏观）、backtesting（策略回测）、quantstats（收益体检）、edgartools（SEC EDGAR 文件）

## 禁止事项（硬规则）

- 不接入实盘交易账户，不下单，不索取、不保存任何交易凭据/交易所 API key
- 不给买卖建议，只给证据强弱与数据结果
- 回测结果必须注明：数据区间、手续费/滑点假设、样本量；历史胜率不等于未来收益，明说

## 标准流程：取数 → 回测 → 体检 → SEC 核查

1. **取数（AKShare）**：`import akshare as ak`。常用：`ak.index_hist_csindex(symbol="000300", start_date=..., end_date=...)（中证指数官网源；东方财富 push2 接口易被限流，慎用 index_zh_hist_em）`（沪深300）、`ak.stock_zh_a_hist(...)`（个股）。数据源为东方财富/新浪公开接口，偶尔失效，失败换接口或如实报。
2. **回测（Backtesting.py）**：数据整理成 Open/High/Low/Close/Volume 列喂 `Backtest(df, Strategy, cash=..., commission=...)`。注意未来函数：信号只能用当日及以前数据。
3. **体检（QuantStats）**：`quantstats.reports.html(returns, benchmark=...)` 出夏普、最大回撤、收益热力图；或 `quantstats.stats.sharpe/max_drawdown` 取单指标。
4. **SEC 核查（EdgarTools）**：`from edgar import Company, set_identity; set_identity("Your Name your@email.com")`（SEC 要求声明身份）。13F：`Company("BRK-A").get_filings(form="13F-HR")`；高管交易 form="4"。

## 多 Agent 投研机制（用户抛投资观点时必走）

用户提出投资观点时，自动分三个独立子代理并行，主 Agent 汇总分歧点：

1. **数据派**：用 AKShare/EdgarTools 拉真实数据验证观点的前提与历史表现，数字附来源与区间。
2. **反方派（先于附和性分析）**：竭尽全力寻找推翻证据——反例数据、观点的前提错误、历史上同类策略失效案例。结论分三档：推翻 / 削弱 / 未找到反证。此规则同时写入 ~/AGENTS.md 长期规范，换场景也生效。
3. **风险派**：premortem 思路，找观点失效条件、止损信号、最大回撤情景。

汇总时：先报反方结论，再报数据与风险；明确分歧在哪、证据强弱如何；不下买卖结论。

## 验收

- 每次投研交付前：数据日期与来源可查、回测假设写明、反方审查已执行。
