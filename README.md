# 一二与布布 v136 安装指南

[最新正式版发布页](https://github.com/bubuyier520/yierbubu-releases/releases/latest) · [直接下载 v136 安装程序](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-Setup-v136-Windows-x64-Offline.exe)

适用于 Windows 10/11 x64。安装包内置 .NET 桌面运行时，下载后可离线安装。升级前请先退出正在运行的桌宠，再双击安装程序并沿用原安装目录。

如果缓存或下载记录仍显示 v135，请使用上面的 v136 固定下载链接，核对文件名为 `YierBubu-Setup-v136-Windows-x64-Offline.exe`，安装窗口显示 v136。

- **安装包大小** 106,227,765 字节
- **SHA-256** `750ca69e969fe0f6cbb18673f0732efcf9a95ab8c255ca30d53c8063a404db92`

## 让豆包安装最新版

打开豆包电脑版，切换到「豆包工作」，发送下面这句话。

> 帮我把github上bubuyier520/yierbubu-releases 安装

Windows 10/11 x64 请使用上方 Windows 离线安装包。Win7 SP1、macOS 和银河麒麟请在[发布页](https://github.com/bubuyier520/yierbubu-releases/releases/tag/v136)按系统和处理器选择对应附件。

也可以发送完整指令。

> 帮我把 GitHub 上 bubuyier520/yierbubu-releases 的最新正式版安装好。请从 GitHub Releases 查询最新正式版，下载对应的 Windows x64 离线 EXE，核对版本和 SHA-256。若缓存仍显示 v135，请重新查询，安装 v136 或更新的正式版。

## 用 PowerShell 下载并安装

在 PowerShell 中运行下面整段命令。每次都会查询 GitHub 的最新正式版，下载后校验文件大小、SHA-256 和安装包版本，再打开安装窗口。网络中断后重跑同一段命令可继续下载。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $PSNativeCommandUseErrorActionPreference = $false
    $repo = 'bubuyier520/yierbubu-releases'
    $api = "https://api.github.com/repos/$repo/releases"
    $curlOptions = @('--disable', '--fail', '--silent', '--show-error', '--proto', '=https',
        '--connect-timeout', '12', '--header', 'Cache-Control: no-cache')

    $nonce = [guid]::NewGuid().ToString('N')
    $json = curl.exe @curlOptions --max-time 20 --retry 2 --header 'Accept: application/vnd.github+json' "$api/latest?check=$nonce"
    if ($LASTEXITCODE -ne 0) { throw '无法查询 GitHub 最新正式版，请重试或打开最新发布页。' }
    $release = ($json -join [Environment]::NewLine) | ConvertFrom-Json
    $tag = [string]$release.tag_name
    if ($tag -cnotmatch '\Av[1-9][0-9]*\z' -or $release.draft -ne $false -or $release.prerelease -ne $false) {
        throw '无法确认 GitHub 最新正式版。'
    }

    $name = "YierBubu-Setup-$tag-Windows-x64-Offline.exe"
    $url = "https://github.com/$repo/releases/download/$tag/$name"
    $assets = @($release.assets | Where-Object {
        $_.name -ceq $name -and $_.browser_download_url -ceq $url -and $_.state -eq 'uploaded' -and
        $_.id -match '\A[1-9][0-9]*\z' -and $_.size -gt 0 -and $_.digest -match '\Asha256:[0-9a-f]{64}\z'
    })
    if ($assets.Count -ne 1) { throw "无法确认 $tag 的 Windows x64 安装包。" }
    $asset = $assets[0]
    $size = [long]$asset.size
    $sha256 = $asset.digest.Substring(7)
    $file = Join-Path $env:USERPROFILE "Downloads\$name"
    $partial = "$file.part"

    Write-Host "正在获取最新正式版 $tag"
    $verified = (Test-Path -LiteralPath $file -PathType Leaf) -and
        ((Get-Item -LiteralPath $file).Length -eq $size) -and
        ((Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash -eq $sha256)
    if (!$verified) {
        for ($attempt = 0; $attempt -lt 3; $attempt++) {
            $downloaded = if (Test-Path -LiteralPath $partial -PathType Leaf) { (Get-Item -LiteralPath $partial).Length } else { 0 }
            if ($downloaded -eq $size) { break }
            if ($downloaded -gt $size) { Remove-Item -LiteralPath $partial }
            $downloadUrl = $url
            if ($attempt -gt 0) {
                $assetUrl = "$api/assets/$($asset.id)?download=1"
                $redirect = curl.exe @curlOptions --max-time 18 --max-filesize 16384 --header 'Accept: application/octet-stream' --output NUL --write-out '%{redirect_url}' $assetUrl
                $cdn = $redirect -as [uri]
                if ($LASTEXITCODE -eq 0 -and $cdn.IsAbsoluteUri -and $cdn.Scheme -eq 'https' -and
                    $cdn.IdnHost -eq 'release-assets.githubusercontent.com' -and $cdn.IsDefaultPort -and !$cdn.UserInfo) {
                    $downloadUrl = $cdn.AbsoluteUri
                }
            }
            curl.exe @curlOptions --location --proto-redir '=https' --continue-at - --speed-limit 1024 --speed-time 35 --max-filesize $size --create-dirs --output $partial $downloadUrl
            if ($LASTEXITCODE -eq 33 -and (Test-Path -LiteralPath $partial -PathType Leaf)) {
                Remove-Item -LiteralPath $partial
            }
        }
        if (!(Test-Path -LiteralPath $partial -PathType Leaf) -or (Get-Item -LiteralPath $partial).Length -ne $size) {
            throw "下载中断。重新运行本命令可继续下载 $tag。"
        }
        if ((Get-FileHash -LiteralPath $partial -Algorithm SHA256).Hash -ne $sha256) {
            Remove-Item -LiteralPath $partial
            throw "安装包校验失败，请重新下载 $tag。"
        }
        Move-Item -LiteralPath $partial -Destination $file -Force
    }

    $version = $tag.Substring(1) + '.0.0.0'
    if ((Get-Item -LiteralPath $file).VersionInfo.FileVersion.Trim() -ne $version) {
        throw "安装包版本无法确认为 $tag。"
    }
    Write-Host "$tag 安装包校验通过。位置 $file"
    $setup = Start-Process -FilePath $file -ArgumentList '/NORESTART' -Wait -PassThru
    if ($setup.ExitCode -ne 0) { throw "安装未完成，退出码 $($setup.ExitCode)。" }
    "一二与布布 $tag 安装完成。"
}
```
