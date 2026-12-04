# SurfCore UI + 桌宠扩展包

SurfCore（[Mieksido/surfcore](https://github.com/Mieksido/surfcore)）的 **UI 侧栏重构 + 桌面桌宠** 扩展包。

本仓库只是一个**扩展包（补丁）**：不含 SurfCore 本体，不能单独运行，需要应用到你已有的 SurfCore 仓库根目录。

> 基于 **小北只会摆烂** 的原版桌宠 / UI 改动而成 ｜ 本扩展包开发者：**云落谪（YOLY1314）**、**轩然**

## 预览

![桌宠](preview-pet.png)

> ⚠️ **示例图**：截图中的角色仅用于演示，**模型文件不在包内**。本插件**不附带任何 Live2D 模型**，需要你自己下载或购买并拥有授权——任何 Live2D 模型都可以导入。

界面截图（浅色 / 深色）：

| 浅色 | 深色 |
| --- | --- |
| ![界面（浅色）](preview-light.png) | ![界面（深色）](preview-dark.png) |

## 下载

- **整包**：从 [Releases](https://github.com/YOLY1314/surfcore-ui-pet-pack/releases/latest) 下载 `surfcore-ui-pet-pack-v*.zip`
- **分件**：直接下载下表里的三个 zip

固定链接（始终指向最新版）：`https://github.com/YOLY1314/surfcore-ui-pet-pack/releases/latest`

## 包含什么

| 文件 | 作用 |
| --- | --- |
| `surfcore-ui-integration.zip` | UI 集成补丁：主侧栏唯一入口、`client.js` 替换、侧栏与 main 注册迁移 |
| `surfcore-desktop-integration.zip` | 桌面集成补丁：桌宠后端源码、独立 Electron 外壳、专项测试 |
| `pet-pack.zip` | 已构建的**无模型**桌宠运行包，填进 SC 的桌宠「安装来源」 |
| `preview-pet.png` / `preview-light.png` / `preview-dark.png` | 预览图 |
| `BUILD-REPORT.json` / `TEST-REPORT.json` / `VERIFICATION.json` | 构建与验证记录 |
| `SHA256SUMS.txt` | 外部校验值 |
| `INSTALL-FOR-DSH.md` | 给 DSH 会话代安装的操作说明 |
| `desktop.README.md` / `ui.README.md` | 两部分的详细说明 |

## 安装

> 安装脚本在**两个 integration zip 内部**，外层文件夹里没有 `apply.mjs`。

```powershell
# 1) 解压对应的 integration zip
Expand-Archive .\surfcore-desktop-integration.zip -DestinationPath .\desktop
Expand-Archive .\surfcore-ui-integration.zip -DestinationPath .\ui

# 2) 检查（只读，不写目标）
node .\desktop\apply.mjs --repo "D:\Projects\surfcore" --check

# 3) 应用
node .\desktop\apply.mjs --repo "D:\Projects\surfcore" --apply

# 4) 只读校验
node .\desktop\verify-install.mjs --repo "D:\Projects\surfcore" --dsh-home "$env:USERPROFILE\.dsh"
```

- `--repo` 必须是**完整的 SC 仓库根目录**，不是 `~/.dsh/plugins` 里的链接目录，也不是桌宠运行目录。
- 建议先应用 desktop 包，需要新界面时再应用 UI 包（UI 包提供完整模型管理工作台）。
- 重复应用同一包会返回 `already-applied`，不会二次写入。
- 原文件与记录保存在目标仓库 `.surfcore-integration-backups/<备份ID>/`。

## 校验下载

```powershell
certutil -hashfile .\surfcore-ui-integration.zip SHA256
```

把输出和 `SHA256SUMS.txt` 里对应的值比一下，对得上再安装。

## 缺少的东西（需自备）

本包**不包含**以下内容：

- **Live2D 模型**（`privateAssetsIncluded: false`）—— 本包**不含任何模型**。任何 Live2D 模型都能导入，不绑定特定角色
- **Live2D Cubism Core** —— 从[官方渠道](https://www.live2d.com/en/sdk/download/web/)获取，放入运行目录 `web/vendor/live2dcubismcore.min.js`
- **Electron 二进制** —— 通过 SC 自带的检测或安装流程获取
- 外部纹理、预设皮肤、令牌、角色/记忆/聊天记录

裸运行包没有默认角色，首次启动后需要自己导入模型——用你自己下载或购买的、有授权的模型即可。

## 回滚

回滚同样要在解压出来的目录里执行：

```powershell
node .\desktop\apply.mjs --repo "D:\Projects\surfcore" --rollback "<apply 输出中的备份ID>"
```

回滚会先确认目标未被再次修改，再恢复原文件；被替换的新文件留在备份中。

## 基线

| 项目 | 值 |
| --- | --- |
| 已核对上游提交 | `0ce8580048d3dddb21860114edb8b115d5d79d1e` |
| 功能源码快照 | `a1a8f27008396275fb0e2ed3b37684c1ffcddead` |
| 目标系统 | Windows 10/11；SC 仓库要求 Node.js ≥ 22.13 |
| DSH | 0.2.1-rc.2 或更新；侧栏入口由 UI 包提供 |

## 来源与致谢

| 角色 | 说明 |
| --- | --- |
| **原版基础** | 本包在小北只会摆烂的原版桌宠 / UI 基础上改动而成；上游基线仓库 [Mieksido/surfcore](https://github.com/Mieksido/surfcore)，源码快照 `a1a8f27` |
| **本包开发者** | 云落谪（YOLY1314）、轩然 |

## 问题反馈

装不上、报错、有建议，开个 [Issue](https://github.com/YOLY1314/surfcore-ui-pet-pack/issues) 就行。

## 许可

源码 MIT，见 [LICENSE](LICENSE)。第三方运行组件另见各 zip 内的 `THIRD-PARTY-NOTICES.md` 与 `licenses/`。
