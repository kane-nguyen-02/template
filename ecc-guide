# ECC Kit — Hướng dẫn dùng hiệu quả (Cursor / Claude)

> Dành cho người mới lẫn AI-agentic. Mục tiêu: hiểu **từng thành phần**, **luồng 1 prompt đi qua đâu**, **khi nào dùng cái gì**, và **template đã chứng minh** để tăng chất lượng output / giảm token lãng phí.
>
> Repo này: **ECC v1.10.0** (`.cursor/`) + **CCG** (multi-model Codex / Antigravity `agy`) + rules dự án (NestJS / Prisma / APISIX).

---

## 0. ECC là gì — hình dung 30 giây

**Everything Claude Code (ECC)** không phải “một model”. Nó là **bộ harness** (khung vận hành) giúp AI coding:

| Không có ECC | Có ECC |
|--------------|--------|
| Chat tự do, dễ lan man, tốn token | Luồng có cổng: Plan → TDD → Review → Commit |
| Agent tự đoán convention | Rules / skills ép chuẩn dự án |
| 1 model làm mọi việc | Chia việc: agent chuyên môn + dual-model (Codex/agy) |
| Lỗi lặp lại mỗi session | Hooks + learning giữ hành vi an toàn |

**Công thức thực dụng:**

```text
Intent rõ (prompt) 
  + Surface đúng (command / skill / agent)
  + Guardrail tự động (rules / hooks)
  + Tool đúng lúc (MCP / script)
  = Output tốt, ít vòng sửa, ít token thừa
```

---

## 1. Bản đồ thành phần (taxonomy)

Hãy nghĩ ECC như một **xưởng phần mềm mini**:

```text
┌─────────────────────────────────────────────────────────────┐
│  BẠN (prompt / slash command)                               │
└───────────────────────────┬─────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  HOOKS (gác cổng tự động — trước/sau mọi hành động)         │
└───────────────────────────┬─────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  RULES (luật luôn đúng — coding / security / git…)          │
│  AGENTS.md (hiến chương agent-first)                        │
└───────────────────────────┬─────────────────────────────────┘
                            ▼
┌──────────────┬──────────────┬──────────────┬────────────────┐
│  COMMANDS    │  SKILLS      │  AGENTS      │  MCP / SCRIPTS │
│  (lối vào)   │  (playbook)  │  (chuyên gia)│  (tay chân)    │
└──────────────┴──────────────┴──────────────┴────────────────┘
                            ▼
                    Code / Plan / PR / Report
```

### 1.1 Agents — “chuyên gia được giao việc”

**Là gì:** File mô tả role + quy trình chuyên biệt (ví dụ `planner`, `code-reviewer`, `tdd-guide`). Agent chạy như **subagent**: nhận brief hẹp, trả kết quả, không “ôm” cả chat.

**Công dụng:** Giảm nhiễu context; mỗi agent chỉ mang đúng kiến thức domain.

**Khi nào dùng:**

| Agent | Khi nào |
|-------|---------|
| `planner` / `/plan` | Feature mới, refactor lớn, yêu cầu mơ hồ |
| `architect` | Quyết định kiến trúc, trade-off |
| `tdd-guide` / `/tdd` | Viết/sửa logic có test |
| `code-reviewer` / `/code-review` | Sau khi vừa sửa code |
| `security-reviewer` | Auth, payment, input user, trước commit nhạy cảm |
| `build-error-resolver` / `/build-fix` | Build/type lỗi |
| `typescript-reviewer` | Review TS/NestJS (dự án này) |
| `database-reviewer` | Schema Prisma, query, index |
| `e2e-runner` / `/e2e` | Flow người dùng quan trọng |
| Language `*-reviewer` / `*-build-resolver` | Go/Rust/Java/… khi đụng stack đó |

**Cách hoạt động:** Lead (model chính) `Task`/`spawn` agent → agent chỉ đọc/sửa trong scope → trả báo cáo → Lead tổng hợp. Agent tốt = **brief rõ + file ownership rõ**.

**Đường dẫn:** `.cursor/agents/*.md` (~48 agents).

---

### 1.2 Commands — “nút bấm quy trình”

**Là gì:** Slash command (`.cursor/commands/*.md`). Khi bạn gõ `/plan ...`, Cursor **nhét toàn bộ file command vào prompt** → model phải tuân thủ workflow trong đó.

**Công dụng:** Chuẩn hóa bước làm việc; giảm prompt tự viết dài.

**Nhóm command quan trọng (dự án này):**

| Nhóm | Commands | Mục tiêu |
|------|----------|----------|
| Lập kế hoạch | `/plan`, `/multi-plan`, `/prp-prd`, `/prp-plan` | Plan trước khi code |
| Thực thi | `/multi-execute`, `/tdd`, `/feature-dev` | Implement có cổng |
| Full vòng | `/multi-workflow` | Research→…→Review (Codex+agy) |
| Chuyên FE/BE | `/multi-frontend`, `/multi-backend` | Dual-model theo domain |
| Chất lượng | `/code-review`, `/verify`, `/quality-gate`, `/e2e` | Gate trước merge |
| Build | `/build-fix`, `/go-build`, … | Sửa lỗi biên dịch |
| Meta | `/prompt-optimize`, `/context-budget`, `/learn`, `/checkpoint` | Tối ưu harness |
| Session | `/save-session`, `/resume-session`, `/sessions` | Giữ ngữ cảnh dài |

**Khi nào dùng command thay vì chat thường:** Bất kỳ việc có **≥3 bước** hoặc cần **gate xác nhận** (plan → approve → code).

---

### 1.3 Skills — “sách hướng dẫn chuyên sâu”

**Là gì:** Thư mục `SKILL.md` (`.cursor/skills/<name>/`). Model **đọc skill khi liên quan** (auto hoặc bạn `@` / nhắc tên). Skills dài hơn rules; chứa pattern, checklist, anti-pattern.

**Công dụng:** Knowledge on-demand — không nhồi hết vào mọi prompt.

**Ví dụ hữu ích với d-token:**

| Skill | Khi nào |
|-------|---------|
| `backend-patterns` | NestJS module, service, DTO |
| `tdd-workflow` | RED→GREEN→REFACTOR |
| `api-design` | Endpoint mới, response envelope |
| `verification-loop` | Verify trước khi Done |
| `strategic-compact` | Context gần đầy |
| `configure-ecc` | Cài/tối ưu ECC |
| `hookify-rules` | Tự tạo rule từ transcript |
| Language skills (`golang-*`, `rust-*`, …) | Khi đụng stack đó |

**Khác rules:** Rules = luôn áp dụng (ngắn). Skills = load khi cần (dài, sâu).

**Policy ECC:** `skills/` là surface chính; `commands/` là lối vào tương thích.

---

### 1.4 Rules — “hiến pháp luôn bật”

**Là gì:** `.cursor/rules/*.mdc` — luôn (hoặc theo glob) inject vào context.

**Công dụng:** Ép coding style, security, git, testing — không phụ thuộc bạn có nhớ nhắc hay không.

**Ví dụ:** `common-security.mdc`, `common-testing.mdc`, `typescript-coding-style.mdc`, cộng rules dự án (`apisix-gateway.mdc`, frontend, …).

**Khi nào sửa rules:** Convention ổn định của team. Không nhét quy trình dài vào rules (đưa sang skill/command).

---

### 1.5 Hooks — “gác cổng không cần nhớ”

**Là gì:** Script chạy theo event (`.cursor/hooks.json` + `.cursor/hooks/*.js`).

**Công dụng:** An toàn + chất lượng tự động, không tốn token “nhắc lại”.

| Event | Việc làm (tóm tắt) |
|-------|---------------------|
| `sessionStart` | Nạp context môi trường / session |
| `sessionEnd` | Lưu state, học pattern |
| `beforeSubmitPrompt` | Cảnh báo secret trong prompt (`sk-`, `ghp_`, …) |
| `beforeShellExecution` | Chặn `--no-verify`, cảnh báo push nguy hiểm |
| `afterFileEdit` | Format / TS check / cảnh báo `console.log` |
| `beforeReadFile` | Cảnh báo đọc `.env` / key |
| `before/afterMCPExecution` | Audit MCP |
| `subagentStart/Stop` | Observability agent |
| `preCompact` / stop | Gợi ý compact, dọn |

**Bạn không “gọi” hooks** — chúng chạy ngầm. Muốn thêm hành vi → `/hookify` hoặc skill `hookify-rules`.

---

### 1.6 MCP — “cắm tay vào hệ thống ngoài”

**Là gì:** Model Context Protocol — tool server (GitHub, Jira, DB, browser, Redis, APISIX, …). Config mẫu: `.cursor/mcp-configs/mcp-servers.json`; project có thể override `.cursor/mcp.json`.

**Công dụng:** AI thao tác thật (query DB, đọc PR, gọi gateway) thay vì đoán.

**Nguyên tắc tiết kiệm token:**

1. Chỉ bật MCP **đang dùng** trong session.
2. Prefer MCP chuyên biệt hơn scrape cả repo.
3. Với kiến trúc nội bộ: dùng codegraph / graphify **trước** khi Grep mù.

---

### 1.7 Scripts — “tiện ích Node chạy bởi hooks/commands”

**Là gì:** `.cursor/scripts/**` — cài đặt, hook helpers, session manager, quality-gate, …

**Công dụng:** Logic deterministic (không LLM) → rẻ, ổn định. Ví dụ block `--no-verify`, log session, quality gate.

---

### 1.8 AGENTS.md — “tuyên ngôn điều phối”

File `.cursor/AGENTS.md`: nguyên tắc Agent-First, TDD, Security, bảng agent, policy skills vs commands. Lead agent nên đọc khi bắt đầu session lớn.

---

### 1.9 CCG / multi-model (bổ sung quan trọng cho repo này)

ECC commands `multi-*` gọi `~/.claude/bin/codeagent-wrapper`:

| Backend | CLI | Vai trò |
|---------|-----|---------|
| `codex` | Codex | Backend / logic authority |
| `antigravity` | `agy` | Frontend / UX authority |
| ~~`gemini`~~ | ~~gemini CLI~~ | **Legacy — không dùng** |

External model **không ghi file**; Claude/Cursor apply code. Session ID: `CODEX_SESSION` / `ANTIGRAVITY_SESSION`.

---

## 2. Một prompt đi qua những bước nào?

### 2.1 Luồng runtime (Cursor + ECC)

```text
1. Bạn gõ prompt hoặc /command
        │
2. beforeSubmitPrompt (hook)
   └── quét secret trong prompt
        │
3. Context assembly
   ├── Rules (.mdc) luôn có
   ├── AGENTS.md / project rules
   ├── Nội dung Command (nếu slash)
   ├── Skills liên quan (nếu match)
   └── (tuỳ chọn) MCP tool schemas
        │
4. Model Lead suy luận
   ├── Đọc file / Grep / MCP
   ├── Spawn Agent (Task) nếu cần
   ├── Gọi codeagent-wrapper (Codex/agy) nếu multi-*
   └── Edit / Shell
        │
5. Hook theo hành động
   ├── before/after Shell
   ├── after FileEdit
   ├── before/after MCP
   └── subagent start/stop
        │
6. Kết quả → bạn
        │
7. sessionEnd / learn / checkpoint (nếu bật)
```

### 2.2 Luồng nghiệp vụ “đúng chuẩn ECC” (nên bắt chước)

```text
Intent
  → Clarify / Plan          (/plan hoặc /multi-plan)
  → User APPROVE            (gate — đừng skip)
  → Implement + TDD         (/tdd hoặc /multi-execute)
  → Review                  (/code-review + security nếu cần)
  → Verify                  (/verify, test, lint)
  → Commit / PR
  → Capture lesson          (/learn hoặc quyết định vào memory/docs)
```

**Anti-pattern tốn token:** nhảy thẳng “viết hết feature” không plan → sửa 5 vòng vì scope lệch.

---

## 3. Phối hợp thành phần — ai gọi ai?

| Thành phần | Gọi / kích hoạt bởi | Kết hợp với |
|------------|---------------------|-------------|
| Command | Bạn (`/…`) | Agent bên trong command; skills được command chỉ định |
| Agent | Lead hoặc command | Rules (vẫn áp); không cần load hết skills |
| Skill | Auto-match hoặc “dùng skill X” | Command/agent đọc SKILL.md rồi làm |
| Rule | Luôn | Mọi thứ |
| Hook | Event hệ thống | Script |
| MCP | Agent khi cần data ngoài | Hooks audit |
| Multi-model | `/multi-*` | Codex + agy song song → Lead tổng hợp |

**Quy tắc vàng phối hợp:**

1. **1 việc chính / 1 message** — đừng “vừa plan vừa implement vừa review PR”.
2. **Plan xong mới code** — trừ bug 1-file rõ ràng.
3. **Review ngay sau edit** — context còn nóng, rẻ hơn review muộn.
4. **Parallel chỉ khi file không giao nhau** — multi-agent / TeamCreate.
5. **Dual-model khi có FE+BE hoặc quyết định kiến trúc** — không dual-model cho typo.

---

## 4. Decision tree — nên dùng gì?

```text
Bạn cần gì?
│
├─ Hỏi “file X ở đâu / flow Y?” 
│     → Chat + codegraph/MCP (không cần /multi-*)
│
├─ Bug nhỏ 1–2 file, nguyên nhân rõ
│     → Chat thẳng → /tdd nếu đụng logic → /code-review
│
├─ Feature mới / scope > 1 module
│     → /plan hoặc /multi-plan → approve → /multi-execute hoặc /tdd
│
├─ Full-stack + muốn Codex∥agy từng phase
│     → /multi-workflow
│
├─ Chỉ UI/UX
│     → /multi-frontend
│
├─ Chỉ API/DB/logic
│     → /multi-backend hoặc /plan + typescript/database reviewer
│
├─ ≥3 file độc lập, cần parallel writers
│     → multi-agent / /ccg:team (sau khi đã có plan)
│
├─ Build đỏ
│     → /build-fix
│
├─ Trước merge / PR
│     → /code-review + security-reviewer + /verify
│
└─ Context đầy / session dài
      → /checkpoint → /context-budget hoặc compact → /resume-session
```

### `/multi-workflow` vs multi-agent (nhắc lại)

| | `/multi-workflow` | multi-agent |
|--|-------------------|-------------|
| Trục | Đa **model** (Codex + agy) | Đa **agent** (Scout/Worker/Soldier) |
| Ai viết code | Lead (Claude/Cursor) | Worker được giao file |
| Output | Plan + code + dual review theo phase | Diff song song + báo cáo team |
| Dùng khi | Cần góc nhìn FE/BE chéo | Cần tốc độ parallel + khóa file |

Có thể **kết hợp:** `/multi-plan` → approve → multi-agent execute → `/code-review`.

---

## 5. Playbook theo loại việc (Epic / Feature / Bug / Docs / Đổi spec)

> Đây là “sổ tay vận hành” hàng ngày. Mỗi mục: **bước làm gì → dùng agentic gì → output kỳ vọng → tránh gì**.

### 5.0 Bản đồ nhanh

| Loại việc | Entry | Agentic chính | Artifact |
|-----------|-------|---------------|----------|
| Epic mới | Brief → spec folder | `architect` + `/multi-plan` (hoặc BA gate) | `.specs/features/<epic>/` |
| Feature mới | `/multi-plan` → approve → execute | Codex∥agy + `tdd-guide` + reviewers | `plan-xx.md`, `tasks.md`, code |
| Bugfix | Prompt hẹp + explore | `tdd-guide` / chat; **không** dual-model trừ khi phức tạp | failing test + minimal fix |
| Docs | Mục tiêu docs rõ | `doc-updater`, `/update-docs`, `documentation-lookup` | `docs/` hoặc API/Swagger |
| Đổi spec / đổi feature | Diff yêu cầu trước | `/plan` hoặc plan-xx mới; **đóng** task cũ | `plan-xx+1.md`, ADR ngắn |

---

### 5.1 Epic mới — bắt đầu như thế nào?

**Epic** = nhóm nhiều feature liên quan (ví dụ “AI matching loan”, “thu nợ tự động”). Đừng nhảy code ngay.

```text
1. Viết brief 5–10 dòng (mục tiêu, actor, out-of-scope, KPI)
2. Tạo folder: .specs/features/<epic-or-feature-name>/
3. Spec: Given/When/Then + REQ-001… + size XS–XL
4. Nếu size ≥ M: design.md (API, data, sequence) — agent architect
5. tasks.md: atomic + file ownership + APISIX task nếu có HTTP mới
6. GATE: bạn approve trước khi /multi-execute
7. Chia epic → feature slices (mỗi slice 1 plan-xx hoặc 1 PR)
```

**Agentic hiệu quả:**

| Bước | Dùng |
|------|------|
| Phân rã epic | `architect` hoặc `/plan` (Lead hỏi / bạn confirm UNCLEAR) |
| Soi codebase “đã có gì” | Scout / codegraph / explore — **chỉ đọc** |
| Plan từng slice | `/multi-plan` (Codex backend + agy FE nếu có UI) |
| Parallel nhiều slice độc lập | multi-agent **sau** khi mỗi slice đã có plan + file lock |
| Theo dõi | `.specs/project/STATE.md` (epic hiện tại, blocker, quyết định) |

**Tránh:** `/multi-workflow` cho cả epic trong 1 session → context nổ, token cháy. Làm **theo slice**.

**Template prompt epic:**

```text
Epic brief: <tên>
Goal: <1 câu>
Actors: <...>
Must-have / Nice-to-have / Out of scope
Constraints: NestJS+Prisma, APISIX 9080 nếu API mới, không phá flow X
Deliverable now: ONLY .specs/features/<name>/{spec,design?,tasks}.md — no code.
Flag UNCLEAR-xxx nếu thiếu info.
```

---

### 5.2 Feature mới — triển khai + agentic

**Thứ tự chuẩn (đã chứng minh trên harness này):**

```text
[Session Plan]
  /multi-plan <feature + acceptance>
       → artifacts + ANTIGRAVITY_SESSION / CODEX_SESSION
  Bạn review → chỉnh → approve

[Session Implement]   ← tách session nếu plan dài
  /multi-execute .claude/plan/<name>.md
    hoặc: /tdd từng TASK trong tasks.md
  Nếu ≥3 cụm file độc lập: multi-agent với owned_files
  Route mới? → cập nhật docker/apisix/apisix.yaml + restart apisix

[Session Quality]
  /code-review (+ typescript-reviewer / database-reviewer)
  security-reviewer nếu auth/PII/payment
  /verify hoặc pnpm test scoped
  GATE trước merge
```

**Map agentic:**

| Phase | Command / Agent | Model ngoài |
|-------|-----------------|-------------|
| Research + plan | `/multi-plan` | Codex + `agy` (antigravity) |
| Chỉ BE | `/multi-backend` hoặc execute route B | Codex |
| Chỉ FE (repo FE) | `/multi-frontend` | `agy` |
| Implement logic | Lead + `tdd-guide` | — |
| Parallel files | multi-agent Workers | — |
| Review | `/code-review`, language reviewers | optional dual review |
| Docs API | Swagger trong Nest + `/update-docs` nếu cần | — |

**Định nghĩa Done feature:**

- [ ] Behavior khớp acceptance / REQ
- [ ] Unit test (happy + error chính)
- [ ] Không đụng file ngoài tasks
- [ ] APISIX nếu có route mới
- [ ] Review Critical = 0

---

### 5.3 Bug fix — áp dụng thế nào?

**Nguyên tắc:** hẹp, tái hiện, test trước, minimal diff. Dual-model **hiếm khi** cần.

```text
Severity?
├─ P0/P1 (prod down / tiền / bảo mật)
│    1) Reproduce + log (không paste secret)
│    2) Explore (codegraph) — chưa sửa
│    3) /tdd: failing test khóa bug
│    4) Fix tối thiểu
│    5) security-reviewer nếu liên quan auth/data
│    6) /code-review + verify verify
│
└─ P2/P3 (glitch / edge)
     Chat hẹp → test nếu rẻ → fix → /code-review
```

**Agentic:**

| Tình huống | Dùng |
|------------|------|
| Biết file/symbol | Chat + `tdd-guide` |
| Không biết gốc | Scout/explore trước; **cấm** multi-execute mù |
| Build/type đỏ sau fix | `/build-fix` |
| Regression nhiều module | `/plan` “blast radius” rồi mới sửa |

**Template:**

```text
Bug: <symptom>
Expected / Actual:
Suspect: <path hoặc symbol>
Reproduce: <steps>
Scope: minimal fix + unit test. No refactor. No drive-by.
```

**Tránh:** `/multi-workflow`, spawn 5 agent, hoặc “refactor luôn cho sạch” trong cùng PR bugfix.

---

### 5.4 Khi cần docs — làm thế nào?

Phân loại docs trước (tránh viết lung tung):

| Loại | Mục đích | Cách làm |
|------|----------|----------|
| **Lookup lib/API ngoài** | “Nest/Prisma/X dùng sao?” | Skill `documentation-lookup` / `/docs` (Context7) — **không** bịa từ memory |
| **Đồng bộ docs dự án** | README, env, scripts, API | `/update-docs` hoặc agent `doc-updater` |
| **Feature / ADR** | Quyết định + REQ | Viết trong `.specs/features/<name>/` hoặc `docs/` khi cần lâu dài |
| **Codemap** | Bản đồ module | `/update-codemaps` nếu có trong kit |
| **Swagger** | Contract API Nest | Sửa DTO + `@ApiResponse` trong code (bắt buộc khi thêm API) |

**Quy trình docs hiệu quả (ít token):**

```text
1) Nêu audience + 1 câu mục tiêu docs
2) Chỉ định source of truth (code / OpenAPI / .env.example)
3) /update-docs hoặc doc-updater — chỉ file liệt kê
4) Không nhân bản: đã có trong spec thì đừng copy sang 3 README
```

**Template:**

```text
/update-docs
Audience: backend dev mới vào module ai-recommend
Sources: services/project/src/modules/ai-recommend/**, APISIX route nếu có
Output: docs/ hoặc section trong README — ngắn, bảng endpoint, không essay.
Do not invent APIs not in code.
```

---

### 5.5 Đổi spec / thay đổi tính năng giữa chừng

**Quan trọng:** đừng “sửa code theo miệng” khi đã có plan cũ — sẽ lệch tasks, test, APISIX.

```text
1. Viết CHANGE LOG yêu cầu (delta):
   - Giữ nguyên / Thêm / Sửa / Xóa (REQ-xxx)
2. Cập nhật artifact (không xóa lịch sử):
   - plan-xx+1.md (hoặc sửa tasks.md + ghi “Changed: …”)
   - Đánh dấu task cũ cancelled / superseded
3. /plan hoặc /multi-plan với prompt “DELTA ONLY — so với plan-0N”
4. Bạn approve delta
5. Implement chỉ phần delta (+ test cập nhật)
6. Review + verify regression path cũ vẫn pass
7. Ghi quyết định vào memory/decisions.md hoặc ADR ngắn nếu trade-off lớn
```

**Agentic:**

| Việc | Dùng |
|------|------|
| Phân tích impact | `architect` hoặc codegraph impact trước khi sửa |
| Plan delta | `/multi-plan` (nhẹ hơn epic) hoặc `/plan` |
| Implement | `/multi-execute` trỏ plan mới; hoặc chat hẹp “chỉ TASK-0xx” |
| Tránh conflict | Huỷ / đừng resume SESSION cũ nếu ngữ cảnh plan đã lệch — **session mới** |

**Template delta:**

```text
/multi-plan
DELTA to feature <name> (base: plan-0N.md)
Keep: REQ-001, REQ-002
Change: REQ-003 now <mô tả mới>
Add: REQ-004 <...>
Remove: REQ-005
Constraints: minimal code churn; update tests; list APISIX if routes change.
Output: plan-0N+1.md + updated tasks.md only. No code.
```

**Tránh:** sửa production trước khi cập nhật spec/tasks → “docs nói A, code làm B”.

---

### 5.6 So sánh 5 loại (nhìn một phát)

```text
Epic     ──► Spec/Design/Tasks ──► nhiều Feature slices
Feature  ──► multi-plan ──► approve ──► execute+TDD ──► review
Bug      ──► reproduce ──► failing test ──► minimal fix ──► review
Docs     ──► chọn loại ──► source-of-truth ──► update-docs / lookup
Spec Δ   ──► delta REQ ──► plan mới ──► approve ──► implement delta
```

---

### Playbook phụ — Refactor lớn

```text
1) /plan hoặc architect — file ownership matrix
2) Approve
3) multi-agent theo cụm file (không overlap)
4) /code-review sau mỗi cụm
5) /verify toàn bộ
```

### Playbook phụ — Chỉ cần ý kiến, chưa code

```text
/multi-plan hoặc /plan → dừng ở Gate; không execute
```

---

## 6. Tối ưu token & hiệu suất (Cursor / Claude)

### 6.1 Nguyên tắc cắt token

| Làm | Tránh |
|-----|--------|
| Prompt: mục tiêu + ràng buộc + Definition of Done | “Làm giúp tôi cái này” mơ hồ |
| Chỉ định file/module | “Đọc cả repo rồi tính” |
| 1 phase / 1 turn | Plan+code+review+docs trong 1 tin |
| Dùng `/plan` rồi session mới cho execute | Session 200k token rồi mới code |
| `@file` / path cụ thể | Paste cả file lớn khi đã có trong workspace |
| MCP/codegraph có chọn lọc | Bật 15 MCP server mọi lúc |
| Compact / checkpoint khi >70% context | Tiếp tục nhồi tới khi model quên đầu |

### 6.2 Chiến lược session

```text
Session 1 — Research/Plan   (nông, nhiều đọc)
Session 2 — Implement       (sâu, ít file)
Session 3 — Review/Verify   (diff-focused)
```

Chuyển session bằng: artifact `.specs/.../plan-xx.md` + `/checkpoint` / `/save-session`.

### 6.3 Model routing thực dụng

| Việc | Gợi ý |
|------|--------|
| Orchestrate / apply code | Cursor Lead (Composer/Claude) |
| Backend analysis / hard logic | Codex qua `/multi-*` |
| FE/UX analysis | Antigravity (`agy`) |
| Việc nhỏ 1 file | 1 model, không dual |

Dual-model = **đắt** nhưng **đáng** khi trade-off kiến trúc / UX; không dùng cho rename biến.

### 6.4 Định nghĩa Done trước khi chạy

Trong mọi prompt lớn, luôn có:

```text
Done when:
- [ ] Behavior X
- [ ] Tests Y pass
- [ ] No unrelated files changed
- [ ] (Nếu API mới) APISIX updated
```

→ Giảm vòng “làm thêm cho chắc”.

---

## 7. Prompt templates (copy dùng được)

### T1 — Plan (an toàn, ít token)

```text
/plan
Context: NestJS module `services/project/src/modules/<x>`
Goal: <1 câu>
Users: <ai dùng>
Constraints:
- Không đổi schema trừ khi bắt buộc (nêu rõ)
- Tuân API envelope { data, meta }
- Test Jest cho happy + 1 error path
Out of scope: <liệt kê>
Deliverable: plan từng bước + file chạm + rủi ro. CHƯA code.
```

### T2 — Multi-plan (dual-model)

```text
/multi-plan
Implement <tính năng> for loan_request type BORROW|LEND.
Acceptance:
- Given <...>, When <...>, Then <...>
Reuse existing ai-recommend module if possible.
Output artifacts under .specs/features/<name>/
Do not modify production code in this phase.
```

### T3 — Execute theo plan

```text
/multi-execute .claude/plan/<name>.md
Follow plan exactly. Minimal diff. Update unit tests first (TDD).
If blocked, stop and ask — do not expand scope.
```

### T4 — Bugfix hẹp

```text
Bug: <symptom>
Expected: <...>
Actual: <...>
Suspect: <path:line or symbol>
Reproduce: <steps>
Constraints: minimal fix; add/adjust unit test; no drive-by refactor.
```

### T5 — Review sau khi agent vừa sửa

```text
/code-review
Review only the files changed in this session related to <feature>.
Priority: correctness > security > regression > style.
Output: Critical / Warning / Info with file:line and fix hint.
```

### T6 — Spawn agent có ownership (multi-agent)

```text
You are Worker for task <id>.
Owned files ONLY:
- path/a.ts
- path/b.ts
Hard rules:
1) Do not edit other files
2) If need cross-file change → report blocker
3) Return: files changed, commands run, risks
```

### T7 — Tối ưu prompt (meta)

```text
/prompt-optimize
Rewrite my request below for: clarity, minimal scope, testable Done criteria,
and which ECC command/agent to use. Keep Vietnamese for user-facing text.
---
<prompt gốc>
```

### T8 — Context sắp đầy

```text
/checkpoint
Summarize: goal, decisions, files touched, open blockers, next 3 actions.
Then /context-budget — what to drop vs keep for resume.
```

---

## 8. Checklist “pro” trước mỗi việc lớn

- [ ] Đã chọn **đúng surface** (chat / `/plan` / `/multi-*` / agent)?
- [ ] Có **Done when** và **Out of scope**?
- [ ] Đã chỉ **module/file** thay vì cả monorepo?
- [ ] Có cần **dual-model** thật không?
- [ ] Sau code: **test + review** chưa?
- [ ] API mới: **APISIX** chưa?
- [ ] Secret không nằm trong prompt?
- [ ] Session có cần **tách** Plan vs Implement?

---

## 9. Bảng tra nhanh “triệu chứng → thuốc”

| Triệu chứng | Thuốc |
|-------------|--------|
| Agent code lan man | `/plan` + Done when; cấm execute chưa approve |
| Sửa xong lại vỡ chỗ khác | `/tdd` + `/verify` |
| Review muộn, quên context | `/code-review` ngay sau edit |
| Tốn tiền dual-model | Chỉ `/multi-*` khi FE+BE / kiến trúc |
| Context đầy, model đãng trí | `/checkpoint` → session mới + resume artifact |
| Lặp lại cùng lỗi git/security | Hook / `/hookify` / rule |
| Không biết convention Nest | skill `backend-patterns` + rules project |
| Build fail vòng vo | `/build-fix` (1 việc) |
| Feature quá to | multi-agent sau plan, chia file ownership |

---

## 10. Cấu trúc thư mục ECC trong repo này

```text
.cursor/
  AGENTS.md           # Hiến chương
  agents/             # ~48 chuyên gia
  commands/           # ~79 slash commands
  skills/             # Playbook on-demand
  rules/              # Luật luôn bật (*.mdc)
  hooks/ + hooks.json # Gác cổng
  scripts/            # Helper deterministic
  mcp-configs/        # Mẫu MCP
  ecc-install-state.json

~/.claude/            # CCG + codeagent-wrapper + prompts codex/antigravity
```

Artifact nghiệp vụ feature (không thuộc ECC core):

```text
.specs/features/<name>/plan-xx.md
.specs/features/<name>/tasks.md
.claude/plan/<name>.md          # bản runtime cho execute
```

---

## 11. Lộ trình học 7 ngày (áp dụng được ngay)

| Ngày | Việc |
|------|------|
| 1 | Đọc §1 + chạy `/plan` cho 1 việc nhỏ — **chưa code** |
| 2 | `/tdd` 1 bug nhỏ + `/code-review` |
| 3 | `/multi-plan` 1 feature vừa; đọc plan, chỉnh, chưa execute |
| 4 | `/multi-execute` theo plan đã approve |
| 5 | Thử dual-model chỉ phần FE hoặc BE (`/multi-frontend` hoặc backend) |
| 6 | Bật 1 MCP thật sự cần; tắt bớt MCP thừa |
| 7 | `/checkpoint` + `/learn` sau 1 feature; rút 3 rule/habit cá nhân |

---

## 12. Tóm tắt một dòng

> **Rules + Hooks giữ an toàn; Commands chọn đúng quy trình; Skills dạy sâu khi cần; Agents làm chuyên môn; MCP/Scripts là tay chân; Multi-model chỉ khi cần góc nhìn chéo — luôn Plan → Approve → TDD → Review → Verify.**

---

## Tham chiếu nhanh

- ECC upstream: https://github.com/affaan-m/ecc  
- Hiến chương local: `.cursor/AGENTS.md`  
- APISIX (dự án): `.cursor/rules/apisix-gateway.mdc`  
- Multi-model frontend CLI: `agy` via `--backend antigravity`

*Tài liệu này mô tả cách vận hành harness ECC trên d-token; cập nhật khi đổi major ECC hoặc đổi mapping Codex/agy.*
