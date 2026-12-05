# 一二与布布

一二与布布是 Windows 桌宠，支持键鼠陪伴、小屋互动、旅行相册和下班倒计时。

## 下载安装

[下载 v124 Windows x64 安装包](https://github.com/bubuyier520/yierbubu-releases/releases/download/v124/YierBubu-Setup-v124-Windows-x64.exe) · [发布页](https://github.com/bubuyier520/yierbubu-releases/releases/tag/v124)

支持 Windows 10 和 Windows 11 x64。安装包自带 .NET 运行时，默认安装到当前用户的 `%LOCALAPPDATA%\Programs\YierBubu`。升级前请先退出正在运行的「一二与布布」。双击安装包按提示安装，完成后从桌面或开始菜单打开「一二与布布」。

| 安装包 | 文件大小 | SHA-256 |
| --- | ---: | --- |
| `YierBubu-Setup-v124-Windows-x64.exe` | 244,730,721 字节 | `55b722742970450b164ac0d5098c8409e3858cf5fdb4d06ea348f1752fc9f24c` |

## 一句话交给 AI 安装

在豆包工作的「本地电脑」模式，或使用有权在目标 Windows 电脑上执行 PowerShell 的 AI，把下面这句话发给它。

> 请按 https://github.com/bubuyier520/yierbubu-releases 的 PowerShell 步骤，在这台 Windows 电脑上下载并校验「一二与布布」v124 安装包，静默安装到当前用户账户，并告诉我安装是否成功。

## PowerShell 安装步骤

以下命令会校验下载文件、等待安装完成，并从 Windows 的卸载记录确认已安装版本。安装出错时会给出日志路径。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $ProgressPreference = 'SilentlyContinue'
    $asset = 'YierBubu-Setup-v124-Windows-x64.exe'
    $url = "https://github.com/bubuyier520/yierbubu-releases/releases/download/v124/$asset"
    $expectedHash = '55b722742970450b164ac0d5098c8409e3858cf5fdb4d06ea348f1752fc9f24c'
    $tempDir = Join-Path ([IO.Path]::GetTempPath()) ('YierBubu-v124-' + [guid]::NewGuid().ToString('N'))
    New-Item -ItemType Directory -Path $tempDir | Out-Null
    $installer = Join-Path $tempDir $asset
    $log = Join-Path $tempDir 'install.log'

    try {
        Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile $installer
        if ((Get-FileHash -LiteralPath $installer -Algorithm SHA256).Hash -ne $expectedHash) {
            throw '安装包的 SHA-256 校验失败。'
        }

        $setupArgs = '/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- /NOCLOSEAPPLICATIONS /LOG="' + $log + '"'
        $setup = Start-Process -FilePath $installer -ArgumentList $setupArgs -Wait -PassThru
        if ($setup.ExitCode -ne 0) {
            throw "安装失败（退出码 $($setup.ExitCode)）。日志位于 $log"
        }

        $uninstallKey = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\YierBubu.Desktop.Offline_is1'
        $installed = Get-ItemProperty -LiteralPath $uninstallKey -ErrorAction SilentlyContinue
        if ($installed.DisplayVersion -ne '124.0' -or -not $installed.InstallLocation) {
            throw "无法确认 v124 的安装记录。日志位于 $log"
        }
        $app = Join-Path $installed.InstallLocation '一二与布布.exe'
        if (-not (Test-Path -LiteralPath $app -PathType Leaf)) {
            throw "找不到已安装的程序。日志位于 $log"
        }
        "已安装一二与布布 v124。启动文件位于 $app"
    }
    finally {
        if (Test-Path -LiteralPath $installer -PathType Leaf) {
            Remove-Item -LiteralPath $installer -ErrorAction SilentlyContinue
        }
    }
}
```

## 使用和卸载

安装目录中的 `使用说明.txt` 随程序提供。可从 Windows「设置 → 应用」卸载「一二与布布」。
