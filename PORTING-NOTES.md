# 移植说明（PORTING-NOTES）

**移植日期**：2026-12-01
**上游**：[je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading) @ `611b73f2c3f577ac5b28aaa19ac8c43d3236c7a5`

## 改动清单

- Apache-2.0 LICENSE 原样保留。
- 未改动任何策略逻辑（保持与论文实现一致，便于复现）。

## 与需求文档的对应关系

本仓库对应《GitHub 仓库工具说明文档》中的第 7 项。

## 使用前必读

- 运行前把 `os.chdir('D:/')` 改掉，或从仓库根目录运行。
- 回测结果不构成投资建议；实盘前必须做样本外验证、风控（仓位上限、止损）与模拟盘试跑。
- 学术策略在真实市场普遍存在衰减，请自行跟踪验证。

---

完整审查结论见 [`SECURITY-REVIEW.md`](SECURITY-REVIEW.md)。
