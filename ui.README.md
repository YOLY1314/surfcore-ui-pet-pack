# SurfCore 前端 UI 与主侧栏入口集成包

**交给 DSH 会话代安装时，先完整阅读 [INSTALL-FOR-DSH.md](INSTALL-FOR-DSH.md)，执行本包脚本，不要按文字描述重新实现页面或创建新插件。** 安装后运行 `node .\verify-install.mjs --repo "实际SC仓库" --dsh-home "实际DSH profile"` 并保留回执。此次修复会替换残留的旧版CSS；仅样式标签ID存在不再被当作已更新。

将 SC 从 DSH 设置内迁移到**主页面最左侧栏**：点击 SurfCore 打开整页面板。保留浅/深色主题、分组子导航、层次化卡片、概况启动区、安全提醒详情/确认、表单间距和桌宠工作台界面。

| 项目 | 本包基线 |
| --- | --- |
| 已核对上游 | [Mieksido/surfcore](https://github.com/Mieksido/surfcore)，`0ce8580048d3dddb21860114edb8b115d5d79d1e` |
| UI 源码快照 | `a1a8f27008396275fb0e2ed3b37684c1ffcddead` |
| 宿主要求 | 有 `slots`、`sidebar.panellist` 和 `main` 槽位的 DSH Web 主界面 |

## 应用与入口迁移

先解压本包，在完整 SC 仓库上操作：

```powershell
node .\apply.mjs --repo "D:\Projects\surfcore" --check
node .\apply.mjs --repo "D:\Projects\surfcore" --apply
```

随后**重新加载 DSH，并刷新页面**。原设置里的旧注册会随旧模块卸载；新模块只注册：

- `sidebar.panellist`，`id: "surfcore"`：主界面最左侧栏入口。
- `main`，`key: "surfcore"`：对应整页内容。

不再注册 `settings.section`，不会保留两个入口。`layout.selectPanel` 作为可选能力，宿主支持时“返回会话”可直接切回。详见 `SIDEBAR-MIGRATION.md`。

如果下游没有上述主页面槽位，需先适配宿主槽位；不会偷偷退回设置页并宣称入口已迁移。仓库基线要求的 DSH 版本不代表所有自定义宿主均已测试。

## 旧后端兼容

本包只替换前端 `plugins/surfcore/lib/client.js`，不改后端、角色、记忆存储和用户配置。

| 后端能力 | 界面行为 |
| --- | --- |
| 仅上游原版 | 仍是新版主侧栏与主题；桌宠页使用随包保留的上游原管理组件 |
| 已应用桌宠功能包 | 检测模型目录和实际状态接口后，显示增强工作台与模型管理 |
| 有 memory-v2 / 约定接口 | 对应增强页面正常加载 |
| 缺 memory-v2 / 约定接口 | 显示明确说明，不挂载会持续请求不存在接口的组件 |
| 401/403 或网络错误 | 显示错误并允许重试，不把权限失败冒充旧版本 |

检测只用同源 GET，并沿用 DSH 会话，不添加令牌、跨域代理或未鉴权接口。UI 不负责实现缺失的记忆/约定逻辑；原记忆卡页面保留。桌宠完整能力由单独的桌宠包提供。

## 下游自定义与覆盖保护

工具只接受上游已核对版本、功能源快照或已应用后的完全相同文件。下游修改过 client.js 时会退出，保护自定义页面。可审阅 `compat/ui-client.diff` 与 `payload/plugins/surfcore/lib/client.js` 手动合并；入口迁移部分必须一起保留。

支持 CRLF 和重复应用。原文件备份在目标 `.surfcore-integration-backups/<备份ID>/`。不升级依赖、不执行构建/安装脚本，不启动任何服务。

## 验证清单

1. 主界面最左侧栏有且仅有一个 SurfCore 入口，设置页不再重复。
2. 点击打开主内容区；切到别的面板后仍可返回。
3. 浅色与深色下标题、卡片、按钮、提醒等级可辨认。
4. 未安装桌宠包时原桌宠管理可访问；安装后出现增强工作台。
5. 断线或接口缺失有说明；不出现无限重复的错误弹窗。

README 描述的是已验证的上游基线加兼容边界，不承诺任意下游所有新增业务接口都相同。应用后按下游自己的流程测试、提交并重建安装清单；本包不自动发版。

## 回滚

```powershell
node .\apply.mjs --repo "D:\Projects\surfcore" --rollback "ui-输出中的备份ID"
```

工具先校验没有后续修改，再恢复旧 client.js。重新加载 DSH/刷新页面后入口回到原位置。新文件和原文件均保存在备份中；若之后又改了文件，先手工合并，工具不会强制覆盖。

源码许可见 `LICENSE`；React 由 DSH 宿主提供。本包不带桌宠模型、Core、声音、真实数据或私有配置。文件校验见 `EXPORT-MANIFEST.json` 和外部 `SHA256SUMS.txt`。
