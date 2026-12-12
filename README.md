# BTC + QQQ 双市场实验性预测面板

中文静态网页 + GitHub Actions 定时任务。标的为 BTC-USD（Kraken XBTUSD）与 QQQ（Yahoo Finance/yfinance）。预测周期 5 分钟、15 分钟、1 小时。

## 部署
1. 将本项目全部文件上传到 GitHub 仓库根目录，保留 `.github/workflows/update.yml` 路径。
2. 仓库 Settings → Actions → General → Workflow permissions，允许 Read and write permissions。
3. Settings → Pages → Deploy from a branch，选择 `main` 和 `/docs`。
4. Actions → Update market data and predictions → Run workflow，运行首次更新。
5. 页面地址：`https://你的用户名.github.io/仓库名/`。

## 限制与风险
- BTC 数据使用 Kraken 公共 OHLC；该接口单次返回数量有限，脚本未声称有完整多年历史。
- QQQ 使用 yfinance 对 Yahoo Finance 的非官方访问，可能延迟、限流、变更或不可用，不是正式交易所行情源。
- GitHub Actions 的 cron 计划不是准点保证，排队或平台限制会造成延迟。
- 这是实验性机器学习示例。概率未经充分校准，收益区间为粗略历史波动估计，不构成投资建议，也不保证盈利。
- 预测结果写入 CSV；历史指标只在样本达到 30 条后显示方向命中率。窗口重叠，样本不独立。
- 不含自动交易功能。

## 可选 Telegram 提醒
在仓库 Settings → Secrets and variables → Actions 添加 `TELEGRAM_BOT_TOKEN` 与 `TELEGRAM_CHAT_ID`。
