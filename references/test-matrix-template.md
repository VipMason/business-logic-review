# Test Matrix Deliverable Specification (`{topic}测试矩阵.md`)

Produce the Simplified Chinese handoff matrix `{topic}测试矩阵.md` alongside `{topic}业务梳理.md` and `{topic}逻辑流程图.html` (or a scoped regression slice for cross-surface/state-machine change impact reviews). Keep these authoring rules in English; write the generated `{topic}测试矩阵.md` in **Simplified Chinese (zh-CN)** using actual verified module names, routes, roles, rules, and identifiers from the inspected project.

---

## 1. Architecture-First Adaptive Scoping

Before generating scenarios, inspect the target repository's **actual architecture** instead of blindly applying boilerplate templates or assuming specific frameworks/surfaces exist:

1. **System & service topology**: Monolith, modular monolith, microservices, serverless/BFF, event-driven workers/cron jobs, or static SPA + API.
2. **Actual client surfaces present in the repo**: Identify only the real user/operator surfaces present (e.g., `web管理端`, `移动端H5`, `客户端H5`, `微信小程序`, `原生App`, `开放API/回调`, `CLI/定时任务`). Never invent test rows for non-existent surfaces; mark unused columns or dimensions as `N/A` if helpful for clarity.
3. **Storage & integration footprint**: Relational DB, Redis/caches, message queues, external RPC/HTTP webhooks, payment gateways, SMS/IM providers.
4. **Existing test infrastructure**: Detect real unit/integration test runners already in the project (e.g., JUnit/Maven, Vitest/Jest, pytest, Go test, Playwright/Cypress) so `[Unit]` / `[API]` cases align with how the project actually runs code.
5. **Domain-specific risk adaptation**: Keep core engineering invariants while adding domain-specific non-standard cases where the project warrants them (e.g., double-entry balance/proration in finance, oversell locking in inventory, SLA escalation & rule thresholds in service/clinical workflows, offline sync conflict resolution in mobile/IoT).

At the top of `{topic}测试矩阵.md`, include a brief **架构适配声明** block (3–6 lines) summarizing the detected stack, active surfaces, data stores, existing test runners, and which scenario dimensions were tailored or marked `N/A`.

---

## 2. Deliverable Structure & 11-Column Table Schema

Organize `{topic}测试矩阵.md` with:

1. **Header & Coverage Summary Block**:
   - Reference `{topic}业务梳理.md`, `{topic}逻辑流程图.html`, and `business-docs/启动部署/{topic}启动与部署.md` (when present)
   - Summarize architecture profile (`技术栈 / 实际端形态 / 现有单测套件`)
   - Live execution counter table (updated surgically by `business-logic-qa` after each module run):
     `优先级 | 总用例数 | 已通过 | 不通过 | 阻塞 | 跳过(含线上只读保护) | 待测`
2. **Module-by-Module Sections** (`## M01 <模块名称>` ...):
   - Group cases by top-level product/business module so `business-logic-qa` can consume and execute one module end-to-end per cycle.
   - Use the **exact 11-column Simplified Chinese table header** below:

```markdown
| 用例ID | 关联S/R/Q | 所属模块 | 应用形态 | 场景分类 | 优先级 | 验证层级 | 测试场景(Given/When/Then) | 允许环境 | 执行状态 | 关联缺陷 |
|---|---|---|---|---|---|---|---|---|---|---|
```

### Field Conventions
- **`用例ID`**: Stable globally unique ID (`T01`, `T02`, ... or module-prefixed `T-ORD-01`). Never renumber existing IDs when appending new cases.
- **`关联S/R/Q`**: Trace back to step (`S01`), rule (`R01`), metric (`M01`), or open question (`Q01`) from `{topic}业务梳理.md`.
- **`所属模块`**: Matches the section heading / top-level UI or domain module name.
- **`应用形态`**: Exact surface(s) involved from the repo (e.g., `web管理端`, `移动端H5`, `客户端H5`, `微信小程序`, `Web↔H5双向`, `后端接口/单元测试`, `定时任务`).
- **`场景分类`**: One of the 8 core dimensions below (or a clearly named domain-specific extension).
- **`优先级`**: `P0`, `P1`, or `P2`.
- **`验证层级`**: `[UI]`, `[API]`, `[Unit]`, or `[Job]` (comma-separated if a scenario requires paired UI + Unit verification).
- **`测试场景(Given/When/Then)`**: Concise single-cell `前置条件(Given) -> 操作/输入(When) -> 预期结果(Then)` covering both positive outcomes and failure guards.
- **`允许环境`**:
  - `local/staging/prod` (safe read-only or non-destructive check)
  - `local/staging` (writes using synthetic/canary test subjects with cleanup)
  - `local` (destructive/isolated checks: empty-DB init, fault injection, cascade delete, isolated unit/integration scripts)
- **`执行状态`**: Initialized as `待测`. Updated by QA runs to `通过`、`不通过`、`阻塞` or `跳过(原因)`.
- **`关联缺陷`**: Initialized as `—`. Linked to the QA draft file & row number once failed (e.g., `[qa-test-draft.md #21](../测试底稿/qa-test-draft.md)` or `#21`).

---

## 3. Eight Core Scenario Dimensions (Tailor to Architecture)

Do **not** stop at happy paths. For each module, systematically derive non-standard, adversarial, and boundary cases across these 8 dimensions (dropping or adapting only those genuinely `N/A` to the architecture):

1. **正常主干 (`正常主干`)**: Primary end-to-end happy path from entry point to observable completion, including automatic downstream creation and metric updates.
2. **异常与逆向流转 (`异常/逆向`)**: Reject, return, cancel, reschedule, overdue, suspend, partial batch failure, and duplicate-submit / retry idempotency.
3. **状态机越界与前置守卫 (`状态守卫`)**: Skipping mandatory prerequisites (e.g., resolving without handling, publishing without review), reversing terminal states, editing archived/locked records, concurrent/double execution.
4. **跨端与跨模块一致性 (`跨端一致性`)**: Two-way mutations between existing surfaces (e.g., Web ↔ Mobile H5 ↔ Client Portal ↔ Mini-Program, or Service A ↔ Service B): counts, statuses, scope labels, notifications, and timeline alignment.
5. **角色权限、数据范围与路由边界 (`权限/路由边界`)**: Menu visibility vs. API enforcement (IDOR / direct URL access), org/tenant/owner row-level isolation, cross-role action rejection, unauthenticated access, unknown sub-route fallback (e.g., mobile URL falling back to desktop dashboard).
6. **空态、脏数据与数值/口径边界 (`数据/口径边界`)**: Fresh/clean DB with unseeded dictionaries, `NULL` / empty-string / `0`-denominator metrics (`List/Set.of` NPE traps), exact age/date cutoffs, same-phone/duplicate-name matching, and idempotent re-sync counter accuracy.
7. **级联失效/删除与孤儿数据 (`级联/孤儿`)**: Soft-deleting, invalidating, or cancelling a master entity (e.g., user, order, plan, tag) and verifying whether downstream tasks, child records, alerts, cache fields, and portal views are cleanly cascaded or leave stale/broken (`0` / `—`) orphan UI.
8. **外部集成缺失与降级兜底 (`外部降级`)**: Missing credentials/disabled integrations (SMS, IM/企微 webhook, third-party ERP/HIS, payment, object storage, AI/TTS) failing gracefully with actionable user guidance instead of raw `500` errors, duplicate error toasts, or false success messages.

---

## 4. Prioritization (`P0`/`P1`/`P2`) & Layer Assignment (`[UI]`/`[API]`/`[Unit]`)

- **`P0` (Must Verify Every Cycle)**: Blockers on fresh/clean init, auth/IDOR bypasses, financial/core data corruption, state-machine guard bypasses, cross-surface split-brain identities/断层, cascading orphan corruption, or unguarded `500`/NPE crashes.
- **`P1` (Must Verify Core Acceptance)**: Standard business workflows, reject/cancel/retry branches, search/filter/enum mapping, KPI vs. drill-down metric parity, import/export integrity, and downstream linkage (`R01..Rn`).
- **`P2` (Opportunistic / Regression Polish)**: Leftover legacy domain copy, placeholder strings, minor chart/layout issues, missing non-critical tooltips, and extreme string length polish.

### Layer Placement Guideline
- Assign **`[UI]`** to navigation, visual feedback, filter/sort wiring, form Enter-key/prefill behavior, state badge colors, chart rendering, file downloads, and cross-surface UI visibility.
- Assign **`[API]`** or **`[Unit]`** to pure calculation formulas (scoring, proration, sync `repaired` deltas), `null`/`Set.of` edge inputs, state-machine transition guards, race/duplicate-submit idempotency, permission checks via direct endpoint calls, and complex SQL/aggregation denominator checks.
