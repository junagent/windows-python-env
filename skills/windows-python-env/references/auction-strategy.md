# 集合竞价首板策略实现细节

## 核心逻辑

### 9:25 竞价结束即时决策

```python
# 入口：strategies/auction_first_board.py
class AuctionFirstBoardAnalyzer:
    def analyze(self, candidate: Dict, auction: Dict) -> Dict:
        # 1. 竞价价格 >= 涨停价 * 0.98
        # 2. 竞价量比 >= 2.0
        # 3. 竞价成交额 >= 1000万
        # 4. 封单量/流通盘 >= 0.5%
        # 5. 历史首板基因 >= 1
        # 6. 非ST、主板、市值50-500亿
```

### 竞价数据字段

| 字段 | 来源 | 说明 |
|------|------|------|
| `price` | 腾讯/新浪/模拟 | 竞价成交价 |
| `volume` | 腾讯/新浪/模拟 | 竞价成交量(手) |
| `amount` | 腾讯/新浪/模拟 | 竞价成交额(元) |
| `bid_volume` | 腾讯/新浪/模拟 | 买一虚拟封单量(手) |
| `pre_close` | 候选池/历史 | 昨收价 |
| `limit_up` | 候选池/计算 | 涨停价(主板×1.1, 创业板×1.2) |
| `float_cap` | 候选池 | 流通市值(亿) |

### 信号分计算

| 条件 | 分值 | 说明 |
|------|------|------|
| 竞价价/涨停价 ≥ 0.98 | +30 | 一字板级别 |
| 竞价价/涨停价 0.95-0.98 | +15 | 强势但未一字 |
| 竞价量比 ≥ 2.0 | +25 | 放量 |
| 竞价金额 ≥ 1000万 | +15 | 资金介入 |
| 封单/流通盘 ≥ 0.5% | +20 | 封单强度 |
| 首板基因 ≥ 1 | +5/次 | 历史强者恒强 |
| 市值 50-500亿 | +10 | 流动性适中 |
| 总分上限 | 100 | |

### 实盘执行器

```python
# strategies/auction_first_board.py
class AuctionExecutor:
    def run_auction_selection(self, candidates):
        # 1. 批量获取竞价数据
        # 2. analyzer.batch_analyze(candidates, auctions)
        # 3. 取 score>=60 的前 max_positions 只
        # 4. client.send_order(price=竞价价, volume=计算量, side="BUY")
        pass
```

### Demo 模式竞价数据生成

```python
def get_simulated_auction(symbol: str, float_cap: float = 100) -> Dict:
    # 1. 从 history_data 获取最近2日日线
    # 2. pre_close = 昨日收盘
    # 3. limit_up = pre_close * 1.1/1.2
    # 4. 70% 概率 price = limit_up (一字板)
    # 5. 量 = 昨日成交量 * 0.1-0.3
    # 6. 封单 = float_cap * 0.5%-2%
```

---

## 回测验证

### 回测标的选择

- 使用通过竞价筛选的 `score >= 60` 标的
- 按分数降序取前 N 只进入回测池
- 回测引擎内部每日动态选票（同 first_board）

### 关键参数

```python
BacktestEngine(
    initial_capital=100000.0,
    slippage=0.005,   # 0.5% 双边
    commission=5.0,   # 5元/笔 万3 最低5元
)
```

---

## 文件结构

```
strategies/
├── auction_first_board.py   # 核心逻辑：分析器+执行器+模拟数据
├── run_miniqmt.py           # 统一入口 --strategy auction
├── candidates.json          # 84只主板涨停候选池
├── candidate_price_cache.json
└── history_data.py          # 历史日线(腾讯/新浪免代理)
```

---

## 常见问题

| 问题 | 解决 |
|------|------|
| 竞价数据获取超时 | Demo模式用 `get_simulated_auction` 离线模拟 |
| sz920634 等非股票报错 | `is_mainboard()` 过滤债券/指数/转债 |
| 实盘 xtquant 连不上 | 检查 `XtMiniQmt.exe` 已登录且勾选极简模式 |
| 回测收益率异常 | 确认买入价用次日开盘，非当日收盘 |