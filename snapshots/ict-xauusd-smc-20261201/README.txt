ICT 黄金 SMC 指标、规则及历史快照 · 2026-12-01

本目录是一次可校验的版本归档。
ICT-XAUUSD-SMC-MT5-1.34-History-20261201.zip 包含下列内容。

1. MT5 指标 1.34
mt5/ICT_H1_Profiles.ex5 从本次源码树重新编译。mt5/ 同时包含 MQ5 和其全部本地 include。
文件复制到 MT5 的 MQL5/Indicators 之后可在导航器加载。项目原有日周及行情桥接标注继续由已有 TSV 导出流程提供。
当前收线逻辑：ST／IT／LT 分层跟踪已确认摆点，各层独立登记严格收破。已知同层方向的同向收破标 BOS、反向收破标 CHoCH。影线越过但收盘未破时不会登记结构突破。
当前画法：确认线从摆点极值水平延伸到触发棒，上破青、下破红；ST 细虚线，IT/LT 实线，类型和层级标签居中并避让。悬停可查看实际确认时间和位移状态。已有 BOS／CHoCH、等高等低、CISD、结构层级、位移等控件。
验证：Result: 0 errors, 0 warnings, 12555 ms elapsed, cpu='X64 Regular'。21 项 Python 回归与 9 个逐棒截断复算通过。这一归档没有重新挂载验证新 EX5 的实际图形显示。

2. 黄金历史参考
history/ 下有完整的 2024–2026 黄金 M15 图例包，保留原始三个 ZIP、617 张黄金图的索引、8 张逐图案例、画线与判定说明和校验值。
研究规则和实际源码分别核对。图示提出的主保护摆点选法及候选线、线端附近的扫回判断仍可按原始行情单独验证。
history/verified_reports/ 保留现有结构、AMD 和仓库扫荡历史复核。历史图源是 Dukascopy，其余报告按各自记录的行情源和时钟使用。

3. 回放与网页控件
scripts/ 和 ict_ai/ 保留有关结构与扫荡的回放源码。部分 Python 回放需要原项目的其余依赖和冻结行情。
解压至任意目录，用 PowerShell 在目录根执行下列独立回放，结果可与 validation/smc_closed_bar_expected.json 比较。
Get-Content validation/smc_closed_bar_fixture.json -Raw | node scripts/replay_native_smc.cjs mt5/ICT_SMC_View.mqh
web/20261122/ 是历史验过的网页 SMC 控件与集成说明。运行时沿用既有网页模板。

manifest.json 列出归档内文件 SHA-256。repo-manifest.json 列出整包 SHA-256。
