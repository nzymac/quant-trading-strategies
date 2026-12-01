# 移植说明（PORTING-NOTES）

**移植日期**：2026-12-01
**上游**：[je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading) @ `611b73f2c3f577ac5b28aaa19ac8c43d3236c7a5`

## 改动清单

- Apache-2.0 LICENSE 原样保留。
- **已修复上游语法错误**：`Oil Money project/Oil Money NOK.py` 存在两处上游缺陷 —— ① 跨行未闭合字符串（`y_label2='Norges Bank Interest Rate` 断行）；② `om.oil_money` 后漏了函数调用的左括号，导致 `om.oil_money holding_threshold=...` 语法错误。移植时已补正，并加注 `[PORT]` 标记。
- **已做可移植性改造**：19 处硬编码 Windows 盘符 `os.chdir('D:/')`（及 `k:/`、`H:/`、`K:/...`）统一替换为自动定位仓库内 `data/` 目录的写法，标记为 `[PORT]`，使脚本可在 macOS / Linux 上直接运行。
- 策略逻辑本身未做任何改动，保持与上游实现一致，便于复现。

## 与需求文档的对应关系

本仓库对应《GitHub 仓库工具说明文档》中的第 7 项。

## 使用前必读

- 已在移植阶段修好上游语法错误与 Windows 路径硬编码，脚本可直接在 macOS / Linux 运行。
- 多数策略依赖自己的行情数据；仓库 `data/` 仅附带 6 个样例数据集（bitcoin / gbpusd / stoxx50 / cme holidays / treasury yield / henry hub），缺失数据需自行补齐。
- 回测结果不构成投资建议；实盘前必须做样本外验证、风控（仓位上限、止损）与模拟盘试跑。
- 学术策略在真实市场普遍存在衰减，请自行跟踪验证。

---

完整审查结论见 [`SECURITY-REVIEW.md`](SECURITY-REVIEW.md)。
