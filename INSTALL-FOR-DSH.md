# 给代安装 DSH 会话：按脚本应用，不要重新实现

本包是现有 SurfCore 的补丁，不是需求说明书。不要根据 README 新建插件、桌宠设置页、外壳进程、61943 服务或 VBS 启动器；不要手写或删减 client.js/CSS。桌宠管理位于 SC → 语音与桌宠 → 桌宠；SC 入口位于 DSH 主界面最左侧栏。

1. 先查当前 DSH profile 的 `plugins/surfcore` 实际链接指向，找到它所属的完整 SC 仓库；不要只凭当前会话工作目录判断安装目标。
2. `apply.mjs` / `verify-install.mjs` **在两个集成 ZIP 内部**，外层目录里没有这两个文件。先解压对应 ZIP，在解压出的目录里运行下列命令（替换真实路径）：

```powershell
Expand-Archive .\surfcore-ui-integration.zip -DestinationPath .\ui
cd .\ui
node .\apply.mjs --repo "D:\Projects\surfcore" --check
node .\apply.mjs --repo "D:\Projects\surfcore" --apply
node .\verify-install.mjs --repo "D:\Projects\surfcore" --dsh-home "$env:USERPROFILE\.dsh"
cd ..
```

装桌宠部分时，把 `surfcore-ui-integration.zip` 换成 `surfcore-desktop-integration.zip`、`.\ui` 换成 `.\desktop`。

3. 必须保留并回报脚本原始结果。检查失败则停止并解释具体错误，不得绕开检查、改写补丁或宣称已安装成功。
4. UI 包必须完整替换受校验的客户端文件，同时迁移侧栏与 main 注册，不加独立 settings.section。桌宠包还要按 README 在 SC 中安装 runtime/pet-pack.zip，不得把外层集成 ZIP 当成运行包。
5. 重新加载实际使用的 DSH profile，再刷新页面。验收主侧栏只有一个 SurfCore，主内容区有分组导航和双列卡片；桌宠工作台在 SC 内；无独立新增的桌宠设置页。

verify-install 是只读检查，可核对安装字节、profile 链接与额外设置插件。发现 whale-pet-shell 或 pet-launch.vbs 时，先确认其来源和使用者；本包不会自行关闭/删除别人的插件或修改该脚本。SC 自带桌宠启动使用 Electron 直接启动，未使用该 VBS，也不依赖 61943 端口。

已经用上一版 apply.mjs 安装的用户可直接应用本次修复：工具依据原备份记录识别未再修改的已管理文件。若之前由会话手工重写、没有备份记录，会拒绝覆盖，须先保留手工改动再合并。
