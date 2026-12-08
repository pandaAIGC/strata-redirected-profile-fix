# Strata 0.2.28 无法启动：把「重定向的用户目录」误判成沙箱

本仓库是一份**问题报告 + 可应用的补丁**。Strata 本身是闭源产品，这里记录一次真实故障的
根因分析和一处最小修复，供作者/维护者合并，或供遇到同样问题的用户自行打补丁。

- 产品：Strata desktop **0.2.28**
- 系统：Windows 10.0.26300
- 出错文件：`host/server/sandbox-layout.mjs`

> 说明：文中路径里的用户名已用 `<user>` 代替，其余信息（日志、目录、错误码）保持原样。

> **状态：上游已修复，不需要提 PR。**
> 同一个问题就是 [issue #7768](https://github.com/Niko1221/Strata/issues/7768)
> 「[GUI] Windows redirected AppData\Roaming is incorrectly detected as a sandbox」，
> 已由 commit `ccea116`（*host: a redirected AppData\Roaming is the account's own folder, not a sandbox (#7768)*）
> 修好，并随 **v0.2.29**（2026-12-08）发布。**只有 0.2.28 及更早的安装包会中招** —— 那正是本次排查的版本。
>
> - 能升级：直接用 `Strata-0.2.29-windows-x64-setup.exe` 覆盖安装（安装器会替换掉本仓的补丁），无需 PR。
> - 不能升级（离线/锁定版本）：用本仓的补丁做热修。

---

## 1. 现象

启动 Strata 立刻弹出：

```
Strata could not start.

Strata's background program did not start. Security software may have blocked a file
in the Strata folder. Allow the Strata folder in it (or reinstall Strata) and start
Strata again.

What happened: the Strata App Host stopped before it became healthy: exit status exit code: 1
```

弹窗建议检查杀毒软件或重装——但两者都无效：**每次启动都失败，重装同一版本也失败**。

## 2. 真实日志

`logs/desktop-crash-*.log` 指向 `logs/desktop-*.log`，后者才是真正的错误：

```
[host] Error: Strata was started with a relocated profile (a sandbox), but its own
folders would still be the real ones, so it did not start:
STRATA_HOME=C:\Users\<user>\AppData\Local\Strata\host is inside the real Strata folder C:\Users\<user>\AppData\Local\Strata;
STRATA_MODELS_DIR=C:\Users\<user>\AppData\Local\Strata\Documents\Strata\Models is inside the real Strata folder C:\Users\<user>\AppData\Local\Strata;
STRATA_WORKSPACE=C:\Users\<user>\AppData\Local\Strata\Documents\Strata\Workspace is inside the real Strata folder C:\Users\<user>\AppData\Local\Strata.
Pin STRATA_HOME and STRATA_DOCUMENTS_DIR (or STRATA_MODELS_DIR and STRATA_WORKSPACE), or STRATA_DATA_DIR, inside the sandbox.
    at applySandboxLayout (file:///D:/Strata/host/server/sandbox-layout.mjs:106:11)
```

即在 `applySandboxLayout()` 里主动 `throw`，退出码 1。

## 3. 根因

`host/server/sandbox-layout.mjs` 有两处互相独立的假设，都把「标准用户目录布局」写死了：

| 位置 | 代码做的事 | 问题 |
| --- | --- | --- |
| `realProfile()` | 用 `path.join(home, 'AppData', 'Roaming')` / `'Local'` 当作**真实**配置目录 | 用户目录被重定向时（`HKCU\...\User Shell Folders` 改了位置），真实目录并不在 `%USERPROFILE%\AppData\*` |
| `isRelocated()` | 拿 `process.env.APPDATA` 与上面那个**写死的**路径比较，不相等即判定「沙箱启动」 | 重定向的机器上 `APPDATA` 永远「不相等」，于是永远判定为沙箱 |

于是一个完全正常的启动被当成沙箱启动；接着保护逻辑发现自己的数据目录「落在真实目录里」，
正确地拒绝了这次「沙箱」启动——但前提判断本身就是错的。

**这解释了为什么重装和杀软白名单都无效：这是程序自身的路径假设问题，与安全软件无关。**
凡是将 `AppData\Roaming` 或「文档」目录迁移到其它盘（常见于 C 盘空间紧张的机器）的 Windows
用户，都会 100% 撞上。

复现要点（无需装任何东西）：

```powershell
# 真实位置（本机）
[Environment]::GetFolderPath('ApplicationData')      # D:\Roaming
[Environment]::GetFolderPath('MyDocuments')          # E:\Sysdok\Documents
# 代码假设的位置
# C:\Users\<user>\AppData\Roaming  ← 不存在
```

## 4. 修复

补丁：[`patch/0001-detect-redirected-profile.patch`](patch/0001-detect-redirected-profile.patch)
（`git apply -p1`，改的是 `host/server/sandbox-layout.mjs`）。改动三处：

1. 新增 `windowsShellFolders()`：向 Windows 查询真实的 Roaming / Local AppData
   （`[Environment]::GetFolderPath('ApplicationData' | 'LocalApplicationData')`），
   进程内缓存一次，失败时回退到原来的 `<home>/AppData/*`；
2. `realProfile()` 的「真实目录清单」改用上面的结果；
3. `isRelocated()` 的比较基准也用同一来源 —— **这处才是关键**：只改 1、2 仍然会误判。

修复前后的完整文件分别在 [`code/before/`](code/before/sandbox-layout.mjs) 与
[`code/after/`](code/after/sandbox-layout.mjs)。

## 5. 验证

| 场景 | 结果 |
| --- | --- |
| 修复前，正常启动 | `relocated=true`，抛错退出（exit 1） |
| 修复后，正常启动 | `relocated=false`，App Host 绑定 `127.0.0.1:30450`，`GET /api/health` → `200 {"ok":true,...}` |
| 修复后，模型目录解析 | `E:\Sysdok\Documents\Strata\Models`（与系统「文档」一致） |
| 回归：`APPDATA` 指向一个假的沙箱路径 | `relocated=true`，仍然正确拒绝 —— 保护没有被削弱 |

健康检查的实际返回（节选）：

```json
{"ok":true,"uptimeSec":18,"backend":{"kind":"openai-compatible","name":"Ollama"},
 "engine":{"status":"stopped"}, "clients":1}
```

## 6. 应用方式

对已安装的 0.2.28（目录以本机 `D:\Strata` 为例）：

```powershell
cd D:\Strata
git apply -p1 --directory=. <本仓库>\patch\0001-detect-redirected-profile.patch
# 或直接：
Copy-Item .\code\after\sandbox-layout.mjs D:\Strata\host\server\sandbox-layout.mjs -Force
```

回滚：用打补丁前的原件覆盖回去即可（`code/before/sandbox-layout.mjs`）。

注意：这是对**已安装程序**的本地热修，**应用自动更新或重装会覆盖它**，问题会重现。

## 7. 给上游的建议（0.2.29 已实现前两条，此处留档）

> 0.2.29 的 `windowsKnownFolders()` 已经实现第 1、2 条；第 3 条（弹窗文案区分「被杀软拦截」与「自检拒绝启动」）
> 仍然值得改，否则用户会被引向重装这条无效路径。

- `realProfile()` 的 Roaming / Local AppData 改为取自系统已知文件夹（User Shell Folders），
  而不是 `%USERPROFILE%\AppData\*`；`isRelocated()` 必须使用**同一来源**进行比较。
- 建议加一条回归测试：把用户目录重定向到其它盘（或直接 stub `GetFolderPath` 的返回值）时，
  普通启动不得被判定为沙箱。
- 弹窗文案可以区分「被杀软拦截」和「自检拒绝启动」：当前文案把后者也归因于安全软件，
  会把用户引向重装这条无效路径。

---

补丁内容与诊断基于对 Strata 0.2.28 安装目录中 `host/server/*.mjs` 的阅读和实际运行验证，
不包含任何 Strata 源码拷贝；`code/` 下的两个文件是该产品自带的同一个文件（修复前/后各一份）。
