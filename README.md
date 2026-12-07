# 一二与布布 v131 Windows 离线安装

[直接下载最新正式版 v131](https://github.com/bubuyier520/yierbubu-releases/releases/download/v131/YierBubu-Setup-v131-Windows-x64-Offline.exe) · [GitHub v131 发布页](https://github.com/bubuyier520/yierbubu-releases/releases/tag/v131)

适用于 Windows 10/11 x64。安装包内置 .NET 桌面运行时，下载完成后可离线安装。

如果浏览器缓存或下载记录仍显示 v130，请从上方 v131 固定链接重新下载。确认文件名为 `YierBubu-Setup-v131-Windows-x64-Offline.exe`，打开安装包后确认安装窗口显示 v131。

- **安装包大小** 103,838,248 字节
- **SHA-256** `ed0af5502f441377d3f9f3951b1b6c46638d59bf59d4cb324030a462a08e870d`

## 用 PowerShell 下载并安装 v131

在 PowerShell 中运行下面整段命令。命令使用 v131 固定下载地址，校验文件大小、SHA-256 和安装包版本，再打开安装窗口。网络中断时保留「下载」目录里的 `.part` 文件，重跑同一段命令即可续传。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $PSNativeCommandUseErrorActionPreference = $false
    $repo = 'bubuyier520/yierbubu-releases'
    $tag = 'v131'
    $name = "YierBubu-Setup-$tag-Windows-x64-Offline.exe"
    $officialUrl = "https://github.com/$repo/releases/download/$tag/$name"
    $api = "https://api.github.com/repos/$repo/releases"
    $size = 103838248
    $sha256 = 'ed0af5502f441377d3f9f3951b1b6c46638d59bf59d4cb324030a462a08e870d'
    $file = Join-Path $env:USERPROFILE "Downloads\$name"
    $partial = "$file.part"
    $curlOptions = @('--disable', '--fail', '--silent', '--show-error', '--proto', '=https',
        '--connect-timeout', '12', '--header', 'Cache-Control: no-cache')

    Write-Host "下载最新正式版 $tag。正在校验 $name"
    $verified = (Test-Path -LiteralPath $file -PathType Leaf) -and
        ((Get-Item -LiteralPath $file).Length -eq $size) -and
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
            $url = $officialUrl
            if ($attempt -gt 1) {
                $json = curl.exe @curlOptions --max-time 15 --header 'Accept: application/vnd.github+json' "$api/tags/$tag"
                if ($LASTEXITCODE -eq 0) {
                    $release = ($json -join [Environment]::NewLine) | ConvertFrom-Json
                    $assets = @($release.assets | Where-Object {
                        $_.name -ceq $name -and $_.browser_download_url -ceq $officialUrl -and
                        $_.state -eq 'uploaded' -and $_.id -match '^[1-9][0-9]*$' -and
                        $_.size -eq $size -and $_.digest -eq "sha256:$sha256"
                    })
                    if ($release.tag_name -ceq $tag -and $release.draft -eq $false -and
                        $release.prerelease -eq $false -and $assets.Count -eq 1) {
                        $assetUrl = "$api/assets/$($assets[0].id)?download=1"
                        $redirect = curl.exe @curlOptions --max-time 18 --max-filesize 16384 --header 'Accept: application/octet-stream' --output NUL --write-out '%{redirect_url}' $assetUrl
                        $cdn = $redirect -as [uri]
                        if ($LASTEXITCODE -eq 0 -and $cdn.IsAbsoluteUri -and $cdn.Scheme -eq 'https' -and
                            $cdn.IdnHost -eq 'release-assets.githubusercontent.com' -and $cdn.IsDefaultPort -and !$cdn.UserInfo) {
                            $url = $cdn.AbsoluteUri
                        }
                    }
                }
            }

            curl.exe @curlOptions --location --proto-redir '=https' --continue-at - --speed-limit 1024 --speed-time 35 --max-filesize $size --create-dirs --output $partial $url
            $curlExit = $LASTEXITCODE
            if (Test-Path -LiteralPath $partial -PathType Leaf) {
                $downloaded = (Get-Item -LiteralPath $partial).Length
                if (($curlExit -eq 33 -and $downloaded -lt $size) -or $downloaded -gt $size) {
                    Remove-Item -LiteralPath $partial
                    $downloaded = 0
                }
            }
        }

        if ($downloaded -lt $size) {
            throw "下载中断，已保留 $downloaded 字节。重跑原命令可续传 $tag。"
        }
        if ((Get-FileHash -LiteralPath $partial -Algorithm SHA256).Hash -ne $sha256) {
            Remove-Item -LiteralPath $partial
            throw "安装包校验失败。请重新下载 $tag。"
        }
        Move-Item -LiteralPath $partial -Destination $file -Force
    }

    if ((Get-Item -LiteralPath $file).VersionInfo.FileVersion.Trim() -ne '131.0.0.0') {
        throw '安装包版本无法确认为 v131。请从 v131 固定链接重新下载。'
    }
    Write-Host "v131 版本与 SHA-256 校验通过。安装包位于 $file"
    try {
        $setup = Start-Process -FilePath $file -ArgumentList '/NORESTART' -Wait -PassThru
    } catch {
        throw "安装程序启动失败。$($_.Exception.Message) 安装包已保存到 $file"
    }
    if ($setup.ExitCode -ne 0) { throw "安装未完成，退出码 $($setup.ExitCode)。" }
    "一二与布布 $tag 安装完成。"
}
```
