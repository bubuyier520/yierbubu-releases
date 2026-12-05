# 一二与布布 v126

[直接下载安装包（64.94 MB）](https://github.com/bubuyier520/yierbubu-releases/releases/download/v126/YierBubu-Setup-v126-Windows-x64.exe) · [发布页](https://github.com/bubuyier520/yierbubu-releases/releases/tag/v126)

## 豆包一句话下载

在豆包工作选择「本地电脑」，发这句话。

> 请按 https://github.com/bubuyier520/yierbubu-releases 的命令下载并校验一二与布布 v126，完成后告诉我保存路径。

## PowerShell 下载

复制整段执行。文件保存在当前用户的 `Downloads` 文件夹。网络中断时，重跑同一段即可续传。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $file = Join-Path $env:USERPROFILE 'Downloads\YierBubu-Setup-v126-Windows-x64.exe'
    $part = "$file.part"
    $size = 64940080
    $sha256 = 'edbe5cdda55ef13f7a484b410dd99bfc2964da0995ab75a8f0c8a26d0f631f04'

    if ((Test-Path -LiteralPath $file) -and (Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash -eq $sha256) {
        $file
        return
    }

    $downloaded = 0
    if (Test-Path -LiteralPath $part) { $downloaded = (Get-Item -LiteralPath $part).Length }
    if ($downloaded -gt $size) { Remove-Item -LiteralPath $part; $downloaded = 0 }
    if ($downloaded -ne $size) {
        $url = 'https://github.com/bubuyier520/yierbubu-releases/releases/download/v126/YierBubu-Setup-v126-Windows-x64.exe'
        curl.exe --fail --location --continue-at - --connect-timeout 20 --create-dirs --output $part $url
        if ($LASTEXITCODE -ne 0) { throw '下载中断，重新执行同一段命令可续传。' }
    }

    if ((Get-FileHash -LiteralPath $part -Algorithm SHA256).Hash -ne $sha256) {
        Remove-Item -LiteralPath $part
        throw 'SHA-256 校验失败，请重新下载。'
    }
    Move-Item -LiteralPath $part -Destination $file -Force
    $file
}
```

## 安装

适用于 Windows 10/11 x64，运行前需要 [Microsoft .NET 8 桌面运行时（x64）](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.34-windows-x64-installer)。新电脑可以先安装运行时，再双击已校验的 EXE。升级前先退出旧版，安装后从桌面或开始菜单打开。 [.NET 8 支持状态](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
