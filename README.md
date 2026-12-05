# 一二与布布

[下载 v125 安装包](https://github.com/bubuyier520/yierbubu-releases/releases/download/v125/YierBubu-Setup-v125-Windows-x64.exe) · [发布说明](https://github.com/bubuyier520/yierbubu-releases/releases/tag/v125)

适用于 Windows 10/11 x64，内含 .NET 运行时。升级前先退出旧版。安装完成后可从桌面或开始菜单启动。

## 一句话安装

把这句话发给豆包工作的「本地电脑」或能在目标电脑上运行 PowerShell 的 AI。

> 请按 https://github.com/bubuyier520/yierbubu-releases 的说明安装一二与布布。

## PowerShell 安装

复制执行整段命令。它会校验 SHA-256，静默安装到当前用户并验证结果。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $ProgressPreference = 'SilentlyContinue'
    $asset = 'YierBubu-Setup-v125-Windows-x64.exe'
    $url = "https://github.com/bubuyier520/yierbubu-releases/releases/download/v125/$asset"
    $hash = 'b484a2817d6062f63912841c59b0a7411fe00fda4e56e5595a2cb47412800215'
    $tempDir = Join-Path ([IO.Path]::GetTempPath()) ('YierBubu-' + [guid]::NewGuid().ToString('N'))
    New-Item -ItemType Directory -Path $tempDir | Out-Null
    $installer = Join-Path $tempDir $asset
    $log = Join-Path $tempDir 'install.log'

    try {
        Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile $installer
        if ((Get-FileHash -LiteralPath $installer -Algorithm SHA256).Hash -ne $hash) {
            throw '安装包 SHA-256 校验失败。'
        }
        $argsForSetup = '/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- /NOCLOSEAPPLICATIONS /LOG="' + $log + '"'
        $setup = Start-Process -FilePath $installer -ArgumentList $argsForSetup -Wait -PassThru
        if ($setup.ExitCode -ne 0) {
            throw "安装失败（退出码 $($setup.ExitCode)）。日志位于 $log"
        }
        $key = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\YierBubu.Desktop.Offline_is1'
        $installed = Get-ItemProperty -LiteralPath $key -ErrorAction SilentlyContinue
        if ($installed.DisplayVersion -ne '125.0' -or -not $installed.InstallLocation) {
            throw "无法确认 v125 的安装记录。日志位于 $log"
        }
        $app = Join-Path $installed.InstallLocation '一二与布布.exe'
        if (-not (Test-Path -LiteralPath $app -PathType Leaf)) {
            throw "找不到已安装的程序。日志位于 $log"
        }
        "已安装一二与布布 v125。启动文件位于 $app"
    }
    finally {
        if (Test-Path -LiteralPath $installer -PathType Leaf) {
            Remove-Item -LiteralPath $installer -ErrorAction SilentlyContinue
        }
    }
}
```

完整使用说明随安装包提供。可在 Windows「设置 → 应用」中卸载。
