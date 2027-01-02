# P1-S11 第一期第一段开发方案 —— Part2：前端底座、规格与排产底座

**来源需求**：需求文档 §4.3.4（企业信息面板、开卡页的规格接口、排产界面的队列接口）、§4.4、§4.5、§4.6；AC-007～AC-009｜**前置依赖**：Part1 全部（TS-001～TS-006）｜**日期**：2027-01-02｜**编写者**：Claude
**总纲**：[P1-S11-R6-C开发方案-总纲.md](P1-S11-R6-C开发方案-总纲.md)

## 概述

本 Part 交付 SL-002 的页面部分（企业信息面板跑通「页面 → 数据适配层 → v1 接口 → 授权检查 → 数据」整条链路），以及 SL-004、SL-005 的底座：规格查找与自动建物料和 BOM（TS-008）、机器队列与预计起止推算（TS-009）。后两者在本 Part 只做到接口可用，页面在 Part3 开卡页、Part4 排产界面里接上。

## 接口契约

### 模块布局

```
frappe_china/
  mes/
    roles.py         五个 ERX 角色名常量（TS-007）
    overview.py      企业信息面板取数（TS-007）
    spec.py          规格：读声明、规格键、查找、自动建物料与 BOM（TS-008）
    calendar.py      机器可用时间：工作时间、假日、停机（TS-009）
    queue.py         机器队列：排位、锁定、版本号、预计起止推算（TS-009）
  api/v1/
    overview.py      fc.overview.*
    spec.py          fc.spec.*
    queue.py         fc.queue.*
  website_translation.py   追加 build_messages（TS-007）
erx_ca001/erx_ca001/
  spec_schema.py     本客户的规格声明（TS-008）
  fixtures/          五个 ERX 角色（TS-007）
  templates/erx/base.html        /erx/ 各页共用布局（TS-007）
  www/erx/index.html、index.py   企业信息面板（TS-007）
  public/erx/css/    tokens.css、components.css（从 meeting1 抽出）
  public/erx/js/     theme.js、adapter.js、mock.js、ui.js
```

### 角色（TS-007 建，后续各 Part 引用）

角色记录由 `erx_ca001` 的 fixtures 建（需求 §4.12）；角色名是各客户共用的固定名，常量放 `frappe_china/mes/roles.py`，`frappe_china` 的通用接口按常量引用。英文角色名是源词，中文进 `zh.csv`。

| 常量 | 角色名 | 中文 | 可进后台 |
|---|---|---|---|
| `SUPERVISOR` | `ERX Supervisor` | ERX 生产主管 | 是 |
| `WORKER` | `ERX Worker` | ERX 工人 | 否 |
| `SHARED_REPORTER` | `ERX Shared Reporter` | ERX 共用报工 | 否 |
| `WAREHOUSE` | `ERX Warehouse` | ERX 仓库 | 是 |
| `BOSS` | `ERX Boss` | ERX 老板 | 否 |

`ALL_ROLES` 为五者合集，即需求 §4.3.4 说明第 2 条的「所有」。

### v1 接口（本 Part 实现的部分）

字段以需求 §4.3.4 为准；本 Part 的增减在下表「相对需求」栏写明，C 回执按 R05 DEC-003 登记。

| 接口 | 模块 | 角色 | 写 | 入参 | 返回 | 相对需求 |
|---|---|---|---|---|---|---|
| `fc.overview.get_company_overview` | `mes` | 老板、主管 | | — | `company`、`machine_count`、`wip_cards`、`today_reports`、`month_completed_qty`、`as_of` | 加 `as_of`（服务器时间） |
| `fc.spec.get_schema` | `mes` | 主管 | | — | `dimensions[]`：`key`、`label`、`unit`、`type`、`options[]`（`value`、`label`） | — |
| `fc.spec.find` | `mes` | 主管 | | `values` | `complete`、`spec_key`、`item`、`candidates[]`、`open_same_spec[]` | 加 `complete` |
| `fc.spec.get_operations` | `mes` | 主管 | | `item` 或 `values` | `default[]`、`all[]`，每项 `operation`、`workstation`、`sequence` | — |
| `fc.spec.get_planned_qty` | `mes` | 主管 | | `item` 或 `values`、`order_qty`、`operations[]` | `order_qty`、`planned_qty`、`yield_rate` | 加 `order_qty`、`yield_rate` |
| `fc.queue.get_machine_queue` | `mes` | 所有 | | `workstation` | 见需求；另加 `calendar_warning` | 加 `calendar_warning` |
| `fc.queue.get_board` | `mes` | 主管、老板 | | `from`、`to` | 见需求 | — |
| `fc.queue.get_unscheduled` | `mes` | 主管 | | — | `cards[]` | — |
| `fc.queue.move` | `mes` | 主管 | ✓ | 见需求；`workstation` 为空且 `position` 为 0 表示退回待排 | 见需求 | 加「退回待排」 |
| `fc.queue.set_locked` | `mes` | 主管 | ✓ | `job_card`、`locked` | 见需求 | — |

### 客户 App 钩子 `erx_spec_schema`

钩子值是一个**函数路径字符串**，`frappe_china` 调它拿规格声明。用字符串而不是字典，是为了避开字典型钩子合并时被摊成列表的问题（AD-011）；取法同样按 App 分开读、取最后一项。

```python
# erx_ca001/hooks.py
erx_spec_schema = 'erx_ca001.spec_schema.get_schema'

# erx_ca001/spec_schema.py 的 get_schema() 返回：
{
  'dimensions': [
    {'key': 'od', 'label': 'Outer Diameter', 'unit': 'mm', 'type': 'float', 'precision': 1, 'code': 'OD{value}'},
    {'key': 'h', 'label': 'Free Length', 'unit': 'mm', 'type': 'float', 'precision': 1, 'code': 'H{value}'},
    {'key': 'color', 'label': 'Color', 'type': 'select', 'code': '{value}',
     'options': [{'value': 'YL', 'label': 'Yellow'}, {'value': 'BL', 'label': 'Blue'}, ...]},
  ],
  'item': {'code_prefix': 'SP-', 'name_template': 'Spring OD{od} H{h} {color_label}',
           'item_group': '…', 'stock_uom': 'Nos'},
  'template_bom': {'by': 'color', 'map': {'YL': '…'}, 'default': '…'},
  'routing': '…',
}
```

- `label`、选项的 `label` 是英文源词，在 `spec_schema.py` 里放进常量 `SPEC_LABEL_SOURCES`（守则第 109 行），译名进 `zh.csv`；`name_template` 里的 `{color_label}` 取选项 `label` 的译名。
- 颜色选项开发期按 JIS 五色填；`item_group`、模板 BOM、工艺路线的实际名字由实施者按现场填（R03 DEC-008）。开发站用 TS-008 测试建的测试数据。

### 自定义字段（`frappe_china` fixtures，加进 `hooks.py` 里 Custom Field 的过滤清单）

| 单据 | 字段 | 类型 | 说明 | 任务 |
|---|---|---|---|---|
| Item | `cn_spec_key` | Data，唯一 | 规格键；唯一约束即索引 | TS-008 |
| Item | `cn_spec_values` | JSON | 各维度规范化后的值 | TS-008 |
| Item、BOM | `cn_auto_created` | Check | 自动建 | TS-008 |
| Item、BOM | `cn_auto_reviewed` | Check | 主管已核对 | TS-008 |
| Job Card | `cn_queue_position` | Int | 队列排位；**0 即待排**（Int 字段落库不为空、默认 0，故以 0 表示需求里的「为空」，AD-004 的「为空」按此理解） | TS-009 |
| Job Card | `cn_locked` | Check | 锁定 | TS-009 |
| Work Order | `cn_due_date` | Date | 交期＝所绑订单里最早的交期，开卡时写（Part3 TS-013） | TS-009 |

### 新单据（模块 `ERX MES`）

| 单据 | 命名 | 字段 | 任务 |
|---|---|---|---|
| `CN Queue Version` | `name = 工位名` | `version`（Int） | TS-009（AD-010） |

## 技术假设

| # | 假设内容 | 状态 | 在哪个任务前验 |
|---|---|---|---|
| HT-008 | 网站页面加载了 `__()` | 未验证 | TS-007（不成立时按 TS-007 第 4 条的补丁函数兜底，不算暂停条件） |
| HT-013 | 网站页模板里拿得到当前会话的 CSRF 令牌（`csrf_token` 在页面上下文里，或框架基础模板已写进 `frappe.csrf_token`） | 未验证 | TS-007 |
| HT-012 | 复制模板 BOM、换成品、按工艺路线换工序后可直接提交；原料单价为 0 不阻止提交 | 未验证 | TS-008 |
| HT-006 | 工序卡草稿的 `expected_start_date`、`expected_end_date` 可由后台直接写 | 未验证 | TS-009 |
| HT-009 | 关闭原生产能计划后，工单提交照常生成工序卡，只是不排时段 | 未验证 | TS-009 |

HT-012、HT-013 是本 Part 新增的，总纲 §八 同步补上。

## 切片划分与验收

| 切片 | 功能点 | 验收条件 |
|---|---|---|
| **SL-002**（页面部分，本 Part 完成即验收整个切片） | 需求 TS-007；§4.4 | ① 老板、主管账号登录后打开 `/erx/`，面板显示的五个数与测试数据一致：测试数据为 2 台机器、1 张进行中的工单、今天 3 条报工计时记录、本月 1 张完工入库凭证（完工数量 100），页面显示 2、1、3、100，公司名为开发站公司（AC-007）<br>② `override_license({'base': 今天})` 去掉 `mes` 后刷新：页面返回 200，显示「本站点未开通「车间执行」」提示，不白屏，浏览器控制台无未捕获错误；同时直接调 `get_company_overview` 返回 403、`exc_type` 为 `LicenseDenied`（AC-007）<br>③ 未登录打开 `/erx/`：跳到 `/login`，登录后回到 `/erx/`<br>④ 地址加 `?mock=1`：页面照常显示（假数据），浏览器网络面板里没有 `/api/method/` 请求（AC-007）<br>⑤ 工人账号打开 `/erx/`：显示「无权查看此页」，不白屏；接口返回 403 `PermissionError`<br>⑥ 停掉 web 进程后点刷新：页面显示「网络异常，请重试」与重试按钮；恢复后点重试能取到数<br>⑦ 会话语言为中文时，页面上所有文字都是中文（从 `zh.csv` 取）；翻译检查 ③ 通过<br>⑧ 必跑测试 ① 补上 E-16（打开 `/erx/` 在去掉 `mes` 时显示未开通、接口被拒）后通过 |
| **SL-004**（本 Part 部分：规格） | 需求 TS-008；§4.5 | 见 TS-008 验证方式；切片整体在 Part3 TS-013 完成后验收 |
| **SL-005**（本 Part 部分：排产底座） | 需求 TS-009；§4.6 | 见 TS-009 验证方式；切片整体在 Part4 TS-015 完成后验收 |

执行每个切片前，对照该切片验收条件检查方案覆盖性——如发现按方案写出的代码无法通过验收条件，暂停反馈，不硬写。

## 任务清单

| 任务 | 对应切片 | 可并行否 |
|---|---|---|
| TS-007 前端底座与企业信息面板 | SL-002 | 否 |
| TS-008 规格与自动建物料和 BOM | SL-004 | 否 |
| TS-009 机器队列与预计起止推算 | SL-005 | 否 |

---

## 任务 TS-007：前端底座与企业信息面板（对应切片 SL-002）

### 目标

`/erx/` 下有一套共用的样式、布局、数据适配层和登录跳转；企业信息面板用真数据跑通整条链路。

### 具体改动

1. **角色**：`erx_ca001` 的 fixtures 建上表五个 `Role`，`desk_access` 按表设；`frappe_china/mes/roles.py` 放常量。五个角色名进 `zh.csv`。
2. **共用样式**：读 `showcase/meeting1/shared/` 下的样式与主题文件，把页面实际用到的设计变量与组件样式抽进 `erx_ca001/public/erx/css/tokens.css`、`components.css`，主题切换逻辑抽进 `public/erx/js/theme.js`。第三方库只带面板实际用到的（面板若用 ECharts，就只带 ECharts 一份）。文件头注明抽自 meeting1 哪个文件。
3. **静态资源的加载方式**：`public/erx/` 下的 JS 写成原生 ES module，页面用 `<script type=module>` 从 `/assets/erx_ca001/erx/…` 加载，不进 Frappe 的打包流程。首次需 `bench build --app erx_ca001` 建资源链接，之后改 JS 刷新即生效。
4. **共用布局 `templates/erx/base.html`**：
   - 引入 `tokens.css`、`components.css`、`theme.js`、`adapter.js`、`ui.js`；
   - 写入 `frappe.csrf_token`（HT-013：上下文里拿得到就直接写，拿不到时由页面控制器取 `frappe.sessions.get_csrf_token()` 放进上下文）；
   - 写入 `frappe._messages = {{ erx_messages }}`（AD-007）；
   - 若页面里没有 `__`（HT-008 不成立），定义一个只读 `frappe._messages`、支持 `{0}` 占位与 context 键（`原文:context`）的同名函数；已有就不定义。
5. **译名注入**：`frappe_china/website_translation.py` 追加
   ```python
   def build_messages(sources: Iterable[str | tuple[str, str]]) -> dict[str, str]: ...
   ```
   元组按 `(原文, context)`，键写成 `原文:context`，做法同官方 Web Form（总纲 §六 第 7 条）。每个页面控制器在模块级常量 `PAGE_SOURCES` 里列出本页 JS 与模板用到的源词，各页共用的放 `erx_ca001/www/erx/_common.py` 的 `COMMON_SOURCES`（两个常量名都以 `SOURCES` 结尾，守则第 109 行）。
6. **页面控制器的共用函数** `erx_ca001/www/erx/_common.py`：
   ```python
   def prepare_page(context, *, roles: list[str], module: str = 'mes', sources: tuple = ()) -> None: ...
   ```
   ```
   prepare_page:
     context.no_cache = 1
     if 当前用户是 Guest:
         frappe.local.flags.redirect_location = '/login?redirect-to=' + 当前路径（含查询串，URL 编码）
         raise frappe.Redirect
     context.erx_licensed = is_licensed(module)
     context.erx_allowed = 当前用户是 Administrator 或角色与 roles 有交集
     context.erx_module_title = 该收费模块显示名的译名
     context.erx_messages = json(build_messages(COMMON_SOURCES + sources))
     context.erx_mock = 查询串 mock=1
   ```
   未开通、无权限时**不抛错**，由模板显示对应提示（SL-002 ②⑤）；数据接口照样由 `@erx_api` 拦。这一处就是总纲 §七 的 E-16。
7. **数据适配层 `public/erx/js/adapter.js`**：
   ```
   export function createAdapter({ mock }) -> {
     read(name, args)           -> Promise<object>     // name 用契约名，如 'fc.overview.get_company_overview'
     write(name, args, opId)    -> Promise<object>     // opId 由调用方为每次用户操作生成一次，重试时原样再传
     newOpId()                  -> string              // UUID v4
   }
   ```
   - 契约名到方法路径：`fc.` → `frappe_china.api.v1.`，`ca.` → `erx_ca001.api.v1.`；读走 GET、写走 POST，带 `X-Frappe-CSRF-Token`，只用相对地址（需求 §4.3.1）。
   - `newOpId` 优先 `crypto.randomUUID`，不可用时（手机经局域网 http 访问，不是安全上下文）用 `crypto.getRandomValues` 拼 UUID v4。
   - 错误统一成 `{ status, excType, message }`：`LicenseDenied` → 未开通；`PermissionError` → 无权限；409 → 队列冲突；417 → 业务校验提示（用返回的提示文字）；网络失败或 5xx → 网络异常。
   - `mock` 为真时转给 `mock.js`：按契约名返回与需求 §4.3.4 同结构的假数据，不发任何请求；写操作返回成功结构。假数据沿用 meeting1 `shared/data.js` 里的名字与规模。
8. **`public/erx/js/ui.js`**：未开通提示、无权限提示、网络异常加重试按钮、加载中四个共用组件，面板与以后各页都用它。
9. **企业信息面板**：
   - 后端 `frappe_china/mes/overview.py` 的 `company_overview() -> dict`，各数的口径：

     | 字段 | 口径 |
     |---|---|
     | `company` | 默认公司 |
     | `machine_count` | `Workstation` 记录数 |
     | `wip_cards` | 已提交、状态不是 Completed／Closed／Stopped／Cancelled 的工单数 |
     | `today_reports` | 服务器日期为今天的工序卡计时记录条数（按 `from_time`） |
     | `month_completed_qty` | 本月已提交的 `Manufacture` 库存凭证里成品行（`is_finished_item=1`）的数量合计 |
     | `as_of` | 服务器当前时间 |

   - 接口 `frappe_china/api/v1/overview.py`：`@erx_api(module='mes', roles=[BOSS, SUPERVISOR])` 的 `get_company_overview() -> dict`，转调上面的函数。
   - 页面 `erx_ca001/www/erx/index.html`、`index.py`：`prepare_page(context, roles=[BOSS, SUPERVISOR], sources=PAGE_SOURCES)`；版式照 meeting1 第二版的企业信息面板（读 `showcase/meeting1/` 下企业信息面板目录里的第二版文件），只保留上表五个数，其余卡片去掉，不留空位。
10. **路由**：`/erx/` 即 `www/erx/index`。后面的 `/erx/c/<id>`、`/erx/m/<code>` 在 Part3 用 `website_route_rules` 加。

### 验证方式

- 先验 HT-008、HT-013：开发站上打开一张只含 `base.html` 的空白 `/erx/` 页，控制台执行 `typeof __`、`frappe.csrf_token`，记 D 回执。
- `frappe_china/tests/test_overview.py`：造 SL-002 ① 的测试数据，断言 `company_overview()` 五个数；再经 API 测试基类断言角色与授权（SL-002 ②⑤ 的接口部分）。
- `erx_ca001/tests/test_erx_pages.py`：经 API 测试基类 GET `/erx/`：Guest 得 302 且 `Location` 含 `redirect-to`；去掉 `mes` 时得 200 且页面含未开通提示；工人账号得 200 且含无权限提示。
- 浏览器实测 SL-002 ①～⑦（浏览器探针写之前先断言站点名），截图记 D 回执。
- 改了 `zh.csv`：跑必跑测试 ③；加了页面：补 E-16 后跑必跑测试 ①。

---

## 任务 TS-008：规格与自动建物料和 BOM（对应切片 SL-004）

### 目标

按客户 App 声明的维度算出规格键、查到物料；规格不存在时，主管确认后自动建物料和 BOM；给开卡页提供默认工序和建议投产数量。

### 具体改动

1. **`frappe_china/mes/spec.py`**：
   ```python
   @dataclass(frozen=True)
   class Dimension:
       key: str
       label: str
       unit: str | None
       type: str                           # 'float'、'int'、'select'
       precision: int
       code: str                           # 含 {value}
       options: tuple[tuple[str, str], ...]  # (value, label)，select 用

   @dataclass(frozen=True)
   class SpecSchema:
       dimensions: tuple[Dimension, ...]
       item: dict
       template_bom: dict
       routing: str | None

   @dataclass(frozen=True)
   class SpecResult:
       item: str
       bom: str
       created_item: bool
       created_bom: bool

   def get_schema() -> SpecSchema | None: ...
   def normalize(values: dict, *, require_all: bool) -> dict[str, str]: ...
   def spec_key(normalized: dict[str, str]) -> str: ...
   def find_item(key: str) -> str | None: ...
   def find_candidates(values: dict, limit: int = 20) -> list[dict]: ...
   def open_same_spec(item: str) -> list[dict]: ...
   def ensure_item_and_bom(values: dict, *, confirm: bool) -> SpecResult: ...
   def default_operations(item: str | None, values: dict | None) -> list[dict]: ...
   def planned_qty(item: str | None, values: dict | None, order_qty: float, operations: list[str]) -> dict: ...
   ```
2. **`get_schema`**：取唯一的客户 App（`customer_apps()`），读它的 `erx_spec_schema` 钩子（函数路径，取最后一项），调用后校验：维度键不重复；`code` 含 `{value}`，且 `code` 本身不含 `-`、`%`、`_`（规格键用 `-` 连接，查找用 `LIKE`，这样不必转义）；`select` 至少一个选项。不合格抛 `frappe.ValidationError` 并列出问题。没有客户 App 时返回 `None`，`fc.spec.*` 接口据此抛「本站点未声明规格」（417）。结果放 `frappe.local` 做本请求内缓存。
3. **`normalize`**：
   - `float`：按十进制解析，必须大于 0，按 `precision` 四舍五入，去掉末尾的 0 和小数点（`25.0`、`25.00` 都成 `25`，`25.50` 成 `25.5`）；`int`：必须是正整数；`select`：必须是某个选项的 `value`。不合格抛 417，提示指明哪一维。
   - `require_all=True` 时缺维度抛 417；为假时只返回填了的维度。
4. **`spec_key`**：按声明顺序把各维度的 `code.format(value=规范化值)` 用 `-` 连起来，如 `OD25-H50-YL`。
5. **`find_candidates`**：各维度填了的用它的 `code`，没填的用 `%`，同样用 `-` 连起来作 `LIKE` 模式，查 `Item.cn_spec_key`（未停用），按规格键排序，最多 20 条；返回 `item`、`item_name`、`spec_key`、`values`。
6. **`open_same_spec(item)`**：已提交、生产物料为 `item`、状态不是 Completed／Closed／Stopped／Cancelled、且名下工序卡**没有任何计时记录**的工单；返回 `work_order`、`qty`、`short_no`。`short_no` 由客户 App 的 `erx_card_info` 钩子给（Part3 TS-010 定），没有时为 `None`。
7. **`ensure_item_and_bom`**：
   ```
   n = normalize(values, require_all=True); key = spec_key(n); schema = get_schema()
   item = find_item(key)
   if item:
       bom = 该物料的默认 BOM；没有则按 frappe_china 现有的选 BOM 逻辑取（S7 bom_selection，读码取函数）
       if bom: return SpecResult(item, bom, False, False)
   elif not confirm:
       frappe.throw(系统里没有这个规格，确认后会自动建物料和 BOM, frappe.ValidationError)
   template = _resolve_template(schema, n)   # 先定模板 BOM 与工艺路线，不合格就在建任何东西之前抛错
   created_item = False
   if not item:
       item = _create_item(schema, n, key); created_item = True
   bom = _create_bom(schema, template, item)
   return SpecResult(item, bom, created_item, True)
   ```
   - `_resolve_template`：`template_bom.map` 按 `template_bom.by` 指的维度取值查模板，查不到用 `default`，仍没有抛「该{维度显示名}没有模板 BOM」（417）；模板必须是已提交的 BOM；`routing` 声明了就必须存在。
   - `_create_item`：`item_code = code_prefix + key`；`item_name` 按 `name_template` 填，`{<维度键>_label}` 取选项显示名的译名；`item_group`、`stock_uom` 取声明（不存在时抛 417，指明是规格声明的问题）；`is_stock_item=1`、`include_item_in_manufacturing=1`；`cn_spec_key`、`cn_spec_values`、`cn_auto_created=1`；忽略权限插入。撞唯一键（别人刚建了同一规格）抛「这个规格刚被别人建好，请重新提交」（417）。自动建时不用人填任何其它字段（需求 §4.5 约束）。
   - `_create_bom`：复制模板 BOM；`item` 换成新物料；`is_active=1`、`is_default=1`、`cn_auto_created=1`、`cn_auto_reviewed=0`；声明了 `routing` 时 `with_operations=1`、清空工序后按工艺路线带出（用原生按工艺路线带工序的方法，读码取名），没声明就保留模板的工序；忽略权限插入并提交。物料的默认 BOM 由原生 BOM 提交逻辑回写。现有 `BOM.before_validate` 的损耗钩子照常跑。
   - 本函数不提交事务，由调用方（Part3 开卡）统一提交或回滚。
8. **`default_operations`**：有 `item` 用它的默认 BOM 的工序；只有 `values` 时先 `find_item`，查到同上，查不到用声明的工艺路线的工序；都没有返回空表。每项 `operation`、`workstation`（工序上的默认工位）、`sequence`（`sequence_id`，没有则用行号）。`fc.spec.get_operations` 的 `all[]` 是全部 `Operation`，同样带默认工位。
9. **`planned_qty`**：调 S8 已有的合格率函数（`frappe_china/production/process_loss.py`，读码取函数名与入参），只算勾选的工序：合格率为各工序 `(1 − 损耗率)` 之积，建议投产数 = 订单数 ÷ 合格率，按该函数原有的取整规则取整。`order_qty ≤ 0` 抛 417。返回 `order_qty`、`planned_qty`、`yield_rate`。
10. **接口 `frappe_china/api/v1/spec.py`**：四个读接口，`@erx_api(module='mes', roles=[SUPERVISOR])`；`values`、`operations` 可能以 JSON 字符串传入，先 `frappe.parse_json`。`find`：维度填全时返回 `complete=True`、`spec_key`、`item`（查不到为 `None`），有 `item` 时带 `open_same_spec`；没填全时返回 `complete=False` 与 `candidates`。
11. **`erx_ca001/spec_schema.py`** 与 `hooks.py` 的 `erx_spec_schema`：按接口契约写；`SPEC_LABEL_SOURCES` 列全部显示名，译名进 `zh.csv`。
12. **自定义字段**：Item、BOM 四个字段按接口契约加进 fixtures。

### 验证方式

`frappe_china/tests/test_spec.py`，在 `ca001.localhost` 跑；`setUp` 建测试用物料组、工序、工艺路线、两张已提交的模板 BOM（黄、蓝各一，另设一张作 `default`）。用例：

- ① 会话语言为中文时 `get_schema` 的显示名是中文；让 `customer_apps` 返回空表时，接口返回 417「本站点未声明规格」。
- ② `25`、`25.0`、`25.00` 得同一规格键；`0`、`-3`、`abc`、不存在的颜色值各返回 417 并指明维度。
- ③ 用 `mock` 换一份 `code` 含 `-` 的声明，`get_schema` 报错。
- ④ `find`：填全且已有 → 返回物料；填全但没有 → `item` 为 `None`；只填外径 → 候选不超过 20 条且按规格键排序。
- ⑤ 新规格 `confirm=False` → 417，库里没有新物料和新 BOM；`confirm=True` → 物料的规格字段与「自动建」标记正确，BOM 已提交、是默认 BOM、工序来自工艺路线、原料行来自对应颜色的模板；颜色不在对照里 → 用 `default` 模板；再去掉 `default` → 417，且没有留下物料。
- ⑥ 同一规格再调一次 → 返回同一物料和 BOM，不新建（AC-008）。
- ⑦ 已有物料但没有 BOM → 只补建 BOM。
- ⑧ 两道工序损耗率 2%、3%，订单 1000 → 建议投产数与 S8 合格率函数的结果一致（按原函数取整，约 1052）；不勾有损耗的工序 → 1000；订单 0 → 417。
- ⑨ `open_same_spec`：没有计时记录的工单列出；给它加一条计时记录后不再列出。
- 改了 `zh.csv`：跑必跑测试 ③。必跑测试 ⑤（开卡建工单）在 Part3 TS-013 写成后覆盖本任务。

---

## 任务 TS-009：机器队列与预计起止推算（对应切片 SL-005）

### 目标

工序卡有队列排位和锁定；能读、能移、能锁；每次调整后推算各卡的预计起止、负荷和是否超交期；并发修改用版本号挡住。

### 具体改动

1. **先验 HT-009、HT-006**：在 `ca001.localhost` 确认 `disable_capacity_planning` 已为 1（TS-001 安装时设），提交一张两道工序的工单，确认照常生成工序卡、`scheduled_time_logs` 为空；对其中一张 `db_set` 预计起止后重载，值还在。
2. **自定义字段与新单据**：Job Card 的 `cn_queue_position`、`cn_locked`，Work Order 的 `cn_due_date`，单据 `CN Queue Version`，按接口契约建。
3. **`frappe_china/mes/calendar.py`**：
   ```python
   def now() -> datetime: ...             # 服务器当前时间；测试用 mock 固定它

   class MachineCalendar:
       def __init__(self, workstation: str, horizon_days: int = 366): ...
       missing_hours: bool                # 机器没填工作时间
       def next_working_instant(self, t: datetime) -> datetime: ...
       def add_working_minutes(self, start: datetime, minutes: float) -> datetime: ...
       def working_minutes_between(self, a: datetime, b: datetime) -> float: ...
       def windows(self, a: datetime, b: datetime) -> list[tuple[datetime, datetime]]: ...
       def downtimes(self, a: datetime, b: datetime) -> list[tuple[datetime, datetime]]: ...
   ```
   - 工作时间取 `Workstation` 的工作时间子表（每行起止时刻；结束早于开始视为跨零点）；假日取工位上的假日表，没有则取公司默认假日表；停机取该工位的 `Downtime Entry`（字段名读码确认）。
   - 可用时段 = 工作时段 − 假日 − 停机。`add_working_minutes` 从 `start` 起沿可用时段逐段扣减分钟数；超出 `horizon_days` 仍扣不完抛「这台机器一年内排不下」（417）。
   - 机器没填工作时间时按全天可用，`missing_hours=True`，队列接口据此返回 `calendar_warning=True`，页面提示主管补填。
4. **`frappe_china/mes/queue.py`**：
   ```python
   def machine_queue(workstation: str) -> dict: ...
   def unscheduled() -> list[dict]: ...
   def board(frm: datetime, to: datetime) -> list[dict]: ...
   def move(job_card: str, workstation: str | None, position: int,
            queue_version: int | None, from_queue_version: int | None = None) -> dict[str, dict]: ...
   def set_locked(job_card: str, locked: bool) -> dict: ...
   def recompute_all() -> None: ...
   def allowed_workstations(job_card: str) -> set[str]: ...
   def get_version(workstation: str, *, for_update: bool = False) -> int: ...
   ```
   - **活动中的卡**：`docstatus=0`、状态不是 Completed／Cancelled、所属工单状态不是 Stopped／Closed／Cancelled。**已开始**：状态为 Work In Progress 或已有计时记录。
   - **一台机器的队列**：工位为该机器、活动中、`cn_queue_position > 0` 的卡，按排位升序；已开始的卡视为锁定，排在队首。**待排**：活动中、`cn_queue_position = 0` 的卡。
   - **`get_version`**：`CN Queue Version` 里没有该工位就先插一行 `version=0`（撞主键即忽略），`for_update` 时 `SELECT … FOR UPDATE`。
   - **`allowed_workstations`**：工序上的默认工位，加上与它同一工位类型的全部工位；工序卡上已有 `workstation_type` 时以它为准。
   - **`move`**：
     ```
     jc = 工序卡；不是活动中 -> 417；已开始 -> 417「已开始的卡不能移动」；cn_locked -> 417「请先解锁」
     src = jc.workstation if jc.cn_queue_position > 0 else None
     if workstation 为空 and position == 0:          # 退回待排
         锁 src 的版本行，核 queue_version（此时指 src 的）；把 jc 从 src 队列拿掉，排位置 0，清预计起止
     else:
         workstation 不在 allowed_workstations(jc) -> 417「这台机器不能做这道工序」
         position < 1 -> 417；大于队尾 +1 时按队尾处理
         按工位名排序依次锁 {workstation, src} 的版本行（防死锁）
         queue_version != 目标机器的版本 -> QueueConflict（409）
         src 存在且不同于目标 and from_queue_version != src 的版本 -> QueueConflict（409）
         从 src 队列拿掉 jc；插入目标队列：已开始的卡固定在最前，jc 的位置不早于它们之后
         两台机器各自重排为 1..n，jc.workstation 改为目标机器（db_set）
     受影响机器的版本号各加一
     recompute_all()
     return {工位: machine_queue(工位) for 受影响的机器}
     ```
     手动移动时，别的卡（含锁定的卡）可能因插入而前后挪一位；锁定只约束一键排（Part4 TS-014）和「锁定的卡本身不能拖」，不冻结它的序号。
   - **`set_locked`**：只改 `cn_locked`；已开始的卡不能解锁（417）；该机器版本号加一；返回该机器的队列。
   - **`recompute_all`**（需求 §4.6 预计起止的算法）：
     ```
     t0 = now()
     在内存里取全部已排、活动中的卡，按 (工位, 排位)
     end_of = {}                                  # 卡 -> 本轮推算的预计结束
     for pass in 1..20:                           # 跨机器有上下游，算到不再变化为止
         changed = False
         for ws in 工位名排序:
             cal = MachineCalendar(ws); free = t0
             for c in 该机器队列:
                 if c 已开始:
                     start = 首条计时记录的开始时间
                     remaining = max(c.time_required − 已计时分钟, 0)
                     end = cal.add_working_minutes(cal.next_working_instant(max(t0, free)), remaining)
                 else:
                     up = 同一工单里 sequence_id 更小、且已排的卡的 end_of 最大值（没有为 None）
                     start = cal.next_working_instant(max(free, up or t0, t0))
                     end = cal.add_working_minutes(start, c.time_required)
                 free = end
                 (start, end) 与上轮不同 -> 记下，changed = True
         if not changed: break
     仍在变化 -> frappe.log_error 记录后按最后一轮写入
     只对值有变化的卡 frappe.db.set_value('Job Card', 名, {expected_start_date, expected_end_date}, update_modified=False)
     ```
     时长 `time_required` 已按本卡数量折算（总纲 §六 第 2 条），不再折算。同一 `sequence_id` 的卡（拆单拆出的、并行工序）互不约束。
   - **卡片字段**（`cards[]` 每项）：`job_card`；`short_no`（`erx_card_info` 钩子，没有为 `None`）；`spec`（物料 `cn_spec_key`，没有则物料名）；`qty`（`for_quantity`）；`operation`；`position`；`planned_start`、`planned_end`；`due_date`（工单 `cn_due_date`）；`overdue`；`locked`（`cn_locked` 或已开始）；`started`；`allowed_workstations`（只在 `get_board`、`get_unscheduled` 里返回，取 `allowed_workstations(job_card)`，供排产界面拖动时标出能放的机器；相对需求新增，C 回执登记）。
   - **超交期**：同一工单里 `sequence_id` 最大的那道工序的卡**全都已排**时，其预计结束的最大值晚于交期当天 23:59:59 即为真；有没排的卡时为假。
   - **负荷**：`load_hours` = 本机队列各卡剩余分钟之和 ÷ 60；`load_ratio` = 剩余分钟之和 ÷ `working_minutes_between(now, 队列最后一张卡的预计结束)`，队列为空或分母为 0 时为 0。
   - **`board(frm, to)`**：全部工位按名排序，每行 `workstation`、`workstation_name`、`cards[]`、`load_hours`、`load_ratio`、`queue_version`、`calendar_warning`、`working_windows`（`cal.windows(frm, to)`）、`downtimes`。`to − frm` 超过 14 天抛 417。
5. **接口 `frappe_china/api/v1/queue.py`**：按接口契约的角色与读写标注套 `@erx_api(module='mes', …)`，转调上面的函数。
6. **推算的调用点**：本任务只在 `move` 里调；Part4 的一键排确认、报工开始与完成也调 `recompute_all`。开卡生成的卡是待排，不用推算。

### 验证方式

`frappe_china/tests/test_queue.py`，在 `ca001.localhost` 跑，`calendar.now` 用 `mock` 固定为某个周一 08:00。测试数据：同一工位类型的 A1、A2，工作时间 08:00–17:00；另一类型的 B1；假日表里有周三；A1 周二 09:00–10:00 登记一段停机；工单两道工序：第 1 道可在 A 类机器上做、时长 120 分钟，第 2 道在 B1、时长 60 分钟，交期为周二。用例：

- ① 工单提交后两张卡都在 `unscheduled()` 里，排位为 0（AD-004；AC-009）。
- ② 把第 1 道移到 A1 第 1 位、第 2 道移到 B1 第 1 位：两台机器的版本号各加一；A1 的卡 08:00–10:00，B1 的卡 10:00–11:00（第 2 道等第 1 道完成，即使 B1 更早空闲）。
- ③ 时间推算：把 A1 的卡时长改为 600 分钟 → 周一 08:00 起做满 540 分钟，周二 08:00 接着做，跳过 09:00–10:00 停机，11:00 结束；再加一张卡使跨到周三 → 周三假日被跳过，周四接着排。
- ④ 已开始的卡：给第 1 道加一条从 08:00 开始的计时记录，`now` 挪到 09:00 → 它的预计开始为 08:00、按剩余时长推算结束；它不能移动、不能解锁（417）。
- ⑤ 用旧版本号 `move` → 409 `QueueConflict`，两台机器的队列都没变；跨机器移动时 `from_queue_version` 旧了 → 409。
- ⑥ 锁定的卡 `move` → 417；移到 B 类机器的卡上做 A 类工序 → 417；`position=0` 且指定了机器 → 417；`position` 远大于队长 → 排到队尾；`workstation` 为空、`position=0` → 退回待排，预计起止被清空。
- ⑦ 把 A1 的卡推到交期之后 → `overdue` 为真；`load_hours`、`load_ratio` 与按上面口径手算的值一致。
- ⑧ `set_locked` 锁、解锁各一次，版本号各加一；`get_board` 的时间范围超过 14 天 → 417；没填工作时间的机器返回 `calendar_warning=True`。
- 另在开发站造 18 台机器、每台 30 张卡，记下一次 `recompute_all` 的耗时进 D 回执；超过 2 秒时回来找用户。
