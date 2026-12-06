# 一二与布布 Windows 离线安装

[查看 GitHub 最新发布](https://github.com/bubuyier520/yierbubu-releases/releases/latest)

适用于 Windows 10/11 x64。安装包内置 .NET 桌面运行时，下载完成后可离线安装。

## PowerShell 安装最新版

使用仓库名 `bubuyier520/yierbubu-releases` 安装时，执行下面整段命令。它从 GitHub 官方 `releases/latest` 读取当前正式版，按版本匹配 Windows 离线包并校验 SHA-256，然后打开安装窗口。

网络中断时保留 `Downloads` 里的 `.part` 文件。在同一台电脑和 Windows 账号下重跑同一段命令即可续传。无法确认最新版时，命令会提示错误。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $PSNativeCommandUseErrorActionPreference = $false
    $repo = 'bubuyier520/yierbubu-releases'
    $api = "https://api.github.com/repos/$repo"
    $curlOptions = @('--disable', '--fail', '--silent', '--show-error', '--proto', '=https', '--connect-timeout', '12')

    $json = curl.exe @curlOptions --max-time 25 --header 'Accept: application/vnd.github+json' --header 'Cache-Control: no-cache' "$api/releases/latest"
    if ($LASTEXITCODE -ne 0) {
        throw '无法读取 GitHub 最新发布，请在网络恢复后重试。'
    }
    $release = ($json -join [Environment]::NewLine) | ConvertFrom-Json
    $tag = [string]$release.tag_name
    if ($release.draft -ne $false -or $release.prerelease -ne $false -or
        $tag -notmatch '^v([1-9][0-9]{0,8})(\.[0-9]{1,8}){0,3}$' -or [int]$Matches[1] -lt 129) {
        throw 'GitHub 返回的版本无法作为当前 Windows 安装版使用。请重试。'
    }

    $name = "YierBubu-Setup-$tag-Windows-x64-Offline.exe"
    $officialUrl = "https://github.com/$repo/releases/download/$tag/$name"
    $assets = @($release.assets | Where-Object { $_.name -ceq $name -and $_.state -eq 'uploaded' })
    if ($assets.Count -ne 1) { throw "GitHub 最新版 $tag 缺少唯一的 Windows x64 离线包。" }
    $asset = $assets[0]
    if ($asset.browser_download_url -cne $officialUrl -or $asset.id -notmatch '^[1-9][0-9]*$' -or
        $asset.size -le 0 -or $asset.digest -notmatch '^sha256:[0-9a-f]{64}$') {
        throw "GitHub 最新版 $tag 的安装包信息或校验值不完整。"
    }
    $size = [long]$asset.size
    $sha256 = $asset.digest.Substring(7)
    $file = Join-Path $env:USERPROFILE "Downloads\$name"
    $partial = "$file.part"

    Write-Host "GitHub 最新正式版 $tag，目标文件 $name"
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
            $assetApi = "$api/releases/assets/$($asset.id)?download=1"
            $redirect = curl.exe @curlOptions --max-time 18 --max-filesize 16384 --header 'Accept: application/octet-stream' --header 'Cache-Control: no-cache' --output NUL --write-out '%{redirect_url}' $assetApi
            $cdn = $redirect -as [uri]
            $url = $officialUrl
            if ($LASTEXITCODE -eq 0 -and $cdn.IsAbsoluteUri -and $cdn.Scheme -eq 'https' -and
                $cdn.IdnHost -eq 'release-assets.githubusercontent.com' -and $cdn.IsDefaultPort -and !$cdn.UserInfo) {
                $url = $cdn.AbsoluteUri
            }

            curl.exe @curlOptions --location --proto-redir '=https' --continue-at - --speed-limit 1024 --speed-time 35 --max-filesize $size --create-dirs --output $partial $url
            if (Test-Path -LiteralPath $partial -PathType Leaf) {
                $downloaded = (Get-Item -LiteralPath $partial).Length
            }
        }

        if ($downloaded -lt $size) {
            throw "下载中断，已保留 $downloaded 字节。重跑原命令可续传 $tag。"
        }
        if ($downloaded -ne $size -or (Get-FileHash -LiteralPath $partial -Algorithm SHA256).Hash -ne $sha256) {
            Remove-Item -LiteralPath $partial
            throw "安装包校验失败。请重新下载 $tag。"
        }
        Move-Item -LiteralPath $partial -Destination $file -Force
    }

    Write-Host "SHA-256 校验通过。安装包位于 $file"
    try {
        $setup = Start-Process -FilePath $file -ArgumentList '/NORESTART' -Wait -PassThru
    } catch {
        throw "安装程序启动失败。$($_.Exception.Message) 安装包已保存到 $file"
    }
    if ($setup.ExitCode -ne 0) { throw "安装未完成，退出码 $($setup.ExitCode)。" }
    "一二与布布 $tag 安装完成。"
}
```

如果 Windows 提示「智能应用控制」已拦截文件，请使用带受信任数字签名的安装包。SHA-256 校验用于确认下载文件与发布附件一致。 [微软智能应用控制说明](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions)
