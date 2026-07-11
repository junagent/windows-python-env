# 市场检查脚本参考

## 用途
定时检查 A 股涨停/跌停池、连板情况，输出市场状态摘要。

## 脚本模板

```python
import akshare as ak
import pandas as pd
from datetime import datetime

print(f"[{datetime.now().strftime('%Y-%m-%d %H:%M:%S')}] 开始检查市场...")

try:
    # 涨停池
    df = ak.stock_zt_pool_em()
    print(f"涨停池数据共 {len(df)} 条")

    # 跌停池
    df_down = ak.stock_zt_pool_dtgc_em()
    print(f"跌停池数据共 {len(df_down)} 条")

    # 昨日涨停池
    df_yz = ak.stock_zt_pool_zbgc_em()
    print(f"昨日涨停池数据共 {len(df_yz)} 条")

    if len(df) == 0:
        print("\n=== 非交易时间或无涨停数据 ===")
        # 可选：获取上证指数最新
        try:
            df_index = ak.stock_zh_index_daily(symbol="sh000001")
            if len(df_index) > 0:
                last = df_index.iloc[-1]
                print(f"上证指数最新: {last['close']} ({last['date'].strftime('%Y-%m-%d')})")
        except:
            pass
    else:
        total = len(df)
        print(f"\n=== 涨停板概览 ===")
        print(f"涨停总数: {total}")

        if '连板数' in df.columns:
            board_counts = df['连板数'].value_counts().sort_index(ascending=False)
            print(f"\n--- 连板分布 ---")
            for k, v in board_counts.items():
                print(f"  {k}连板: {v}家")
            max_board = board_counts.index[0]
            print(f"\n最高连板: {max_board}连")

        strong = df[df['连板数'] >= 2] if '连板数' in df.columns else pd.DataFrame()
        if len(strong) > 0:
            print(f"\n⚡ 强势连板股 ({len(strong)}家):")
            for _, row in strong.iterrows():
                code = row.get('代码','')
                name = row.get('名称','')
                board = row.get('连板数','')
                reason = row.get('涨停原因','')
                print(f"  {code} {name} - {board}连板 | {reason}")

except Exception as e:
    print(f"错误: {e}")
```

## 注意事项

1. **非交易日返回空**：`stock_zt_pool_em()` 在周末/节假日返回空 DataFrame，需判断 `len(df) == 0`
2. **跌停池日期限制**：`stock_zt_pool_dtgc_em()` 只能获取最近30个交易日数据，超出范围会报错
3. **列名变化**：不同版本的 AKShare 列名可能不同，用 `if '连板数' in df.columns` 做兼容
4. **执行时间**：建议在交易日 15:30 之后（收盘后数据完整）或 9:25 之后（集合竞价结束）
5. **Windows 环境**：使用 `/c/Python314/python.exe` 直接运行，绕过 Hermes venv 的 pip 缺失问题

## Cron 配置示例

```yaml
# 每个交易日 15:45 执行市场检查
- name: market-check
  schedule: "45 15 * * 1-5"
  command: /c/Python314/python.exe /c/Users/16400/qmt_trade/check_market.py
```
