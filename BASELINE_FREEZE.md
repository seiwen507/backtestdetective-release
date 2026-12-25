# 回测侦探 / BacktestDetective · release/v1.4.1-lts 基线冻结清单

- 冻结时间：2026-12-25T09:39:43Z
- 冻结分支：`release/v1.4.1-lts`
- 冻结标签：`v1.4.1`
- 冻结提交：`51ef279b355e5e78ebece2c314a7ee515e4474ea`
- 公开仓库：https://github.com/seiwen507/backtestdetective-release
- 基线说明（含发布资产与 v1.4.1 源码哈希）：[../v1.4.1-free/FREEZE.md](../v1.4.1-free/FREEZE.md)

## 冻结策略（Code Freeze）

1. `release/v1.4.1-lts` 指向 `v1.4.1` 的单一清理提交，公开树不含价格、购买链接、个人联系方式或收款账户绑定。
2. 分支仅允许本冻结清单这一份文档追加；**零代码、零发布资产变更**。只读锁定（Settings → Branches → Branch rulesets → Lock branch）需在 GitHub 网页端手动开启：当前自动化的细粒度 PAT 不含 Administration 权限，调用分支保护 API 返回 403，因此保护规则尚未生效，请手动补齐。
3. 后续 v2.0 架构演进、特性开关与合规闸门只在开发分支进行，不得回写 LTS 分支。
4. 如需回到 v1.4.1 行为，以本提交与 `baseline/v1.4.1-free/FREEZE.md` 中的 SHA256 为准。

## 确定性测试基准（Deterministic Test Baseline）

v1.4.1-lts 基线（离线夹具、零网络依赖）：

| 套件 | 命令 | 结果 |
| --- | --- | --- |
| 回测规则 P0 | `py -3.11 _test_rules_p0.py` | 12/12 通过 |
| 回放无未来函数 | `py -3.11 _test_replay.py` | 11/11 通过 |
| 合计 | `py -3.11 run_tests.py`（v1.4.1 入口） | 23/23 通过 |

关键测试与引擎文件 SHA256（与 2026-12-20 冻结清单一致，证明基线未漂移）：

- `_test_rules_p0.py` `74a88a36030d8d053623ae9563b845de2752c96979a85e3a0c9d19fc6239320c`
- `_test_replay.py` `a23a97825a49c16e9ef9c5cb16a362eb95449b47fc3b26c26c916f5c6b740bea`
- `tests/fixtures.py` `1442b88aadde74c490bd6814f2055de0b9f476ba9d626900e75b32872303d174`
- `services/replay_engine.py` `d38fd4780220b5b28efded353a0f06b04467a43a368f28dc0db04862261380be`

v2.0 开发分支的确定性基准在该基线之上扩展（13 套、314+ 项），执行 `py -3.11 run_tests.py`，同样不使用网络与模拟兜底。

## 合规与定位

- 公开表面已去商业化：无 CTA、无定价、无购买/收款入口、无外部联系方式。
- 定位为离线、教育级回测研究与体检工具；不荐股、不预测、不承诺收益。
- v1.4.1 随包 EULA 为历史文本；开源许可与教育级非商业免责声明在 v2.0 开发分支统一切换。
