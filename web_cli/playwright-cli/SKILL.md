---
name: playwright-cli
description: Use when automating browser interactions, testing web pages, filling forms, capturing screenshots, extracting page data, or working with Playwright tests.
allowed-tools: Bash(playwright-cli:*) Bash(npx:*) Bash(npm:*)
---

# Browser Automation with playwright-cli

## Output Directory

Unless the user explicitly requests otherwise, save generated Playwright scripts and runtime artifacts under `/src/workspace/`.

- Playwright test files: `/src/workspace/*.spec.ts`
- Snapshots and default runtime output: `/src/workspace/.playwright-cli/`
- Screenshots / PDFs / videos / state files: save with explicit filenames under `/src/workspace/`

## Quick start

### Monitoring

```bash
playwright-cli show
```

在执行测试任务前，先用 `playwright-cli show` 打开可视化仪表盘，便于观察和控制正在运行的浏览器会话。

### Basic browser flow

```bash
# open new browser
playwright-cli open
# navigate to a page
playwright-cli goto https://playwright.dev
# interact with the page using refs from the snapshot
playwright-cli click e15
playwright-cli type "page.click"
playwright-cli press Enter
# take a screenshot (rarely used, as snapshot is more common)
playwright-cli screenshot
# close the browser
playwright-cli close
```

## Commands

### Core

```bash
playwright-cli open
# open and navigate right away
playwright-cli open https://example.com/
playwright-cli goto https://playwright.dev
playwright-cli type "search query"
playwright-cli click e3
playwright-cli dblclick e7
# --submit presses Enter after filling the element
playwright-cli fill e5 "user@example.com"  --submit
playwright-cli drag e2 e8
playwright-cli hover e4
playwright-cli select e9 "option-value"
playwright-cli upload ./document.pdf
playwright-cli check e12
playwright-cli uncheck e12
playwright-cli snapshot
playwright-cli eval "document.title"
playwright-cli eval "el => el.textContent" e5
# get element id, class, or any attribute not visible in the snapshot
playwright-cli eval "el => el.id" e5
playwright-cli eval "el => el.getAttribute('data-testid')" e5
playwright-cli dialog-accept
playwright-cli dialog-accept "confirmation text"
playwright-cli dialog-dismiss
playwright-cli resize 1920 1080
playwright-cli close
```

### Navigation

```bash
playwright-cli go-back
playwright-cli go-forward
playwright-cli reload
```

### Keyboard

```bash
playwright-cli press Enter
playwright-cli press ArrowDown
playwright-cli keydown Shift
playwright-cli keyup Shift
```

### Mouse

```bash
playwright-cli mousemove 150 300
playwright-cli mousedown
playwright-cli mousedown right
playwright-cli mouseup
playwright-cli mouseup right
playwright-cli mousewheel 0 100
```

### Save as

```bash
playwright-cli screenshot
playwright-cli screenshot e5
playwright-cli screenshot --filename=src/workspace/page.png
playwright-cli pdf --filename=src/workspace/page.pdf
```

### Tabs

```bash
playwright-cli tab-list
playwright-cli tab-new
playwright-cli tab-new https://example.com/page
playwright-cli tab-close
playwright-cli tab-close 2
playwright-cli tab-select 0
```

### Storage

```bash
playwright-cli state-save
playwright-cli state-save src/workspace/auth.json
playwright-cli state-load src/workspace/auth.json

# Cookies
playwright-cli cookie-list
playwright-cli cookie-list --domain=example.com
playwright-cli cookie-get session_id
playwright-cli cookie-set session_id abc123
playwright-cli cookie-set session_id abc123 --domain=example.com --httpOnly --secure
playwright-cli cookie-delete session_id
playwright-cli cookie-clear

# LocalStorage
playwright-cli localstorage-list
playwright-cli localstorage-get theme
playwright-cli localstorage-set theme dark
playwright-cli localstorage-delete theme
playwright-cli localstorage-clear

# SessionStorage
playwright-cli sessionstorage-list
playwright-cli sessionstorage-get step
playwright-cli sessionstorage-set step 3
playwright-cli sessionstorage-delete step
playwright-cli sessionstorage-clear
```

### Shadow 自动登录

当要打开以下 Shadow 页面时，必须在打开浏览器前自动调用 `.claude/skills/api-test-suite/web_cli/tokenUtil.py` 获取对应环境 token 并生成 Playwright storage state。不要要求用户手动提供 token，也不要把 token 打印到终端或最终回复。

若页面属于 APP运营平台 / `onion-backstage`，或测试用例提到菜单层级、三方订单管理、通用三方、抖店、渠道投放等菜单，**REQUIRED SUB-SKILL:** Use `shadow-path` to resolve the menu hierarchy and route before executing `playwright-cli` steps. Execute the test case against the route from `shadow-path`, then verify the opened page with `snapshot` before continuing.

- 测试环境：`https://shadow-test.yangcong345.com/shadow`，使用 `env="test"`
- 预发布环境：`https://shadow-stage.yangcong345.com/shadow`，使用 `env="stage"`
- 线上环境：`https://shadow.yangcong345.com/shadow`，使用 `env="online"`

推荐流程：

```bash
python - <<'PY'
import importlib.util
import json
from pathlib import Path

module_path = Path(".claude/skills/api-test-suite/web_cli/tokenUtil.py").resolve()
spec = importlib.util.spec_from_file_location("tokenUtil", module_path)
module = importlib.util.module_from_spec(spec)
assert spec and spec.loader
spec.loader.exec_module(module)

target_url = "https://shadow-test.yangcong345.com/shadow/#/"
if "shadow-stage.yangcong345.com" in target_url:
    env = "stage"
elif "shadow.yangcong345.com" in target_url:
    env = "online"
else:
    env = "test"

state = module.getShowTokenStorageState(env=env)
Path("exports/.shadow_storage_state.json").write_text(
    json.dumps(state, ensure_ascii=False),
    encoding="utf-8",
)
PY
playwright-cli open --browser=chrome
playwright-cli state-load exports/.shadow_storage_state.json
playwright-cli goto 'https://shadow-test.yangcong345.com/shadow/#/'
```

如果用户提供的是 stage、online 或更深的 Shadow 路由，`target_url` 和最后一步 `goto` 都使用用户提供的原始 URL。截图或操作完成后删除 `exports/.shadow_storage_state.json`，避免 token 留在工作区。

### C 端 H5 自动拼接 App Token

打开 C 端 H5（如 `7to12-test.yangcong345.com/revenue-resident-page/...`、福利页、活动页、payment 我的页）时：

1. **用户只给功能名、没有完整 URL**：先按 `codewiki-h5` 用 CodeWiki 查出路由并拼出 `rawUrl`（host + `/{repo}` + 页面 path）。会话未注册 CodeWiki 工具时执行 `python .claude/skills/api-test-suite/web_cli/codewiki-h5/scripts/resolve_h5_routes.py --query "<功能名>" --env test`。路由不唯一不得 `goto`。
2. 再调用 `tokenUtil.buildH5UrlWithAppToken()`：内部走 `getAppToken(userId, env)`，把结果写入查询参数 `token`（`Bearer <jwt>`，空格编码为 `%20`）。不要要求用户手动贴 token，也不要把完整 token 打印到终端、报告或最终回复。

环境按 host 推断：

- `7to12-test.yangcong345.com` → `env="test"`
- `7to12-stage.yangcong345.com` → `env="stage"`
- `7to12.yangcong345.com` → `env="online"`

`userId` 必须先按 `web_cli` 总入口「解析 userId」用 `.claude/skills/api-test-suite/web_cli/ops-ass/userUtil.py` 得到：已是 id 则直接用；手机号用 `phoneUserInfo`；用户名用 `nameUserInfo`；允许新建时用 `userCheckPhone` / `userCheckName`。URL 已带合法 `userId` / `user` / `sojumpparm` 时可直接用。禁止在已有手机号或用户名时向用户追问 `userId`。后台 `7to12-*/backend/zlb` 与 Shadow 页面不走本流程。

```bash
python - <<'PY'
import importlib.util
from pathlib import Path

module_path = Path(".claude/skills/api-test-suite/web_cli/tokenUtil.py").resolve()
spec = importlib.util.spec_from_file_location("tokenUtil", module_path)
module = importlib.util.module_from_spec(spec)
assert spec and spec.loader
spec.loader.exec_module(module)

raw_url = "https://7to12-test.yangcong345.com/revenue-resident-page/welfare-index?userId=6a97e5f5794e610001730042"
opened = module.buildH5UrlWithAppToken(raw_url)
Path("exports/.h5_open_url.txt").write_text(opened, encoding="utf-8")
print("H5 URL ready")
PY
playwright-cli open --browser=chrome
playwright-cli goto "$(cat exports/.h5_open_url.txt)"
```

打开完成后删除 `exports/.h5_open_url.txt`。报告只写 host、path、`userId`、环境，不写 `token` 明文。

### Shadow APP运营平台路径

执行 APP运营平台测试用例时，先从 `shadow-path` 匹配菜单行，再使用完整路径打开页面：

```bash
playwright-cli goto 'https://shadow-test.yangcong345.com/onion-backstage/revenue/channelManager/commonOrder'
playwright-cli snapshot
```

报告中记录 `一级菜单 / 二级菜单 / 三级菜单 / 路径`。例如「通用三方」对应 `三方订单管理 / 通用三方 / - / /onion-backstage/revenue/channelManager/commonOrder`。非电商造数页「三方数据管理」对应 `三方订单管理 / 三方数据管理 / - / /onion-backstage/revenue/channelManager/outerDataManager`。不要改写为 `#/shadow-admin/...`。

通用三方默认选中「电商平台」Tab。执行非电商用例前必须显式切换到「非电商平台」。非电商夹具必须先在三方数据管理上传成功，再回到本页非电商 Tab 验证。

### Network

```bash
playwright-cli route "**/*.jpg" --status=404
playwright-cli route "https://api.example.com/**" --body='{"mock": true}'
playwright-cli route-list
playwright-cli unroute "**/*.jpg"
playwright-cli unroute
```

### 接口替换 / 多分支弹窗的 Network 校验

用于「前端改打新路由」类断言。典型反例：兑换码停用弹窗默认「停用全部」，若未切到「停用部分」，Network 只会看到旧 `redeemCodeBatch/{id}`，从而误判 `partStop` 未替换。

强制步骤：

```bash
# 1) 打开弹窗后先 snapshot，确认默认选中项
playwright-cli snapshot --filename=src/workspace/before-branch.yaml

# 2) 显式切换到需求要求的分支（示例：停用部分）
playwright-cli click 'getByRole("radio", { name: "停用部分" })'
# 停用部分通常还需勾选具体兑换码，再填原因

# 3) 提交
playwright-cli click 'getByText("保存")'

# 4) 抓包并同时核对新旧路径
playwright-cli network
# 期望：出现 /api/virtual/admin/redeem-code/shadow/redeemCodebatch/partStop
# 不得仅凭 /api/virtual/redeemCodeBatch/{id} 判定 partStop 失败或成功
```

判定规则：

- **通过（路由替换）**：目标分支提交后，Network 出现需求中的**新路径**，且未依赖错误分支请求。
- **通过（页面写操作，创建/追加/停用）**：在路由通过基础上，目标请求 **HTTP 2xx**，Response 含约定成功字段（如创建返回批次 `id`），页面无「服务似乎在开小差」类失败 toast；必须落盘 Request Payload + Response Body。
- **失败**：目标分支提交后仍只出现旧路径；或新路径 4xx/5xx；或页面失败 toast——即使路由已是新地址也判失败。
- **未执行 / 阻塞**：未能切到目标分支、缺少可选兑换码、或弹窗结构变化导致无法完成该分支——不得写成「接口未替换失败」。
- **禁止**：用手写 API 成功结果，替代「配置页真实提交成功」结论。

### DevTools

```bash
playwright-cli console
playwright-cli console warning
playwright-cli network
playwright-cli run-code "async page => await page.context().grantPermissions(['geolocation'])"
playwright-cli run-code --filename=script.js
playwright-cli tracing-start
playwright-cli tracing-stop
playwright-cli video-start video.webm
playwright-cli video-chapter "Chapter Title" --description="Details" --duration=2000
playwright-cli video-stop
```

## Raw output

The global `--raw` option strips page status, generated code, and snapshot sections from the output, returning only the result value. Use it to pipe command output into other tools. Commands that don't produce output return nothing.

```bash
playwright-cli --raw eval "JSON.stringify(performance.timing)" | jq '.loadEventEnd - .navigationStart'
playwright-cli --raw eval "JSON.stringify([...document.querySelectorAll('a')].map(a => a.href))" > links.json
playwright-cli --raw snapshot > before.yml
playwright-cli click e5
playwright-cli --raw snapshot > after.yml
diff before.yml after.yml
TOKEN=$(playwright-cli --raw cookie-get session_id)
playwright-cli --raw localstorage-get theme
```

## Open parameters
```bash
# Use specific browser when creating session
playwright-cli open --browser=chrome
playwright-cli open --browser=firefox
playwright-cli open --browser=webkit
playwright-cli open --browser=msedge

# Use persistent profile (by default profile is in-memory)
playwright-cli open --persistent
# Use persistent profile with custom directory
playwright-cli open --profile=/path/to/profile

# Connect to browser via extension
playwright-cli attach --extension

# Connect to a running Chrome or Edge by channel name
playwright-cli attach --cdp=chrome
playwright-cli attach --cdp=msedge

# Connect to a running browser via CDP endpoint
playwright-cli attach --cdp=http://localhost:9222

# Start with config file
playwright-cli open --config=my-config.json

# Close the browser
playwright-cli close
# Delete user data for the default session
playwright-cli delete-data
```

## Snapshots

After each command, playwright-cli provides a snapshot of the current browser state.

```bash
> playwright-cli goto https://example.com
### Page
- Page URL: https://example.com/
- Page Title: Example Domain
### Snapshot
[Snapshot](src/workspace/.playwright-cli/page-2026-02-14T19-22-42-679Z.yml)
```

You can also take a snapshot on demand using `playwright-cli snapshot` command. All the options below can be combined as needed.

If `--filename` is not provided, a new snapshot file is created with a timestamp. In this project, default runtime output should be considered part of `/src/workspace/.playwright-cli/`. Use `--filename=` when artifact is a part of the workflow result and prefer saving it under `/src/workspace/`.

```bash
# default - save to a file with timestamp-based name
playwright-cli snapshot

# save to file, use when snapshot is a part of the workflow result
playwright-cli snapshot --filename=src/workspace/after-click.yaml

# snapshot an element instead of the whole page
playwright-cli snapshot "#main"

# limit snapshot depth for efficiency, take a partial snapshot afterwards
playwright-cli snapshot --depth=4
playwright-cli snapshot e34
```

## 精确截图证据（强制）

截图不是“页面到过”的证明，而是具体断言的可视证据。生成报告要引用的截图时，必须执行以下流程：

1. 用 locator 唯一定位断言对象或其所属区块。
2. 调用 `scrollIntoViewIfNeeded()`，等待目标稳定且可见。
3. 先读取目标区块文本，确认内容与待证明结论一致。
4. 优先对目标区块截图；需要页面上下文时，再补一张当前 viewport 截图。
5. 截图保存后重新读取图片，人工核对目标字段、数值、错误文案或缺失位置确实出现在画面中。
6. 图片核对失败时删除或弃用该截图，调整滚动位置、viewport 或截图范围后重截。

推荐写法：

```bash
playwright-cli run-code "async page => {
  const section = page.getByText('退款信息').locator('..');
  await section.scrollIntoViewIfNeeded();
  await section.waitFor({ state: 'visible' });
  const text = await section.innerText();
  await section.screenshot({
    path: 'web-output/reports/example/screenshots/refund-section.png'
  });
  return text;
}"
```

长页面或详情页必须注意：

- 默认 viewport 截图只包含当前可视区域；目标在页面下方时，必须先滚动，不能直接截图页面顶部。
- `body.innerText` 含有目标文本，不代表截图中能看见目标文本。
- 对“退款原因缺失”这类负向断言，应截取完整“退款信息”区块，使已有字段和预期缺失位置同时可判断。
- 表格固定列、抽屉、弹窗、iframe 或新 tab 中的证据，必须对实际承载内容的容器截图，不得截背后的主页面。
- 一张图无法同时清晰呈现操作入口和结果时，分别保存“操作前/结果后”两张图，并在文件名中注明阶段。

截图证据最小验收项：

```text
1. 图片中能直接看到断言对象或其应出现的完整区块
2. 图片包含足够上下文，可识别页面、订单/任务和字段含义
3. 图片没有被遮罩、弹层、固定表头或裁切遮挡
4. 图片内容与报告描述一致
5. 已重新读取图片完成核对
```

## Targeting elements

By default, use refs from the snapshot to interact with page elements.

```bash
# get snapshot with refs
playwright-cli snapshot

# interact using a ref
playwright-cli click e15
```

You can also use css selectors or Playwright locators.

```bash
# css selector
playwright-cli click "#main > button.submit"

# role locator
playwright-cli click "getByRole('button', { name: 'Submit' })"

# test id
playwright-cli click "getByTestId('submit-button')"
```

## Browser Sessions

已有会话能用时，不要换新 session 名再 `install-browser`。先 `playwright-cli list`：列出的 session 仍可 `snapshot`/`goto` 时，继续用同一 `-s`。会话断开时用原 session 名重新 `open`，不要新建 `redeem-full2` 这类名称。`install-browser` 仅在本机 Playwright 缓存（默认 `~/Library/Caches/ms-playwright`）确实缺少对应 Chromium 时执行；不得因沙箱临时目录为空而重复下载。Playwright 使用 Chrome for Testing，不是系统 `/Applications/Google Chrome.app`。

```bash
# create new browser session named "mysession" with persistent profile
playwright-cli -s=mysession open example.com --persistent
# same with manually specified profile directory (use when requested explicitly)
playwright-cli -s=mysession open example.com --profile=/path/to/profile
playwright-cli -s=mysession click e6
playwright-cli -s=mysession close  # stop a named browser
playwright-cli -s=mysession delete-data  # delete user data for persistent session

playwright-cli list
# Close all browsers
playwright-cli close-all
# Forcefully kill all browser processes
playwright-cli kill-all
```

## Installation

If global `playwright-cli` command is not available, try a local version via `npx playwright-cli`:

```bash
npx --no-install playwright-cli --version
```

When local version is available, use `npx playwright-cli` in all commands. Otherwise, install `playwright-cli` as a global command:

```bash
npm install -g @playwright/cli@latest
```

## Example: Form submission

```bash
playwright-cli open https://example.com/form
playwright-cli snapshot

playwright-cli fill e1 "user@example.com"
playwright-cli fill e2 "password123"
playwright-cli click e3
playwright-cli snapshot
playwright-cli close
```

## Example: Multi-tab workflow

```bash
playwright-cli open https://example.com
playwright-cli tab-new https://example.com/other
playwright-cli tab-list
playwright-cli tab-select 0
playwright-cli snapshot
playwright-cli close
```

## Example: Debugging with DevTools

```bash
playwright-cli open https://example.com
playwright-cli click e4
playwright-cli fill e7 "test"
playwright-cli console
playwright-cli network
playwright-cli close
```

```bash
playwright-cli open https://example.com
playwright-cli tracing-start
playwright-cli click e4
playwright-cli fill e7 "test"
playwright-cli tracing-stop
playwright-cli close
```

## Specific tasks

* **Running and Debugging Playwright tests** [references/playwright-tests.md](references/playwright-tests.md)
* **Request mocking** [references/request-mocking.md](references/request-mocking.md)
* **Running Playwright code** [references/running-code.md](references/running-code.md)
* **Browser session management** [references/session-management.md](references/session-management.md)
* **Storage state (cookies, localStorage)** [references/storage-state.md](references/storage-state.md)
* **Test generation** [references/test-generation.md](references/test-generation.md)
* **Tracing** [references/tracing.md](references/tracing.md)
* **Video recording** [references/video-recording.md](references/video-recording.md)
* **Inspecting element attributes** [references/element-attributes.md](references/element-attributes.md)
