# cn-etf-options-yield-enhance

我想在这个 repo 里实现一个针对中国宽基 ETF 的「备兑期权收益增强策略」的回测框架，语言用 Python，尽量用 pandas / numpy 实现一个清晰、可扩展的结构。

### 一、策略目标

回测一个宽基 ETF（例如 510050/510300/510500）的「买入并持有」与「买入 ETF + 每月卖 10% 虚值认购期权（Covered Call）」两条曲线，对比：

- 年化收益率
- 最大回撤
- 夏普比率
- 不同参数（行权价、覆盖比例）的影响

第一阶段：期权价格先用 Black–Scholes 的理论价格（BS）来模拟，不依赖真实 opt_daily 数据；
第二阶段：预留接口方便以后替换成真实期权行情（比如 Tushare/Wind 导出的数据）。

### 二、基本设定

- 回测标的：任意一只宽基 ETF，先假设只有一列 `close` 的日线数据。
- 起始资金：默认 100000（可参数化）。
- 策略逻辑（简化版）：
  1. 长期持有 ETF，按日用 `close` 计价。
  2. 每个月的第一个交易日作为「卖 Call 调仓日」。
  3. 每个周期（从调仓日到下一个调仓日前一天）：
     - 用前 60 个交易日的 ETF 收益率估算日度波动率，再换算成年化波动率 `sigma`。
     - 行权价 K = 当日收盘价 S0 * (1 + moneyness)，默认 moneyness = 0.10（即 10% 虚值 Call）。
     - 到期时间 T = 当前周期长度（天数） / 252。
     - 用 Black–Scholes 公式计算该周期起始时的 Call 价格 C0。
     - 用起始资金买入 ETF，并卖出相应数量的 Call（完全备兑或部分备兑，覆盖比例 `call_coverage` 默认为 1.0）。
     - 每天用 BS 重新给该 Call 定价（剩余到期时间不断减少），组合价值 = ETF市值 – short call 市值。
  4. 周期结束时，把组合最终价值作为下一周期的初始资金，继续重复直到回测结束。

- 第一版策略先不加 Put 保护，后面可以在代码结构里预留 long put 的位置。

### 三、项目结构需求

我希望你帮我设计一个清晰的文件结构，例如：

- `data_loader.py`
  - 提供加载 ETF 日线数据的函数，比如 `load_etf_from_csv(path) -> DataFrame`，要求 index 为 DatetimeIndex，至少包含 `close` 列。
- `bs_pricing.py`
  - 实现 Black–Scholes 定价函数：
    - `norm_cdf(x)`
    - `bs_call_price(S, K, T, r, sigma)`
- `backtest.py`
  - 核心回测逻辑：
    - `generate_rebal_dates(etf: DataFrame, lookback: int) -> List[pd.Timestamp]`  
      按照“每月第一个交易日 + 至少有 lookback 天历史数据”的规则生成调仓日列表。
    - `simulate_cycle(etf_cycle: DataFrame, hist: DataFrame, capital_start: float, moneyness: float, call_coverage: float, r: float, days_per_year: int) -> Tuple[float, Series]`  
      在一个周期内用 BS 定价模拟组合价值，返回结束资金和该周期的日度净值 Series。
    - `backtest_covered_call(etf: DataFrame, initial_capital: float = 100000, moneyness: float = 0.10, lookback: int = 60, call_coverage: float = 1.0, r: float = 0.02, days_per_year: int = 252) -> Series`  
      多周期串联完整回测，返回策略整体净值曲线（按日期索引）。
    - `backtest_buy_and_hold(etf: DataFrame, initial_capital: float = 100000) -> Series`  
      返回简单买入持有 ETF 的净值曲线用于对比。
- `metrics.py`
  - 绩效指标计算：
    - `calc_annual_return(nav: Series) -> float`
    - `calc_max_drawdown(nav: Series) -> float`
    - `calc_sharpe(nav: Series, rf: float = 0.02, days_per_year: int = 252) -> float`
- `plotting.py`
  - 简单画图函数，用 matplotlib：
    - 画策略 vs ETF 的净值曲线对比
    - 可选画回撤曲线

- `main.py`
  - 演示如何使用整个框架：
    1. 从 CSV 加载 510050 的日线数据；
    2. 跑买入持有 vs 备兑策略（比如 moneyness=0.10, call_coverage=1.0）；
    3. 输出三项指标：年化、最大回撤、夏普；
    4. 画一张简单的曲线图。

### 四、代码风格和要求

- 使用 Python 3.10+，类型标注尽量完整（typing hints）。
- 核心逻辑放在函数中，避免写太多散乱的脚本代码。
- 对关键步骤（比如调仓日生成、单周期模拟）写清楚注释，方便之后我自己改参数。
- 允许先用随机游走价格生成一段虚拟数据写一个简单的 `__main__` 测试，确保回测流程跑通。
- 暂时不要引入太重的框架（比如 zipline、backtrader），用纯 pandas 就行。

### 五、扩展预留（现在只需要预留接口，不用实现）

请在设计的时候预留以下扩展点（可以先用 TODO 注释标记）：

1. 把 BS 理论价格替换成真实期权价格（未来会从 Tushare/Wind 导入 opt_daily）；
2. 支持加 long put（远虚值保护），参数包括：
   - put 行权价相对现价的比例（例如 -20%）
   - 是否买 put 的条件（比如基于隐含波动率或估值水平）
3. 支持不同行权价/覆盖比例的参数扫描（grid search），方便我后面对比：
   - moneyness ∈ {0.05, 0.10, 0.15}
   - call_coverage ∈ {0.5, 0.7, 1.0}

请你先根据上述需求搭建整个项目的骨架代码和基础实现，保证我只需要准备一份 ETF 的日线 CSV 文件，就能在 `main.py` 里跑出：

- 备兑策略 NAV 曲线
- 买入持有 NAV 曲线
- 两者的年化、最大回撤、夏普对比

如果有你认为更合理的结构，也可以适当调整，但请保留清晰的模块划分和注释。
