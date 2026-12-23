## 变更摘要

<!-- 简洁说明本次 PR 解决的问题、核心设计决策与改动范围 -->

关联 Issue：Fixes #

## 变更类型

- [ ] `feat`：新增纯通用基础能力或可选扩展点
- [ ] `fix`：缺陷修复或边界回归修复
- [ ] `security`：安全加固（密钥、鉴权、CSRF、SSRF、限流等）
- [ ] `refactor`：内部重构（无行为破坏）
- [ ] `docs`：文档、OpenAPI 契约或模板更新
- [ ] `chore`：构建、依赖、CI 或运维脚本调整

## 影响范围

- [ ] `packages/shared`（共享核心底座）
- [ ] `apps/portal`（用户账户门户）
- [ ] `apps/admin`（配套运营管理后台）
- [ ] `drizzle/`（数据库迁移与索引）
- [ ] `e2e/` / `.github/`（E2E 测试与 CI 流水线）
- [ ] `README.md` / OpenAPI / 文档

## 提交前自检清单

- [ ] 已本地运行并通过 `pnpm lint` 与 `pnpm typecheck`
- [ ] 已本地运行并通过 `pnpm test`（新增/修改逻辑已补充对应单元测试）
- [ ] 已验证 `pnpm build` 双端 Standalone 构建无报错（含 Edge Middleware 零 Node 依赖校验）
- [ ] 如涉及跨端行为、探针、安全头或 UI 变更，已验证 `pnpm test:e2e`
- [ ] 如涉及接口或前端文案改动，已同步更新双端 OpenAPI 3.1.0 契约与中英文 i18n
- [ ] 严格遵守「纯通用基础、零强业务耦合」原则，且未提交任何 `.env.local` 或敏感密钥
