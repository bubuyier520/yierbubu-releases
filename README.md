# 一二与布布 v128 离线安装版

[下载 Windows x64 安装包（103.83 MB）](https://github.com/bubuyier520/yierbubu-releases/releases/download/v128/YierBubu-Setup-v128-Windows-x64-Offline.exe) · [发布页](https://github.com/bubuyier520/yierbubu-releases/releases/tag/v128)

适用于 Windows 10/11 x64。安装包已内置 .NET 8 桌面运行时，下载完成后可离线安装。

桌宠支持官网的强制升级规则。如果版本低于官网设定的最低可用版本，会显示升级提示。官网不可达、超时或返回异常时，桌宠照常运行。

## 豆包一句话安装

在豆包工作选择「本地电脑」，发送这句话。

> 请在我的 Windows 电脑上执行 https://github.com/bubuyier520/yierbubu-releases/blob/v128/README.md 里的 PowerShell 命令，下载、校验并安装一二与布布 v128，下载中断就重跑原命令续传，安装完成后告诉我结果。

## PowerShell 下载并安装

复制整段到 PowerShell 执行。中断时会保留 `Downloads` 里的 `.part` 文件，在同一台电脑和 Windows 账号下重跑原命令即可续传。校验通过后会安装到当前用户，完成后可从桌面或开始菜单打开。升级前请先退出旧版。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $PSNativeCommandUseErrorActionPreference = $false
    $url = 'https://github.com/bubuyier520/yierbubu-releases/releases/download/v128/YierBubu-Setup-v128-Windows-x64-Offline.exe'
    $file = Join-Path $env:USERPROFILE 'Downloads\YierBubu-Setup-v128-Windows-x64-Offline.exe'
    $partial = "$file.part"
    $size = 103833474
    $sha256 = 'd4a4ca2582439acc544c4f739fc37f7e267462c47b77912ddf45237b057c0cf0'

    $verified = (Test-Path -LiteralPath $file -PathType Leaf) -and
        ((Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash -eq $sha256)

    if (!$verified) {
        $downloaded = 0
        if (Test-Path -LiteralPath $partial -PathType Leaf) {
            $downloaded = (Get-Item -LiteralPath $partial).Length
            if ($downloaded -gt $size) {
                Remove-Item -LiteralPath $partial
                $downloaded = 0
            }
        }

        for ($attempt = 1; $attempt -le 3 -and $downloaded -lt $size; $attempt++) {
            curl.exe --fail --location --continue-at - --connect-timeout 20 --speed-limit 1024 --speed-time 45 --create-dirs --output $partial $url
            if (Test-Path -LiteralPath $partial -PathType Leaf) {
                $downloaded = (Get-Item -LiteralPath $partial).Length
            }
        }

        if ($downloaded -lt $size) {
            throw "下载中断，已保存 $downloaded 字节。请重跑同一段命令续传。"
        }
        if ($downloaded -ne $size -or (Get-FileHash -LiteralPath $partial -Algorithm SHA256).Hash -ne $sha256) {
            Remove-Item -LiteralPath $partial
            throw '安装包校验失败，请重跑同一段命令重新下载。'
        }

        Move-Item -LiteralPath $partial -Destination $file -Force
    }

    $setup = Start-Process -FilePath $file -ArgumentList '/SP-','/SILENT','/SUPPRESSMSGBOXES','/NORESTART' -Wait -PassThru
    if ($setup.ExitCode -ne 0) {
        throw "安装未完成，退出码 $($setup.ExitCode)。"
    }
    "一二与布布 v128 安装完成。安装包位于 $file"
}
```

手动安装也可以直接双击上述 EXE。[v127 下载与安装说明](https://github.com/bubuyier520/yierbubu-releases/blob/v127/README.md)
