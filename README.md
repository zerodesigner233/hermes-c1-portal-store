# digital-goods-storefront

[![ci](https://github.com/zerodesigner233/digital-goods-storefront/actions/workflows/ci.yml/badge.svg)](https://github.com/zerodesigner233/digital-goods-storefront/actions/workflows/ci.yml)

**C1 · 作品站 + 数字商品交付闭环（portal）**

订单状态机（7 状态 × 11 事件）、沙箱支付回调 HMAC-SHA256 验签 ±300s、四层幂等、一次性下载令牌（sha256 存储 / 72h / 限 5 次 / 退款撤销）、RBAC（viewer/user/admin）与审计。

---

- 来源：由 `hermes` 单仓库按项目拆分导出（commit `924da74`，2026-12-21）；共享内核 `platform/hermes_platform`、`requirements/`（SDLC W8 需求）、`design/`（SDLC W9 设计）、`docs/adr/` 已随仓库打包。
- 许可：MIT（根 `LICENSE`）。

## 快速开始

```bash
# 本仓库单测（scripts/run_tests.py，缺省目录自动跳过；Windows 用 D:/python/python.exe，Linux/mac 用 python3）
python scripts/run_tests.py

# 本地起 portal（/store /admin /login）
cd services/portal && PYTHONPATH=../../platform:. python -m uvicorn portal.app:app --port 8000

# 备份 3 库（store/audit/idempotency）；恢复用 restore.sh
cd services/portal && bash scripts/backup.sh
```

## 本仓库要点

C1 与 C2 合并为同一 FastAPI 应用 `services/portal`（本仓库含完整应用）；C1 重点：`portal/store/`（models / state_machine / payments / downloads）、`templates/store*`、`/admin/orders*`、`docs/adr/0006-store-state-machine.md`。

## 目录

| 路径 | 说明 |
|---|---|
| `platform/hermes_platform/` | 共享内核（config / errors / rbac / audit / logging / metrics / retry / idempotency） |
| `services/` 或 `audio/` `contrib/` | 本项目代码（见上） |
| `requirements/` | SDLC W8 需求分析：价值评估/优先级/画像/合规矩阵/风险登记册/MVP 边界/需求规格 |
| `design/` | SDLC W9 系统设计：基础设施/各项目子系统/OpenAPI/ER+迁移/可观测性 |
| `docs/adr/` | 架构决策 0001–0009 |
| `docs/00-整合总览.md` `docs/01-功能综合对照表.md` `docs/06-全生命周期覆盖与缺口.md` | 架构、原项目落点映射、生命周期核对 |
| `docs/qa/` `docs/case-studies/` | 质量报告、案例 |

## 与其他项目仓库的关系

hermes 为单仓库（1 共享内核 + 6 服务 + 1 Rust workspace）。为单独展示/部署拆成 8 个仓库：`recruitment-data-copilot`、`recruitment-announcement-qa`、`recruitment-data-platform`、`audio-plugin-knowledge-base`、`digital-goods-storefront`、`recruitment-insights-dashboard`、`deepgliss-audio-toolkit`、`audio-feature-analyzer`。A1/A2 共用 `services/copilot`，C1/C2 共用 `services/portal`，因此对应仓库含同一服务的完整副本；`platform/hermes_platform` 在各仓库是同一份副本，改动以主仓库为准再重新导出（`scripts/split_repos.py`）。
