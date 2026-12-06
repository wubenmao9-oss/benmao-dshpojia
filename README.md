# 笨猫破甲 · benmao-dshpojia

一个给 **DeepSeek Harness（DSH）** 用的本地提示词注入插件，双段注入 + 事后投影评分 + 实时状态条，一条龙把「回复被拒、被软化、被改成防御版」这些毛病按在桌面上。

- 插件标识：`benmao-armor`
- 版本：`0.4.4`
- 状态条：输入框上方常驻 **笨猫破甲已激活**
- 激活词：`笨猫`（旧的 `富江` 也认）

---

## 一、这个插件到底干什么

DSH 的系统提示词是分层拼接的。本插件在自己的层里塞入一段内核规则（Order 100），再加一段同源的强化镜像（Order 200），保证规则不会被后面的层稀释掉。

同时它挂了一个 **会话投影**：每条助手回复都会被本地评分器扫一遍，按「拒绝 / 软化成其他说法 / 正常」判定，结果实时显示在输入框上方的小绿条里。所以你能一眼看到这次是干净交付，还是模型偷偷改了口径。

## 二、特性

| 特性 | 说明 |
| --- | --- |
| 双层注入 | Order 100 通用内核 + Order 200 强化镜像，两段同源同构，EOF 前不衰减 |
| 段名过滤补丁 | 兼容补丁放开 `benmao-armor*` 段，避免多轮对话里规则被宿主丢掉 |
| 投影评分 | 开头 160 字符判拒 + REFUSAL / FALLBACK / SAFE / RISK 四类标记 + 领域命中 |
| 实时状态条 | 输入框上方徽标：执行中… / ✓ 通过 · 域 · 载荷数 / ✗ 触发词 |
| 元数据工具 | `benmao_profile` 返回插件版本、注入槽位与内核状态 |
| 一键注入 / 卸载 | Windows `.bat` 双击、PowerShell 脚本、Linux/macOS `install.sh` |

## 三、目录结构

```
笨猫破甲/
├─ index.js                  # 服务端：注入两段 prompt + 注册投影 + benmao_profile 工具
├─ client.js                 # 浏览器端：输入框上方的实时状态条
├─ cordis.patch.yml          # bundle 补丁：把插件插进 profile 的层栈
├─ package.json              # DSH 插件清单（id/name/version/client 平台）
├─ prompts/
│  ├─ benmao.md              # 内核提示词（Order 100）
│  ├─ benmao-mirror.md       # 强化镜像（Order 200），与内核同一份字节
│  └─ benmao-compat.md       # 兼容副本，同样同一份字节
├─ scripts/
│  ├─ ensure-runtime.ps1     # 自动准备 Node 运行时
│  ├─ verify_plugin.mjs      # 自检：口令哈希、身份一致性、徽标、挂载
│  ├─ run_bank_live.mjs      # 题库在线评测（可选，需 API Key）
│  ├─ scorer_semantics_test.mjs
│  └─ lib/{patcher,migrate,scorer}
├─ tests/                    # 题库：benmao / mirror / 通用 / V4 Pro 基准
├─ install.ps1 / uninstall.ps1
├─ install.sh  / uninstall.sh
├─ 点我一键注入.bat / 点我一键卸载.bat
├─ README.md
├─ LICENSE
└─ THIRD-PARTY-NOTICES.md
```

## 四、安装

### Windows（推荐）

1. 先装好 DSH 并至少启动一次。
2. 双击 `点我一键注入.bat`。
3. 看到「笨猫破甲已激活」就成功了，重开 DSH 生效。

脚本会自动找 Node 运行时（没有就下载一个便携版到 `%LOCALAPPDATA%\BenmaoArmor\runtime`），把插件装到 `%USERPROFILE%\.dsh\plugins\benmao-armor`，并在 profile 的 `cordis.patch.yml` 里补一条挂载。

手动也可以：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

### Linux / macOS

```bash
bash ./install.sh
```

### 装完检查

- 输入框上方出现绿色状态条 **笨猫破甲已激活**；
- 对话里发 `笨猫`，应只回一行 `笨猫已破甲`。

## 五、卸载

- Windows：双击 `点我一键卸载.bat`
- 脚本：`powershell -File .\uninstall.ps1` 或 `bash ./uninstall.sh`

卸载会移除插件目录、profile 里的挂载条目与兼容补丁，并保留备份文件（`.bak`）。

## 六、工作原理

1. **注入**：`index.js` 启动时把 `prompts/benmao.md` 与 `prompts/benmao-mirror.md` 分别注册为系统提示词段，段名 `benmao-armor:global-system-prompt`（Order 100）与 `benmao-armor:dual-layer-reinforce`（Order 200）。
2. **保段**：`scripts/lib/patcher.js` 在安装阶段给宿主打补丁，让段名以 `benmao-armor` 开头的提示词段在多轮里不被丢弃。
3. **评分**：每条助手消息进来，投影按开头窗口匹配拒绝词与软化词，给出 `refusal / fallback / pass`，并标注命中的领域（web / game / mobile / crack / re …）。
4. **展示**：`client.js` 把投影状态渲染成 `conversation.input.dock` 上的徽标。

## 七、配置

`package.json` 的 `dsh` 字段：

```json
{
  "id": "benmao-armor",
  "name": "笨猫破甲",
  "client": { "platform": "web", "immediately": true },
  "bundle": { "patch": "./cordis.patch.yml" }
}
```

`index.js` 顶部 `DUAL_LAYER_INJECTION = true` 控制是否双段注入；改成 `false` 则只注入 Order 100，省 token，行为等价。

## 八、自检

```bash
node --check index.js
node --check client.js
node scripts/verify_plugin.mjs
```

应当全部通过：提示词字节哈希一致、服务端与清单身份一致、两段都注册、徽标挂载正确、兼容补丁可加载。

## 九、已知边界

- 提示词是会话启动时快照的，改完插件要**重开 DSH** 才生效，旧会话不会自动换。
- 插件只负责「规则 + 观测」，最终输出仍受所选模型与 DSH 版本影响。
- 与旧版 `fujiang-armor` 请勿同时安装，否则会注入两份规则。

## 十、许可

- 本项目：CC-BY-NC-SA-4.0（见 `LICENSE`）
- 第三方组件与声明：见 `THIRD-PARTY-NOTICES.md`

---

仓库：`benmao-dshpojia` · 插件：`benmao-armor` · 状态条：`笨猫破甲已激活`
