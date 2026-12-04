# SurfCore 桌宠功能集成包

**交给 DSH 会话代安装时，先完整阅读 [INSTALL-FOR-DSH.md](INSTALL-FOR-DSH.md)，执行本包脚本，不要创建独立桌宠设置插件或VBS外壳。** 桌宠工作台属于SC内部。安装后运行 `node .\verify-install.mjs --repo "实际SC仓库" --dsh-home "实际DSH profile"` 并保留回执。本包已包含SC原生Electron启动服务；不生成pet-launch.vbs，也不要求61943服务。

面向 [Mieksido/surfcore](https://github.com/Mieksido/surfcore) 及其下游仓库的桌宠增强代码包。保留独立 Electron 进程，由 SC 管理模型、工作台和本机接口。

| 项目 | 本包基线 |
| --- | --- |
| 已核对的上游提交 | `0ce8580048d3dddb21860114edb8b115d5d79d1e` |
| 功能源码快照 | `a1a8f27008396275fb0e2ed3b37684c1ffcddead` |
| 目标系统 | Windows 10/11；SC 仓库要求 Node.js ≥22.13 |
| DSH | 上游所述 0.2.1-rc.2 或更新；侧栏入口由 UI 包提供 |

## 包含什么

- SC 内维护的桌宠 TypeScript/JS 源码、构建工具与专项测试。
- Live2D 指针方向校准、分区互动、绕圈识别、平滑动作与队列、保持开关、资源能力识别。
- 托盘/工作台实际状态同步，按参数、目标值与模型说明判断互斥；未知关系不强行猜测。
- 模型本地导入、重命名、两种移除范围及恢复备份、Core 检测、可折叠参数调节、会话状态联动。
- 气泡、对话、麦克风入口、窗口层级与穿透、全屏避让、实时缩放。
- `runtime/pet-pack.zip`：已构建的无模型运行包，可填写进 SC 的桌宠安装来源。

没有 Electron 二进制、外部模型、纹理、预设皮肤、Cubism Core、令牌、角色/记忆/聊天记录或机器配置。附带托盘图标是程序生成的通用图标。裸运行包没有默认角色：首次使用须先导入自己的授权模型。

## 与 UI 包的关系

本包增加桌宠后端和独立运行组件，不覆盖 `lib/client.js`，也不修改 SC 入口。**首次使用建议再应用 UI 包**，获得主页面最左侧栏入口及完整模型管理工作台。UI 包可单独使用；未安装本包时它保留上游原有桌宠管理页。

本包沿用下游原有记忆与对话服务，只补动画标记及事件字段；不会搬入本机 memory-v2、QQ/B站业务改动或另建记忆库。DSH 会话联动默认关闭，需要在面板主动启用。

## 安全应用

先解压本集成 ZIP。以下目标必须是**完整 SC 仓库根目录**，不是 `~/.dsh/plugins` 的链接目录，也不是桌宠运行目录。

```powershell
node .\apply.mjs --repo "D:\Projects\surfcore" --check
node .\apply.mjs --repo "D:\Projects\surfcore" --apply
```

检查不写目标。应用前先计算完整计划，发现下游修改、定位歧义或链接会退出；不会强行覆盖。支持 Windows CRLF。原文件与记录保存在目标仓库 `.surfcore-integration-backups/<备份ID>/`。重复应用同一包应返回 `already-applied`。

源码补丁只接入既有受保护的 `/dsh-surfcore/api/pet` 处理器，不另开未鉴权服务。不会启动、停止 DSH/桌宠或修改用户配置。插件 `files` 白名单只追加激活所必需的三个辅助源码文件，不把模型目录加入 npm 分发。

若下游已经改过 `pet-api.js` 等文件，工具会拒绝覆盖。对照 `compat/integration-hooks.diff`、`payload/` 和 `integration.json` 手工合并；它们不是让你覆盖整个仓库的模板。

## 首次运行顺序

1. 应用本包；需要新界面时再应用 UI 包。重新加载 DSH。
2. SC 桌宠 → 安装设置：选择本包中的 `runtime/pet-pack.zip` 安装；通过 SC 检测或安装 Electron。
3. 在 SC 本地模型面板导入自己有权使用的模型。**这一步可在桌宠进程启动前完成**。
4. 按 Core 检测提供的 [Live2D 官方渠道](https://www.live2d.com/en/sdk/download/web/) 自行获取 Core，放入运行目录 `web/vendor/live2dcubismcore.min.js`。
5. 启动桌宠。测试指针四向跟随、一个保持效果、托盘取消后工作台同步，以及恢复自然。

已有桌宠用户：先停止桌宠，再通过 SC 更新运行 ZIP；保留原有 `data/`、授权模型和皮肤。应用源码包本身不会覆盖现有运行目录。

## 构建与检查

从 SC 仓库根目录：

```powershell
npm --prefix plugins/surfcore/desktop-pet ci
node plugins/surfcore/scripts/build-desktop-pet.mjs
node plugins/surfcore/scripts/test-desktop-pet.mjs
node plugins/surfcore/scripts/test-pet-model.mjs
node plugins/surfcore/scripts/test-pet-playback-state.mjs
```

依赖安装需要网络；包中不含 node_modules。不要直接运行旧的宽泛目录打包脚本把本机 skins/models 打出去；本包的运行 ZIP 从源码白名单生成。后续重新发布应审查自己的素材许可、提交源码并更新下游安装清单。本次不是上游官方 Release，也没有改版本号或打标签。

## 回滚

先停止准备替换的程序，然后使用应用输出的备份 ID：

```powershell
node .\apply.mjs --repo "D:\Projects\surfcore" --rollback "desktop-输出中的备份ID"
```

回滚会检查目标未再被修改，再恢复原文件；被替换的新文件也留在备份中。发现后续改动会退出，避免覆盖你的工作。源码回滚不代替运行包回滚；用户数据和授权素材不在本工具操作范围内。

## 范围与许可

模型没有完整动作轨迹时，不能凭空补出抬手过程；匿名参数也无法可靠推断全部互斥关系。ASR/TTS 为可选服务，需要用户配置自己的服务，不预置声音模型和固定端口承诺。

源码许可见 `LICENSE`；第三方运行组件另见 `THIRD-PARTY-NOTICES.md` 和 `licenses/`。每个 ZIP 的文件清单与 SHA-256 在 `EXPORT-MANIFEST.json`，外部校验值见随附 `SHA256SUMS.txt`。
