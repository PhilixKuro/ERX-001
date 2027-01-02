# P1-S11 第一期第一段开发方案 —— Part4：排产、报工、钢丝与入库、岗位页、EXE

**来源需求**：需求文档 §4.3.4（排产界面、报工页、钢丝录入与入库清点、岗位页）、§4.9～§4.13；AC-014～AC-020；RS-005、RS-006｜**前置依赖**：Part1～Part3 全部（TS-001～TS-013）；TS-015 另依赖用户确认过的排产界面设计稿｜**日期**：2027-01-02｜**编写者**：Claude
**总纲**：[P1-S11-R6-C开发方案-总纲.md](P1-S11-R6-C开发方案-总纲.md)

## 概述

本 Part 交付 SL-005（排产）的其余部分、SL-006～SL-010。TS-015 手动排产界面要等用户确认设计稿（`P1-S11-R6-C排产界面设计稿.md` 与原型）后才写；确认前执行到 TS-015 就跳过，先做 TS-016～TS-018，确认后回补 TS-015，再做 TS-019（总纲 §四）。

## 接口契约

### 模块布局

```
frappe_china/
  mes/
    schedule.py      一键按交期排：预览与确认（TS-014）
    report.py        报工：开始、暂停、继续、完成、撤回、补录（TS-016）
    wire.py          钢丝逐盘录入（TS-017）
    stock_in.py      入库清点：待入库、首盘点、完工入库（TS-017）
    dashboard.py     四个岗位页的取数（TS-018）
  api/v1/schedule.py、report.py、wire.py、stock_in.py、dashboard.py
erx_ca001/erx_ca001/www/erx/
  schedule.html/.py  手动排产界面（TS-015）
  index.html/.py     改为按角色分流的岗位入口（TS-018）
  overview.html/.py  企业信息面板从 /erx/ 挪到这里（TS-018）
  supervisor、warehouse、boss、worker 四个岗位页（TS-018）
  wire.html/.py、stock-in.html/.py（TS-017）
  machine.html/.py   补上报工操作（TS-016）
desktop/erx-shell/    EXE 外壳工程（TS-019，AD-008；放主仓库）
```

### v1 接口（本 Part 实现的部分）

字段以需求 §4.3.4 为准；本 Part 的增减见「相对需求」栏，C 回执登记。

| 接口 | 角色 | 写 | 相对需求 |
|---|---|---|---|
| `fc.schedule.preview_by_due`、`fc.schedule.apply_preview` | 主管 | 后者 ✓ | — |
| `fc.report.list_employees`、`start`、`pause`、`resume`、`complete`、`undo`、`backfill`、`my_today` | 见需求 | 写接口 ✓ | `start` 返回另加 `not_head`（选的不是队首）；`complete` 返回另加 `job_card`（撤回完成后卡名会变，见 TS-016） |
| `fc.wire.list`、`add_coil`、`update_coil`、`delete_coil` | 主管 | 后三者 ✓ | `delete_coil` 为软删除 |
| `fc.stock_in.get_pending`、`check`、`submit` | 仓库、主管 | `submit` ✓ | — |
| `fc.dashboard.supervisor`、`warehouse`、`boss`、`worker` | 见需求 | | — |
| `ca.cards.list_reprints` | 主管 | | **新增**：补印日志（需求 §4.7.4「在岗位页能查到」） |

### 自定义字段与新单据

| 单据／字段 | 说明 | 任务 |
|---|---|---|
| Job Card Time Log 原生 `employee` | 即「报工人」，不另建字段 | TS-016 |
| Job Card Time Log 的 `cn_operator`（Link User） | 操作人：提交这条记录的账号 | TS-016 |
| Job Card Time Log 的 `cn_source`（Select：Self／Shared／Supervisor） | 来源；以后加 ESP32 | TS-016 |
| Job Card Time Log 的 `cn_backfill`（Check） | 补录 | TS-016 |
| Job Card Time Log 的 `cn_op_id`（Data） | 该段计时由哪次写操作建的 | TS-016 |
| 单例 `CN MES Settings`（模块 `ERX MES`） | `undo_minutes`（Int，默认 10） | TS-016 |
| `CN Wire Coil`（模块 `ERX MES`） | 一盘一条：`work_order`、`item`、`label_kg`、`lot`、`deleted`；记修改历史 | TS-017 |
| `CN Counted Item`（模块 `ERX MES`） | `name = 物料`；`counted_on`、`stock_reconciliation` | TS-017 |
| `erx_spec_schema` 加键 `wire_item_group` | 钢丝所在物料组，用来从 BOM 原料行里认出钢丝（TS-008 契约的追加，C 回执登记） | TS-017 |

## 技术假设

| # | 假设内容 | 状态 | 在哪个任务前验 |
|---|---|---|---|
| HT-018 | 工序卡完成时，原生按「完工数＋`process_loss_qty` ＝ 本卡数量」校验后允许提交，并回写工单工序的完工数 | 未验证 | TS-016 |
| HT-019 | 原生 `validate_sequence_id` 在上一道已有完工数后才允许下一道开工；我们直接往草稿工序卡追加计时记录时它同样生效 | 未验证 | TS-016 |
| HT-020 | 已提交的工序卡在下一道还没开工时可以取消，取消后工单工序的完工数回退 | 未验证 | TS-016 |
| HT-007 | 删去原料行后，`Manufacture` 凭证仍能提交并回写工单已生产数量 | 未验证 | TS-017 |
| HT-021 | 库存对账单在物料没有估价时，行上设 `allow_zero_valuation_rate` 即可提交 | 未验证 | TS-017 |
| HT-010 | `electron-builder` 一键式 NSIS 包按当前用户安装不弹管理员授权；`deleteAppDataOnUninstall` 卸载时删净 `userData`，`%APPDATA%`、`%LOCALAPPDATA%` 无残留 | 未验证 | TS-019 |

HT-018～HT-021 是本 Part 新增的，总纲 §八 同步补上。

## 切片划分与验收

| 切片 | 功能点 | 验收条件 |
|---|---|---|
| **SL-005** 排产（本 Part 完成即验收整个切片） | 需求 TS-009、TS-014、TS-015；§4.6、§4.9 | ① Part2 TS-009 的全部用例通过（AC-009）<br>② 一键排能预览、能确认；预览不改库；确认后各卡的机器、排位、预计起止与预览一致；锁定的卡与已开始的卡机器不变、相对顺序不变（AC-014）<br>③ 预览之后有人改了其中任一台机器的队列，再确认：返回 409 `QueueConflict`，这次预览整体作废，库里一张卡都没动；预览超过 30 分钟再确认：417「预览已过期，请重新排」（AC-014）<br>④ 排产界面的设计稿有用户确认的记录（设计稿文件里的确认栏，或 D 回执里引用的对话）（AC-015）<br>⑤ 按设计稿实现；在电脑上把一张卡拖到另一台机器、拖到同一台机器的另一个位置、从待排区拖进机器、锁定与解锁，每次松手后该行负荷与超交期标记立即更新（AC-015）<br>⑥ 拖动时若服务器返回冲突或校验错误，色块弹回原处并给出中文提示；冲突时整板重新加载<br>⑦ 老板账号能看排产界面，但拖不动、也没有锁定与一键排按钮；接口层面老板调 `move` 返回 403 |
| **SL-006** 报工 | 需求 TS-016；§4.10 | 见 TS-016 验证方式（AC-016） |
| **SL-007** 钢丝与入库 | 需求 TS-017；§4.11 | 见 TS-017 验证方式（AC-017） |
| **SL-008** 岗位页 | 需求 TS-018；§4.12 | 见 TS-018 验证方式（AC-018） |
| **SL-009** 电脑端 EXE | 需求 TS-019；§4.13 | 见 TS-019 验证方式（AC-019） |
| **SL-010** 全段链路 | AC-020 | 见 TS-020 验证方式 |

执行每个切片前，对照该切片验收条件检查方案覆盖性——如发现按方案写出的代码无法通过验收条件，暂停反馈，不硬写。

## 任务清单

| 任务 | 对应切片 | 可并行否 |
|---|---|---|
| TS-014 一键按交期排 | SL-005 | 否 |
| TS-015 手动排产界面（等设计稿确认） | SL-005 | 否 |
| TS-016 报工接口与手机端报工 | SL-006 | 否 |
| TS-017 钢丝录入与入库清点 | SL-007 | 否 |
| TS-018 岗位查看页 | SL-008 | 否 |
| TS-019 电脑端 EXE | SL-009 | 否 |
| TS-020 全段验证与收尾 | SL-010 | 否 |

---

## 任务 TS-014：一键按交期排（对应切片 SL-005）

### 目标

按交期从早到晚，把待排（可选连同已排、未锁、未开始）的工序卡放到能让它最早完成的机器的队尾；先预览，主管确认后才写入；确认时只要有一台机器被别人改过，整次预览作废。

### 具体改动

1. **先把 TS-009 的推算拆出纯函数**（`frappe_china/mes/queue.py`）：
   ```python
   def simulate(queues: dict[str, list[dict]], now: datetime,
                calendars: dict[str, MachineCalendar]) -> dict[str, tuple[datetime, datetime]]: ...
   ```
   输入各机器的有序卡列表（卡带 `time_required`、`work_order`、`sequence_id`、已开始信息），返回每张卡的预计起止；算法就是 TS-009 `recompute_all` 里的那段。`recompute_all` 改为「读库 → `simulate` → 只写有变化的」。TS-009 的用例必须照旧通过。
2. **`frappe_china/mes/schedule.py`**：
   ```python
   def preview_by_due(only_unscheduled: bool) -> dict: ...
   def apply_preview(preview_id: str, queue_versions: dict[str, int]) -> dict[str, dict]: ...
   ```
   `preview_by_due`：
   ```
   keep[ws] = 各机器队列里保留不动的卡，按原排位：
       only_unscheduled 为真 -> 已排的全部保留
       否则 -> 只保留锁定的与已开始的（已开始的在最前）
   scope = 待排的卡 ＋（only_unscheduled 为假时）已排、未锁、未开始的卡
   scope 排序键：(工单 cn_due_date，空的排最后；工单创建时间即开卡先后；sequence_id；工序卡名)
   base = simulate(keep, now, calendars)            # 保留卡的预计起止
   free[ws] = keep[ws] 队尾卡的预计结束，空队列为 now
   end_of = base 里各卡的结束
   for c in scope:
       up = 同一工单里 sequence_id 更小的卡在 end_of 里的最大值（没有为 None）
       for ws in allowed_workstations(c):
           start = cal[ws].next_working_instant(max(free[ws], up or now, now))
           end = cal[ws].add_working_minutes(start, c.time_required)
       选 end 最早的 ws，相同时取工位名小的
       把 c 接到 keep[ws] 队尾；free[ws] = end；end_of[c] = end
   各机器重排为 1..n；记下每张被动过的卡的 (机器, 排位, 预计结束, 是否超交期)
   versions = 涉及到的每台机器（原所在与新所在）当前的 get_version
   preview_id = uuid；存 frappe.cache：'erx_schedule_preview:' + preview_id，
       内容 {user, assignments, versions}，30 分钟过期
   return {preview_id, assignments: [{job_card, short_no, workstation, position,
           planned_end, overdue}], queue_versions: versions}
   ```
   同一工单的卡按 `sequence_id` 依次处理，所以下游总在上游之后算（需求 §4.9.1 第 4 条）。不算换型时间，不求最优（R03 DEC-009）。预览**不写库**。
   `apply_preview`：
   ```
   p = 缓存里的预览（读时 use_local_cache=False）；没有 -> 417「预览已过期，请重新排」
   p.user 不是当前用户 -> 417
   按工位名排序依次锁 p.versions 里的每台机器
   任一台当前版本 != p.versions 或 != 传入的 queue_versions -> 删掉预览；抛 QueueConflict
   按 p.assignments 逐张写 workstation 与 cn_queue_position；各机器重排为 1..n
   这些机器的版本号各加一；recompute_all()；删掉预览
   return {工位: machine_queue(工位)}
   ```
3. **接口 `frappe_china/api/v1/schedule.py`**：`preview_by_due`（读）、`apply_preview`（写，带 `op_id`），`@erx_api(module='mes', roles=[SUPERVISOR])`。
4. **页面入口**：一键排的按钮放在手动排产界面（TS-015）。TS-015 确认前，先在机器贴纸落地页的主管视图里放一个临时入口：点了显示预览表（卡、机器、排第几、预计完成、是否超交期），底部「确认」「放弃」。TS-015 做好后把临时入口去掉。

### 验证方式

`frappe_china/tests/test_schedule.py`，沿用 TS-009 的测试机器与日历，`now` 固定。测试数据：三张工单交期分别为周一、周二、周三，各两道工序；第三张工单比第二张先开卡、交期相同的另造一张用于比先后；A1 上有一张锁定的卡。用例：

- ① 预览之后库里任何一张卡的机器、排位、预计起止都没变。
- ② 顺序：交期早的工单的卡排在前；交期相同时先开卡的在前；同一工单第 2 道的预计开始不早于第 1 道的预计结束。
- ③ 选机器：A1 前面有锁定卡、A2 空闲时，第一张 A 类工序卡放进 A2；两台都空时放进工位名小的那台。
- ④ `only_unscheduled=True`：已排的卡一张都不动，待排的接在各机器队尾；为假时已排、未锁、未开始的卡参与重排，锁定卡与已开始卡机器不变、相对顺序不变。
- ⑤ 确认：各卡的机器、排位、预计起止与预览一致，涉及的机器版本号各加一。
- ⑥ 冲突：预览后用 `move` 改其中一台机器，再确认 → 409，库里没有任何变化，同一个 `preview_id` 再确认 → 417 过期。
- ⑦ 过期：把缓存里的预览删掉模拟超时 → 417；别的账号拿同一个 `preview_id` 确认 → 417。
- ⑧ 超交期：把某工单交期改到很早，预览里它的卡 `overdue` 为真。
- 重跑 TS-009 的 `test_queue.py`，确认拆出 `simulate` 后结果不变。

---

## 任务 TS-015：手动排产界面（对应切片 SL-005）

### 目标

按用户确认过的设计稿，做出主管在电脑上拖动排产、在手机上简单调整的界面；一键排的按钮也在这一页。

### 执行前提（D 步必须先核）

- `P1-S11-R6-C排产界面设计稿.md` 里「用户确认」一栏已填，或 D 回执能引用用户确认的对话。**没有就跳过本任务**，先做 TS-016～TS-018（总纲 §四）。
- 确认后按设计稿重估人日（需求 §4.15 重估节点 ①）；超出 8～15 人日的 30%（即高于 19.5 人日）时先回来找用户，不开工。

### 具体改动

1. **页面** `erx_ca001/www/erx/schedule.html`、`schedule.py`：`prepare_page(context, roles=[SUPERVISOR, BOSS], …)`；`context.erx_can_edit` 只对主管为真。版式、交互细节、手机端取舍一律以设计稿为准；本方案只定下面这些设计稿不得违背的基线（需求 §4.9.2）：
   - 每台机器一行，每张卡一个色块，长度按预计时长，横轴为时间，默认显示今天起 3 天，可切到 7 天；`get_board(from, to)` 一次取整板。
   - 待排区列出 `get_unscheduled` 的卡；可以把卡从待排区拖进某台机器、在机器之间拖、在同一台机器内换位置、拖回待排区（`move` 的退回待排）。
   - 锁定、解锁调 `set_locked`；锁定的卡和已开始的卡不能拖（色块上有标记）。
   - 点开卡看详情：规格、数量、交期、这张工单各道工序各在哪台机器、第几位（复用 `ca.cards.get_card`，卡上没有号时用工单查）。
   - 每次松手立即调 `move`，带上目标机器与原机器的 `queue_version`；成功后用返回的新队列替换受影响的行；失败时色块弹回原处并显示提示，`QueueConflict` 时整板重新加载。
   - 每行显示负荷；超交期的卡标红并在卡上显示交期；拖动过程中按目标行的工作时段与停机（`get_board` 已返回）在前端估出松手后的预计完成时间并显示——这只是估算、不算跨机器的上下游，松手后以服务器返回的为准。
   - 「一键按交期排」按钮：调 `preview_by_due`，在板上用虚线色块显示预览结果并列出会超交期的卡，主管点「确认」调 `apply_preview`、点「放弃」还原；TS-014 第 4 条的临时入口随之去掉。
   - 手机上至少能看整板，并能做「换机器」「上移」「下移」三种调整（都转成 `move`），具体按设计稿。
   - 老板只读：不显示拖动、锁定、一键排；接口层面由 `@erx_api` 的角色挡住（SL-005 ⑦）。
2. **数据**：页面只经数据适配层调接口；先按设计稿附带的原型用假数据跑通，再切到真接口。
3. **界面文字**：按 TS-007 的写法放进 `PAGE_SOURCES`，译名进 `zh.csv`。

### 验证方式

- 用假数据（`?mock=1`）与真数据各走一遍 SL-005 ⑤～⑦，截图记 D 回执；浏览器探针写之前先断言站点名。
- `erx_ca001/tests/test_erx_pages.py` 补：老板、主管打开 `/erx/schedule` 得 200，`erx_can_edit` 分别为假、真；工人打开显示无权限。
- 按设计稿里写的「主管每天排一次大概要做几步」实际走一遍，步数记 D 回执，与设计稿对照。
- 改了 `zh.csv`：跑必跑测试 ③；新加页面：在必跑测试 ① 的 E-16 补上 `/erx/schedule`。

---

## 任务 TS-016：报工接口与手机端报工（对应切片 SL-006）

### 目标

工人本人、共用手机、主管代报三种方式都能开始、暂停、继续、完成、撤回；每段计时记在工序卡原生的计时记录里，分清报工人与操作人；时间一律取服务器收到请求的时间；主管可以事后补录。

### 具体改动

1. **先验 HT-018～HT-020**：在开发站上，对一张两道工序的工单：第 1 道追加计时记录、填完工数与 `process_loss_qty` 后提交工序卡，看工单工序完工数；第 1 道没有完工数时给第 2 道追加计时记录并保存，看原生是否拒绝；第 2 道还没开工时取消第 1 道的工序卡，看工单工序完工数是否回退。结论记 D 回执。HT-018 不成立时暂停。
2. **字段与设置**：按接口契约建 Job Card Time Log 的四个字段与单例 `CN MES Settings`。
3. **`frappe_china/mes/report.py`**：
   ```python
   def resolve_reporter(employee: str | None) -> tuple[str, str]: ...   # 返回 (员工, 来源)
   def list_employees(workstation: str) -> list[dict]: ...
   def start(job_card: str, employee: str | None) -> dict: ...
   def pause(job_card: str, employee: str | None) -> dict: ...
   def resume(job_card: str, employee: str | None) -> dict: ...
   def complete(job_card: str, employee: str | None, good_qty: float | None, loss_qty: float | None) -> dict: ...
   def undo(time_log: str) -> dict: ...
   def backfill(job_card: str, employee: str, from_time: datetime, to_time: datetime,
                good_qty: float | None, loss_qty: float | None) -> dict: ...
   def my_today() -> list[dict]: ...
   def default_good_qty(job_card: str) -> float: ...
   ```
4. **报工人与来源**（`resolve_reporter`，需求 §4.10「代报受限」，在接口层校验）：
   - 账号有 `ERX Supervisor`：`employee` 必填，来源 Supervisor；
   - 否则有 `ERX Shared Reporter`：`employee` 必填，来源 Shared；
   - 否则有 `ERX Worker`：报工人固定为 `user_id` 是本账号的在职员工（没有就 417「这个账号没有绑员工档案」）；传了别的 `employee` → 403 `PermissionError`；来源 Self；
   - 传入的员工必须在职（`status=Active`），否则 417。
   - 操作人一律是当前账号。
5. **开始 `start`**：
   ```
   jc 须活动中、已排进某台机器（排位 > 0），否则 417「这张卡还没排到机器上」
   (emp, src) = resolve_reporter(employee)
   同一机器上另有一张卡存在未结束的计时记录（to_time 为空）-> 417「这台机器上 {短序号} 正在做，请先暂停或完成」
   emp 在任何一张卡上有未结束的计时记录 -> 417「{员工} 正在做 {短序号}，请先结束」
   t = now()                      # 服务器时间（R03 DEC-027），不接收手机传来的时间
   jc.append('time_logs', {employee: emp, from_time: t, cn_operator: 当前账号, cn_source: src, cn_op_id: 本次 op_id})
   jc.save(ignore_permissions)    # 原生顺序校验（HT-019）照常生效；它的报错原样返回
   recompute_all()
   return {time_log, server_time: t, not_head: jc 不是这台机器的队首}
   ```
   `op_id` 由 `@erx_api` 处理去重；装饰器已把当前 `op_id` 放进 `frappe.local.erx_op_id`（Part1 TS-006），这里读取后写进 `cn_op_id`。
6. **暂停 `pause`、继续 `resume`**：暂停结束该员工在这张卡上未结束的那段（`to_time=now`，算 `time_in_mins`），没有就 417；继续新开一段，检查同「开始」。
7. **完成 `complete`**：
   ```
   (emp, src) = resolve_reporter(employee)
   该员工在这张卡上有未结束的一段 -> 结束它；没有且这张卡从没开始过 -> 417「还没开始，不能完成」
   good = good_qty 不传则 default_good_qty(jc)；good < 0 -> 417
   loss = loss_qty 不传则为 0；loss < 0 -> 417；good + loss > 本卡数量 -> 417（超产走 S8 的超产放行，不在这里放大）
   最后那一段的 completed_qty = good
   在 S8 已有的工序损耗记录里记 loss（loss > 0 时；单据与写法读码取，记回执）
   jc.process_loss_qty = 本卡数量 − good    # 原生要求完工数＋损耗数＝本卡数量（HT-018）；
                                            # 这里填的是「本道没有交出的数量」，真实损耗以 S8 记录为准
   jc.submit()                              # 原生回写工单工序的完工数
   recompute_all()
   return {job_card, status, next_default_qty: 下一道的 default_good_qty}
   ```
   「真实损耗」与「本道没交出的数量」不相等的情形（上一道交来的就少于本卡数量）见 C 回执拿不准处。
8. **默认完工数 `default_good_qty(jc)`**：第一道（同一工单最小的 `sequence_id`）为本卡数量；其余为 `min(本卡数量, 上一道已交出的良品合计 − 本道其它卡已报的良品合计)`，不小于 0（R03 DEC-013）。拆单拆成多张的卡各自按这个式子算。
9. **撤回 `undo(time_log)`**：
   - 只有这条记录的操作人本人或主管能撤；`creation` 距今超过 `CN MES Settings.undo_minutes` → 417「超过撤回时限，请找主管在后台修改」（需求 §4.10）。
   - 撤回「开始」（这段还没结束、工序卡还是草稿）：删掉这一段；这张卡再没有计时记录时状态回到 Open。
   - 撤回「完成」（工序卡已提交）：下一道已有计时记录 → 417「下一道已开工，不能撤回」；否则取消这张工序卡（HT-020），按原样复制一张草稿（`amended_from` 指向原卡），去掉最后一段的完工数与 `process_loss_qty`，排位与锁定照搬，删掉本次在 S8 损耗记录里记的那条；返回新卡名。页面刷新时按返回的新卡名继续。
   - 两种都调 `recompute_all()`。
10. **补录 `backfill`**：只给主管（接口角色只写主管）；`from_time < to_time ≤ now`；该员工在这段时间里与别的计时记录重叠 → 417；写一段 `cn_backfill=1`、来源 Supervisor 的计时记录；传了 `good_qty` 就接着按「完成」的第 7 条处理。补录的记录在主管岗位页单独列出（TS-018），成本核算时可分开（R05 NV-004）。
11. **`list_employees(workstation)`**：工人账号只返回本人；其它角色返回全部在职员工，最近在这台机器上报过工的排在前面（按该员工在这台机器上最后一段的 `from_time` 倒序），其余按姓名。**`my_today()`**：工人返回本人作报工人的今天的记录；共用报工返回本账号作操作人的今天的记录。
12. **接口 `frappe_china/api/v1/report.py`**：按需求 §4.3.4 的角色套 `@erx_api(module='mes', …)`；`from_time`、`to_time` 按服务器时区解析。
13. **报工页面**（机器贴纸落地页 `/erx/m/<code>` 的工人、共用报工、主管视图）：队列里每张卡可点选，默认选中队首；选了不是队首的卡时提示「这张不是队首，确定先做它吗」；共用报工与主管先选工人（`list_employees`，列表顶部是最近在这台机器上报过的）；按钮随状态变：开始／暂停、继续／完成；「完成」弹出完工数（默认值已填好）和损耗数（默认 0），没有损耗直接点确认；每次成功后底部出现「撤回」按钮，时限内有效；页面底部是「我今天的报工」。卡查看页的 `report` 入口跳到该卡所在机器的贴纸落地页并预选这张卡；主管在卡查看页另有「补录」表单。

### 验证方式

`frappe_china/tests/test_report.py`，在 `ca001.localhost` 跑，`now` 固定。账号：工人甲（绑员工甲）、共用报工账号、主管；员工乙没有账号。用例：

- ① 三种方式各报一次：工人甲本人 → 报工人甲、操作人工人甲、来源 Self；共用账号选乙 → 报工人乙、操作人共用账号、来源 Shared；主管选乙 → 来源 Supervisor（AC-016）。
- ② 工人甲替乙报 → 403；共用账号不传员工 → 417；选一个已离职员工 → 417；工人账号没绑员工 → 417（AC-016）。
- ③ 时间：请求里夹带一个 `from_time` 参数 → 被忽略，计时记录的开始时间等于固定的服务器时间（AC-016）。
- ④ 同一机器已有一张卡在做时开始另一张 → 417；同一员工在 A1 做着时去 A2 开始 → 417；选非队首的卡 → 成功且 `not_head` 为真。
- ⑤ 暂停后继续 → 两段计时记录；完成时不传完工数 → 第一道为本卡数量、第二道为上一道良品数；报损耗 30 → S8 损耗记录有 30，工序卡已提交，工单工序完工数正确；完工数＋损耗数超过本卡数量 → 417。
- ⑥ 撤回：10 分钟内撤回开始 → 那段被删；撤回完成 → 原卡已取消、新草稿卡继承排位，S8 损耗记录那条被删；第 11 分钟撤回 → 417；工人乙的账号（另建一个）撤工人甲的记录 → 403；下一道已开工时撤回上一道的完成 → 417。
- ⑦ 补录：主管补一段昨天 08:00–10:00 → `cn_backfill=1`；与已有记录重叠 → 417；`to_time` 在未来 → 417；工人账号调 `backfill` → 403（AC-016）。
- ⑧ 同一个 `op_id` 重发「开始」→ 只有一段计时记录。
- 浏览器实测：手机上用工人账号、共用账号各完成一张卡的开始到完成，截图记 D 回执。
- 改了 `zh.csv`：跑必跑测试 ③。

---

## 任务 TS-017：钢丝录入与入库清点（对应切片 SL-007）

### 目标

主管逐盘录钢丝标签重量，系统累加这张卡的钢丝总重（第一段只记录，不出库存凭证）；仓库填数量做完工入库，只入成品、不扣原料（AD-005）；遇到从没盘点过的规格先盘点再入库。

### 具体改动

1. **先验 HT-007、HT-021**：在 `ca001.localhost` 用开卡建一张工单、报完各道工序，按下面第 5 条生成入库凭证、删原料行后提交，看工单已生产数量；对一个没有估价的新物料建一张库存对账单、行上设 `allow_zero_valuation_rate` 后提交。结论记 D 回执，HT-007 不成立时暂停。
2. **钢丝 `frappe_china/mes/wire.py`**：
   ```python
   def default_wire_item(work_order: str) -> str | None: ...
   def list_coils(work_order: str) -> dict: ...
   def add_coil(work_order: str, item: str, label_kg: float, lot: str | None) -> dict: ...
   def update_coil(name: str, **fields) -> dict: ...
   def delete_coil(name: str) -> dict: ...
   def total_kg(work_order: str) -> float: ...
   ```
   - `default_wire_item`：工单 BOM 的原料行里，物料组属于规格声明 `wire_item_group`（或其下级组）的第一行；没有返回 `None`，页面要求主管自己选。
   - `add_coil`：工单须已提交、未关闭；`label_kg > 0`；`item` 须为库存物料；批号或炉号选填。每次提交带 `op_id`。
   - `update_coil`、`delete_coil`：只有这条的录入人或主管能改删；删除是把 `deleted` 置 1，不真删；`CN Wire Coil` 开修改历史，改与删都留痕（需求 §4.11）。
   - `total_kg`：未删除的 `label_kg` 之和；Part3 TS-012 卡查看页的 `wire_total_kg` 改为调它。
   - **不建任何库存凭证**；扣不扣库存、怎么对账随 D 成本定（LG-007）。
3. **接口 `frappe_china/api/v1/wire.py`**：`list`、`add_coil`、`update_coil`、`delete_coil`，主管，`@erx_api(module='mes', …)`；返回按需求 §4.3.4。
4. **钢丝录入页** `/erx/wire?card=<card_id>`（`erx_ca001/www/erx/wire.html`）：入口是卡查看页的 `wire` 动作，或主管在拉丝机器的队列里选卡；列出已录各盘与合计，一行一个「改」「删」；新增一盘：物料（默认带出）、标签重量、批号。
5. **入库 `frappe_china/mes/stock_in.py`**：
   ```python
   def pending() -> list[dict]: ...
   def check(work_order: str) -> dict: ...
   def submit(work_order: str, qty: float, existing_qty: float | None, close: bool) -> dict: ...
   ```
   - `pending`：已提交、未关闭的工单里，最后一道（最大 `sequence_id`）的工序卡全部已完成、且 `produced_qty` 小于最后一道良品合计的；每项 `work_order`、`short_no`、`spec`、`available_qty`（最后一道良品合计 − `produced_qty`）、`needs_count`。
   - `check`：返回 `default_qty = available_qty` 与 `needs_count`（该物料不在 `CN Counted Item` 里）。
   - `submit`：
     ```
     qty <= 0 -> 417；工单已关闭 -> 417
     needs_count = 物料不在 CN Counted Item
     if needs_count:
         existing_qty 为空 -> 417「该规格还没盘点，请先填仓里现有的数量」；existing_qty < 0 -> 417
         if existing_qty > 0:
             库存对账单：成品仓、该物料、数量 existing_qty；
             估价取物料现有估价，没有时该行 allow_zero_valuation_rate=1（HT-021）；提交
         插入 CN Counted Item（记对账单号，existing_qty 为 0 时为空）
     se = 按工单生成原生 Manufacture 库存凭证（erpnext 工单的 make_stock_entry），数量 qty
     删去 se 里全部非成品行，只留 is_finished_item 的行（AD-005）
     成品行单价为 0 时设 allow_zero_valuation_rate=1
     se.insert(ignore_permissions); se.submit()      # S8 的完工入库科目钩子照常生效
     if close: 按原生方式把工单关闭（结单）
     return {stock_entry, reconciliation, produced_qty}
     ```
     对账单与入库凭证同一事务；对账单的过账时间不晚于入库凭证。数量超过可入数量时不在这里拦，交给原生与 S8 的超产放行判断，报错原样返回。
6. **接口 `frappe_china/api/v1/stock_in.py`**：`get_pending`、`check`、`submit`，仓库与主管，`@erx_api(module='mes', …)`。
7. **入库页** `/erx/stock-in`（列表）与 `/erx/stock-in?card=<card_id>`（单张）：列表来自 `get_pending`，按交期排；单张页先调 `check`，`needs_count` 为真时先显示「该规格还没盘点，请把仓里现有的这个规格全部数一遍」与「现有数量」输入框（可填 0），再填本次入库数量（默认已填）与「结单」勾选，提交带 `op_id`。成功后卡查看页的 `stocked_qty` 随之变化。

### 验证方式

`frappe_china/tests/test_wire_stock_in.py`，在 `ca001.localhost` 跑，用开卡与报工造一张最后一道已完成、良品 980 的工单。用例：

- ① 钢丝：录三盘 25.3、24.8、25.0 → 合计 75.1（AC-017）；删掉第二盘 → 合计 50.3，记录仍在且 `deleted=1`；改第三盘为 25.5 → 修改历史里有这次改动；`label_kg` 为 0 或负数 → 417；别的主管以外的账号改 → 403；全程没有新的库存凭证。
- ② `default_wire_item` 带出 BOM 里属于钢丝物料组的原料；BOM 里没有钢丝时返回空。
- ③ 入库：`pending` 列出这张工单、可入 980；第一次入库且没盘点过 → 不给 `existing_qty` 时 417；给 `existing_qty=120` → 先有一张 120 的库存对账单，再有一张 980 的完工入库凭证，凭证里只有成品行，`CN Counted Item` 有这个物料；再开同规格的第二张卡入库 → 不再要求盘点（AC-017）。
- ④ `existing_qty=0` → 不建对账单，只记已盘点。
- ⑤ 分两次入：先入 500、再入 480 → `produced_qty` 为 980，`pending` 不再列出；`close=True` → 工单状态为关闭。
- ⑥ 入库凭证的科目与 S8 完工入库科目规则一致（AC-017）；原料仓的余额没有变化（钢丝不被扣成负数，RS-005）。
- ⑦ `qty=0` → 417；对已关闭的工单入库 → 417；同一个 `op_id` 重发 → 只有一张入库凭证。
- 浏览器实测：手机上主管录两盘钢丝、仓库账号完成一次首盘点入库，截图记 D 回执。
- 改了 `zh.csv`：跑必跑测试 ③；新加单据：跑必跑测试 ①（对照表自检）。

---

## 任务 TS-018：岗位查看页（对应切片 SL-008）

### 目标

主管、仓库、老板、工人（含共用报工）各有一张手机优先的只读岗位页；`/erx/` 按角色进对应的页；工人账号进不了 `/app`。

### 具体改动

1. **路由调整**：企业信息面板从 `/erx/` 挪到 `/erx/overview`（TS-007 的页面与测试随之改地址，内容不变）；`/erx/` 改为岗位入口，按角色跳转，一个账号有多个角色时按下表从上到下取第一个：

   | 角色 | 跳到 |
   |---|---|
   | `ERX Supervisor` | `/erx/supervisor` |
   | `ERX Boss` | `/erx/boss` |
   | `ERX Warehouse` | `/erx/warehouse` |
   | `ERX Worker`、`ERX Shared Reporter` | `/erx/worker` |
   | 都没有 | 显示「无权查看此页」 |

2. **`frappe_china/mes/dashboard.py`**，四个函数各返回一页的数据，全部从报工、入库、队列等记录现算，不另存一份（需求 §4.12）：

   | 函数 | 返回 |
   |---|---|
   | `supervisor()` | `machines[]`：每台机器正在做的卡（有未结束计时记录的那张）、队列张数、`load_hours`、`load_ratio`；`unscheduled[]`；`overdue[]` 与 `due_soon[]`（交期在明天之内、尚未超期）；`wip[]`：在制工单各做到第几道（已提交工序卡的最大 `sequence_id`）；`auto_created[]`：`cn_auto_created=1` 且 `cn_auto_reviewed=0` 的物料与 BOM，各带后台链接；`backfills[]`：近 7 天的补录记录 |
   | `warehouse()` | `pending[]`（即 `stock_in.pending()`）；`stocked_today[]`：今天已提交的完工入库凭证；`uncounted[]`：在制或待入库工单的物料里不在 `CN Counted Item` 的 |
   | `boss()` | `overview`（即 `company_overview()`）；`wip[]`；`overdue[]` |
   | `worker()` | `machines[]`：本人（共用账号为本账号作操作人）近 7 天报工最多的至多 5 台机器，各带贴纸码；`today[]`（即 `report.my_today()`） |

   各列表默认按紧急程度排：超交期的在前，其次按交期升序，没交期的最后。卡的 `short_no` 一律经 `erx_card_info` 钩子取。
3. **接口 `frappe_china/api/v1/dashboard.py`**：`supervisor`（主管）、`warehouse`（仓库、主管）、`boss`（老板、主管）、`worker`（工人、共用报工、主管），`@erx_api(module='mes', …)`。
4. **补印日志接口** `ca.cards.list_reprints(days: int = 30)`：主管；返回近 `days` 天的补印日志（短序号、第几次、谁、何时）。
5. **四个岗位页**（`erx_ca001/www/erx/` 下 `supervisor`、`warehouse`、`boss`、`worker`）：`prepare_page` 各自限定角色（主管能看全部四张）；页面打开时取一次数，支持下拉刷新，不做实时推送（需求 §4.12）；页面本身只读，要操作时点进对应页面（卡查看页、排产界面、入库页、机器贴纸落地页）。主管页另调 `ca.cards.get_pool_status` 显示卡池余量与「该启用下一组」提醒（需求 §4.7.2），并调 `list_reprints` 列补印日志。
6. **工人进不了后台**：`ERX Worker`、`ERX Shared Reporter`、`ERX Boss` 三个角色不可进后台（TS-007 已设）；只有这些角色的账号是网站用户，框架会拦它访问 `/app`（R03 第 3 步核实 5）。本任务不写拦截代码，只做验证。

### 验证方式

- `frappe_china/tests/test_dashboard.py`：造 2 台机器（一台有正在做的卡）、1 张待排卡、1 张超交期工单、1 张明天交期的工单、1 个未核对的自动建物料、1 条补录、1 张待入库工单、1 个未盘点规格；断言四个函数返回的各列表内容与排序。
- 经 API 测试基类：五种角色各调四个 `fc.dashboard.*`，只有表里给的角色得 200，其余 403（AC-018）。
- `erx_ca001/tests/test_erx_pages.py` 补：五种角色各打开 `/erx/`，跳到对应岗位页；打开别的角色的岗位页显示无权限；工人、共用报工、老板账号请求 `/app` 被框架挡住，不能进后台（AC-018）。
- 浏览器实测：手机上五个账号各打开一次 `/erx/`，截图记 D 回执；主管页看得到卡池余量提醒与补印日志。
- 改了 `zh.csv`：跑必跑测试 ③；新加页面：在必跑测试 ① 的 E-16 补上四张岗位页。

---

## 任务 TS-019：电脑端 EXE（对应切片 SL-009）

### 目标

一个只装当前用户、装完即用的 Windows 外壳，打开服务器上的 `/erx/` 页面，沿用会话登录；卸载后不留痕迹（R03 DEC-023、R05 DEC-008）。

### 执行前提

TS-015、TS-018 已完成（EXE 要包的电脑端页面是企业信息面板、手动排产界面、岗位页）。构建在 Windows 宿主机上做（需要 Node），不在容器里。

### 具体改动

1. **工程** `desktop/erx-shell/`（主仓库，AD-008）：Electron ＋ `electron-builder`，不用前端框架。Electron 锁定一个当前稳定大版本，版本号写进 `package.json`、记 D 回执；不引入 `electron-updater`（第一段不做自动更新）。文件：`main.js`（主进程）、`preload-settings.js`（只给设置页用）、`settings.html`、`offline.html`。目录内 `.gitignore` 排除 `node_modules/`、`dist/` 与安装包产物。
2. **窗口与导航**：
   - 主窗口打开 `<服务器地址>/erx/`；服务器地址存在 `app.getPath('userData')` 下的 `config.json`（即 `%APPDATA%\<应用名>\`）。
   - 第一次启动或配置里没有地址时，打开外壳自带的一张本地设置页（打包在安装包里的静态 HTML），输入地址并保存后跳转；之后按 `Ctrl+,` 可再打开设置页改地址。
   - 只允许在服务器同源地址内导航：`will-navigate` 拦非同源跳转，`setWindowOpenHandler` 拦新窗口，非同源的一律 `shell.openExternal` 交给系统浏览器。
   - 远端页面**不拿任何本机能力**，就是一个普通网页：`nodeIntegration: false`、`contextIsolation: true`、`sandbox: true`、`webSecurity: true`，不挂 preload；`session.setPermissionRequestHandler` 对摄像头、麦克风、通知、定位等一律拒。本地设置页另用 `preload-settings.js`，经 `contextBridge` 只暴露「读配置」「写服务器地址」两个函数。正式构建关掉开发者工具。
   - 登录就是 `/erx/` 的网页登录，会话 cookie 存在默认会话的持久存储里（`userData` 目录下），关掉再开仍是登录状态；不用令牌、不开跨域（需求 §4.3.2）。页面加载失败（`did-fail-load`）时显示外壳自带的 `offline.html`（「连不上服务器」与重试按钮，第一段不做离线，需求 §4.13）。
3. **安装包**：`electron-builder` 的 NSIS 目标，`oneClick: true`、`perMachine: false`（装到 `%LOCALAPPDATA%\Programs\<应用名>`），不需要管理员权限；不注册服务、不加开机自启、不改防火墙与系统设置。Chromium 随包自带，不依赖 WebView2。应用名与窗口标题用 `ERX CA-001`。
4. **卸载**：`deleteAppDataOnUninstall: true`（只对一键式安装包生效，所以第 3 条选一键式），卸载时删除 `%APPDATA%\<应用名>`（`userData`：cookie、缓存、配置）；程序目录由卸载器删。HT-010 验证卸载后 `%APPDATA%`、`%LOCALAPPDATA%` 下没有本应用的目录；有残留（如 `%LOCALAPPDATA%\<应用名>-updater`）时在 NSIS 的 `customUnInstall` 宏里补删，记回执。
5. **按客户构建**：`desktop/erx-shell/build.ps1 -Title <标题> -Identifier <标识> -DefaultServer <地址>`，把这三项写进 `electron-builder` 配置（`productName`、`appId`）与外壳的默认配置后出安装包。外壳代码本身不含任何客户信息；客户差异只在这三个参数，参数也只用编号 `CA-001`，不写客户名称。
6. **使用说明**：`desktop/erx-shell/README.md` 写构建步骤、装与卸、改服务器地址、卸载会删掉哪些目录。

### 验证方式

在一台干净的 Windows 10（虚拟机即可）上，用不含管理员权限的账号：

- ① 安装不弹管理员授权；启动后输入开发站地址 → 看到登录页 → 用主管账号登录 → 能打开企业信息面板与排产界面，能拖一张卡（AC-019）。
- ② 关掉再开，仍是登录状态；`Ctrl+,` 改成一个错误地址 → 显示「连不上服务器」与重试；改回后恢复。
- ③ 页面里点一个外部链接 → 用系统浏览器打开，外壳窗口不跳走。
- ④ 卸载后：`%APPDATA%`、`%LOCALAPPDATA%` 下没有本应用标识的目录；开始菜单与桌面快捷方式已删；`shell:startup`、注册表 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 里没有它；服务列表里没有它（AC-019）。每项截图或命令输出记 D 回执。
- ⑤ 安装包大小记 D 回执（预计 80～100 MB）。
- ⑥ 用开发构建打开 `/erx/`，在开发者工具控制台执行 `typeof require`、`typeof process`，都为 `undefined`；页面请求摄像头权限被拒。

---

## 任务 TS-020：全段验证与收尾（对应切片 SL-010）

### 目标

在 CA-001 站点上跑通整条链路（AC-020），跑齐五类必跑测试并记耗时，补齐常驻文件与覆盖登记，写 D 回执。全量回归不在这里，留给 E、F 两步（R04 DEC-015）。

### 具体改动

1. **端到端测试** `erx_ca001/tests/test_end_to_end.py`（在 `ca001.localhost` 跑，经 API 测试基类，按真实角色账号分别登录）：
   ```
   主管：create_batch(A, 10) -> request_ecard
   主管：open_card（两张订单、新规格、三道工序）-> 得工单与三张工序卡
   主管：preview_by_due -> apply_preview -> 三张卡都已排
   工人甲：第 1 道 start -> complete（良品 = 投产数）
   共用账号：选员工乙，第 2 道 start -> complete（损耗 10）
   主管：代员工乙报第 3 道 start -> complete（这就是「一次代报」）
   主管：add_coil 两盘
   仓库：stock_in.submit（首盘点 existing_qty=0）
   每一步之后调 get_company_overview，断言 wip_cards、today_reports、month_completed_qty 按预期变化
   最后：get_card 的各道工序状态、wire_total_kg、stocked_qty 与上面一致
   ```
2. **人工走一遍**：用手机（主管、工人、共用账号、仓库）和 EXE（主管）按上面同样的顺序在 `ca001.localhost` 上操作一次，每步截图记 D 回执（AC-020）。浏览器探针写之前先断言站点名。
3. **五类必跑测试全部跑一遍**（需求 §4.14），每类耗时记 D 回执；总耗时明显拖慢进度时按 R05 DEC-006 的失效条件回来找用户。
4. **其它检查**：`ca001.localhost`、`test.localhost`、演示站的 `check_app_order` 都为 `ok`（开发站的 `allow_tests_on_customer_site` 为真属预期，记回执）；`translation_check` 在 `ca001.localhost` 与演示站都通过；Ruff 的 lint 与格式基线仍为 0；在演示站打开首页、物料、工单、CRM、Raven 各一页照常可用（RS-004）；在 `ca001.localhost` 用主管账号打开 `/crm`、`/insights`、`/raven` 与 HRMS 员工列表各一页照常可用（AD-013）。
5. **常驻文件**（动笔前载入 `docs/流程体系/常驻文件契约.md`，按其判据决定写哪、写什么；总纲 §九 第 8 条）：
   - `docs/开发守则.md`：「装完任何新 app 后让 `frappe_china` 归位并验」「三层仓库的分工」两条加上客户 App；本段新立的长效工程约定（如「v1 接口一律套 `@erx_api`，写接口不 `commit`」「新加单据、白名单方法、报表、页面、定时任务先在收费模块对照表登记归属」「客户 App 不占覆盖位，钩子用函数路径字符串」）按契约判断后写入。
   - `docs/项目概况.md`：App 列表与模块结构加 `erx_ca001`、`desktop/erx-shell/`，`frappe_china` 一行补上 `licensing/`、`api/`、`mes/`。
   - `frappe_china/README.md`：「后端覆盖登记」补 TS-005 两处补丁的说明；新增钩子（`has_permission['*']`、`permission_query_conditions['*']`、`before_request`、`before_job`）写进已知限制或说明节，注明作用与失效症状。
6. **D 回执**：按 D Spec 写，至少包含：每个任务的完成情况与续跑锚点；全部技术假设 HT-001～HT-022 的实测结论；总纲 §七 入口清单补上的确切位置与新发现的入口；接口契约相对需求 §4.3.4 的全部增减（含 C 回执已登记的与 D 步新出现的）；五类必跑测试的耗时；各任务实际人日与需求估算的对照（超出上限 30% 的要单列，需求 §4.15 重估节点 ③）。

### 验证方式

- 端到端测试通过，人工走一遍的截图齐全（AC-020）。
- 五类必跑测试全部通过并记下耗时。
- 第 4 条的各项检查全部通过。
- 对照本方案全部切片的验收条件逐条自查一遍，结果写进 D 回执，供 E 步核对。
