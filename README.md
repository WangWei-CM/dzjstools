# dzjstools

本仓库用于保存安全部门授权使用的 Windows 处置工具。

## GuardTerminator

`GuardTerminator.exe` 是一个中文控制台程序，用于处置已确认的三进程守护型恶意程序：

- 固定双进程守护成员：`jfglzsn.exe`
- 后台关键进程：`zmserv.exe`
- 随机 5 位小写字母进程：通过 `jfglzsn.exe` 被重新拉起后的父进程识别
- 关联服务：`zmserv`

程序会自动请求管理员权限，启用 `SeDebugPrivilege`，先结束 `jfglzsn.exe`，等待其被随机守护进程拉起后识别父进程；随后清除 `zmserv.exe` 的 `ProcessBreakOnTermination` 关键进程标识，并在最终阶段同步结束目标进程，同时停止并删除 `zmserv` 服务。

> 仅限在已授权的主机和应急处置场景中使用。若无法确认 `zmserv.exe` 的关键进程标识已被安全清除，程序会中止最终终止动作，避免触发系统崩溃风险。

## 构建

需要 Windows、Visual Studio/MSVC 与 MSBuild。

```powershell
msbuild D:\Projects\dzjstools\dzjstools.sln /m /p:Configuration=Release /p:Platform=x64
```

生成文件位于：

```text
D:\Projects\dzjstools\bin\x64\Release\GuardTerminator.exe
```

## 使用

查看帮助：

```powershell
D:\Projects\dzjstools\bin\x64\Release\GuardTerminator.exe --help
```

演练模式，不执行终止、停止服务或删除服务：

```powershell
D:\Projects\dzjstools\bin\x64\Release\GuardTerminator.exe --dry-run --no-pause
```

正式执行：

```powershell
D:\Projects\dzjstools\bin\x64\Release\GuardTerminator.exe
```

## 配置

可在 `src\GuardTerminator\config.h` 中调整目标进程名、服务名、等待时间和安全校验策略。
