# run_miniqmt.py 统一入口使用指南

## 简介

`run_miniqmt.py` 是 MiniQMT 项目的统一运行入口，支持两种策略模式：

- **first_board** — 日线首板策略（收盘后选股 → 次日开盘买）
- **auction** — 集合竞价首板策略（9:25竞价结束 → 即时分析 → 9:25-9:30立即买）

---

## 安装依赖

```bash
cd C:\Users\16400\qmt_trade
# 激活虚拟环境
.venv311\Scripts\activate

# 核心依赖已安装：
# vnpy 4.4.0, vnpy_qmt, akshare, pandas, numpy, requests
```

---

## 基础用法

### 1. 日线首板策略回测

```bash
# Demo 模拟（无需 QMT Mini）
python run_miniqmt.py --strategy first_board --days 30 --mode demo --slippage 0.005 --commission 5.0

# 参数说明：
# --strategy first_board    策略模式
# --days 30                 回测天数
# --mode demo               demo/live
# --slippage 0.005          滑点 0.5%
# --commission 5.0          手续费 5元/笔 (万3 最低5元)
```

### 2. 集合竞价首板策略回测

```bash
# Demo 模拟（无需 QMT Mini，用离线模拟竞价数据）
python run_miniqmt.py --strategy auction --days 30 --mode demo --slippage 0.005 --commission 5.0

# 实盘（需安装 QMT Mini + xtquant）
python run_miniqmt.py --strategy auction --mode live --slippage 0.005 --commission 5.0
```

---

## 完整参数列表

```bash
python run_miniqmt.py --help
```

| 参数 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `--strategy` | choice | first_board | 策略模式：`first_board` / `auction` |
| `--symbols` | str | "" | 指定代码，逗号分隔，留空用真实涨停池 |
| `--days` | int | 30 | 回测/模拟天数 |
| `--mode` | choice | demo | 运行模式：`demo` / `live` |
| `--slippage` | float | 0.005 | 滑点比例，如 0.005=0.5% |
| `--commission` | float | 5.0 | 手续费，单位元，最低5元 |
| `--no-real-pool` | flag | False | 不用真实涨停池，用 --symbols 指定标的 |

---

## 运行流程对比

### first_board 策略

```
1. 加载真实涨停池 (AKShare stock_zt_pool_em)
2. 过滤主板 (600/601/603/605 + 000/001/002/003)
3. enrich_pool: 计算 open_change_pct/vol_ratio/amplitude/turnover/history_board_count
4. FirstBoardAnalyzer: 8项过滤打分
5. 选 Top 3 买入 (次日开盘价 + 滑点)
6. 回测: 止盈8% / 止损5% / 持有3天
```

### auction 策略

```
1. 加载真实涨停池 → 过滤主板 → enrich_pool
2. get_simulated_auction(symbol, float_cap): 生成竞价数据
   - 70% 概率 price = limit_up (一字板)
   - 量 = 昨日成交量 × 0.1-0.3
   - 封单 = float_cap × 0.5%-2%
3. AuctionFirstBoardAnalyzer: 竞价6条件打分
4. 选 score≥60 前 3 只 → 竞价价买入
5. 回测: 同 first_board 引擎
```

---

## 输出解读

### 策略分析输出

```
=== 筛选结果 ===
sz000032 深桑达Ａ: 分数=95 ✅ 通过 原因=['一字板:%10.0', '巨量:4.5', '连板基因:2']
sh601696 中银证券: 分数=88 ✅ 通过 原因=['一字板:%10.0', '巨量:3.8']
```

### 回测输出

```
=== 回测验证 (30天) ===
总交易: 27 笔
胜率: 55.6%
收益率: 29.78%
最大回撤: 7.56%

最近交易:
🟢 06-11 sz000032 SELL @ 17.11 利润=3832.95 (止盈)
🔴 06-08 sh601696 SELL @ 10.46 利润=-1484.88 (止损)
```

---

## 进阶用法

### 1. 指定标的测试

```bash
# 不用真实涨停池，用指定代码
python run_miniqmt.py --strategy first_board --symbols sz000768,sh603065 --days 5 --no-real-pool
```

### 2. 调整风控参数

```bash
# 更激进：滑点0.2%，手续费3元
python run_miniqmt.py --strategy auction --slippage 0.002 --commission 3.0

# 更保守：滑点1%，手续费10元
python run_miniqmt.py --strategy first_board --slippage 0.01 --commission 10.0
```

### 3. 仅跑筛选不回测

```bash
# 修改 run_miniqmt.py 中 run_xxx_strategy，将 days=0 或注释 bt.backtest()
# 或直接调用分析器：
python -c "
from strategies.first_board_strategy import load_pool, FirstBoardAnalyzer
from strategies.enrich_candidates import enrich_pool, filter_mainboard
from strategies.history_data import HistoryDataLoader

loader = HistoryDataLoader()
cands = load_pool()
cands = filter_mainboard(cands)
cands = enrich_pool(cands, loader)
results = FirstBoardAnalyzer().batch_analyze(cands)
for r in results[:10]:
    print(f'{r[\"symbol\"]} {r[\"name\"]} 分数={r[\"score\"]} 原因={r[\"reasons\"]}')
"
```

---

## 实盘切换

### 前置条件

1. 安装 QMT Mini 客户端
2. 登录 `XtMiniQmt.exe` 并勾选"极简模式（独立交易）"
3. 配置 `xtquant_path` 指向 `<QMT根目录>/userdata_mini/xtquant`

### 配置 QMT 客户端

在 `strategies/qmt_client.py` 中配置：

```python
client = QmtClient(
    mode="live",
    config={
        "account_id": "你的资金账号",
        "password": "你的密码",
        "xtquant_path": r"C:\Program Files\QMT\XTQMT\userdata_mini\xtquant",
    }
)
```

### 运行实盘

```bash
# 实盘模式（需 QMT Mini 运行中）
python run_miniqmt.py --strategy auction --mode live --days 1
```

---

## 常见问题

| 问题 | 原因/解决 |
|------|-----------|
| `ImportError: cannot import name 'filter_mainboard'` | 已修复：直接在 run_miniqmt.py 内定义 |
| `sz920634` 历史数据报错 | 已修复：`is_mainboard()` 过滤债券/指数 |
| 实盘 `xtquant` 导入失败 | 检查 QMT Mini 是否安装，`xtquant_path` 是否正确 |
| 回测收益异常低/高 | 检查买入价是否用次日开盘价、是否加了滑点手续费 |
| 竞价数据获取超时 | Demo 模式用 `get_simulated_auction` 离线模拟 |

---

## 关键文件

| 文件 | 说明 |
|------|------|
| `run_miniqmt.py` | 统一入口 |
| `strategies/auction_first_board.py` | 集合竞价核心逻辑 |
| `strategies/first_board_strategy.py` | 日线首板核心逻辑+回测引擎 |
| `strategies/enrich_candidates.py` | 数据增强(量比/换手/连板/换手) |
| `strategies/history_data.py` | 历史日线加载器(腾讯/新浪免代理) |
| `strategies/qmt_client.py` | QMT 客户端 Demo/Live 双模式 |
| `strategies/update_candidates.py` | 每日刷新真实涨停池 |
| `strategies/candidates.json` | 当日候选池(84只主板) |