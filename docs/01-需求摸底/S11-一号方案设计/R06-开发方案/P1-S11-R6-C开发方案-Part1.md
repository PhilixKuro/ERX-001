# P1-S11 第一期第一段开发方案 —— Part1：中间层与模块授权

**来源需求**：需求文档 §4.1～§4.3、§4.14 ①②；RS-001～RS-004、RS-010、RS-011｜**前置依赖**：无（本段第一个 Part）｜**日期**：2027-01-02｜**编写者**：Claude
**总纲**：[P1-S11-R6-C开发方案-总纲.md](P1-S11-R6-C开发方案-总纲.md)（架构决策 `AD-`、入口清单 `E-`、假设 `HT-` 的全文在总纲）

## 概述

本 Part 交付 SL-001（站点按授权开放）和 SL-002 的接口底座（TS-006）。做完后：CA-001 开发站 `ca001.localhost` 装齐全部官方 App 与 `erx_ca001`，已购的 `base`、`mes` 及 `crm`、`hr`、`insights`、`raven` 照常可用，其余模块在总纲 §七 的每个入口都被拒；同一 bench 上的演示站、`test.localhost` 靠 `frappe_debug` 的全模块授权照常可用，不装 `frappe_china` 的站点不受补丁影响；v1 接口有统一的装饰器、错误类型和写操作去重，后面各 Part 的接口都套在它上面。

## 接口契约

### 模块布局

```
frappe_china/
  licensing/
    __init__.py      只导出下表列出的函数与异常
    errors.py        LicenseDenied、CardStateError、QueueConflict
    license.py       授权读取与判定（TS-002）
    catalog.py       收费模块对照表与归属查询（TS-003）
    selfcheck.py     对照表自检（TS-003）
    allowlist.py     放行清单（TS-004）
    guard.py         拦截 ① 请求入口、② 单据读写、③ 后台任务（TS-004）
    testing.py       测试用授权替身（TS-002）
  api/
    __init__.py
    decorators.py    @erx_api 与接口注册表（TS-006）
    v1/__init__.py
    v1/meta.py       fc.meta.whoami（TS-006）
  mes/               车间执行逻辑（AD-001，Part2 起用）
erx_ca001/            新 App（TS-001）
  erx_ca001/hooks.py、install.py、modules.txt、api/v1/、tests/
```

### 对外函数

| 函数 | 文件 | 签名 | 说明 |
|---|---|---|---|
| `get_license` | `licensing/license.py` | `() -> License` | 本站点生效的授权，按站点缓存 |
| `is_licensed` | 同上 | `(key: str, on: date \| None = None) -> bool` | 某收费模块今天（或 `on`）可不可用，含依赖判定 |
| `licensed_modules` | 同上 | `(on: date \| None = None) -> dict[str, bool]` | 对照表里全部收费模块键 → 是否可用，给前端用 |
| `license_problems` | 同上 | `() -> list[str]` | 配置错误清单，`check_app_order` 汇报用 |
| `clear_license_cache` | 同上 | `() -> None` | 挂 `clear_cache`、`after_migrate` |
| `get_catalog` | `licensing/catalog.py` | `() -> dict[str, ChargeModule]` | 对照表，已合并客户 App 的 `erx_catalog` 追加项 |
| `charge_module_of` | 同上 | `(kind: str, name: str) -> str \| None` | `kind` 取 `doctype`／`method`／`report`／`page`／`workspace`／`job`；查不到返回 `None` |
| `find_unassigned` | `licensing/selfcheck.py` | `(apps: tuple[str, ...] \| None = None) -> list[tuple[str, str, str]]` | 自检：`(app, kind, name)` 三元组，空表即通过 |
| `is_allowlisted` | `licensing/allowlist.py` | `(kind: str, name: str) -> bool` | 放行清单判定（TS-004） |
| `require_module` | `licensing/guard.py` | `(key: str) -> None` | 不可用即抛 `LicenseDenied`；装饰器、网站页控制器都调它（E-15、E-16） |
| `erx_api` | `api/decorators.py` | `(module: str, roles: list[str] \| None = None, write: bool = False)` | v1 接口装饰器（TS-006） |
| `override_license` | `licensing/testing.py` | `(modules: dict[str, str \| date] \| None, *, customer: str = 'TEST', allow_unassigned: bool = False)` | 上下文管理器。替身写进 Redis 键 `erx_license_override`（带站点前缀），`get_license` 只在站点配置 `allow_tests` 为真时认它；`allow_tests` 不为真时调用直接抛 `RuntimeError`。这样经完整请求管线的 API 测试（请求处理会重建 `frappe.local`）也能看到替身 |
| `customer_apps` | `install.py` | `(installed: list[str] \| None = None) -> list[str]` | 已装 App 里名字以 `erx_ca` 开头的，按安装顺序 |

### 数据结构

```python
@dataclass(frozen=True)
class License:
    customer: str | None            # 'CA-001'；frappe_debug 的为 'DEBUG'；无授权为 None
    source_app: str | None          # 声明它的 App
    modules: dict[str, date]        # 收费模块键 -> 到期日（含当天）
    allow_unassigned: bool          # 只有 frappe_debug 的全模块授权为真（见 TS-002）
    problems: tuple[str, ...]

@dataclass(frozen=True)
class ChargeModule:
    key: str
    title: str                      # 英文源词，译名进 zh.csv
    requires: tuple[str, ...] = ()
    apps: tuple[str, ...] = ()      # 整个 App 归属（官方业务 App 用，总纲 AD-013）
    routes: tuple[str, ...] = ()    # 独立前端路由前缀，如 '/crm'（总纲 E-18）
    modules: tuple[str, ...] = ()   # Frappe 模块名，整模块归属
    doctypes: tuple[str, ...] = ()  # 逐个单据的例外归属，优先于 modules
    methods: tuple[str, ...] = ()   # 白名单方法路径前缀
    reports: tuple[str, ...] = ()
    pages: tuple[str, ...] = ()
    scheduler: tuple[str, ...] = () # 定时与后台任务方法路径前缀
```

### 异常

| 类 | 基类 | `http_status_code` | 何时抛 |
|---|---|---|---|
| `LicenseDenied` | `frappe.PermissionError` | 403 | 模块未购、已过期、依赖未声明；提示「本站点未开通「{0}」」，`{0}` 为收费模块显示名的译名 |
| `CardStateError` | `frappe.ValidationError` | 417 | 卡状态不允许该操作（Part3 用） |
| `QueueConflict` | `frappe.ValidationError` | 409 | 队列版本号对不上（Part2 用） |

三个类都放 `frappe_china/licensing/errors.py`，客户 App 从这里导入，不自己定义。

### 客户 App 声明的钩子

| 钩子 | 形状 | 谁读 | 定在 |
|---|---|---|---|
| `erx_license` | `{'customer': 'CA-001', 'modules': {'base': {'until': '2027-12-31'}, 'mes': {'until': '2027-12-31'}}}` | `license.get_license` | TS-002 |
| `erx_catalog` | `{'mes': {'modules': ['ERX CA001'], 'methods': ['erx_ca001.']}}`：只能往对照表**已有**的收费模块键里追加 `modules`／`doctypes`／`methods`／`reports`／`pages`／`scheduler`，出现未知键记入 `license_problems` | `catalog.get_catalog` | TS-003 |
| `erx_spec_schema` | 见 Part2 TS-008 | `frappe_china.mes.spec` | TS-008 |
| `erx_card_info` | 见 Part3 TS-010 | `frappe_china.mes` 的通用接口 | TS-010 |

### `frappe_china/hooks.py` 本 Part 新增项

| 键 | 值 | 任务 |
|---|---|---|
| `before_request` | 现有两条 `ensure_patched` 之后追加 `frappe_china.licensing.guard.check_request` | TS-004 |
| `before_job` | 现有内容之后追加 `frappe_china.licensing.guard.check_job` | TS-004 |
| `has_permission` | `{'*': 'frappe_china.licensing.guard.has_permission'}` | TS-004 |
| `permission_query_conditions` | `{'*': 'frappe_china.licensing.guard.permission_query_conditions'}` | TS-004 |
| `clear_cache`、`after_migrate` | 追加 `frappe_china.licensing.license.clear_license_cache`；`after_migrate` 另追加 `frappe_china.licensing.guard.sync_scheduler_stops` | TS-002、TS-004 |
| `scheduler_events` | `daily` 追加 `frappe_china.api.decorators.purge_op_logs` | TS-006 |

## 技术假设

本 Part 用到总纲 §八 的 HT-001～HT-005、HT-011。执行到对应任务前先验：

| # | 假设内容（摘要） | 状态 | 在哪个任务前验 |
|---|---|---|---|
| HT-005 | `get_hooks('erx_license', app_name=…)` 只返回该 App 的值、按站点缓存 | 未验证 | TS-002 |
| HT-001 | `has_permission`、`permission_query_conditions` 支持键 `'*'`；**验证时同时记下框架调用这两个钩子时传的参数形态**，写进 D 回执，`guard.py` 的签名按实测写 | 未验证 | TS-004 |
| HT-002 | `has_permission` 钩子返回 `False` 即拒，`None`／`True` 不改原判 | 未验证 | TS-004 |
| HT-003 | `before_request` 里抛 `LicenseDenied`，两种 `/api` 路径都返回 403、`exc_type` 为 `LicenseDenied` | 未验证 | TS-004 |
| HT-004 | `before_job` 拿得到方法路径，定时任务能取到真正的方法 | 未验证 | TS-004 |
| HT-011 | 不可进后台的账号能调 `/api/method` 白名单方法 | 未验证 | TS-006 |
| HT-022 | 四个官方 App 的 `Module Def.app_name` 取得到；独立前端页面请求经过 `before_request`，拒绝时返回 403 错误页 | 未验证 | TS-003、TS-004 |

另有两处按读码写、未实跑、但判为成熟做法未列假设：`frappe.clear_cache()` 会逐个调用 `clear_cache` 钩子；`Scheduled Job Type` 有 `stopped` 字段、置 1 后调度器不再入队。执行时发现不成立，按假设不成立处理。

## 切片划分与验收

| 切片 | 功能点 | 验收条件 |
|---|---|---|
| **SL-001** 站点按授权开放 | 需求 TS-001～TS-005；§4.1、§4.2 | ① `ca001.localhost` 上 `check_app_order()['ok']` 为真，`installed_apps` 为 `frappe, erpnext, crm, hrms, insights, raven, frappe_china, erx_ca001`；跑过 `setup.sh` 后演示站与 `test.localhost` 的 `installed_apps` 都不含 `erx_ca001`（AC-001）<br>② 测试里让 `erx_ca001` 的钩子带上 `override_whitelisted_methods`：`check_app_order()['ok']` 为假，`customer_app_overrides` 列出该键（AC-001 异常路径）<br>③ 授权判定（AC-002）：已声明的模块可用；未声明的拒；`until` 为昨天拒、为今天可用；`until` 格式错时该模块拒且 `license_problems()` 列出；装了两个客户 App 时全部业务拒且 `check_app_order` 报出；声明了 `mes` 却没声明 `base` 时 `mes` 拒且报出；`frappe_debug` 装在 `frappe_debug_allowed` 不为 1 的站点时其授权不生效<br>④ 对照表自检 `find_unassigned()` 在 `ca001.localhost` 与 `test.localhost` 都返回空表；测试里临时注入一个没有归属的单据、一个没有归属的白名单方法时，返回值包含这两个名字（AC-003）<br>⑤ 必跑测试 ①：`mes` 设为未购时，总纲 §七 E-01～E-18 每行至少一个用例被拒；E-01～E-10、E-13～E-18 返回 `LicenseDenied`／403，E-11、E-12 由框架返回 `PermissionError`／403（这两处不经 `before_request`，只靠 ② 兜底）；放行清单里的每一类各一个用例照常通过；`Administrator` 不受限；到期的与未购的结果相同（AC-004）<br>⑥ 在 `ca001.localhost` 用主管、仓库两个非 `Administrator` 账号：打开物料、仓库、工单的列表与表单，保存一张物料，运行「库存余额」报表，再打开 `/crm`、`/insights`、`/raven` 与 HRMS 的员工、报销列表，全程无报错、浏览器网络面板无 403（AC-004）<br>⑦ 加钩子前后各测 20 次 1000 条物料的列表请求，取中位数，增幅不超过 20%，数值记入 D 回执（RS-003）<br>⑧ 必跑测试 ② 全部通过（AC-005）：同一进程轮流接入 `ca001.localhost`、`test.localhost`、`plain.localhost`（不装 `frappe_china`）；`plain` 上勾了按批建卡的工序按原生 `batch_size` 拆卡，另两站按 `cn_job_card_split_qty` 拆；`overproduction` 同理；每站读到的授权都是本站的；`test.localhost` 在进程内把 `frappe_debug_allowed` 置 0 后，除放行清单外一律拒 |
| **SL-002**（本 Part 只做接口底座，页面验收在 Part2） | 需求 TS-006；§4.3 | ① 注册表自检：`frappe_china.api.v1`、`erx_ca001.api.v1` 下每个白名单函数都在 `@erx_api` 注册表里；漏一个时测试失败并列出函数路径（AC-006）<br>② 写接口同一 `op_id` 提交两次：第二次原样返回第一次的结果，业务记录只有一条，`CN Op Log` 只有一条；同一 `op_id` 换用户或换方法再提交返回 417（AC-006）<br>③ 写接口缺 `op_id`、`op_id` 不是 UUID 时返回 417；写接口用 GET 调用被拒<br>④ 模块未购返回 403 且 `exc_type` 为 `LicenseDenied`；角色不符返回 403 `PermissionError`；未登录返回 403（AC-006：错误按需求 §4.3.3 返回）<br>⑤ 业务函数中途抛错时业务写入与 `CN Op Log` 都不留下；之后用同一 `op_id` 重试能正常执行<br>⑥ 工人账号（角色不可进后台）调 `fc.meta.whoami` 返回 200，内容含本账号角色与各收费模块是否可用 |

执行每个切片前，对照该切片验收条件检查方案覆盖性——如发现按方案写出的代码无法通过验收条件，暂停反馈，不硬写。

## 任务清单

| 任务 | 对应切片 | 可并行否 |
|---|---|---|
| TS-001 客户 App 骨架与装序 | SL-001 | 否 |
| TS-002 授权声明与读取 | SL-001 | 否 |
| TS-003 收费模块对照表与自检 | SL-001 | 否 |
| TS-004 四处拦截与放行清单 | SL-001 | 否 |
| TS-005 运行时补丁按站点 | SL-001 | 否 |
| TS-006 v1 接口装饰器、错误与去重 | SL-002 | 否 |

---

## 任务 TS-001：客户 App 骨架与装序（对应切片 SL-001）

### 目标

建出 `erx_ca001`，让归位与检查认得客户 App，且它只装进 CA-001 站点。

### 具体改动

1. **新 App** `frappe-bench/apps/erx_ca001/`（用 `bench new-app` 生成后改）：
   - `hooks.py`：`app_name = 'erx_ca001'`、`app_title = 'ERX CA-001'`、`required_apps = ['frappe_china']`、`after_install = 'erx_ca001.install.after_install'`；`erx_license` 先写 `base`、`mes`、`crm`、`hr`、`insights`、`raven` 到 `2027-12-31`（形状见 TS-002；后四个见总纲 AD-013）；`erx_catalog` 见 TS-003。**不得**出现 `override_whitelisted_methods`、`override_doctype_class`、`override_doctype_dashboards`。
   - `modules.txt`：一行 `ERX CA001`。
   - `install.py`：`after_install() -> None`，把 `Manufacturing Settings.disable_capacity_planning` 置 1（AD-003），幂等。
   - 代码、注释、README、数据文件只用编号 `CA-001`，不写客户名称（R05 DEC-001）。
2. **`frappe_china/install.py`**：
   - 加 `CUSTOMER_APP_PREFIX: Final = 'erx_ca'` 与 `customer_apps()`。
   - `reorder_installed_apps()` 的目标顺序改为：
     ```
     tail = ['frappe_china'] + customer_apps(installed) + (['frappe_debug'] if 'frappe_debug' in installed else [])
     target = [a for a in installed if a not in tail] + tail
     ```
     其余行为（写回、广播清缓存）不变。
   - `check_app_order()` 保留现有各项，新增返回键：`customer_apps`；`customer_app_overrides`（各客户 App 用 `frappe.get_hooks(键, app_name=…)` 查三个覆盖键，非空的列出）；`license_problems`（TS-002）；`debug_with_customer`（`frappe_debug` 与客户 App 同时已装）。`ok` 另要求后三项为空或假。现有「`frappe_china` 之后只许有尾部 app」的判断改为认 `erx_ca*` 与 `frappe_debug` 两类，且顺序为客户 App 在前。
3. **`docker/apps.json`、`setup.sh`**：按安装顺序在 `frappe_china` 与 `frappe_debug` 之间加 `erx_ca001` 一条。先读 `setup.sh` 怎么按 `apps.json` 装站点：`erx_ca001` 只拉代码进 bench，**不装进演示站和测试站**（装进去演示站会只剩 `base`、`mes`）。已有按条目跳过安装的机制就用它；没有就在 `setup.sh` 里按 App 名跳过并写注释说明原因。仓库地址、首次推送先问用户（总纲 §九 第 9 条）。
4. **建开发站** `ca001.localhost`（总纲 AD-006：装齐现有全部官方 App）：新建空站 → 依次装 `erpnext`、`crm`、`hrms`、`insights`、`raven` → 装 `frappe_china` → 走建账（公司名用 `CA001 开发公司`，缩写 `CA1`，科目表 `小企业会计准则(2024)`，币种 CNY）→ 按演示站的做法开 CRM 集成（公司、币种 CNY），确认 HRMS 报销类型已由 `frappe_china` 预配中式科目 → 装 `erx_ca001` → `reorder_installed_apps` → `clear-cache` → 重启 `bench start` → `check_app_order`。不装 `frappe_debug`、不设 `frappe_debug_allowed`；Raven 不建 bot。HRMS 装后的已知副作用（改舍入设置等）按开发守则的记载处理。所用命令原样记入 D 回执。全新安装的初始化缺口按已知的做法补（fixtures、默认单位、价目表、币种、配置完成标记）。
5. **翻译测试**：`_app_source_strings()` 的源词来源从只收 `frappe_china` 扩到 `frappe_china` ＋ bench 里全部 `erx_ca*` App（按 `frappe.get_all_apps()` 取，不看本站点装没装），写法规则不变（守则第 109 行）。

### 验证方式

- `frappe_china/tests/test_install_order.py`：纯函数用例——`[frappe, erpnext, frappe_debug, erx_ca001, frappe_china]` 归位为 `[frappe, erpnext, frappe_china, erx_ca001, frappe_debug]`；没有客户 App 时结果与改动前一致；两个客户 App 保持原相对顺序。
- 同文件：用 `unittest.mock` 让 `get_hooks` 对 `erx_ca001` 返回一个覆盖键，断言 SL-001 ②。
- 在 `ca001.localhost` 跑 `check_app_order`，断言 SL-001 ①；在演示站、`test.localhost` 查 `installed_apps`。
- 客户名称由用户在对话里告诉执行者，执行者在 `erx_ca001` 目录下全文搜索，命中数为 0 记入 D 回执（回执里不写名称本身）。
- 改了翻译测试：跑必跑测试 ③。

---

## 任务 TS-002：授权声明与读取（对应切片 SL-001）

### 目标

`frappe_china` 按站点读出唯一一份生效授权，判定每个收费模块今天能不能用。

### 具体改动

1. **`frappe_china/licensing/license.py`**，签名见接口契约。读取算法：
   ```
   get_license():
     if frappe.conf.allow_tests and Redis 里有 erx_license_override: return 替身
     先查 frappe.local.erx_license（本请求内），再查 frappe.cache.get_value('erx_license')（Redis 键自带站点前缀）
     命中即返回
     apps = frappe.get_installed_apps()
     declared = []
     for a in customer_apps(apps):
         raw = frappe.get_hooks('erx_license', app_name=a)
         if raw: declared.append((a, _unwrap(raw)))
     if len(declared) >= 2:
         lic = License(None, None, {}, False, ('装了多个客户 App：' + 各 App 名,))
     elif len(declared) == 1:
         lic = _parse(*declared[0])
     elif 'frappe_debug' in apps and cint(frappe.conf.get('frappe_debug_allowed')) == 1:
         lic = _debug_full_license()
     else:
         lic = License(None, None, {}, False, ())
     lic = _drop_missing_requires(lic)
     写入两级缓存后返回
   ```
   - `_unwrap`：字典型钩子经框架合并后各键的值会变成列表（读码，HT-005 一并验），每个键取列表最后一项。
   - `_parse`：`modules` 里每项取 `until`，`getdate` 解析；解析失败或缺 `until` 的模块不放进 `modules`，并记一条 problem。`modules` 里出现对照表没有的键也记 problem。
   - `_drop_missing_requires`：按对照表 `requires` 求传递闭包，闭包里有未声明的键时把该模块去掉，并记 problem「{模块} 依赖的 {键} 未声明」。
   - `_debug_full_license`：`modules` 为对照表全部键、到期日 `date.max`，`allow_unassigned=True`。只有声明来自 `frappe_debug` 且 `modules == '*'` 时才这样解读；客户 App 写 `'*'` 记 problem 并按无授权处理。
   - 客户 App 与 `frappe_debug` 同时在场时，以客户 App 为准，`frappe_debug` 的声明忽略（`check_app_order` 另报 `debug_with_customer`，RS-010）。
   - `allow_unassigned` 的理由：CRM、HRMS、Insights、Raven 已按 AD-013 进对照表，全模块授权本身就覆盖它们；仍放过无归属项，是为了让演示站上 `frappe_debug` 自身的调试方法、演示期临时加的东西不被默认拒绝挡住（RS-004）。客户站点上没有这一项，无归属的一律拒。
2. **到期判定**集中在一个函数 `_is_active(until: date, on: date) -> bool`，返回 `on <= until`，`on` 默认 `getdate(nowdate())`（服务器日期）。缓存里存的是到期日而不是判定结果，所以跨天不用清缓存。LG-004 若改成「过期只读」，只改这一处和调用它的 `require_module`。
3. **`is_licensed(key, on)`**：`key` 在 `modules` 里且 `_is_active` 为真。`licensed_modules()` 对对照表全部键逐个调它。
4. **清缓存**：`clear_license_cache()` 删 `frappe.local.erx_license` 与 Redis 键 `erx_license`；挂 `clear_cache`、`after_migrate` 钩子。改授权的流程（需求 §4.2.1）最后一步「清缓存」即 `bench --site <站> clear-cache`。
5. **`licensing/testing.py`** 的 `override_license`：进入时把替身 `License` 序列化写进 Redis 键 `erx_license_override` 并清两级缓存，退出时删键、再清缓存；站点配置 `allow_tests` 不为真时直接抛 `RuntimeError`。`check_app_order` 另返回 `allow_tests_on_customer_site`（客户 App 已装且 `allow_tests` 为真），只提示、不影响 `ok`——开发站 `ca001.localhost` 会是真，客户正式库必须是假。
6. **`frappe_debug/hooks.py`**：加 `erx_license = {'customer': 'DEBUG', 'modules': '*'}`。
7. **`check_app_order`** 的 `license_problems` 取 `license_problems()`（TS-001 第 2 条已留键）。

### 验证方式

- 先验 HT-005：在 `ca001.localhost` 与 `test.localhost` 各调一次 `frappe.get_hooks('erx_license', app_name=…)`，把原样返回值记进 D 回执；形状与 `_unwrap` 的假设不符时暂停。
- `frappe_china/tests/test_license.py`：用 `mock` 替换 `get_installed_apps`、`get_hooks`、`frappe.conf` 构造各情形，逐条断言 SL-001 ③；另断言同一请求内第二次调用不再读钩子（两级缓存生效），`clear_license_cache` 之后重新读取。
- 跨站不串由 TS-005 的必跑测试 ② 覆盖。

---

## 任务 TS-003：收费模块对照表与自检（对应切片 SL-001）

### 目标

任何单据、方法、报表、页面、工作区、任务都能查到属于哪个收费模块；没有归属又不在放行清单里的，自检报出来。

### 具体改动

1. **`frappe_china/licensing/catalog.py`**：`CATALOG` 首版条目如下。`title` 是英文源词，另在常量 `CHARGE_MODULE_TITLE_SOURCES` 里列一遍（守则第 109 行写法），译名进 `zh.csv`。

   | 键 | `title` | `requires` | 归属 |
   |---|---|---|---|
   | `base` | `Base` | — | erpnext 模块：Setup、Stock、Utilities、Portal、Communication、Regional、EDI、Telephony、Bulk Transaction、ERPNext Integrations、Selling、Buying、CRM、Projects、Support、Maintenance、Quality Management、Subcontracting、Assets。单据例外：被库存与生产单据链接、只在表单加载和链接下拉里用到的会计主数据——Account、Cost Center、Fiscal Year、Finance Book、Accounting Dimension、Item Tax Template、Tax Category、Payment Terms Template；D 步做 SL-001 ⑥ 时发现别的，补进这一列并记回执。方法：路径第二段不是模块的 erpnext 通用方法（如 `erpnext.controllers.`、`erpnext.startup.`），以自检报出的为准 |
   | `cn_tax` | `China Tax and Accounting` | `base` | erpnext 模块 Accounts；`frappe_china` 模块 CN Tax；方法 `frappe_china.accounting.` |
   | `mes` | `Shop Floor Execution` | `base` | erpnext 模块 Manufacturing；`frappe_china` 模块 Production Plus（下两行的例外除外）与 ERX MES（AD-001）；方法 `frappe_china.production.`、`frappe_china.mes.`；客户 App 经 `erx_catalog` 追加 |
   | `replenishment` | `Replenishment` | `base` | `frappe_china` 模块 Stock Plus；方法 `frappe_china.replenishment.` |
   | `piece_rate` | `Piece Rate` | `mes` | 单据 Piece Rate Summary |
   | `spc` | `SPC Quality Inspection` | `mes` | SPC 两张报表与 SPC 控制图页面（确切名称读 `production_plus/report/`、`page/` 下的 json 填） |
   | `crm` | `CRM` | `base` | 整个 App `crm`；路由 `/crm`；方法 `frappe_china.crm_sidepanel.`、`frappe_china.crm_status.`、`frappe_china.crm_contact.`（AD-013） |
   | `hr` | `HR and Payroll` | `base` | 整个 App `hrms`；路由 `/hrms`（装的版本带它时）。`Employee` 不在此列，归 `base`（AD-006） |
   | `insights` | `Insights` | `base` | 整个 App `insights`；路由 `/insights` |
   | `raven` | `Raven` | `base` | 整个 App `raven`；路由 `/raven` |
   | `boss_qa` | `Boss Q&A` | `raven` | `frappe_china` 给 Raven bot 的只读工具方法（前缀读码填） |
   | `cost` | `Costing` | `mes` | 首版为空，D 成本时填 |

   `frappe_china` 里的框架支撑项（译名自检、实时通道检查、装序检查、Desk 补丁、独立前端译名注入）不进对照表，进放行清单（TS-004）；CRM 侧栏覆盖、商机状态、联系人补挂这三组专为 CRM 写的方法归 `crm`（v1.1 调整）。各项最终怎么定价、CA-001 买哪些是 S10 的事（LG-005），不影响本表结构。
2. **`get_catalog()`**：以 `CATALOG` 为底，逐个已装客户 App 读 `erx_catalog`（同样 `_unwrap`），把各列追加到同名键上；未知键记入 `license_problems`。结果按站点缓存，随 `clear_license_cache` 一起清。
3. **`charge_module_of(kind, name)`**，查询顺序：
   ```
   doctype:   对照表 doctypes 例外 → frappe.get_cached_value('DocType', name, 'module') → 模块表 → 该模块所属 App（Module Def.app_name）→ apps 表
   method:    对照表 methods 最长前缀 → 路径第二段按该 App 的 modules.txt（scrub 后）映射到 Frappe 模块 → 模块表 → 路径第一段（App 名）→ apps 表
   route:     对照表 routes 最长前缀（总纲 E-18）
   report、page、workspace 在模块表不中时同样按所属 App 查 apps 表
   report:    对照表 reports → Report.module → 模块表；Report Builder 类型再按 ref_doctype 查 doctype
   page:      对照表 pages → Page.module → 模块表
   workspace: Workspace.module → 模块表
   job:       对照表 scheduler 最长前缀 → 按 method 规则
   都不中返回 None
   ```
   `DocType.module`、`Report.module` 等查询结果建一张按站点缓存的索引（Redis 键 `erx_catalog_index`），请求里只查内存字典（RS-003）。
4. **`frappe_china/licensing/selfcheck.py` 的 `find_unassigned(apps)`**，`apps` 缺省为 `('erpnext', *已装的官方业务 App, 'frappe_china', *customer_apps())`，官方业务 App 取常量 `OFFICIAL_APPS = ('crm', 'hrms', 'insights', 'raven')` 与已装列表的交集：
   - 单据：`DocType` 里 `module` 属于该 App 模块的全部记录；
   - 白名单方法：用 `pkgutil.walk_packages` 导入该 App 包下全部模块（跳过 `tests`、`patches`；导入失败的记成一条 `(app, 'import', 模块名)`），再取 `frappe.whitelisted` 里 `__module__` 属于该 App 的函数，路径为 `f'{fn.__module__}.{fn.__qualname__}'`；
   - 报表、页面、工作区：对应表里 `module` 属于该 App 模块的记录；
   - 任务：`frappe.get_hooks('scheduler_events', app_name=app)` 展平后的全部方法路径；
   - 每一项 `charge_module_of` 为 `None` 且 `is_allowlisted` 为假，即放进结果。
5. **`erx_ca001/hooks.py`** 的 `erx_catalog`：`{'mes': {'modules': ['ERX CA001'], 'methods': ['erx_ca001.']}}`。

### 验证方式

- `frappe_china/tests/test_catalog.py`：在 `ca001.localhost` 与 `test.localhost` 断言 `find_unassigned()` 为空，失败时把清单逐行打印；用 `mock` 注入一个无归属单据和一个无归属白名单函数，断言 SL-001 ④。
- 同文件：`charge_module_of` 的代表用例各一条——`Item` → `base`、`Work Order` → `mes`、`Sales Invoice` → `cn_tax`、`Piece Rate Summary` → `piece_rate`、`Account` → `base`、`erx_ca001.` 下任一方法 → `mes`、`CRM Lead` → `crm`、`Expense Claim` → `hr`、`Employee` → `base`、`raven.` 下任一方法 → `raven`、`Insights Query`（名称读码定）→ `insights`、路由 `/crm/leads` → `crm`；`OFFICIAL_APPS` 全部已装时 `find_unassigned()` 为空（先验 HT-022）。
- 改了对照表：跑必跑测试 ①（本任务时 TS-004 未做，① 只跑自检部分，拦截部分在 TS-004 跑）。

---

## 任务 TS-004：四处拦截与放行清单（对应切片 SL-001）

### 目标

在总纲 §七 的每个入口按对照表判定，默认拒绝；框架必需项放行；`Administrator` 的请求不拦。

### 具体改动

1. **先验 HT-001～HT-004**，把 `has_permission`、`permission_query_conditions`、`before_job` 实际收到的参数形态记进 D 回执；再读码把总纲 §七 每行补上框架里的确切位置（文件:行），一并记回执。发现 §七 以外的入口，补进回执并加用例。

2. **`licensing/allowlist.py`**：
   - 整个 `frappe` 应用自身的单据、白名单方法、页面、报表、工作区、任务一律放行（单据按 `DocType.module` 所属 App 判，方法按路径第一段判）。
   - `frappe_china` 的框架支撑方法前缀 `FRAMEWORK_METHOD_PREFIXES`：`frappe_china.translation_check.`、`frappe_china.realtime_check.`、`frappe_china.install.`、`frappe_china.website_translation.`、`frappe_china.dashboards.`、`frappe_china.licensing.`（三组 `crm_*` 已移到对照表 `crm`，TS-003）。D 步以 TS-003 自检报出的为准增减，每加一条在回执写理由。
   - 放行的是「方法本身」。`frappe.client.get_list` 这类通用方法放行后，它的单据参数仍按第 3 条判。
   - 对外函数 `is_allowlisted(kind, name) -> bool`。

3. **`licensing/guard.py` 的 `check_request()`**（拦截 ①，`before_request`）：
   ```
   check_request():
     if frappe.session.user == 'Administrator': return
     lic = get_license()
     if lic.allow_unassigned and not lic.problems: return     # frappe_debug 全模块授权，不必逐项查
     for kind, name in _targets_from_request(): _require(kind, name)

   _targets_from_request():       # 返回 (kind, name) 列表
     /api/method/<m>、/api/v2/method/<m>          -> ('method', m)
     /api/resource/<dt>…、/api/v2/document/<dt>…  -> ('doctype', 路径段解码)
     /printview                                   -> ('doctype', 参数 doctype)
     请求路径命中对照表 routes 前缀（/crm、/hrms、/insights、/raven 及子路径） -> ('route', 前缀)（总纲 E-18）
     form_dict 的 doctype、dt、reference_doctype、ref_doctype -> ('doctype', 值)
     form_dict 的 doc、docs 若是带 doctype 的 JSON            -> ('doctype', 其 doctype)
     METHOD_ARGS 表里的方法：
       frappe.desk.query_report.run／export_query／get_script -> ('report', report_name)
       frappe.desk.desk_page.getpage                          -> ('page', name)
       frappe.desk.desktop.get_desktop_page                   -> ('workspace', 参数 page 解析出的名字)
     参数名以读码为准，记回执

   _require(kind, name):
     if is_allowlisted(kind, name): return
     if kind == 'method':
         先 import 该方法所在模块；在 API_REGISTRY 里的，按其声明模块 require_module 后返回（TS-006）
     key = charge_module_of(kind, name)
     if key is None:
         if get_license().allow_unassigned: return
         raise LicenseDenied（本站点未开通此功能）
     require_module(key)

   require_module(key):
     if not is_licensed(key): raise LicenseDenied（本站点未开通「{title 的译名}」）
   ```
   - 提示文字的英文源词放常量 `LICENSE_DENIED_SOURCES`：`This site has not enabled {0}`、`This site has not enabled this feature`，译名进 `zh.csv`。
   - 现有两条 `ensure_patched` 保持在 `check_request` 之前（需求 §4.2.3）。

4. **`has_permission(doc, ptype=None, user=None, **kwargs)`**（拦截 ② 兜底，签名按 HT-001 实测）：用户是 `Administrator` 返回 `None`；取单据名（`doc` 可能是对象，也可能是字符串）→ 可用返回 `None`，不可用返回 `False`。**可用时不返回 `True`**（HT-002）。

5. **`permission_query_conditions(user=None, doctype=None, **kwargs)`**（签名按实测）：`Administrator` 或可用时返回空串，不可用时返回 `(1=0)`。这是兜底：经过请求入口的列表、计数、搜索，已在第 3 条按单据参数拦下并返回 `LicenseDenied`；这里只挡不带单据参数、从后端内部发起但又没忽略权限的查询。这类查询静默返回空结果而不抛错，免得启动信息、通知等内部查询把整页打挂。

6. **`check_job(**kwargs)`**（拦截 ③，`before_job`，参数按 HT-004 实测）：**不跳过 `Administrator`**，因为定时任务以 `Administrator` 身份跑。取要执行的方法路径 → `_require('job', 路径)`；参数里有 `doctype`／`reference_doctype` 的再 `_require('doctype', …)`；数据导入任务按 `Data Import.reference_doctype` 判。被拒时先 `frappe.logger('erx_license').warning(站点、方法、模块)`，再抛 `LicenseDenied`。

7. **`sync_scheduler_stops()`**（挂 `after_migrate`）：遍历 `Scheduled Job Type`，对不属于 `frappe` 应用的任务，按 `_require('job', method)` 的判定结果设 `stopped`。它只动自己停掉的任务——停掉的任务名记在 `frappe.db.get_default('erx_license_stopped_jobs')`（JSON 列表），恢复授权时只恢复这张表里的，人工停掉的不碰。这样未购模块的定时任务根本不入队，不会每个周期都在后台任务里报一次错；第 6 条是兜底。改授权的流程（部署）里本来就有 `migrate`。

8. **`frappe_china/hooks.py`** 按接口契约加钩子；`frappe_debug` 不用再改（TS-002 已声明）。

### 验证方式

- `frappe_china/tests/test_license_guard.py`（必跑测试 ①，在 `ca001.localhost` 跑）：用框架自带的 API 测试基类（`FrappeAPITestCase`，导入路径读码定）走完整请求管线；用例以主管账号发起，`override_license({'base': 今天})` 让 `mes` 处于未购状态：
  - E-01 调 `frappe_china.production` 下任一白名单方法；E-02 `GET /api/resource/Work Order`；E-03 用 `frappe.client.get_list`／`get_count`／`insert` 各操作一次 `Work Order`；E-04 `reportview.get` 与 `get_count`；E-05 `getdoc`、`savedocs`；E-06 `search_link` 查 `Work Order`；E-07 运行并导出 `Capacity Load` 报表；E-08 `download_pdf` 一张工单；E-09 打开 SPC 控制图页面（`spc` 依赖 `mes`）；E-10 打开 Manufacturing 工作区；E-11 下载附在工单上的私有文件；E-12 调 `frappe.realtime.can_subscribe_doc` 订阅一张工单；E-13 直接调 `check_job`，传一个 `frappe_china.production` 下的方法；E-14 跑 `sync_scheduler_stops`，断言 `mes` 下的定时任务 `stopped=1`，恢复授权再跑一次，断言已恢复；E-15 调一个 `mes` 模块的 v1 接口（TS-006 之后补上）；E-16 打开 `/erx/` 下一张页面（Part2 之后补上）；E-17 建一张 `Work Order` 的数据导入并启动；E-18 打开 `/crm`、`/insights`、`/raven`（以及装的版本带它时的 `/hrms`）各一次，另调 `crm.`、`hrms.` 下任一白名单方法、`GET /api/resource/Expense Claim`（这时四个 App 模块也都未购）。逐条断言状态码与 `exc_type`（SL-001 ⑤）。
  - 放行：登录、登出、`ping`、启动信息、`frappe.translate` 取译名、上传文件、用 `frappe.client.get_list` 查 `ToDo` 各一条，都照常通过；`Administrator` 调 E-02 通过；`override_license({'base': 昨天, 'mes': 昨天})` 时 `GET /api/resource/Item` 被拒（到期的与未购的结果相同）。
- SL-001 ⑥ 在浏览器里实测，截图与网络面板的结论记进 D 回执（浏览器探针写之前先断言站点名）。
- SL-001 ⑦ 在 `bench console` 里用 `timeit` 调 `frappe.desk.reportview.get` 测耗时；钩子开关靠临时注释 `hooks.py` 里两个 `'*'` 项来切，测完还原。
- 在演示站打开首页、物料、工单、CRM、Raven 各一页，确认 `frappe_debug` 授权下照常可用（RS-004），记回执。

---

## 任务 TS-005：运行时补丁按站点（对应切片 SL-001）

### 目标

`job_card_split`、`overproduction` 的进程级替换函数，在没装 `frappe_china` 的站点上走原函数（R03 LG-012）。

### 具体改动

1. 新文件 `frappe_china/production/site_guard.py`：`site_uses_frappe_china() -> bool`，返回 `'frappe_china' in frappe.get_installed_apps()`（框架已按站点缓存已装 App 列表，不另加缓存）。
2. `production/job_card_split.py` 的 `split_qty`：第一行加 `if not site_uses_frappe_china(): return _original(wo_doc, row, qty)`，其余不变；`UPSTREAM_SHA256` 守卫不受影响。
3. `production/overproduction.py` 的替换函数：同样在第一行判断，不成立时调它保存的原函数，参数原样传。
4. 两处改动在 `frappe_china/README.md`「后端覆盖登记」对应行的「作用」栏补一句「只在装了 `frappe_china` 的站点生效」。
5. 建对照站 `plain.localhost`：只装 `erpnext`，建一家最简公司。它在总纲 §九 第 4 条之外另建，只给必跑测试 ② 用。
6. 新文件 `frappe_china/tests/cross_site_check.py`（必跑测试 ②）。它不走 `bench run-tests`，因为要在一个进程里轮流换站点，才能复现补丁串站：
   ```
   main(sites):                      # 任一项不符即以非 0 退出码结束
     for round in 1..3:
       for site in sites:
         frappe.init(site); frappe.connect()
         try: 按下表逐项检查
         finally: frappe.db.rollback(); frappe.destroy()
   ```

   | 检查 | `plain.localhost` | `ca001.localhost`、`test.localhost` |
   |---|---|---|
   | 事务内建一道勾了按批建卡的工序，构造 `wo_doc`、`row`；给 `job_card_split._original` 套计数替身后调 `work_order.split_qty_based_on_batch_size` | 替身被调 1 次，`row.job_card_qty` 等于 `batch_size` | 替身 0 次，按 `cn_job_card_split_qty` 拆 |
   | `overproduction` 同样做法 | 走原函数 | 走替换函数 |
   | `get_license().customer` | 不检查（本站不加载 `frappe_china` 的钩子） | `ca001` 为 `CA-001`，`test` 为 `DEBUG` |
   | 在 `test` 上进程内置 `frappe.local.conf.frappe_debug_allowed = 0` 并清授权缓存，再 `_require('doctype', 'Item')` | — | 抛 `LicenseDenied`；放行项 `('doctype', 'ToDo')` 不抛 |

   运行方式：在 `frappe-bench/sites` 下用 bench 的 Python 跑 `-m frappe_china.tests.cross_site_check ca001.localhost test.localhost plain.localhost`，命令与输出记进 D 回执。

### 验证方式

- 必跑测试 ② 通过（SL-001 ⑧）。
- 现有 `test_job_card_split` 与超产相关测试在 `test.localhost` 上仍通过。

---

## 任务 TS-006：v1 接口装饰器、错误与去重（对应切片 SL-002）

### 目标

所有 v1 接口用同一个装饰器完成授权、角色检查和写操作去重，错误按需求 §4.3.3 返回。

### 具体改动

1. **`frappe_china/api/decorators.py`**：
   ```python
   @dataclass(frozen=True)
   class ApiSpec:
       path: str
       module: str
       roles: tuple[str, ...]
       write: bool

   API_REGISTRY: dict[str, ApiSpec] = {}

   def erx_api(module: str, roles: list[str] | None = None, write: bool = False): ...
   def purge_op_logs(days: int = 30) -> None: ...
   ```
   包装逻辑：
   ```
   deco(fn):
     path = fn.__module__ + '.' + fn.__qualname__
     登记 API_REGISTRY[path]；module 不是对照表里的键 -> 导入时就抛 ValueError
     wrapper(**kwargs)（functools.wraps(fn)）:
       require_module(module)
       if roles 非空 and 当前用户不是 Administrator and 当前角色与 roles 无交集:
           frappe.throw(…, frappe.PermissionError)
       if not write: return _ensure_dict(fn(**kwargs))
       op_id = kwargs.pop('op_id', None)
       不是合法 UUID -> frappe.throw(…, frappe.ValidationError)
       frappe.local.erx_op_id = op_id          # 给业务函数写进自己的记录用（如 Part4 TS-016 的 cn_op_id）
       row = CN Op Log 里 name=op_id 那条的 method、owner、result
       if row:
           row.method != path 或 row.owner != 当前用户 -> frappe.throw(操作编号已被使用, frappe.ValidationError)
           return json.loads(row.result)
       result = _ensure_dict(fn(**kwargs))
       try: 插入 CN Op Log(name=op_id, method=path, result=json.dumps(result, default=str))，忽略权限
       except frappe.DuplicateEntryError:     # 同一 op_id 并发到达，另一个请求先落了库
           frappe.db.rollback(); 回读那一条的 result 返回
       return result
     return frappe.whitelist(methods=['POST'] if write else ['GET', 'POST'])(wrapper)
   ```
   - `_ensure_dict`：返回值不是 `dict` 时抛 `TypeError`。这是写接口的人的错，不是用户的错。
   - v1 写接口内部**不得**调 `frappe.db.commit()`：去重记录与业务写入靠同一事务一起落库或一起回滚（AD-009）。请求出错时框架会整体回滚（SL-002 ⑤）。
   - 读码核对框架按函数签名过滤参数的做法（`get_newargs` 一类）对 `**kwargs` 包装函数是否把 `op_id` 与业务参数都传进来；不符就在包装里先按 `inspect.signature(fn)` 过滤参数再调 `fn`，记回执。
   - 给写接口的人的约定：业务函数签名里不写 `op_id`；参数都带类型注解；返回对象，不返回裸列表（需求 §4.3.3）。
2. **新 Frappe 模块 `ERX MES`**：`frappe_china/modules.txt` 加一行；按守则先 `clear-cache` 再 `migrate`，并查 `tabModule Def` 确认。
3. **新单据 `CN Op Log`**（模块 `ERX MES`）：由代码给名字（`name = op_id`）；字段 `method`（Data）、`result`（Long Text）；不记修改历史；权限只给 System Manager 只读。对照表 `base.doctypes` 加上它，清理任务随 `base` 走。
4. **`purge_op_logs`**：删掉 `creation` 早于 30 天的记录，挂 `scheduler_events.daily`。
5. **`guard._require` 与 `selfcheck.find_unassigned`**：在 `API_REGISTRY` 里的函数按它声明的模块判定、视为已有归属（TS-004 第 3 条已写；TS-003 的自检相应跳过这些函数）。
6. **`frappe_china/api/v1/meta.py` 的 `whoami`**：`@erx_api(module='base')`，无入参；返回 `user`、`full_name`、`roles`、`customer`、`modules`（即 `licensed_modules()`）、`module_titles`（各收费模块显示名的译名）。它是需求 §4.3.4 之外新增的接口，给前端判断「本站点未开通」用，按 R05 DEC-003 在 C 回执登记。
7. **`erx_ca001/erx_ca001/api/v1/__init__.py`**：建空包，后续 Part 往里加接口。

### 验证方式

- 先验 HT-011：临时建一个不勾「可进后台」的角色和一个只有该角色的账号（正式的 `ERX 工人` 角色在 Part4 TS-018 建），用它调 `whoami`，记结果。
- `frappe_china/tests/test_erx_api.py`：测试用接口放 `frappe_china/tests/erx_api_fixtures.py`（一个读接口、一个建 `ToDo` 的写接口、一个中途抛错的写接口），经 API 测试基类调用，逐条断言 SL-002 ②～⑤；⑥ 用上面那个账号。
- 注册表自检（SL-002 ①）：导入 `frappe_china.api.v1`、`erx_ca001.api.v1` 下全部模块，`frappe.whitelisted` 里属于这两个包的函数必须都在 `API_REGISTRY` 里；临时注入一个没套装饰器的白名单函数，断言自检失败并列出它。
- 补上必跑测试 ① 的 E-15 用例后重跑 ①。
- 改了 `zh.csv`：跑必跑测试 ③。
