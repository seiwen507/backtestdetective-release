# 回测侦探 / BacktestDetective v1.4.1（免费学习版）

**不荐股的回测研究与教学工具（Windows 本机）**

![回测侦探封面](assets/00_cover.png)

[下载 Windows 安装包](https://github.com/seiwen507/backtestdetective-release/releases/tag/v1.4.1) · [SHA256SUMS](https://github.com/seiwen507/backtestdetective-release/releases/download/v1.4.1/SHA256SUMS.txt) · [使用说明](QUICKSTART.md) · [许可协议](EULA.md) · [风险提示](RISK.md)

> 当前公开版本为免费学习版：不提供购买、订阅或付费授权入口。Windows 10/11 64 位；首版未做代码签名，SmartScreen 可能提示“未知发布者”，请先核对 SHA-256。

## 它能帮你做什么

- 把历史回测的成交口径、成本和资金约束放到台面上：收盘确认信号、下一交易日开盘成交；整手、T+1、资金不足一手提示；固定成本口径；同期标的买入持有基准。
- 近两年 A 股/场内 ETF 前复权日线；本机运行，不接券商、不自动下单。
- 策略训练场：历史回放 + 三套 MA 教学预设（MA10/60、MA20/60、MA5/20）；风控开关仅作教学演示。
- 数据来源、缓存日期与口径卡在界面可见。

## 首版明确不提供

选股、诊股、买卖点、目标价、上涨概率或“今日综合倾向”；AI/新闻解读；真实回测（backtrader）、因子审校、每日自动审计；持仓/手动交易模拟；自定义快慢线/参数族/调参；涨跌停/停牌约束建模；回测记录/报告导出；实盘、自动交易、券商接口、跟单；macOS、手机、Linux。后续是否加入未定，不构成对任何未来版本的承诺。

## 界面演示

![回测主界面](assets/01_main_backtest.png)

*历史数据界面演示，不构成收益承诺。截图中的数字仅用于展示界面。*

![资金不足一手提示](assets/03_insufficient_funds.png)

![策略训练场](assets/05_training_ground.png)

## 下载与验证

- Release：<https://github.com/seiwen507/backtestdetective-release/releases/tag/v1.4.1>
- 安装包：BacktestDetective_Setup_v1.4.1.exe（约 82 MB）
- 建议先下载 [SHA256SUMS.txt](https://github.com/seiwen507/backtestdetective-release/releases/download/v1.4.1/SHA256SUMS.txt)，在 PowerShell 中校验：

      Get-FileHash .\BacktestDetective_Setup_v1.4.1.exe -Algorithm SHA256

- 当前版本：v1.4.1（免费学习版）。

## 反馈

- 问题与建议：<https://github.com/seiwen507/backtestdetective-release/issues>
- 请勿提交密码、验证码、API Key、券商账号或真实账户信息。软件本机运行，不上传你的设置或回测记录。

## 许可与风险

- 安装包与文档按随包 EULA 提供，仅供个人研究/学习；不得转售、出租、出借或公开传播。详见 [EULA.md](EULA.md)。
- 本软件为回测研究与编程教育工具，不构成证券投资咨询、投资顾问服务或任何形式的投资建议；不提供具体证券的分析意见、价格预测、选择建议或买卖时机建议。详见 [RISK.md](RISK.md)。
- 历史回测基于简化假设（固定成本口径、整手、T+1、未建模涨跌停/停牌等），不代表真实交易结果或未来表现；数据来自公开接口，可能延迟、缺失或存在复权差异。
- 当前版本没有付费购买、订阅或自动续费入口；请勿向任何声称代表本项目收费的人付款。
- 本仓库只放产品页与发布文档，不含桌面版源码；免费 DSH 体检插件 dsh-quant-audit（MIT）为独立项目：<https://github.com/seiwen507/dsh-quant-audit>。
