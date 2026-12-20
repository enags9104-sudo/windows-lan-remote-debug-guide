# Windows 局域网远程调试完整手册
## 调试另一台台式机 · 管理员权限 · 用户态与内核态

- 文档版本：v1.0
- 生成日期：2026-11-04
- 本机：<HOST_NAME> · Windows 11 Home China 26200.9457 x64 · <HOST_IP>
- 候选目标：<TARGET_IP>（<TARGET_NAME>，待确认）
- 默认符号目录：<SYMBOL_PATH>
- 默认 dump 目录：<DUMP_DIR>
- 风险等级：中高：远程调试本质是远程代码执行通道



# 使用说明

这份手册解决一个具体问题：在局域网内，用一台 Windows 电脑调试另一台 Windows 台式机，并且需要管理员权限，甚至 SYSTEM 权限。

手册不假设你已经有 Visual Studio、WinDbg 或目标机管理员账号。每一步都给出检查方法和失败后的处理方向。

## 变量约定

| 变量 | 本手册取值 | 说明 |
|---|---|---|
| HOST_IP | <HOST_IP> | 运行调试器的那台电脑，当前为 Wi-Fi |
| TARGET_IP | <TARGET_IP> | 候选目标，需你确认；主机名 <TARGET_NAME> |
| HOST_USER | <DOMAIN_USER> | 当前登录用户 |
| TARGET_USER | <USER> | 建议在目标机新建的同名本地管理员 |
| VS_PORT | 4026 | VS 2022/2026 远程调试器主端口 |
| WOW64_PORT | 4025 或 4040 | x64 远程调试器调 32 位进程时使用 |
| DBGSRV_PORT | 5005 | WinDbg 进程服务器示例端口 |
| KDNET_PORT | 50000 | 内核调试推荐端口范围 50000–50039 |
| SYMBOL_PATH | <SYMBOL_PATH> | 微软符号缓存 |
| DUMP_DIR | <DUMP_DIR> | dump 保存目录 |

## 5 分钟快速开始

如果目标就是 <TARGET_IP>，且只调普通程序或服务，按下面 8 步走：

1. 目标机管理员 PowerShell 执行 `net user <USER> * /add`，再执行 `net localgroup Administrators <USER> /add`。
2. 目标机安装与 host VS 匹配的 Remote Tools for Visual Studio。
3. 目标机运行 `rdbgwiz.exe`，勾选 Run the Visual Studio Remote Debugger as a service。
4. 目标机服务登录账户设为 `.\<USER>`，或直接改成 Local System。
5. 目标机防火墙只放行 HOST_IP 到 TCP 4026；32 位进程再加 4025/4040。
6. Host 安装 Visual Studio IDE（C++ 或 .NET 工作负载），右键以管理员运行。
7. Host 打开 Debug → Attach to Process → Remote (Windows) → `<TARGET_IP>:4026`。
8. Host 点 Refresh，勾选显示所有用户进程，选择目标进程，Attach。

如果第 7 步连不上，直接跳到「故障排查表」，按报错关键词查。


> 目录：在支持大纲的 Markdown 阅读器（Typora、VS Code、Obsidian）中按标题自动生成。


# 1. 先选方案：5 条路线

远程调试不是只有一种做法。先判断你要调的是「进程」还是「内核」，再决定要不要装 Visual Studio。

| 方案 | 最适合 | 管理员/SYSTEM | 优点 | 主要限制 |
|---|---|---|---|---|
| A. msvsmon 服务 | 普通程序、Windows 服务、C++/C# | 可以，服务可用 LocalSystem | 图形化，断点/变量/调用栈最顺手 | 要装 VS IDE 和 Remote Tools |
| B. dbgsrv + WinDbg | 不想装 VS、习惯 WinDbg | 可以，管理员或 SYSTEM 启动 | 轻量，WinDbg 命令全可用 | 只能用户态；版本必须匹配 |
| C. KDNET | 驱动、内核、蓝屏 | 内核级 | 能断内核、看蓝屏现场 | 目标网卡必须支持；会整机停住 |
| D. PsExec + ProcDump | 只要崩溃/卡死 dump | 可以，-s 直接 SYSTEM | 最省事，不用交互式调试 | 事后分析，不能实时控制 |
| E. RDP | 只想进桌面操作 | 登录后本地管理员 | 零学习成本 | 目标必须是 Pro/Enterprise |

## 1.1 三条推荐路线

**路线 1（大多数人的选择）：msvsmon 服务。** 目标机装 Remote Tools，把远程调试器注册成 Windows 服务，host 用 Visual Studio 附加。适合调普通 exe、C++/C# 程序、Windows 服务，图形化最好用。

**路线 2（不想装 VS）：dbgsrv + WinDbg。** 目标机装 Debugging Tools for Windows，管理员或 SYSTEM 启动 dbgsrv，host 用 WinDbg `-premote` 连接。适合习惯命令行调试的人，只能调用户态。

**路线 3（驱动/蓝屏）：KDNET。** 目标机配置 KDNET，host 用 WinDbg `-k net` 连接。不要试图用 msvsmon 调内核，它做不到。

## 1.2 不要做的事

- 不要把 4026、5005、50000 端口映射到公网，也不要在路由器上做端口转发。
- 不要在目标机上长期运行 msvsmon 服务或 dbgsrv；调试完就停。
- 不要选 msvsmon 的 No Authentication 模式，除非目标机和 host 在完全隔离的实验网段。
- 不要在生产力机器上开 Driver Verifier 或 KDNET 调试内核；整机会被断住。
- 不要把 PsExec 的密码直接写在命令历史里；省略 -p，让它交互式提示。
- 不要在目标机用 Microsoft 账户 + 远程调试器；workgroup 下优先本地账号。




# 2. 环境检查

在动手之前，先确认网络、端口、权限、系统版本。很多「连不上」其实是端口没开或网络位置不对。

## 2.1 Host 侧检查

```powershell
# 当前身份和网络
whoami
Get-NetIPConfiguration | Where-Object { $_.IPv4DefaultGateway } |
  Select-Object InterfaceAlias, @{n="IPv4";e={$_.IPv4Address.IPAddress}}, @{n="Gateway";e={$_.IPv4DefaultGateway.NextHop}}

# 网络位置必须是 Private，Public 下很多入站规则不生效
Get-NetConnectionProfile
```

预期输出里能看到类似：

```text
InterfaceAlias IPv4         Gateway
-------------- ----         -------
WLAN           <HOST_IP>  <GATEWAY_IP>
```

如果 NetworkCategory 是 Public，改成专用（用实际接口名）：

```powershell
Set-NetConnectionProfile -InterfaceAlias "WLAN" -NetworkCategory Private
```

## 2.2 Target 侧检查

在目标机管理员 PowerShell 里：

```powershell
# 系统版本、架构
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber, OsArchitecture

# 当前用户是否管理员
whoami
whoami /groups | findstr "S-1-5-32-544"

# 网络和防火墙
Get-NetIPConfiguration
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
Get-NetConnectionProfile
```

## 2.3 从 Host 探测 Target

```powershell
# 先 ping
Test-Connection <TARGET_IP> -Count 2

# 再用端口探测，比 ping 更可靠
foreach ($p in 445, 3389, 5985, 4026, 5005, 50000) {
  $r = Test-NetConnection <TARGET_IP> -Port $p -WarningAction SilentlyContinue
  "{0,-6} {1}" -f $p, $r.TcpTestSucceeded
}
```

本机实测结果（2026-11-04）：

| 端口 | <TARGET_IP> | 含义 |
|---|---|---|
| 445 | 开 | SMB 可用，PsExec 有戏 |
| 3389 | 关 | 没开 RDP |
| 5985 | 关 | 没开 WinRM |
| 4026 | 关 | 远程调试器没启动 |
| 5005 | 关 | dbgsrv 没启动 |
| 50000 | 关 | KDNET 没配置 |

> **说明**　4026、5005、50000 现在关着是正常的。它们是你配置之后才会监听的端口，不是系统默认服务。

## 2.4 判断目标机是 Home 还是 Pro

```powershell
(Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion").EditionID
```

- Core / CoreCountrySpecific：Home，不能作为 RDP 服务端，没有完整 Hyper-V 管理组件
- Professional：Pro，可以开 RDP 和 Hyper-V
- Enterprise / Education：功能最全

Home 不影响 msvsmon、dbgsrv、KDNET 和 PsExec 这些方案。


# 3. 方案 A：msvsmon 服务方式（推荐）

适合：C++/C# 程序、Windows 服务、无源码 exe、需要图形化断点和调用栈。

原理：目标机运行 `msvsmon.exe`，注册成 Windows 服务并以 LocalSystem 或专用管理员运行；host 的 Visual Studio 通过 TCP 4026 连接，使用 Windows 身份验证。服务模式默认只允许管理员连接。

## 3.1 第 1 步：目标机建管理员调试账号

在目标机用管理员 PowerShell：

```powershell
# 会提示输入密码，不把密码留在命令历史
net user <USER> * /add
net localgroup Administrators <USER> /add
```

说明：

- 你 host 当前用户是 `<DOMAIN_USER>`。workgroup 下最省事的做法是：目标机也建本地用户 `<USER>`，密码和 host 的 `<USER>` 一样，并加入 Administrators。
- 也可以建专用账号 `dbg`，host 端用 `runas /user:.\dbg` 启动 VS。
- 如果目标机在域里，直接用域账号，并确保它属于目标机本地 Administrators。

检查：

```powershell
whoami
net localgroup Administrators
```

## 3.2 第 2 步：目标机安装 Remote Tools

下载与 host VS 版本匹配的 Remote Tools for Visual Studio：

- VS 2026：`https://aka.ms/vs/download/?cid=learn-onpage-download-cta#remote-tools-for-visual-studio-2026`
- VS 2022：`https://aka.ms/vs/download/?cid=learn-onpage-download-cta#remote-tools-for-visual-studio-2022`

要点：

- VS 2022 和 VS 2026 的远程工具可以互相兼容；更老的远程工具不能配更新的 VS。
- 目标机是 x64 就装 x64 远程工具。
- 远程工具安装目录通常类似：

```text
C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\Remote Debugger\x64
```

以实际安装路径为准。

## 3.3 第 3 步：把远程调试器注册成服务

在目标机管理员 PowerShell：

```powershell
$rd = "C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\Remote Debugger\x64"
& "$rd\rdbgwiz.exe"
```

向导里：

1. 选择 Run the Visual Studio Remote Debugger as a service。
2. 服务账户：
   - 调普通管理员进程：填 `.\<USER>` 和密码。
   - 调 SYSTEM 服务：在 `services.msc` 里把该服务的登录改为 Local System account。
3. 服务起不来时，检查该账户是否有 Log on as a service 权限：
   - `secpol.msc` → Local Policies → User Rights Assignment → Log on as a service
   - Windows Home 没有 `secpol.msc`，用本地管理员账户或 LocalSystem 规避。
4. 启动类型建议设为 Manual，调试时再启动，不要长期常开。

验证服务：

```powershell
Get-Service | Where-Object { $_.DisplayName -match "Remote Debugger" } |
  Format-List Name, DisplayName, Status, StartType
```

启动后再验证端口：

```powershell
Get-NetTCPConnection -LocalPort 4026 -State Listen
```

正常应该能看到 `msvsmon.exe` 在监听 4026。

## 3.4 第 4 步：身份验证和权限

如果用 `msvsmon.exe` 应用模式运行：

- 打开 Remote Debugger 窗口
- Tools → Options
- 身份验证选 Windows Authentication
- 不要选 No Authentication

权限：

- Tools → Permissions
- 把 host 用来连接的账号加进去，例如 `<USER>` 或 `<TARGET_NAME>\<USER>`
- 服务模式默认只允许管理员连接，所以目标机上的 `<USER>` 必须在 Administrators 组里

不想点 GUI 也可以命令行启动：

```powershell
& "$rd\msvsmon.exe" /allow <USER>@<TARGET_NAME> /port 4026 /nodiscovery
```

具体账号格式以 `msvsmon /?` 为准。

## 3.5 第 5 步：防火墙只放行 Host

目标机管理员 PowerShell：

```powershell
# 只允许 host <HOST_IP> 访问 4026
New-NetFirewallRule `
  -DisplayName "VS Remote Debugger 4026" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 4026 `
  -RemoteAddress <HOST_IP> `
  -Action Allow `
  -Profile Private

# 调 32 位进程时可能用到 4025
New-NetFirewallRule `
  -DisplayName "VS Remote Debugger 4025" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 4025 `
  -RemoteAddress <HOST_IP> `
  -Action Allow `
  -Profile Private
```

注意：

- 4025 用于 64 位远程调试器调 32 位进程。
- 某些版本服务模式调 32 位进程默认用 4040，具体看 Remote Debugger 窗口显示的端口。
- 规则用了 `-Profile Private`，目标机当前网络若是公用网络，规则不生效，先 `Get-NetConnectionProfile` 检查。
- 不要把 4026 开给整个网段，更不要开给 Any。如果 host IP 是 DHCP，至少限制在可信网段。

## 3.6 第 6 步：Host 安装 Visual Studio IDE

先检查 host 是否已有完整 IDE：

```powershell
& "@{env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" -all -products * -property displayName
```

如果只看到 Visual Studio Build Tools，说明没有 IDE，需要装：

- VS Community 2026 或 2022
- 工作负载：C++ 选 Desktop development with C++；C#/.NET 选 .NET desktop development

装好后，右键 Visual Studio → 以管理员身份运行。这一步很重要：目标进程是管理员进程时，host VS 自己不是管理员，会提示权限不足。

## 3.7 第 7 步：Host 连接 Target

先测端口：

```powershell
Test-NetConnection <TARGET_IP> -Port 4026
```

应该看到 `TcpTestSucceeded : True`。

然后：

1. 以管理员身份运行 Visual Studio。
2. Debug → Attach to Process，快捷键 `Ctrl+Alt+P`。
3. Connection type 选 Remote (Windows)。
4. Connection target 填 `<TARGET_IP>:4026` 或 `<TARGET_NAME>:4026`。
5. 点 Refresh。
6. 勾选 Show processes from all users。
7. 找到目标进程，点 Attach。

如果提示登录失败：

```powershell
# 先建立 IPC 凭据，再重试 VS
net use \\<TARGET_IP>\ipc$ /user:<TARGET_IP>\<USER>
```

也可以直接在 VS 连接时输入 `<TARGET_IP>\<USER>`。域环境用 `DOMAIN\user`，不需要 `net use`。

## 3.8 第 8 步：符号和源码

Host VS 里设置：

```text
Tools → Options → Debugging → Symbols
```

- 勾选 Microsoft Symbol Servers
- 缓存目录填 `<SYMBOL_PATH>`

自己的程序：

- 最稳的方式：在 host 上编译，把 exe + pdb 一起部署到目标机，host 保留同一份 PDB。
- 如果 PDB 只在目标机，复制回 host 对应路径，或放到 host 能访问的共享目录。
- C++ 用 Debug 配置，不要用优化过的 Release 去打断点。
- 断点不命中时，先检查 PDB 是否和 exe 完全匹配、代码类型是否选对、是否开了 Just My Code。


# 4. 方案 B：dbgsrv + WinDbg（不装 VS）

适合：不想装完整 Visual Studio，或习惯 WinDbg。限制：dbgsrv 只能调用户态，不能调内核/驱动。

## 4.1 Target 安装 Debugging Tools for Windows

目标机也需要 Debugging Tools。两条路：

- 打开 Windows SDK 安装器，只勾选 Debugging Tools for Windows。
- 或安装 WDK/SDK 时带上该组件。

默认路径：

```text
C:\Program Files (x86)\Windows Kits\10\Debuggers\x64
```

确认有 `dbgsrv.exe`：

```powershell
Test-Path "C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\dbgsrv.exe"
```

## 4.2 Target 启动 dbgsrv

管理员命令提示符：

```powershell
cd "C:\Program Files (x86)\Windows Kits\10\Debuggers\x64"
.\dbgsrv.exe -t tcp:port=5005,password=ChangeMe_123
```

防火墙只放行 host：

```powershell
New-NetFirewallRule `
  -DisplayName "dbgsrv 5005" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 5005 `
  -RemoteAddress <HOST_IP> `
  -Action Allow `
  -Profile Private
```

要调 SYSTEM 进程，可用 PsExec 以 SYSTEM 启动 dbgsrv：

```powershell
.\PsExec.exe -s -d \\<TARGET_IP> `
  -u <TARGET_IP>\<USER> `
  "C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\dbgsrv.exe" `
  -t tcp:port=5005,password=ChangeMe_123
```

省略 `-p`，让 PsExec 交互式提示密码，避免密码留在命令历史里。

## 4.3 Host 连接

先在目标机查目标进程 PID：

```powershell
Get-Process | Where-Object { $_.ProcessName -like "*MyApp*" } |
  Select-Object Id, ProcessName, Path
```

Host 上：

```powershell
windbg -premote tcp:server=<TARGET_IP>,port=5005,password=ChangeMe_123 -p 1234
```

如果让 WinDbg 直接启动目标程序：

```powershell
windbg -premote tcp:server=<TARGET_IP>,port=5005,password=ChangeMe_123 `
  -g -G "C:\Path\MyApp.exe"
```

注意：

- Host 和目标的 Debugging Tools 版本要一致。
- TCP 密码不加密，只适合可信局域网。更安全的是 npipe、spipe 或 ssl。
- dbgsrv 会一直运行，调试结束记得杀掉：

```powershell
taskkill /IM dbgsrv.exe /F
```

- 目标机 445 开着时，也可用命名管道：
  - 目标：`dbgsrv -t npipe:pipe=RemoteDbg,password=...`
  - Host：`net use \\<TARGET_IP>\ipc$ /user:<TARGET_IP>\<USER>`
  - Host：`windbg -premote npipe:server=<TARGET_IP>,pipe=RemoteDbg,password=... -p 1234`


# 5. 方案 C：KDNET 内核调试（驱动/蓝屏）

适合：驱动、内核、蓝屏、需要 !process、内核栈、断在驱动里。这不是 msvsmon 能做的；必须用 KDNET / USB3 / 串口，让 target 整个系统停下来。

## 5.1 先检查目标网卡

把 host 上的两个文件复制到目标机 C:\KDNET：

```text
C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\kdnet.exe
C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\VerifiedNICList.xml
```

目标机管理员命令提示符：

```powershell
cd C:\KDNET
.\kdnet.exe
```

输出里列出支持的网卡和 busparams，说明可用。没有你的网卡就换 USB3 调试线、串口，或改用虚拟机。

## 5.2 Target 配置 KDNET

```powershell
.\kdnet.exe <HOST_IP> 50000
```

它会输出类似：

```text
Key=xxxxx.xxxxx.xxxxx.xxxxx
To debug this vm, run:
windbg -k net:port=50000,key=xxxxx.xxxxx.xxxxx.xxxxx
```

记下 key，重启目标机：

```powershell
shutdown /r /t 0
```

手动配置的等价命令：

```powershell
bcdedit /debug on
bcdedit /dbgsettings net hostip:<HOST_IP> port:50000 key:<key>
```

物理机 PCI/PCIe 网卡通常还要指定 busparams：

```powershell
bcdedit /set "{dbgsettings}" busparams b.d.f
```

b、d、f 从设备管理器网卡属性的位置里看。

## 5.3 Host 连接

```powershell
windbg -k net:port=50000,key=xxxxx.xxxxx.xxxxx.xxxxx
```

需要早期断住就加 -d：

```powershell
windbg -k -d net:port=50000,key=xxxxx.xxxxx.xxxxx.xxxxx
```

注意：

- Host 用什么网卡都行，Wi-Fi 也可以。
- Target 必须用受支持的以太网卡，这是硬限制。
- 改 BCD 前可能需要临时关闭 Secure Boot / BitLocker，调试完恢复。
- 目标机被断住时整个系统会停住，不要在生产台式机上做。
- Windows Home 也能配 KDNET，内核调试不看 Hyper-V 版本。
- 第一次连接时，host 防火墙要允许 WinDbg engine process (TCP)，弹窗里域/专用/公用都勾上。

## 5.4 常用内核调试命令

```text
!analyze -v
lm
!process 0 0
!thread
k
!vm
!memusage
```

蓝屏 dump 先跑 !analyze -v，再看 bugcheck code 和调用栈，不要只看驱动文件名。


# 6. 方案 D：PsExec + ProcDump（只要 dump）

如果只是想知道程序为什么崩、为什么卡死，不一定要交互式远程调试。直接在目标机以 SYSTEM 抓 dump，拷回 host 分析。

## 6.1 下载工具

Host 上：

- PsTools：`https://learn.microsoft.com/en-us/sysinternals/downloads/psexec`
- ProcDump：`https://learn.microsoft.com/en-us/sysinternals/downloads/procdump`

你本机已经有 ProcDump v12.02，可以直接用。

## 6.2 远程抓 dump

```powershell
.\PsExec.exe -s -d \\<TARGET_IP> `
  -u <TARGET_IP>\<USER> `
  -c .\procdump.exe `
  -accepteula -ma -e -h MyApp.exe C:\dumps
```

参数含义：

- -s：目标机上以 SYSTEM 运行
- -d：不等待进程结束
- -c：把 procdump.exe 复制到目标机再执行
- -ma：full dump
- -e：未处理异常时抓
- -h：窗口卡死时抓
- C:\dumps：目标机上的 dump 目录

抓完拷回 host：

```powershell
Copy-Item "\\<TARGET_IP>\C$\dumps\*.dmp" <DUMP_DIR>\
```

## 6.3 本地分析

```powershell
windbg -z <DUMP_DIR>\MyApp_20261104_120000.dmp
```

进入 WinDbg 后：

```text
!analyze -v
.ecxr
k
lm
~* k
```

## 6.4 常见失败

如果 PsExec 提示 Access Denied：

```powershell
# 目标机管理员 PowerShell：允许本地管理员远程访问管理员共享
New-ItemProperty `
  "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name LocalAccountTokenFilterPolicy `
  -Value 1 -PropertyType DWord -Force
```

如果还是登录失败：

```powershell
# 0 = Classic，本地用户以自己身份认证
Set-ItemProperty `
  "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" `
  -Name ForceGuest -Value 0 -Type DWord
```

改完重启或重新建立连接。这两个设置会降低目标机的网络安全级别，只在可信局域网临时用，调试完恢复原值。

## 6.5 WER 自动抓崩溃 dump（可选）

目标机管理员 PowerShell：

```powershell
$k = "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps"
New-Item $k -Force | Out-Null
New-ItemProperty $k -Name DumpFolder -PropertyType ExpandString -Value "<DUMP_DIR>" -Force
New-ItemProperty $k -Name DumpType   -PropertyType DWord       -Value 2          -Force
New-ItemProperty $k -Name DumpCount  -PropertyType DWord       -Value 10         -Force
```

DumpType 取值：1 为 mini，2 为 full。只想对某个程序生效，在 LocalDumps 下建子键，例如 `LocalDumps\MyApp.exe`。


# 7. 方案 E：RDP / WinRM / SMB 辅助手段

这些不是调试器，但能帮你把命令送过去、把文件拷回来。

## 7.1 RDP：目标必须是 Pro/Enterprise

```powershell
# Host
mstsc /v:<TARGET_IP>
```

登录后在目标机本地装 WinDbg / Visual Studio，以管理员身份本地调试。

限制：

- Windows 11 Home 不能作为 RDP 服务端。
- 目标机需要开启远程桌面：

```powershell
# 目标机管理员 PowerShell
Set-ItemProperty `
  "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" `
  -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

- 目标机账户必须设了密码；空密码账户默认不能远程登录。
- 建议只允许局域网，不要把 3389 映射到公网。

## 7.2 WinRM / PowerShell Remoting

适合远程执行命令、启动服务、拷文件，不适合断点调试。

目标机管理员 PowerShell：

```powershell
Enable-PSRemoting -Force
```

Host：

```powershell
# workgroup 下需要把目标加入 TrustedHosts
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "<TARGET_IP>" -Concatenate

# 交互式会话
Enter-PSSession -ComputerName <TARGET_IP> -Credential <TARGET_IP>\<USER>
```

或执行单条命令：

```powershell
Invoke-Command -ComputerName <TARGET_IP> -Credential <TARGET_IP>\<USER> -ScriptBlock {
  Get-Service | Where-Object { $_.DisplayName -match "Remote Debugger" }
}
```

注意：

- 需要 5985（HTTP）或 5986（HTTPS）端口。
- TrustedHosts 会降低客户端校验强度，只在可信网段用。
- 域环境下不需要 TrustedHosts，用域账号即可。

## 7.3 SMB / 管理员共享

你实测 <TARGET_IP> 的 445 是开的，说明可以用管理员共享拷文件、建 IPC 凭据。

```powershell
# 建立凭据
net use \\<TARGET_IP>\ipc$ /user:<TARGET_IP>\<USER>

# 拷文件到目标机的 C:\
Copy-Item .\procdump.exe \\<TARGET_IP>\C$\Tools\

# 从目标机拷 dump 回来
Copy-Item "\\<TARGET_IP>\C$\dumps\*.dmp" <DUMP_DIR>\
```

限制：

- 需要目标机本地管理员，且没有禁用管理员共享。
- workgroup 下需要目标机本地账号，Microsoft 账户通常不行。
- 如果报 Access Denied，检查第 6.4 节的两个注册表项。


# 8. Workgroup 与权限的特殊处理

两台机器不在域里时，登录失败是最常见的问题。这一章把根因和修法集中讲清楚。

## 8.1 账号不一致

Workgroup 下，host 的 `<DOMAIN_USER>` 在目标机上没有意义。三种解法：

- 目标机建一个同名同密码的本地管理员 `<USER>`。这是最简单的方式。
- 建专用账号，host 用 `runas /user:.\dbg` 启动 VS。
- 先建立 IPC 凭据：`net use \\<TARGET_IP>\ipc$ /user:<TARGET_IP>\<USER>`。

## 8.2 ForceGuest 默认是 Guest only

Microsoft 文档明确提到：workgroup 远程登录失败，常见原因是目标机默认设置为 Guest only，本地用户以 Guest 身份认证。

修复：

```powershell
Set-ItemProperty `
  "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" `
  -Name ForceGuest -Value 0 -Type DWord
```

Windows Home 没有 `secpol.msc`，只能用注册表。改完重启或注销。

等价的图形路径（Pro 及以上）：

```text
secpol.msc → Local Policies → Security Options
→ Network access: Sharing and security model for local accounts
→ Classic - local users authenticate as themselves
```

## 8.3 管理员权限不够

在目标机管理员 PowerShell 检查：

```powershell
whoami /priv | findstr SeDebugPrivilege
```

如果当前进程没有 SeDebugPrivilege：

- 确认账号在 Administrators 组。
- 用「以管理员身份运行」启动 msvsmon / VS / dbgsrv。
- 要调 SYSTEM 服务，最稳的是让 msvsmon 服务以 LocalSystem 运行，或用 PsExec `-s` 启动 dbgsrv。

## 8.4 受保护进程

如果目标进程是 PPL（Protected Process Light）或受保护的系统进程，普通管理员调试器也附加不上。需要在目标机禁用该保护，或者改用内核调试。不要为了调试随便关系统安全功能。

## 8.5 防火墙网络位置是公用

```powershell
Get-NetConnectionProfile
```

公用网络下很多入站规则不生效。把有线网卡设为专用：

```powershell
Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private
```

接口名可能是「以太网」，按 `Get-NetConnectionProfile` 的输出改。

## 8.6 Microsoft 账户

目标机用 Microsoft 账户登录时，远程 SMB/调试器认证经常出问题。调试机建议建一个纯本地管理员账号，不要用 Microsoft 账户。


# 9. 符号、源码与调试质量

## 9.1 WinDbg 符号

WinDbg 命令窗口：

```text
.symfix <SYMBOL_PATH>
.reload
```

或设置用户环境变量：

```powershell
[Environment]::SetEnvironmentVariable(
  "_NT_SYMBOL_PATH",
  "srv*<SYMBOL_PATH>*https://msdl.microsoft.com/download/symbols",
  "User"
)
```

自己的程序有 PDB：

```text
.sympath+ D:\你的项目\bin\Debug
.reload
```

没有符号，WinDbg 只能看到地址，`!analyze -v` 的价值会大打折扣。

## 9.2 Visual Studio 符号

```text
Tools → Options → Debugging → Symbols
→ 勾选 Microsoft Symbol Servers
→ 缓存目录填 <SYMBOL_PATH>
```

## 9.3 源码匹配

- exe 和 pdb 必须来自同一次编译。
- C++ 用 Debug 配置；Release 优化后断点位置会漂移。
- 远程调试时，host 上要有源码，或配置源码路径映射。
- 如果 PDB 在目标机，复制回 host 的同一相对路径，或设置符号路径指向共享目录。

## 9.4 dump 分析命令

用户态 dump：

```text
!analyze -v
.ecxr
k
lm
~* k
```

内核 dump：

```text
!analyze -v
lm
!process 0 0
!thread
!vm
!memusage
```

## 9.5 .NET 程序

如果是 .NET Core / .NET 5+，`dotnet-dump` 往往比 WinDbg 更直接：

```powershell
dotnet tool install -g dotnet-dump
dotnet-dump collect -p 1234 -o <DUMP_DIR>\app.dmp
dotnet-dump analyze <DUMP_DIR>\app.dmp
```

进入分析器后：

```text
clrstack
pe
dumpheap -stat
syncblk
```

注意：dotnet-dump 主要针对 .NET Core/.NET 5+；.NET Framework 还是用 ProcDump + WinDbg + SOS。


# 10. 故障排查表

按报错关键词查。

| 现象 | 最可能原因 | 处理 |
|---|---|---|
| 端口 4026 连不上 | 服务没启动 / 防火墙 / 网络位置为公用 | 目标机 Get-Service 查 Remote Debugger；Get-NetTCPConnection -LocalPort 4026；检查 -Profile Private 和 Get-NetConnectionProfile |
| 端口通但 VS 报登录失败 | workgroup 账号不匹配 / ForceGuest | 目标机建同名同密码本地管理员；设置 ForceGuest=0；先 net use \\IP\ipc$ /user:IP\<USER> |
| MSVSMON.EXE does not appear to be running | msvsmon 没运行或版本不匹配 | 启动远程调试器服务；确认 host VS 与远程工具版本兼容 |
| insufficient privileges to debug this process | 调试器不是管理员 / 目标进程更高权限 | 以管理员身份运行 VS 或 msvsmon；服务改用 LocalSystem |
| You do not have permission to inspect the process identity | Terminal Services 被禁用 / 权限不足 | 检查 RDP 相关服务；用管理员运行；确认 SeDebugPrivilege |
| RPC requires authentication | RPC 策略限制 | 检查 HKLM\Software\Policies\Microsoft\Windows NT\RPC\RestrictRemoteClients；或改用更安全的认证 |
| Remote machine does not appear | 跨子网 / msvsmon 没跑 / 防火墙 | 手动填 IP:4026；启动 msvsmon；放行防火墙 |
| dbgsrv 连上但附加失败 | 版本不匹配 / 权限不足 | host 和目标用同一版 Debugging Tools；用 -s 以 SYSTEM 启动 dbgsrv |
| KDNET 一直 Waiting to reconnect | 网卡不支持 / key 错 / 防火墙 | 目标机 kdnet.exe 检查网卡；确认 key 和端口；放行 WinDbg TCP |
| KDNET 连接后目标立即蓝屏 | 驱动问题 / 调试设置错误 | 用 -d 早期断住；检查 bcdedit /dbgsettings；临时关 Driver Verifier |
| PsExec Access Denied | 本地账户令牌过滤 / 共享关闭 | 设置 LocalAccountTokenFilterPolicy=1；确认 445 和 ADMIN$；用本地管理员账号 |
| PsExec 登录失败 | ForceGuest / 账号不对 | ForceGuest=0；用 目标机名\账号 格式；先 net use |
| 断点不命中 | PDB 不匹配 / 代码优化 / 代码类型错误 | 重新编译并同步 PDB；用 Debug 配置；检查 Just My Code 和代码类型 |
| 符号加载失败 | 网络 / TLS / 缓存权限 | .symfix <SYMBOL_PATH>；!sym noisy；确认能访问 msdl.microsoft.com，TLS 1.2+ |

## 10.1 通用排查顺序

1. 先 ping，再测端口。ping 通不代表端口通。
2. 端口不通，先看目标机服务是否监听：`Get-NetTCPConnection -State Listen`。
3. 服务在监听但连不上，看防火墙和网络位置。
4. 端口通但认证失败，看账号、ForceGuest、IPC 凭据。
5. 认证通过但附加失败，看权限、位数、版本、PDB。
6. 附加成功但断点不命中，看符号和编译配置。

## 10.2 抓取诊断信息

目标机：

```powershell
# 服务状态
Get-Service | Where-Object { $_.DisplayName -match "Remote Debugger|dbgsrv" } |
  Format-List Name, DisplayName, Status, StartType

# 监听端口
Get-NetTCPConnection -State Listen |
  Where-Object { $_.LocalPort -in 4026, 4025, 4040, 5005, 50000 } |
  Select-Object LocalAddress, LocalPort, OwningProcess

# 防火墙规则
Get-NetFirewallRule -DisplayName "*Debug*" |
  Select-Object DisplayName, Enabled, Direction, Action

# 网络位置
Get-NetConnectionProfile

# 账号和组
whoami
net localgroup Administrators

# 相关注册表
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" -Name ForceGuest
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -Name LocalAccountTokenFilterPolicy
```

Host：

```powershell
Test-NetConnection <TARGET_IP> -Port 4026
Test-NetConnection <TARGET_IP> -Port 5005
Test-NetConnection <TARGET_IP> -Port 50000
```


# 11. 安全清理清单

调试结束后，在目标机逐项执行。

## 11.1 停止服务

```powershell
Get-Service | Where-Object { $_.DisplayName -match "Remote Debugger" }

# 找到实际服务名后
Stop-Service -Name "<服务名>"
Set-Service -Name "<服务名>" -StartupType Manual
```

## 11.2 关闭 dbgsrv

```powershell
taskkill /IM dbgsrv.exe /F
```

## 11.3 删除防火墙规则

```powershell
Remove-NetFirewallRule -DisplayName "VS Remote Debugger 4026" -ErrorAction SilentlyContinue
Remove-NetFirewallRule -DisplayName "VS Remote Debugger 4025" -ErrorAction SilentlyContinue
Remove-NetFirewallRule -DisplayName "dbgsrv 5005" -ErrorAction SilentlyContinue
```

## 11.4 删除临时账号

```powershell
net user <USER> /delete
```

如果这个账号是你日常在用的，跳过。

## 11.5 恢复注册表原值

先确认你改之前是什么值，再决定删还是改：

```powershell
# LocalAccountTokenFilterPolicy：删除即恢复默认
Remove-ItemProperty `
  "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name LocalAccountTokenFilterPolicy -ErrorAction SilentlyContinue

# ForceGuest：默认值通常是 1，恢复前先记录原值
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" -Name ForceGuest
```

## 11.6 关闭内核调试

```powershell
bcdedit /debug off
```

然后重启，恢复 Secure Boot / BitLocker。

## 11.7 清理 IPC 连接

```powershell
net use \\<TARGET_IP>\ipc$ /delete
```

## 11.8 检查清单

- 远程调试服务已停止，启动类型为 Manual 或 Disabled
- dbgsrv 进程已结束
- 防火墙规则已删除，或至少只对可信 IP 开放
- 临时调试账号已删除
- LocalAccountTokenFilterPolicy / ForceGuest 已恢复
- bcdedit /debug off 已执行并重启
- Secure Boot / BitLocker 已恢复
- 调试产生的 dump、日志、trace 已归档或删除
- 记录本次使用的账号、端口、key，便于审计


# 12. 命令速查表

## 12.1 网络与端口

```powershell
ipconfig
Test-Connection <TARGET_IP> -Count 2
Test-NetConnection <TARGET_IP> -Port 4026
Get-NetTCPConnection -State Listen | Where-Object LocalPort -in 4026,5005,50000
Get-NetConnectionProfile
Get-NetFirewallProfile
```

## 12.2 账号与权限

```powershell
whoami
whoami /priv
whoami /groups
net user <USER> * /add
net localgroup Administrators <USER> /add
net localgroup Administrators
net user <USER> /delete
runas /user:.\<USER> cmd
```

## 12.3 服务

```powershell
Get-Service | Where-Object { $_.DisplayName -match "Remote Debugger" }
Start-Service -Name "<服务名>"
Stop-Service -Name "<服务名>"
Set-Service -Name "<服务名>" -StartupType Manual
Get-NetTCPConnection -LocalPort 4026 -State Listen
```

## 12.4 防火墙

```powershell
New-NetFirewallRule `
  -DisplayName "VS Remote Debugger 4026" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 4026 `
  -RemoteAddress <HOST_IP> `
  -Action Allow `
  -Profile Private
Remove-NetFirewallRule -DisplayName "VS Remote Debugger 4026"
Get-NetFirewallRule -DisplayName "*Debug*"
```

## 12.5 WinDbg

```text
.symfix <SYMBOL_PATH>
.reload
!analyze -v
.ecxr
k
lm
~* k
!process 0 0
!thread
```

## 12.6 远程调试连接串

```text
# msvsmon：在 VS Attach to Process 里填
<TARGET_IP>:4026

# dbgsrv
windbg -premote tcp:server=<TARGET_IP>,port=5005,password=ChangeMe_123 -p 1234

# KDNET
windbg -k net:port=50000,key=xxxxx.xxxxx.xxxxx.xxxxx

# 内核 dump
windbg -z C:\Windows\MEMORY.DMP
```

## 12.7 ProcDump 常用参数

```text
-ma      full dump
-mm      mini dump
-mt      triage dump
-e       未处理异常
-e 1     第一次机会异常
-h       窗口卡死
-c 80    CPU 超过 80%
-s 5     持续 5 秒
-n 3     最多抓 3 个
-o       覆盖已有文件
```

## 12.8 PsExec 常用参数

```text
-s       以 SYSTEM 运行
-d       不等待
-c       复制程序到目标机
-i       交互式，指定会话
-u       用户名
-p       密码（建议省略，交互输入）
-h       提升令牌
-accepteula
```


# 13. 场景剧本

这一章给三种最常见的场景，按顺序执行即可。

## 13.1 场景一：目标机是 Windows 11 Pro，要调一个 C++ 程序

1. 目标机建本地管理员 `<USER>`，密码与 host 一致。
2. 目标机装 Remote Tools for Visual Studio，运行 rdbgwiz.exe 注册为服务，登录账户 `.\<USER>`。
3. 目标机防火墙放行 <HOST_IP> 到 4026 和 4025。
4. Host 装 Visual Studio，C++ 工作负载，以管理员运行。
5. Host 执行 `Test-NetConnection <TARGET_IP> -Port 4026`，确认 True。
6. VS → Attach to Process → Remote (Windows) → <TARGET_IP>:4026 → Refresh。
7. 勾选显示所有用户进程，找到目标 exe，Attach。
8. 如果断点不命中，检查 PDB 是否与目标机 exe 同一次编译。

## 13.2 场景二：目标机是 Windows 11 Home，要调一个 Windows 服务

1. 目标机建本地管理员 `<USER>`。
2. 目标机装 Remote Tools，rdbgwiz.exe 注册为服务。
3. 服务登录账户改成 Local System account，这样能附加 SYSTEM 服务。
4. 目标机防火墙放行 host IP 到 4026。
5. Host 装 VS，以管理员运行。
6. Attach to Process，勾选显示所有用户进程，选择服务进程，Attach。
7. 如果服务没有界面，可以用 Debug → Attach to Process 后设置断点，再在目标机重启服务触发。

## 13.3 场景三：目标机蓝屏，要分析原因

1. 目标机确认 dump 设置：

```powershell
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" |
  Select-Object CrashDumpEnabled, DumpFile, MinidumpDir
```

2. 蓝屏后把 `C:\Windows\MEMORY.DMP` 或 `C:\Windows\Minidump\*.dmp` 拷到 host。
3. Host 上：

```powershell
windbg -z <DUMP_DIR>\MEMORY.DMP
```

4. 执行：

```text
!analyze -v
lm
!process 0 0
```

5. 看 bugcheck code、疑似驱动、调用栈；不要只看驱动文件名，结合时间戳和版本判断。

## 13.4 场景四：只要抓一个偶发崩溃

1. Host 用 PsExec 在目标机以 SYSTEM 启动 ProcDump：

```powershell
.\PsExec.exe -s -d \\<TARGET_IP> -u <TARGET_IP>\<USER> `
  -c .\procdump.exe -accepteula -ma -e MyApp.exe C:\dumps
```

2. 等程序崩溃，dump 出现在目标机 `C:\dumps`。
3. 拷回 host：

```powershell
Copy-Item "\\<TARGET_IP>\C$\dumps\*.dmp" <DUMP_DIR>\
```

4. 用 WinDbg 打开，执行 `!analyze -v`。

## 13.5 场景五：驱动蓝屏，需要断在驱动里

1. 目标机 `kdnet.exe` 检查网卡是否支持。
2. 支持则 `kdnet.exe <HOST_IP> 50000`，记下 key。
3. 重启目标机。
4. Host `windbg -k net:port=50000,key=...`。
5. 连接后 `lm` 确认驱动加载，`bu 驱动名!函数名` 下断点。
6. 触发驱动路径，断住后 `k` 看栈，`!analyze -v` 看蓝屏信息。
7. 不支持 KDNET 就换 USB3 调试线，或用虚拟机 + 串口管道。


# 14. 官方资料与下载

## 14.1 Visual Studio 远程调试

- Remote debugging：https://learn.microsoft.com/en-us/visualstudio/debugger/remote-debugging
- Attach to Process：https://learn.microsoft.com/en-us/visualstudio/debugger/attach-to-running-processes-with-the-visual-studio-debugger
- Remote Debugger Port Assignments：https://learn.microsoft.com/en-us/visualstudio/debugger/remote-debugger-port-assignments
- Configure Windows Firewall：https://learn.microsoft.com/en-us/visualstudio/debugger/configure-the-windows-firewall-for-remote-debugging
- Remote Debugging Errors and Troubleshooting：https://learn.microsoft.com/en-us/visualstudio/debugger/remote-debugging-errors-and-troubleshooting
- Workgroup Remote Logon Failure：https://learn.microsoft.com/en-us/visualstudio/debugger/error-workgroup-remote-logon-failure
- Remote machine does not appear：https://learn.microsoft.com/en-us/visualstudio/debugger/error-remote-machine-does-not-appear-in-a-remote-connections-dialog
- Remote tools 下载：https://aka.ms/vs/download/?cid=learn-onpage-download-cta#remote-tools-for-visual-studio-2026

## 14.2 WinDbg / Debugging Tools

- Install WinDbg：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/
- Debugging Tools for Windows：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/debugger-download-tools
- Get started with Windows debugging：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/getting-started-with-windows-debugging
- Get started with WinDbg user mode：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/getting-started-with-windbg
- Debugging environments：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/debuggers-in-the-debugging-tools-for-windows-package
- Process servers：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/process-servers--user-mode-
- Activating a process server：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/activating-a-process-server
- Activating a smart client：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/activating-a-smart-client
- Remote debugging with WinDbg：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/remote-debugging-using-windbg
- Security during remote debugging：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/security-during-remote-debugging
- Microsoft public symbols：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/microsoft-public-symbols

## 14.3 内核调试

- KDNET automatic：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/setting-up-a-network-debugging-connection-automatically
- KDNET manual：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/setting-up-a-network-debugging-connection
- VM network debugging with KDNET：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/setting-up-network-debugging-of-a-virtual-machine-host
- VM COM port debugging：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/attaching-to-a-virtual-machine--kernel-mode-
- Serial cable debugging：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/setting-up-a-null-modem-cable-connection
- USB 3.0 debugging：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/setting-up-a-usb-3-0-debug-cable-connection
- KDNET USB：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/setting-up-a-kdnet-usb-connection
- Supported Ethernet NICs：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/supported-ethernet-nics-for-network-kernel-debugging-in-windows-11
- Local kernel debugging：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/performing-local-kernel-debugging
- Analyze kernel dump：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/analyzing-a-kernel-mode-dump-file-with-windbg

## 14.4 Dump 与诊断

- ProcDump：https://learn.microsoft.com/en-us/sysinternals/downloads/procdump
- LiveKD：https://learn.microsoft.com/en-us/sysinternals/downloads/livekd
- PsExec：https://learn.microsoft.com/en-us/sysinternals/downloads/psexec
- Collecting user-mode dumps：https://learn.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps
- Task Manager live dump：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/task-manager-live-dump
- TTD overview：https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/time-travel-debugging-overview

## 14.5 系统

- Hyper-V overview：https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/overview
- WSL FAQ：https://learn.microsoft.com/en-us/windows/wsl/faq
- Windows Sandbox：https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/
- WinRM configuration：https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management
- PowerShell remoting：https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/running-remote-commands
- PSRemoting requirements：https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_remote_requirements

## 14.6 版本说明

本手册写作时的版本参考：

- WinDbg：1.2610.1001.0
- ProcDump：12.02
- Windows 11：26200.9457
- 本机 SDK：10.1.26100.8249

版本会变，命令和路径以实际安装为准。


# 附录 A：环境信息记录模板

> 发布说明：原个人机器与局域网实测记录已脱敏，使用时请按自身环境填写下表。

## A.1 本机（Host）

| 项目 | 示例 / 占位符 |
|---|---|
| 主机名 | `<HOST_NAME>` |
| 用户 | `<DOMAIN_USER>` |
| 系统 | Windows 11 / 10 x64 |
| IP | `<HOST_IP>` |
| 网关 | `<GATEWAY_IP>` |
| WinDbg | 已安装 / 未安装 |
| Windows SDK | `<SDK_VERSION>` |
| Visual Studio | `<VS_VERSION>` |
| ProcDump | `<PROCDUMP_VERSION>` |

## A.2 候选目标（Target）

| 项目 | 示例 / 占位符 |
|---|---|
| 主机名 | `<TARGET_NAME>` |
| IP | `<TARGET_IP>` |
| ping | 通 / 不通 |
| 445 / 3389 / 5985 / 4026 / 5005 / 50000 | 按实际探测结果填写 |

## A.3 部署前检查清单

- 确认目标机 IP 与主机名
- 确认目标机 Windows 版本（Home / Pro）及管理员账号
- 明确调试对象（普通 exe / Windows 服务 / 驱动或蓝屏）
- 确认防火墙策略仅对 `<HOST_IP>` 放行调试端口


# 附录 B：关键概念

## B.1 host / target

- host：运行调试器、看代码的那台电脑。
- target：被调试的 Windows，可以是物理机、虚拟机、另一台台式机。

## B.2 user mode / kernel mode

- 用户态：普通程序、服务（大部分）、C++/C# 应用。
- 内核态：驱动、内核模块、蓝屏。

用户态调试可以用 msvsmon 或 dbgsrv；内核态必须用 KDNET / USB3 / 串口。

## B.3 PDB

程序数据库文件，包含函数名、变量名、行号。没有 PDB，调试器只能显示地址。

## B.4 dump

进程或内核在某一时刻的内存快照。用户态 dump 用 ProcDump / 任务管理器 / WER 抓；内核 dump 在蓝屏时由系统生成。

## B.5 KDNET

Windows 内核调试的网络传输方式。target 必须用受支持的以太网卡。

## B.6 msvsmon

Visual Studio 远程调试器。可以应用模式或服务模式运行。服务模式默认只允许管理员连接。

## B.7 dbgsrv

Debugging Tools for Windows 自带的进程服务器，只能用户态调试。

## B.8 SYSTEM

Windows 最高权限本地账户。用 PsExec `-s` 或让服务以 LocalSystem 运行，可以调试 SYSTEM 进程。

## B.9 Secure Boot / BitLocker

内核调试改变 BCD 前可能需要临时关闭。调试完恢复。
