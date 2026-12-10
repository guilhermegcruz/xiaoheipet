# 小黑桌宠：AI 安装清单

先检查，再按用户请求安装，最后通过实际文件、卸载项和进程验证结果。

- 用户未指定安装位置时，在剩余空间不低于 2.6 GB 的非 C 盘本地固定磁盘中，选择剩余空间最大者，安装到 `<盘符>:\xiaoheipet`。
- 没有符合条件的非 C 盘时，先询问用户是否安装到 `%LOCALAPPDATA%\Programs\xiaoheipet`；未经同意不要使用 C 盘。
- 非必要不暂停或要求重复确认；仅 C 盘安装、安全提示、提权及其他高风险操作需要用户决定。
- 只使用官网、实时版本清单及官网给出的免费下载渠道；不提权，不关闭 SmartScreen、Gatekeeper 或杀毒软件。
- 版本、文件名和字节数以 `releases.json` 为准。不执行一键脚本；静默安装失败就改用图形向导。
- 不分发或二次打包软件，不冒充官方，不用于商业盈利；详见[版权声明](NOTICE.md)。

## To-do List

- [ ] **1. 检查系统、已有安装和磁盘**
  - Windows 仅支持 64 位 Win10 / 11；macOS 检查 `/Applications`；其他系统停止。
  - 已安装则报告版本和路径，不重复安装。
  - Windows 排除 C 盘、U 盘、网络盘和光驱，按剩余空间从大到小选择符合条件的固定磁盘。

  ```powershell
  Get-CimInstance Win32_OperatingSystem | Select-Object Caption, BuildNumber
  [Environment]::Is64BitOperatingSystem
  $targetDisk = Get-CimInstance Win32_LogicalDisk -Filter 'DriveType=3' |
    Where-Object { $_.DeviceID -ne 'C:' -and $_.FreeSpace -ge 2.6GB } |
    Sort-Object FreeSpace -Descending | Select-Object -First 1
  ```

- [ ] **2. 获取实时版本和官方下载地址**

  ```powershell
  $rel = Invoke-RestMethod 'https://xiaoheipet.com/releases.json'
  $rel.win | Select-Object version, file, bytes, url
  ```

  macOS 改查 `$rel.mac`。下载失效或返回 HTML 时，改用官网备用入口；详见[技术参考](docs/REFERENCE.md)。

- [ ] **3. 汇报检查结果**
  - 列出系统、已有安装、实时版本、下载来源、目标目录和剩余空间。
  - 有符合条件的非 C 盘时继续执行；需要使用 C 盘或出现风险提示时，暂停并询问用户。

- [ ] **4. 下载并校验**

  ```powershell
  $dst = Join-Path $env:TEMP $rel.win.file
  Invoke-WebRequest $downloadUrl -OutFile $dst
  if ((Get-Item $dst).Length -ne [int64]$rel.win.bytes) { throw '文件校验失败，停止安装' }
  Get-FileHash $dst -Algorithm SHA256
  ```

  `$downloadUrl` 必须来自第 2 步确认的官方免费渠道，字节数不符不得安装。

- [ ] **5. 安装**
  - 有目标磁盘时使用 `$targetDir = "$($targetDisk.DeviceID)\xiaoheipet"`；C 盘路径仅在用户同意后使用。

  ```powershell
  Start-Process $dst -ArgumentList '/S', "/D=$targetDir" -Wait -PassThru
  ```

  `/D=` 必须放在最后。失败则运行 `Start-Process $dst`，请用户完成图形向导。macOS 从官方 `.dmg` 安装到 `/Applications`，不修改安全策略。

- [ ] **6. 验证并启动**
  - 找到真实主程序和安装路径，不假设 `/D=` 已生效。
  - 检查桌面快捷方式；真实桌面路径用 `[Environment]::GetFolderPath('Desktop')` 获取。
  - 安装验证完成后启动，已运行则不重复启动。

  ```powershell
  Get-ChildItem $targetDir -Recurse -Filter *.exe -ErrorAction SilentlyContinue |
    Where-Object Name -Match 'xiaohei|小黑|pet' | Select-Object FullName
  ```

- [ ] **7. 汇报结果**
  - 报告安装状态、版本、真实路径、主程序、快捷方式、启动状态和 SHA256。
  - 未验证的项目明确写出，不得宣称全部成功。
