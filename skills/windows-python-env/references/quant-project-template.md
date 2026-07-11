# 量化交易项目模板 (VNPY + AI 分析引擎)

从零搭建 A 股量化交易系统的完整项目结构。

## 项目结构

```
qmt_trade/
├── .venv311/                 # Python 3.11 虚拟环境 (uv 创建)
├── config.yaml               # 全局配置 (策略参数/风控/回测)
├── start.bat                 # Windows 一键启动
├── .env.template             # LLM API Key 配置模板
│
├── strategies/               # VNPY 策略包
│   ├── double_ma.py          # 双均线策略
│   └── bollinger.py          # 布林带策略
│
├── backtest/                 # 回测引擎
│   └── simple_backtest.py    # 简易回测 (支持手续费/滑点/止损)
│
├── data/                     # 数据获取
│   └── fetcher.py            # AKShare 数据获取器 (含本地缓存)
│
├── ai_analysis/              # AI 分析引擎 (OpenAshare 移植)
│   ├── ashare_data.py        # 腾讯/新浪免费行情 (无需代理)
│   ├── myt.py                # 48 个技术指标 (通达信风格)
│   ├── signals.py            # 多指标投票信号生成器
│   ├── llm_analyzer.py       # LLM 智能分析 (DeepSeek/OpenRouter)
│   └── engine.py             # 统一分析入口
│
├── run_qmt.py                # VNPY + QMT 实盘启动
├── run_backtest.py           # 一键回测入口
├── ai_analyze.py             # AI 分析命令行入口
└── test_data.py              # 数据获取测试
```

## 快速搭建步骤

```bash
# 1. 创建项目目录
mkdir qmt_trade && cd qmt_trade

# 2. 创建虚拟环境 (uv)
uv venv .venv311 --python 3.11 --seed

# 3. 安装依赖
uv pip install numpy pandas akshare
uv pip install vnpy vnpy-ctastrategy vnpy-ctabacktester vnpy-datamanager vnpy-riskmanager
uv pip install vnpy-qmt  # QMT 网关 (需 QMT 客户端)

# 4. 测试
python run_backtest.py --symbol 000001 --strategy double_ma
python ai_analyze.py --symbol 000001
```

## AI 分析引擎核心模块

### 1. 数据源 (ashare_data.py)
- 腾讯接口: 日线/周线/月线/分钟线
- 新浪接口: 全周期备用
- 实时行情: `get_spot_price()` 返回 dict
- **无需 AKShare，不依赖代理**

### 2. 技术指标 (myt.py)
48 个指标，通达信/同花顺公式风格:
- 均线: MA5/10/20/60
- 趋势: MACD, DMI, TRIX
- 超买超卖: KDJ, RSI, WR, CCI
- 波动: 布林带, ATR
- 成交量: OBV, VR, CR
- 其他: PSY, BRAR, EMV, DMA, MTM, ROC

### 3. 信号生成 (signals.py)
多指标投票系统:
- 每个指标独立分析 → BUY/SELL/HOLD
- 综合投票 → 最终信号 + 置信度
- 输出: signal, score, confidence, reasons[]

### 4. LLM 分析 (llm_analyzer.py)
- 支持 DeepSeek / OpenRouter / OpenAI-compatible API
- 输入: 技术指标 + 信号结果 + 价格数据
- 输出: 技术面分析、操作建议、止损/目标价、风险提示
- 降级: LLM 不可用时自动切换规则分析

### 5. 统一引擎 (engine.py)
```python
engine = AIEngine(api_key="sk-xxx")
result = engine.analyze("000001")        # 单股分析
results = engine.screen(["000001", ...]) # 批量选股
engine.print_report(result)              # 打印报告
```

## 策略模板 (VNPY CTA)

```python
from vnpy_ctastrategy import CtaTemplate, BarGenerator, ArrayManager

class MyStrategy(CtaTemplate):
    author = "trader"
    fast_window = 10
    slow_window = 20
    parameters = ["fast_window", "slow_window"]
    variables = ["fast_ma", "slow_ma"]

    def __init__(self, cta_engine, strategy_name, vt_symbol, setting):
        super().__init__(cta_engine, strategy_name, vt_symbol, setting)
        self.bg = BarGenerator(self.on_bar)
        self.am = ArrayManager()

    def on_bar(self, bar):
        self.am.update_bar(bar)
        if not self.am.inited:
            return
        fast_ma = self.am.sma(self.fast_window)[-1]
        slow_ma = self.am.sma(self.slow_window)[-1]
        # 交易逻辑...
```

## 回测配置 (config.yaml)

```yaml
backtest:
  start_date: "2024-01-01"
  end_date: "2024-12-31"
  initial_capital: 100000
  rate: 0.0003        # 手续费万3
  slippage: 0.001     # 滑点千1
  pricetick: 0.01
  size: 100           # A股 1手=100股

risk:
  max_position: 1000
  max_drawdown: 0.1
  max_single_loss: 0.02
  daily_loss_limit: 0.03
```

## QMT 对接

```python
# run_qmt.py
from vnpy.event import EventEngine
from vnpy.trader.engine import MainEngine
from vnpy.trader.ui import MainWindow, create_qapp
from vnpy_qmt.qmt_gateway import QmtGateway
from vnpy_ctastrategy import CtaStrategyApp

def main():
    qapp = create_qapp()
    event_engine = EventEngine()
    main_engine = MainEngine(event_engine)
    main_engine.add_app(CtaStrategyApp)
    main_engine.add_gateway(QmtGateway)
    main_window = MainWindow(main_engine, event_engine)
    main_window.showMaximized()
    qapp.exec()
```

**前置条件**: 安装 QMT Mini 客户端并登录

## LLM 配置

```bash
# .env
LLM_API_KEY=sk-or-...
LLM_BASE_URL=https://openrouter.ai/api/v1
LLM_MODEL=deepseek/deepseek-chat
```

## 注意事项

1. AKShare 列名随版本变化 → 用中文列名做 fallback
2. vnpy_qmt 需要 QMT 客户端的 `xtquant` 模块
3. PySide6 128MB+ → 用后台任务安装
4. Windows 代理 → 在 Python 代码中设置 os.environ
5. 回测用本地缓存 → 避免网络问题影响回测
