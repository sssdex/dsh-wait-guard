# 审查与验收记录（fork 0.3.7 / 0.3.8）

本 fork 只补 HANDOFF 第 4 节的等待缺口（P0-2 / P0-3 / P1-6），其余规则与行为沿用上游。

## 基线与提交

| 项 | 值 |
| --- | --- |
| 上游 | Lion-Li-git/dsh-wait-guard（MIT），原样导入 commit `7995ba8df76d68b08e98a73caa339a13a082ec85`（0.3.6） |
| 本 fork 分支 | `fix/wait-policy-p0p1` |
| 补丁提交 | `6690621` P0-2/P0-3/P1-6（审查两轮后无改动） |
| 宿主 | DSH `0.2.2-rc.5`，Node `v24.19.0` |
| 测试 | `npm test`：48 例全绿（上游 35 例 + 新增 13 例） |

审查基线：`git diff 7995ba8..HEAD`。审查协议与提示词见 `dsh-sleep-guard` 的 `REVIEW.md`
（同一子代理同时审两个仓库）。

## 发布

| 项 | 值 |
| --- | --- |
| fork | https://github.com/sssdex/dsh-wait-guard |
| 分支 | `fix/wait-policy-p0p1` |
| 补丁提交 | `6690621` |
| 审查记录提交 | 本文件所在提交（分支头） |
| upstream remote | https://github.com/Lion-Li-git/dsh-wait-guard |

未向上游开 PR（按约定，用户明确要求时才开）。

## 审查结果

- **第一轮**：审查者对 wait-guard 未报任何问题，确认 `tools/pre-execute` /
  `tools/post-execute` / `exec.parent` / `jobs.get(id, caller)` / `wait_agent.timeout_ms`
  与 DSH 0.2.2-rc.5 一致；并确认 guard 拒绝时宿主仍会跑 `post-execute`，预占不会泄漏。
  同轮的 BLOCK 全部落在 sleep-guard。
- **第二轮、第三轮**：wait-guard 无改动，复核仍无问题；第三轮结论为 PASS。

审查者的原话（节选）：

> 六条上轮问题均已实际关闭……sleep-guard 576/576、wait-guard 48/48、`_accept.mjs`
> 28/28 全绿……wait-guard 无改动。
>
> # PASS …… 测试与判定：sleep-guard 587/587、wait-guard 48/48……仓库干净、
> 无 node_modules、LICENSE 在。

## 改动

| 编号 | 缺口 | 实现 |
| --- | --- | --- |
| P0-2 | `run_code` 的 `timeoutMs` 可到 600000，程序里的 JS 等待无人管 | `pre-execute`：`timeoutMs > programDeadlineMs`（默认 120000）即拒绝，并指向 `pwsh({ run_in_background: true })` + 结束回合；文案说明那是「单回合作业预算」 |
| P0-3 | `wait_agent` 只有单次上限、没有累计预算 | 单次 ≤ `waitAgentMaxMs`（60000，高于宿主默认 30000）；每 agent 在 `waitAgentWindowMs`（120000）内累计 ≤ `waitAgentBudgetMs`（60000）；放行时按请求额度预占，`post-execute` 按实际等待结算（已完成则几乎不花钱）；拒绝文案为「结束回合，完成通知开下一轮；不要用更小的 timeout 重试」 |
| P1-6 | 读到已完成 job 的无等待 `job_output` 也被算作状态探针，多 job 收件时第 4 个被误拒 | 直接 `job_output` 先 `ctx.get('jobs').get(id, agentId)`：非 `running` 视为取结果，不计探针并清零；`running` 才按探针计；服务缺失或查询失败 fail open |

## 验收矩阵

### 假宿主（`node D:\zcode文件\dsh-wait-guards\_accept.mjs`，28/28）

| 调用 | 结果 |
| --- | --- |
| `run_code {timeoutMs:600000}` | deny |
| `run_code {timeoutMs:120000}` | allow |
| `run_code {timeoutMs:180000}` | deny |
| `run_code` 无 `timeoutMs` | allow |
| `wait_agent {timeout_ms:600000}` | deny |
| `wait_agent {timeout_ms:30000}` × 3 | allow, allow, deny（累计 60 s） |
| `wait_agent {timeout_ms:60000}` 单次 | allow |
| `wait_agent {timeout_ms:60000}` 紧接着第二次 | deny |
| 等待立即返回（`post` 结算 ~0）后再请求 | allow（不占预算） |
| `job_output {job_id:'d1..d4', wait:false}`，job 均 completed | 全 allow |
| `job_output {job_id:'r1', wait:false}` × 4，job running | 前 3 allow，第 4 deny |
| `job_output {job_id:'r1', wait:true, timeout_ms:600000}`，running | deny |

单测另覆盖：`timeoutMs` 为字符串 / `null` / `NaN` / 负数时不判定、`waitAgentWindowMs` 过期
后预算重置、配置项 `waitAgentMaxMs` 生效、缺 jobs 服务时连续 6 次放行且不计数、
已完成 job 读取会清零探针连击。

### headless 端到端（真宿主）

同 sleep-guard 的临时 `link:` 安装，验收后已清理（`--dump-config` 计数 0）。

| 用例 | 结果 | session id |
| --- | --- | --- |
| `job_output(wait:true, timeout_ms:600000)`（后台 `Start-Sleep 120`） | `[wait-guard] job_output wait: true accepts at most 20000ms; got 600000ms.` | session-ef8c092b-ddd0-4d18-9ade-c1e895abcf98 |
| `wait_agent(600000)` | `[wait-guard] wait_agent takes at most 60000ms in one call; got 600000ms. End the turn; … Do not retry with a smaller timeout.`（无 `job_output` 字样） | session-8ac84ff4-d37f-44e2-a067-4d7862d0d5dc |
| 四个已完成 job 逐个 `job_output(wait:false)` | 全放行，4 个 job 均 `completed`，无 `status probe` 拒绝 | session-39ffa3ca-f504-41f6-a3be-25075f2d2815 |

环境限制（非本补丁问题）：headless profile 没有 `run_code` 工具，也没有真正的
`wait_agent`（模型工具表里是 `subagent`），所以 P0-2 / P0-3 的端到端只能由假宿主矩阵
与单测覆盖；`wait_agent` 的拒绝发生在 `tools/pre-execute`，因此 headless 里也能看到
guard 生效。desktop profile 里两者都存在。

## 兼容性

DSH `>=0.2.0`、cordis `>=4`、Node `>=22.19`，无运行时依赖。新增配置项
`waitAgentMaxMs` / `waitAgentBudgetMs` / `waitAgentWindowMs` 已补进 `lib/index.d.ts`。

## 第二轮补漏（0.3.8）

2026-12-08，在 0.3.7 之上补每回合累计缺口。基线 commit `f53ed98`，改动在工作区，未提交。

| 缺口 | 改动 |
| --- | --- |
| `run_code` 单次上限挡不住连发：实测 5×120s=600s 全放行 | `runCodeBudgetMs`（240000）按 `agent.phase.turn` 建台账；pre 按请求额度预占，post 按实际耗时结算，跑得快的程序几乎不花钱 |
| `wait_agent` 每 120s 时间窗重置，长回合可无限续 | 有 turn 时只按 turn 重置（同回合隔 200s 仍拒、新回合恢复）；无 turn 保留原 `waitAgentWindowMs`（fail open） |
| `job_output` 只按 job id 记账，换新 job 可绕过 | `jobOutputTurnBudgetMs`（60000）每回合总量，预占 + 结算；原 per-job 预算保留 |

测试 54/54（原 48 + 6）。两轮 BLOCK 全部落在 sleep-guard，wait-guard 的
`src/index.js` / `test/index.test.mjs` 在两轮之间未改动；复审确认原 48 条未改判、
无 turn 时 fail open、deny 不泄漏预占、`_accept.mjs` 28/28。
