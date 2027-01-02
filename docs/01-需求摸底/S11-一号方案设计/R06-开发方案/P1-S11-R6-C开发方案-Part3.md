# P1-S11 第一期第一段开发方案 —— Part3：工艺卡与开卡

**来源需求**：需求文档 §4.3.4（卡落地页、卡查看页、卡池页、机器贴纸落地页、开卡页）、§4.7、§4.8、§4.14 ④⑤；AC-010～AC-013、AC-008；RS-007、RS-008｜**前置依赖**：Part1、Part2 全部（TS-001～TS-009）｜**日期**：2027-01-02｜**编写者**：Claude
**总纲**：[P1-S11-R6-C开发方案-总纲.md](P1-S11-R6-C开发方案-总纲.md)

## 概述

本 Part 交付 SL-003（卡池、电子卡与落地页）与 SL-004（开卡）。卡相关的单据、页面和接口放 `erx_ca001`（R04 DEC-007）；建工单、订单行、新建客户这些通用逻辑放 `frappe_china`，由客户 App 调用，`frappe_china` 不反过来读客户 App 的单据（需求 §4.3.4 说明第 4 条），要卡上的信息时经 `erx_card_info` 钩子取。

## 接口契约

### 模块布局

```
erx_ca001/erx_ca001/
  erx_ca001/doctype/          （模块 ERX CA001）
    erx_card_settings/        单例：组大小、余量阈值、正式域名
    erx_card_batch/           批次
    erx_card/                 一个号一条
    erx_card_log/             号状态变化与补印日志
  cards/
    pool.py                   批次生成、号状态、轮换与退役、电子卡、作废与换卡（TS-010）
    render.py                 卡面渲染、二维码、PDF、打印任务、补印（TS-011）
    view.py                   卡查看页取数（TS-012）
    open.py                   开卡、撤销开卡（TS-013）
  machines.py                 机器贴纸（TS-012）
  templates/erx/card_face.html     唯一的卡面模板（TS-011，AD-012）
  templates/erx/sticker.html       机器贴纸模板（TS-012）
  www/erx/pool.html、pool.py       卡池页（TS-010、TS-011）
  www/erx/card.html、card.py       卡落地页：按状态分流，含开卡表单与卡查看（TS-012、TS-013）
  www/erx/ecard.html、ecard.py     电子卡页（TS-011）
  www/erx/machine.html、machine.py 机器贴纸落地页（TS-012）
  api/v1/cards.py、machines.py
frappe_china/
  mes/orders.py               订单行、客户查找与新建、重号检查（TS-013）
  mes/open_card.py            按开卡参数建工单、撤销（TS-013）
  api/v1/orders.py            fc.orders.*（TS-013）
```

### 单据（`erx_ca001`，模块 `ERX CA001`）

| 单据 | 命名 | 主要字段 | 说明 |
|---|---|---|---|
| `ERX Card Settings`（单例） | — | `group_size`（Int，默认 100）、`low_threshold`（Int，默认 20）、`official_domain`（Data） | 需求 §4.7.1；LG-008 的值在这里改 |
| `ERX Card Batch` | 按 `{group}-{generation}-{####}` 自动命名 | `group`（A／B／C）、`generation`（该组第几次启用）、`seq_from`、`seq_to`、`status`（Active／Retired）、`retired_on` | 需求 §4.7.1 |
| `ERX Card` | `name = card_id` | `batch`、`group`、`generation`、`seq`、`short_no`（如 `A-123`）、`state`（Unused／Printed／ECard／Used／Void）、`work_order`、`state_before_open`、`replaced_by`、`void_reason` | `(group, generation, seq)` 唯一；状态值英文，界面译名进 `zh.csv` |
| `ERX Card Log` | 自动 | `card`、`action`（generate／print／ecard／open／undo_open／void／replace／reprint）、`from_state`、`to_state`、`reason`、`reprint_no` | 记谁、何时由框架的 `owner`、`creation` 给 |

四个单据归属收费模块 `mes`（Part1 TS-003 的 `erx_catalog` 已把模块 `ERX CA001` 追加进 `mes`）。权限：`ERX Supervisor` 读；写只经接口（接口内忽略权限），后台不给写权限，免得绕过状态校验。

### 单据（`frappe_china`，模块 `ERX MES`）与自定义字段

| 单据／字段 | 说明 | 任务 |
|---|---|---|
| 子表 `CN Work Order Order` | 订单行：`customer`（Link Customer）、`order_no`（Data）、`qty`（Float）、`due_date`（Date）（R05 DEC-009） | TS-013 |
| Work Order 的 `cn_order_lines` | Table → `CN Work Order Order` | TS-013 |
| Workstation 的 `cn_sticker_code` | Data，唯一；贴纸码 | TS-012 |

### 号状态机（`pool.transition` 的唯一依据）

| 从 | 动作 | 到 |
|---|---|---|
| —（生成） | `generate` | Unused |
| Unused | `print` | Printed |
| Unused | `ecard` | ECard |
| Unused、Printed、ECard | `open` | Used（记下 `state_before_open`） |
| Used | `undo_open` | `state_before_open` |
| Unused、Printed、ECard、Used | `void` | Void |
| Unused、Printed、ECard | `replace`（作为换卡的新号） | Used |
| Printed、ECard、Used | `reprint` | 不变（只记日志） |

表外的转换一律抛 `CardStateError`（417）。所属批次已退役的号，除 `reprint` 外的动作都抛 `CardStateError`「此卡所属批次已退役，请销毁」。

### 客户 App 钩子 `erx_card_info`

```python
# erx_ca001/hooks.py
erx_card_info = 'erx_ca001.cards.pool.card_info'

def card_info(work_orders: list[str]) -> dict[str, dict]:
    '''工单 -> {short_no, card_id}，只返回当前绑着 Used 号的工单'''
```

`frappe_china` 的队列、规格、岗位页接口用它填 `short_no`；钩子取法同 `erx_spec_schema`（函数路径，取最后一项）；没有客户 App 时这些字段为 `None`。

### v1 接口（本 Part 实现的部分）

字段以需求 §4.3.4 为准；本 Part 的增减见「相对需求」栏，C 回执登记。

| 接口 | 角色 | 写 | 入参 | 返回 | 相对需求 |
|---|---|---|---|---|---|
| `ca.cards.get_pool_status` | 主管 | | — | 见需求 | — |
| `ca.cards.create_batch` | 主管 | ✓ | `group`、`count` | 见需求 | — |
| `ca.cards.print_batch` | 主管 | ✓ | 见需求 | `job_id` | 结果改由下一行取 |
| `ca.cards.get_print_result` | 主管 | | `job_id` | `status`（queued／done／failed）、`pdf_url`、`printed`、`skipped`、`error` | **新增** |
| `ca.cards.request_ecard` | 主管 | ✓ | — | 见需求 | — |
| `ca.cards.get_ecard` | 主管 | | `card_id` | `html` | — |
| `ca.cards.reprint` | 主管 | ✓ | `card_id` | 见需求 | — |
| `ca.cards.void` | 主管 | ✓ | 见需求 | 见需求 | — |
| `ca.cards.resolve` | 所有 | | `card_id` | 见需求 | — |
| `ca.cards.get_card` | 所有 | | `card_id` | 见需求 | — |
| `ca.cards.open_card` | 主管 | ✓ | 见需求 | 见需求；另加 `warnings[]` | 加 `warnings` |
| `ca.cards.undo_open` | 主管 | ✓ | `card_id` | 见需求 | — |
| `ca.machines.resolve_sticker` | 所有 | | `code` | 见需求 | — |
| `ca.machines.print_stickers` | 主管 | ✓ | `workstations[]` | 见需求；另加 `test_print` | 加 `test_print` |
| `fc.orders.search_customers` | 主管 | | `txt` | `customers[]`：`name`、`customer_name` | **新增** |
| `fc.orders.check_duplicates` | 主管 | | `orders[]`（`customer`、`order_no`） | `duplicates[]`：`customer`、`order_no`、`work_order`、`short_no` | **新增** |

`ca.` 接口都套 `@erx_api(module='mes', …)`；`fc.orders.*` 同样归 `mes`。

### 网站路由（`erx_ca001/hooks.py` 的 `website_route_rules`，追加型钩子，不占覆盖位）

| 地址 | 页面 |
|---|---|
| `/erx/c/<card_id>` | `erx/card` |
| `/erx/e/<card_id>` | `erx/ecard` |
| `/erx/m/<code>` | `erx/machine` |
| `/erx/pool` | `erx/pool`（`www` 目录自带路由） |

## 技术假设

| # | 假设内容 | 状态 | 在哪个任务前验 |
|---|---|---|---|
| HT-017 | `website_route_rules` 里带 `<card_id>` 的规则，参数能在页面控制器的 `frappe.form_dict` 里取到 | 未验证 | TS-010（卡池页不用参数，但落地页要用；在 TS-010 建页面骨架时一并验） |
| HT-014 | bench 环境里有可用的二维码库（框架双因素登录用的 `pyqrcode` 一类），能生成 SVG | 未验证 | TS-011 |
| HT-015 | 框架的 PDF 生成（`frappe.utils.pdf.get_pdf`）在容器里能正确画出中文与 SVG 二维码；已知重建容器会丢字体 | 未验证 | TS-011 |
| HT-016 | 取消工单时原生会删掉名下的草稿工序卡 | 未验证 | TS-013 |

四条都是本 Part 新增的，总纲 §八 同步补上。

## 切片划分与验收

| 切片 | 功能点 | 验收条件 |
|---|---|---|
| **SL-003** 卡池、电子卡与落地页 | 需求 TS-010～TS-012；§4.7 | ① 必跑测试 ④ 全部通过（AC-010）<br>② 同一张已开卡的号，补印 PDF 与电子卡页由同一个模板、同一份取数结果渲染：测试断言两者传给模板的数据完全相同；人工截图对照一次，记 D 回执（AC-011）<br>③ 批量打印只打状态为「未用」的号，返回的打印数与跳过数与实际相符；打过的号改为「已打印」；补印记一条日志、号状态不变（AC-011）<br>④ 卡池设置里正式域名为空时，批量打印按钮不可用，直接调接口返回 417；PDF 生成失败时任务状态为 failed，号状态全部不变<br>⑤ 卡落地页五种分流与需求 §4.7.5 的表一致：查不到的号显示「不是本厂的卡」；已退役批次的号显示「此卡所属批次已退役，请销毁」；作废号显示「此卡已作废」，换过卡的给出新卡短序号；空白号对主管显示开卡表单、对其他人显示「空白卡，还没开卡」；已开卡的号显示卡查看页，操作入口按角色给（AC-012）<br>⑥ 扫机器贴纸打开这台机器的队列；贴纸码查不到时显示「未找到这台机器」（AC-012）<br>⑦ 未登录扫卡：先登录，登录后回到同一张卡的地址 |
| **SL-004** 开卡（本 Part 完成即验收整个切片） | 需求 TS-008、TS-013；§4.5、§4.8 | ① 必跑测试 ⑤ 全部通过（AC-013）<br>② 在手机浏览器上完成一次两张订单合并的开卡、一次撤销开卡，截图记 D 回执（AC-013）<br>③ 新规格开卡后自动建好物料和 BOM 并带「自动建」标记；同一规格第二次开卡查到它，不再新建（AC-008）<br>④ 异常：订单行为空、数量为 0、交期格式错、新规格未确认、一道工序都没勾，各返回 417 并给出中文提示，库里什么都没建；用同一个 `op_id` 重发开卡请求只建一张工单<br>⑤ 同一客户下订单号重复时页面给出提示，主管确认后仍可提交；同规格有还没开工的卡时页面给出「A-12 同规格，还没开工」提示 |

执行每个切片前，对照该切片验收条件检查方案覆盖性——如发现按方案写出的代码无法通过验收条件，暂停反馈，不硬写。

## 任务清单

| 任务 | 对应切片 | 可并行否 |
|---|---|---|
| TS-010 卡池与 ABC 轮换 | SL-003 | 否 |
| TS-011 卡面模板、打印队列、电子卡、补印 | SL-003 | 否 |
| TS-012 卡落地页、卡查看页、机器贴纸 | SL-003 | 否 |
| TS-013 开卡页与开卡建工单 | SL-004 | 否 |

---

## 任务 TS-010：卡池与 ABC 轮换（对应切片 SL-003）

### 目标

主管能按组生成一批号；号按状态机转换并留日志；A、B、C 三组轮换、同时最多两组在用，旧组按系统状态自动退役；能申请电子卡、作废与换卡。

### 具体改动

1. **单据**：按接口契约建四个单据与单例的默认值。
2. **`erx_ca001/cards/pool.py`**：
   ```python
   GROUPS: Final = ('A', 'B', 'C')
   ID_ALPHABET: Final = '23456789ABCDEFGHJKMNPQRSTUVWXYZ'   # 去掉 0、O、1、I、L

   def active_groups() -> list[tuple[str, int]]: ...          # [(组, generation)]，按启用先后
   def create_batch(group: str, count: int) -> dict: ...
   def transition(card: str, action: str, *, reason: str | None = None, **extra) -> None: ...
   def blanks(group: str, generation: int) -> int: ...
   def need_next_group() -> str | None: ...                   # 该提示启用的组，不需要时为 None
   def maybe_retire() -> list[str]: ...                       # 返回本次退役的组
   def request_ecard() -> dict: ...
   def void(card: str, reason: str, replacement: str | None) -> dict: ...
   def resolve(card_id: str) -> dict: ...
   def card_info(work_orders: list[str]) -> dict[str, dict]: ...
   def pool_status() -> dict: ...
   ```
3. **并发**：凡改号状态、生成批次的操作，先 `_lock_pool()`——对 `ERX Card Settings` 在单例表里的行 `SELECT … FOR UPDATE`，把卡池的写操作串起来。一家厂只有一两个主管，串行不构成瓶颈；这样并发申请电子卡不会发出同一个号（必跑测试 ④ 末项）。
4. **`create_batch(group, count)`**：
   ```
   _lock_pool()
   count 不在 1..group_size -> 417
   act = active_groups()
   if group 在用:                 # 同一组在一次在用期内分几批生成
       gen = 该组当前 generation；start = 该 generation 已用到的最大 seq + 1
       start + count - 1 > group_size -> 417「本组剩余号数不足」
   elif len(act) == 0:
       group 必须是 'A' -> 否则 417；gen = 该组历史最大 generation + 1；start = 1
   elif len(act) == 1:
       group 必须是轮换里紧接在在用组后面的那一组（A→B→C→A）-> 否则 417
       gen = 该组历史最大 generation + 1；start = 1        # 退役过的组重新启用，短序号从 1 重排
   else:                          # 已有两组在用
       417「已有两组在用，不能再启用第三组」
   建 ERX Card Batch（status=Active）
   for seq in start..start+count-1:
       card_id = 10 位，从 ID_ALPHABET 用 secrets.choice 取
       插入 ERX Card（state=Unused、short_no=f'{group}-{seq}'）；撞主键就换一个 ID 重试，最多 5 次
       记 generate 日志
   return {batch, group, seq_from, seq_to}
   ```
   唯一 ID 在本站点内靠主键保证不重复；跨站点靠 31^10 的随机空间（约 8×10^14）保证，跨库无法查重。
5. **`transition`**：按契约的状态机表校验；退役批次的号按契约处理；写状态与一条 `ERX Card Log`。`open` 时把原状态存进 `state_before_open`；`undo_open` 时恢复它并清空 `work_order`。
6. **`blanks`**：该组该 generation 在用批次里状态为 Unused、Printed、ECard 的号数。**`need_next_group`**：只有一组在用、且它的空白号少于 `low_threshold` 时，返回轮换里的下一组。
7. **`maybe_retire()`**：两组在用时，看较早启用的那组：它名下没有任何 Used 号绑着「未完成」的工单（工单状态不是 Completed、Closed、Cancelled 即算未完成，Stopped 也算未完成），就把该组该 generation 的全部批次改为 Retired、填 `retired_on`，并为每个批次记日志。调用点：`pool_status`、`void`、开卡与撤销开卡之后，以及 `erx_ca001/hooks.py` 的 `doc_events['Work Order']` 的 `on_update_after_submit`、`on_cancel`（工单完成、关闭、取消时）。退役只看系统状态，不看实体卡收没收回（需求 §4.7.2）。
8. **`request_ecard()`**：`_lock_pool()` → 在用组里取较新那组（只有一组时就是它）序号最小的 Unused 号 → `transition(…, 'ecard')` → 返回 `card_id`、`short_no`。没有 Unused 号时抛 417「在用组里没有空白号，请先生成一批」。
9. **`void(card, reason, replacement)`**：`reason` 必填。原号绑着未完成工单时 `replacement` 必填，且必须是在用批次里的空白号（Unused、Printed、ECard）：新号 `transition(…, 'replace')`、`work_order` 改到新号；原号 `replaced_by` 指向新号，再 `transition(…, 'void')`。原号没绑未完成工单时不得传 `replacement`（417）。之后调 `maybe_retire()`。返回新旧两个号的状态。
10. **`resolve(card_id)`**：查不到 → `unknown`（不查、也不提示别的站点）；批次已退役 → `retired`；Void → `void`，带 `replaced_by` 的短序号；Unused、Printed、ECard → `blank`；Used → `used`。`actions[]` 按当前账号角色给：空白号对主管给 `open`；已开卡的号对主管给 `reprint`、`void`、`schedule`、`wire`，工单还没有任何计时记录时另给 `undo_open`；对工人、共用报工给 `report`；对仓库给 `stock_in`。
11. **`card_info`**：按工单取状态为 Used 的号，返回 `short_no`、`card_id`；并按接口契约在 `hooks.py` 声明 `erx_card_info`。
12. **接口 `erx_ca001/api/v1/cards.py`**：`get_pool_status`（含 `need_next_group`、各组各状态号数、空白余量与阈值、批次列表）、`create_batch`、`request_ecard`、`void`、`resolve` 按契约实现。
13. **卡池页 `/erx/pool`**：`prepare_page(context, roles=[SUPERVISOR], sources=PAGE_SOURCES)`；显示在用组、各状态号数、空白余量；`need_next_group` 非空时顶部提示「请生成 {组} 组」；生成批次表单（组、张数）；「要一张电子卡」按钮（申请后跳 `/erx/e/<card_id>`）。打印相关按钮在 TS-011 加。

### 验证方式

- 先验 HT-017：建 `/erx/c/<card_id>` 的路由与一个只打印 `card_id` 的页面骨架，访问看能否取到参数，记 D 回执。
- `erx_ca001/tests/test_card_pool.py`（必跑测试 ④ 的卡池部分；打印部分在 TS-011 补）：
  - 多批：A 组分三批生成 30＋30＋40 张，短序号连续、唯一 ID 全部不同；再生成 1 张 → 417「本组剩余号数不足」。
  - 轮换：只有 A 在用时生成 C 组 → 417；生成 B 组 → 成功；A、B 在用时生成 C 组 → 417「已有两组在用」。
  - 退役：A 组有一个号绑着进行中的工单 → 不退役；把该工单置为 Completed → `maybe_retire` 让 A 组全部批次退役；之后生成 C 组成功；C 组退役后再启用 A 组，短序号从 `A-1` 起，唯一 ID 与上一轮全不相同。
  - 扫到退役批次的号：`resolve` 返回 `retired`，`transition(…, 'open')` 抛 `CardStateError`。
  - 状态机：表内每条转换各一次成功；表外任取三条（Used → Printed、Void → Unused、Printed → ECard）各抛 `CardStateError`；每次成功转换都有一条日志。
  - 作废与换卡：绑着未完成工单的号不传新号作废 → 417；传一个已用的号作新号 → `CardStateError`；传空白号 → 工单改绑新号，旧号 Void 且 `replaced_by` 正确，`resolve` 旧号返回新号的短序号。
  - 余量提示：组大小 100、阈值 20，A 组剩 19 张空白时 `need_next_group` 为 `B`，剩 20 张时为 `None`。
  - 并发申请电子卡：两个线程各开一个数据库连接同时调 `request_ecard`，拿到的号不同。
- 改了 `zh.csv`：跑必跑测试 ③；新加单据与页面：跑必跑测试 ①（对照表自检会要求 `ERX CA001` 模块已有归属）。

---

## 任务 TS-011：卡面模板、打印队列、电子卡、补印（对应切片 SL-003）

### 目标

一个卡面模板同时出打印 PDF 和手机上的电子卡；批量打印只打未用的号；补印只记日志、不改状态。

### 具体改动

1. **先验 HT-014、HT-015**：在开发站用二维码库生成一个 SVG，放进一段含中文的 HTML，调 `frappe.utils.pdf.get_pdf` 出 PDF，打开确认中文与二维码都正常、扫码能读出网址，记 D 回执。字体缺失时按已知做法在容器里补装，并把补装步骤记进回执。
2. **`erx_ca001/cards/render.py`**：
   ```python
   def card_url(card_id: str, *, for_print: bool) -> str: ...
   def face_context(card: str) -> dict: ...
   def render_face_html(card: str, *, for_print: bool) -> str: ...
   def render_pdf(cards: list[str]) -> bytes: ...
   def enqueue_print(card_ids: list[str]) -> str: ...          # 返回 job_id
   def build_print_pdf(job_id: str, card_ids: list[str]) -> None: ...   # 后台任务本体
   def print_result(job_id: str) -> dict: ...
   def reprint(card: str) -> dict: ...
   ```
   - **`card_url`**：打印用时取 `ERX Card Settings.official_domain`，为空抛 417「正式域名未设置，不能打印实体卡」；电子卡用时取 `frappe.utils.get_url()`。都拼成 `https://<域名>/erx/c/<card_id>`（电子卡按 `get_url()` 原样，不强改协议）。
   - **`face_context(card)`**：返回模板要用的全部字段——`short_no`、`card_id`、`qr_svg`；号状态为 Used 时另有 `spec`、`qty`、`orders[]`（客户、订单号、数量、交期）、`due_date`、`operations[]`（工序名，画成格子）；其余状态这几项为空，模板留空白给主管手写。已开卡字段从工单、订单行、工序卡取，取数写成一个函数，TS-012 的卡查看页复用它。
   - **`render_face_html`**：用 `frappe.render_template('erx_ca001/templates/erx/card_face.html', face_context(card) | {'for_print': …})`。打印 PDF 与电子卡只在 `for_print` 上不同（二维码网址的域名、是否套打印页边距），字段与排版相同（需求 §4.7.3）。
3. **卡面模板 `templates/erx/card_face.html`**：HTML＋CSS；版式参数（纸张、每页几张、每张尺寸、边距、字号）集中写在模板顶部的一段 CSS 变量里。样张未到时按 AD-012 的占位版式：A4 竖排 2×4，每张 105×74 mm；短序号用大字。模板里的固定文字（「规格」「数量」「订单」「交期」「工序」等）用 `_()`，源词在 `render.py` 的 `CARD_FACE_SOURCES` 里列一遍。
4. **批量打印**：
   ```
   ca.cards.print_batch(batch 或 group＋seq_from＋seq_to):
     先调 card_url(for_print=True) 确认正式域名已设
     选出范围内全部号（不筛状态，交给任务里在锁内筛）
     job_id = enqueue_print(card_ids)；返回 {job_id}

   enqueue_print: 生成 job_id；frappe.cache.set_value('erx_print:' + job_id, {status: 'queued'}, expires_in_sec=86400)
                  frappe.enqueue(build_print_pdf, queue='long', job_id=job_id, card_ids=…, enqueue_after_commit=True)

   build_print_pdf(job_id, card_ids):            # 后台任务；拦截 ③ 按 mes 查授权
     try:
       _lock_pool(); todo = 其中状态为 Unused 的号（按序号）；skipped = 其余
       pdf = render_pdf(todo)
       存成私有 File，附在该批次上，文件名 cards-<组>-<起>-<止>.pdf（ASCII）
       todo 逐个 transition(…, 'print')
       frappe.db.commit()
       写结果 {status: 'done', pdf_url, printed: len(todo), skipped: len(skipped)}
     except Exception:
       frappe.db.rollback(); 写结果 {status: 'failed', error: 提示文字}; frappe.log_error(…)
   ```
   - PDF 生成成功之后才改号状态，且与存文件同一事务；失败时号状态全部不变（SL-003 ④）。
   - 后台任务里可以 `commit`：这不是 v1 写接口本体（TS-006 的约定管的是接口函数）；`print_batch` 接口本身只入队、不提交。
   - `ca.cards.get_print_result(job_id)` 调 `print_result`：读缓存时带 `use_local_cache=False`（开发守则「轮询别的进程写进缓存的值时跳过本地副本」）；键不存在返回 `status: 'expired'`。
   - 同一批号重复进打印队列时，任务里只打仍为 Unused 的号（需求 §4.7.3）。
5. **电子卡**：
   - `ca.cards.get_ecard(card_id)`：号状态须为 ECard 或 Used，否则 `CardStateError`；返回 `render_face_html(card, for_print=False)`。
   - 电子卡页 `/erx/e/<card_id>`：`prepare_page(context, roles=[SUPERVISOR], …)`，页面调 `get_ecard` 把 HTML 放进卡面容器，整卡按手机屏宽缩放、二维码不小于 40 mm 等效宽度，方便另一台手机扫。需要登录才能看（需求 §4.7.4）。
6. **补印 `reprint(card)`**：号状态须为 Printed、ECard、Used（否则 `CardStateError`），且 `card_url(for_print=True)` 不报错；`render_pdf([card])` 出单张 PDF，存成私有 File 附在该号上；`transition(…, 'reprint')` 只写日志，`reprint_no` 为该号已有补印日志条数 ＋1；同步返回 `pdf_url`、`reprint_no`。
7. **卡池页**加：每个批次一行「打印未用的号」按钮（正式域名为空时置灰，悬停提示原因）；点了之后轮询 `get_print_result`，完成时给出下载链接与「打印 N 张，跳过 M 张」。

### 验证方式

- `erx_ca001/tests/test_card_pool.py` 补上必跑测试 ④ 的打印部分：
  - 一批 10 个号，其中 2 个已申请电子卡、1 个已作废：批量打印后 7 个变为 Printed，结果为打印 7、跳过 3；同一批再打一次 → 打印 0、跳过 10。
  - 先打印、再对同一批申请电子卡 → 申请到的是这批以外的 Unused 号，不会出现同一个号既有电子卡又被批量打印。
  - 让 `render_pdf` 抛错 → 任务结果 failed，10 个号状态都没变。
  - 正式域名为空 → `print_batch`、`reprint` 都返回 417。
  - 补印一个 Used 号两次 → `reprint_no` 为 1、2，号状态仍为 Used。
- 同一张 Used 号：断言打印与电子卡两种渲染传给模板的数据除 `for_print`、`qr_svg` 外完全相同（SL-003 ②）。
- 人工：下载一份批量打印 PDF 和一张补印 PDF，手机打开一张电子卡，三者截图对照版式；用另一台手机扫电子卡上的码，打开的是这张卡的落地页。截图记 D 回执。
- 改了 `zh.csv`：跑必跑测试 ③。

---

## 任务 TS-012：卡落地页、卡查看页、机器贴纸（对应切片 SL-003）

### 目标

扫卡按号状态落到对应页面；已开卡的号能看到各道工序的进度；扫机器贴纸打开这台机器的队列。

### 具体改动

1. **卡落地页 `/erx/c/<card_id>`**（`www/erx/card.html`、`card.py`）：`prepare_page(context, roles=ALL_ROLES, …)`；页面加载后调 `ca.cards.resolve`，按 `state` 分流：

   | `state` | 显示 |
   |---|---|
   | `unknown` | 「不是本厂的卡」 |
   | `retired` | 「此卡所属批次已退役，请销毁」 |
   | `void` | 「此卡已作废」；有 `replaced_by` 时加「已换为 {短序号}」 |
   | `blank` | `actions` 含 `open`：开卡表单（TS-013）；否则「空白卡，还没开卡」 |
   | `used` | 卡查看页（下一条），底部按 `actions` 给操作入口 |

   未开通、无权限、网络异常用 TS-007 的共用组件。页面顶部始终用大字显示短序号（`unknown` 除外）。
2. **卡查看页取数 `erx_ca001/cards/view.py`** 的 `card_detail(card) -> dict`，即 `ca.cards.get_card` 的返回：
   - `short_no`、`spec`（各维度值、`spec_key`、`item`）、`qty`、`orders[]`、`due_date`、`work_order`：复用 TS-011 的已开卡字段取数函数；
   - `operations[]`：工单名下每张工序卡一项（拆单拆出的多张各一项），按 `sequence_id`、再按工序卡名排；每项 `seq`、`operation`、`job_card`、`workstation`、`position`（0 即待排）、`status`、`completed_qty`（工序卡 `total_completed_qty`）、`loss_qty`（S8 已有的工序损耗记录，读码取单据与字段）；
   - `wire_total_kg`：TS-017 建钢丝领用之前固定为 0，TS-017 改为合计；
   - `stocked_qty`：工单的 `produced_qty`。
   号状态不是 Used 时 `get_card` 抛 `CardStateError`。
3. **操作入口**（卡查看页底部，按 `actions`）：`reprint` → 调补印并给下载链接；`void` → 作废与换卡对话框（原因必填；绑着未完成工单时要求扫或输入新卡号）；`undo_open` → 撤销开卡（TS-013）；`schedule` → 跳排产界面（Part4 TS-015；之前先跳 `/erx/m/<这道工序所在机器的贴纸码>`）；`wire`、`report`、`stock_in` → 分别跳 Part4 的钢丝录入、报工、入库页面（那些页面做好之前入口不显示，以 JS 里按页面是否存在的一张表控制，Part4 各任务往表里加）。
4. **机器贴纸码**（`frappe_china`）：Workstation 自定义字段 `cn_sticker_code`；`frappe_china/mes/stickers.py` 的 `ensure_sticker_code(doc, method=None)` 挂 `doc_events['Workstation']['before_insert']`，为空时生成 8 位随机码（同 `ID_ALPHABET`），与工位名无关，工位改名不用重印；`ensure_all_sticker_codes()` 挂 `after_migrate`，给已有工位补码。
5. **`erx_ca001/machines.py` 与接口**：
   - `ca.machines.resolve_sticker(code)`：按 `cn_sticker_code` 查工位，返回 `workstation`、机器名；查不到抛 `frappe.DoesNotExistError`（404）。
   - `ca.machines.print_stickers(workstations[])`：用 `templates/erx/sticker.html`（机器名＋二维码 `/erx/m/<贴纸码>`）出 PDF，同步返回 `pdf_url`。正式域名已设时用它；**未设时用 `get_url()` 出一份「测试用」水印的 PDF**，返回 `test_print=True`——贴纸和卡不同，开发期要贴到测试机器上扫，不能等备案；正式贴纸等域名设好后重印。
6. **机器贴纸落地页 `/erx/m/<code>`**（`www/erx/machine.html`、`machine.py`）：`prepare_page(context, roles=ALL_ROLES, …)`；调 `resolve_sticker`，查不到显示「未找到这台机器」；查到后调 `fc.queue.get_machine_queue` 显示队列（短序号、规格、数量、工序、预计起止、交期、超交期标红、锁定标记）。主管另外看到负荷与「去排产」入口。工人、共用报工账号在队列里选卡报工的入口由 Part4 TS-016 加。

### 验证方式

- `erx_ca001/tests/test_card_pages.py`：经 API 测试基类分别以主管、工人账号对五种状态的号各请求一次 `resolve`，断言 `state` 与 `actions`；`get_card` 对一张两道工序、其中一道拆成两张卡的工单返回三项 `operations`，字段值与库里一致；对空白号调 `get_card` → `CardStateError`。
- `frappe_china/tests/test_stickers.py`：新建工位自动有贴纸码；`after_migrate` 补码后全部工位非空且互不相同；改工位名后贴纸码不变。
- `resolve_sticker` 查不到 → 404；`print_stickers` 在正式域名为空时返回 `test_print=True` 且 PDF 上有水印（人工看一眼）。
- 浏览器实测 SL-003 ⑤～⑦：五种状态各扫一次（电子卡屏幕扫码即可），截图记 D 回执。
- 改了 `zh.csv`：跑必跑测试 ③；新加页面：在必跑测试 ① 的 E-16 里补上 `/erx/c/` 与 `/erx/m/` 两条。

---

## 任务 TS-013：开卡页与开卡建工单（对应切片 SL-004）

### 目标

主管在手机上扫空白卡、录订单、选规格、勾工序、定投产数量，提交后一次建好工单与工序卡并绑卡；要么全部成功，要么一样都不做；还没报工时可撤销。

### 具体改动

1. **先验 HT-016**：在开发站提交一张工单（生成草稿工序卡）后取消它，确认草稿工序卡被删掉或一并取消，记 D 回执。不成立时由 `undo_work_order` 先删草稿工序卡再取消工单，不算暂停条件。
2. **订单行与自定义字段**：按接口契约建子表 `CN Work Order Order` 与 Work Order 的 `cn_order_lines`。
3. **`frappe_china/mes/orders.py`**：
   ```python
   def search_customers(txt: str, limit: int = 20) -> list[dict]: ...
   def ensure_customer(row: dict) -> str: ...                # row 带 customer 或 new_customer_name
   def validate_orders(orders: list[dict]) -> list[dict]: ... # 返回规范化后的订单行
   def find_duplicates(orders: list[dict]) -> list[dict]: ...
   ```
   - `validate_orders`：至少一行；每行 `qty > 0`、`due_date` 是合法日期、`order_no` 非空（不校验格式）、`customer` 已存在或给了 `new_customer_name`；不合格抛 417，提示指明第几行哪一项。
   - `ensure_customer`：`new_customer_name` 非空时先按名称查同名客户，有就用它，没有就只填名称新建（客户组、区域取系统默认值），忽略权限。
   - `find_duplicates`：同一客户、同一订单号、所在工单未取消的订单行；返回 `customer`、`order_no`、`work_order`、`short_no`（经 `erx_card_info` 钩子）。
   - 接口 `frappe_china/api/v1/orders.py`：`search_customers`、`check_duplicates`，`@erx_api(module='mes', roles=[SUPERVISOR])`。
4. **`frappe_china/mes/open_card.py`**：
   ```python
   def create_work_order(item: str, bom: str, qty: float, operations: list[str],
                         orders: list[dict], due_date: date) -> dict: ...   # 返回 work_order、job_cards[]
   def undo_work_order(work_order: str) -> None: ...
   def has_reports(work_order: str) -> bool: ...                          # 名下工序卡有无计时记录
   ```
   `create_work_order`：
   ```
   默认公司、生产设置里的默认在制品仓与成品仓缺任何一个 -> 417「请先在生产设置里设默认仓库」
   wo = new Work Order：production_item=item、bom_no=bom、qty=qty、company、
        wip_warehouse、fg_warehouse、skip_transfer=1（AD-005）、
        planned_start_date=now、expected_delivery_date=due_date、cn_due_date=due_date、
        cn_order_lines=orders
   按原生方法从 BOM 带出工序后，只留 operations 里勾选的；
   勾了 BOM 里没有的工序：按工艺路线里的位置插入（不在工艺路线里就放最后），
     工位取工序的默认工位，工时记 0（页面提示「此工序没有标准工时」）
   重排 sequence_id 为 1..n（保持上面定下的先后）
   wo.insert(ignore_permissions); wo.submit()      # 原生在提交时生成工序卡（AD-003）
   return {work_order: wo.name, job_cards: 名下工序卡按 sequence_id 排}
   ```
   `undo_work_order`：`has_reports` 为真抛 417「已有报工，不能撤销，只能换卡或在后台处理」；否则取消工单（HT-016 的结论决定要不要先删草稿工序卡），再删掉该工单的订单行（直接删子表行）。自动建的物料和 BOM 保留，仍带「自动建」标记（需求 §4.8）。两个函数都不提交事务。
5. **`erx_ca001/cards/open.py` 与接口**：
   ```
   ca.cards.open_card(card_id, orders, values, operations, qty, confirm_new_spec):   # 写接口，带 op_id
     _lock_pool()
     card 状态不是 Unused／Printed／ECard，或批次已退役 -> CardStateError
     orders = validate_orders(orders)；各行 customer = ensure_customer(行)
     res = spec.ensure_item_and_bom(values, confirm=confirm_new_spec)          # TS-008
     operations 为空，或含不存在的工序 -> 417
     qty 为空则取 spec.planned_qty(res.item, None, 订单合计, operations)；qty <= 0 -> 417
     due = 订单行里最早的交期
     wo = open_card.create_work_order(res.item, res.bom, qty, operations, orders, due)
     transition(card, 'open'); card.work_order = wo.work_order
     maybe_retire()
     return {short_no, work_order, job_cards, created_item: res.created_item,
             created_bom: res.created_bom, warnings: [没有标准工时的工序…]}

   ca.cards.undo_open(card_id):                                                     # 写接口，带 op_id
     _lock_pool(); card 状态不是 Used -> CardStateError
     open_card.undo_work_order(card.work_order); transition(card, 'undo_open'); maybe_retire()
     return {state: 恢复后的状态}
   ```
   全部在一个请求的事务里；任何一步抛错由框架整体回滚，连同 `CN Op Log`（RS-008）。开卡路径上的代码不得 `commit`（TS-006 的约定）。
6. **开卡表单**（卡落地页 `blank` 且有 `open` 时显示；手机优先）：
   1. 顶部大字短序号，提示「请核对和手里的卡一致」。
   2. 订单行：客户（输入即调 `search_customers`，没有就选「新建客户」只填名称）、订单号、数量、交期；可加多行；订单号失焦时调 `check_duplicates`，重复就在该行下提示「该客户已有此订单号（{短序号}）」，不拦提交。
   3. 规格：按 `fc.spec.get_schema` 逐维度出下拉或数字框；每改一维调 `fc.spec.find`：填全且有物料 → 显示物料名；填全但没有 → 显示「系统里没有这个规格，提交时会自动建物料和 BOM」与一个必须勾上的确认框；没填全 → 列候选，点候选即填上各维度；`open_same_spec` 非空 → 提示「{短序号} 同规格，还没开工」。
   4. 工序：调 `fc.spec.get_operations`，`default[]` 默认勾上，`all[]` 其余列在下面可勾；顺序按 BOM 或预设，页面上不可调。
   5. 投产数量：订单合计与建议投产数（`fc.spec.get_planned_qty`）并列显示，投产数可改；改了工序或订单数量后重算建议值（主管手改过就不覆盖，只在旁边提示新建议值）。
   6. 提交：表单打开时生成一个 `op_id`，提交失败重试用同一个；成功后显示短序号、工单号、各道工序卡，以及「去排产」「继续开下一张」两个按钮（「去排产」在 TS-015 做好前跳第一道工序所在机器的贴纸落地页；「继续开下一张」回到卡池页或提示扫下一张卡）。之后再开新的一张另生成 `op_id`。
7. **撤销入口**：卡查看页的 `undo_open` 动作，点击后二次确认，调 `ca.cards.undo_open`，成功后页面切回空白卡状态。

### 验证方式

必跑测试 ⑤ 分两处：通用部分 `frappe_china/tests/test_open_card_core.py`（直接调 `create_work_order`、`undo_work_order`、`orders.*`），整条链路 `erx_ca001/tests/test_open_card.py`（经 API 测试基类调 `ca.cards.open_card`）。在 `ca001.localhost` 跑，用 TS-008 的测试规格数据。用例：

- ① 两张订单、同一规格合并开一张卡：一张工单，`cn_order_lines` 两行，`cn_due_date` 为较早的交期，卡变为 Used 并绑到该工单，`state_before_open` 记下原状态。
- ② 新规格、`confirm_new_spec=True`：返回 `created_item`、`created_bom` 为真；同一规格再开一张卡：两者为假，物料只有一个（AC-008）。
- ③ 已有规格：工序卡与 BOM 的工序一一对应；只勾三道里的两道 → 只有两道工序卡，`sequence_id` 为 1、2；加勾一道 BOM 以外的工序 → 多一张工时为 0 的工序卡，`warnings` 提到它；勾了按批建卡且 `cn_job_card_split_qty` 为 3000 的工序、投产 10000 → 该工序拆成 4 张卡。
- ④ 不传 `qty`：投产数等于 `planned_qty` 的结果；传 `qty=0` → 417。
- ⑤ 同一个 `op_id` 连发两次：只有一张工单，第二次返回与第一次相同的结果。
- ⑥ 回滚：用 `mock` 让 `transition(…, 'open')` 抛错 → 库里没有新工单、新物料、新 BOM、新客户，卡状态不变，没有 `CN Op Log`；再让 `wo.submit` 抛错，结果相同。
- ⑦ 异常输入：订单行为空、数量为 0、交期为 `2027-13-01`、新规格未确认、工序为空、工序名不存在，各返回 417 且库里无新增；已用的号再开卡 → `CardStateError`；退役批次的号开卡 → `CardStateError`。
- ⑧ 撤销：没有报工时撤销 → 工单已取消、草稿工序卡不在了、订单行已删、卡回到原状态、自动建的物料和 BOM 还在；给工序卡加一条计时记录后撤销 → 417。
- ⑨ `check_duplicates`：同一客户同一订单号在未取消工单里 → 返回它；工单取消后 → 不再返回。新建客户时已有同名客户 → 用已有的，不重复建。
- 浏览器实测 SL-004 ②⑤，截图记 D 回执；浏览器探针写之前先断言站点名。
- 改了 `zh.csv`：跑必跑测试 ③；改了开卡、规格：跑必跑测试 ④（开卡改号状态）与 ⑤。
