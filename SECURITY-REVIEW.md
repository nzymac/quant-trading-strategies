# 安全审查报告（SECURITY-REVIEW）

**审查对象**：`quant-trading-strategies` ← [je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading) @ `611b73f2c3f577ac5b28aaa19ac8c43d3236c7a5`
**审查日期**：2026-12-01
**审查结论**：🟢 低风险（纯离线） / 🟡 研究与合规提示

## 审查范围

12 个回测脚本 + CSV 行情数据 + Apache-2.0 LICENSE。

## 扫描方式

1. 全量文本模式匹配：硬编码密钥（AWS/GitHub/Slack/Google/Stripe/Telegram/OpenAI/私钥块/URL 内嵌凭据等 11 类规则）
2. 危险行为模式：`curl|bash`、`wget|sh`、`base64 -d|sh`、`eval/exec`、`os.system`、`shell=True`、`pyautogui`、证书校验关闭、反弹 shell、crontab/systemd 持久化、启动文件篡改
3. 外联域名提取与分类（数据外传端点、追踪广告、可疑 TLD、挖矿、CDN 分发）
4. 安装钩子核查：npm `pre/postinstall`、`setup.py` 自定义命令、Dockerfile 远程脚本、GitHub Actions 权限与 secrets 使用
5. 依赖清单核查：`requirements.txt` / `package.json` / `setup.py`
6. 人工复核命中的每个高危项（区分真实风险与模式误报）

## 发现

- **完全离线**：全库无 requests/urlopen/ccxt/交易所 API 调用，无网络请求、无 API Key 读取、无私钥/助记词、无下单或提现代码。
- 依赖仅 numpy / pandas / matplotlib 等科学计算库，无可疑包。
- 命中项均为注释里的数据来源链接（histdata、investopedia、bloomberg 等），非代码调用。
- 代码成于 2018 年，依赖旧版 pandas API，在新版 pandas 上可能报错。
- 脚本内有硬编码 `os.chdir('D:/')`（Windows 路径），在 macOS / Linux 上会直接失败，需改为相对路径或参数化。

## 移植时已执行的动作

- Apache-2.0 LICENSE 原样保留。
- **已修复上游语法错误**：`Oil Money project/Oil Money NOK.py` 存在两处上游缺陷 —— ① 跨行未闭合字符串（`y_label2='Norges Bank Interest Rate` 断行）；② `om.oil_money` 后漏了函数调用的左括号，导致 `om.oil_money holding_threshold=...` 语法错误。移植时已补正，并加注 `[PORT]` 标记。
- **已做可移植性改造**：19 处硬编码 Windows 盘符 `os.chdir('D:/')`（及 `k:/`、`H:/`、`K:/...`）统一替换为自动定位仓库内 `data/` 目录的写法，标记为 `[PORT]`，使脚本可在 macOS / Linux 上直接运行。
- 策略逻辑本身未做任何改动，保持与上游实现一致，便于复现。

## 使用建议与残留风险

- 已在移植阶段修好上游语法错误与 Windows 路径硬编码，脚本可直接在 macOS / Linux 运行。
- 多数策略依赖自己的行情数据；仓库 `data/` 仅附带 6 个样例数据集（bitcoin / gbpusd / stoxx50 / cme holidays / treasury yield / henry hub），缺失数据需自行补齐。
- 回测结果不构成投资建议；实盘前必须做样本外验证、风控（仓位上限、止损）与模拟盘试跑。
- 学术策略在真实市场普遍存在衰减，请自行跟踪验证。

---
*本报告由自动化扫描 + 人工复核生成；扫描脚本与原始结果留存于本地迁移工作目录。*
