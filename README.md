# 一二与布布 v136 安装指南

**Windows 10 / 11 x64**　[直接下载 v136 离线安装程序](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-Setup-v136-Windows-x64-Offline.exe) · [最新正式版发布页](https://github.com/bubuyier520/yierbubu-releases/releases/latest)

Windows 7 SP1、Mac 和银河麒麟用户请按下表选择安装包。升级前请先退出正在运行的桌宠。

## 让豆包或其他 AI 助手安装

打开豆包电脑版，切换到「豆包工作」，发送原来的指令即可。

> 帮我把github上bubuyier520/yierbubu-releases 安装

也可以用这条完整指令。

> 帮我安装 GitHub 上 bubuyier520/yierbubu-releases 的最新正式版。请先识别要安装的电脑的系统、版本和处理器架构，按仓库安装指南精确匹配一个安装包，核对大小和 SHA-256 后再安装。如果无法识别，请先问我。如果没有适配的安装包，请停止并告诉我原因。

## 按系统选择安装包

| 目标系统 | 处理器或系统架构 | v136 官方下载 | 安装方法 |
| --- | --- | --- | --- |
| Windows 10 / 11 | 64 位 x64（Intel 或 AMD） | [YierBubu-Setup-v136-Windows-x64-Offline.exe](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-Setup-v136-Windows-x64-Offline.exe) | 双击安装，升级时沿用原目录 |
| Windows 7 SP1 | 32 位 x86 或 64 位 x64 | [YierBubu-v136-Win7-SP1-Setup.exe](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-v136-Win7-SP1-Setup.exe) | 双击安装，程序自动选择位数 |
| macOS 12 及以上 | Apple 芯片（M 系列） | [YierBubu-v136-macOS-arm64.dmg](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-v136-macOS-arm64.dmg) | 打开 DMG，将应用拖入「应用程序」 |
| macOS 12 及以上 | Intel 处理器 | [YierBubu-v136-macOS-x64.dmg](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-v136-macOS-x64.dmg) | 打开 DMG，将应用拖入「应用程序」 |
| 银河麒麟桌面版（DEB） | amd64（x86_64） | [YierBubu-v136-Kylin-amd64.deb](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-v136-Kylin-amd64.deb) | 双击 DEB，按系统提示安装 |

**银河麒麟 ARM64（aarch64）暂无安装包。** 请勿安装 amd64 版或 Mac 的 ARM64 版。Mac 测试版仅做了本地签名，未经 Apple 公证，系统可能阻止打开。

## AI 助手如何识别系统和校验下载

先确认目标电脑。远程安装时，以目标电脑的信息为准。若只能看到云端、容器或 WSL 环境，请让用户确认目标系统和架构。

- **Windows**　查看「系统信息」中的系统名称、版本和系统类型。也可用 `Get-CimInstance Win32_OperatingSystem` 读取 `Caption`、`OSArchitecture` 和 `ServicePackMajorVersion`，用 `Get-CimInstance Win32_Processor` 读取 `Architecture`（9 为 x64，0 为 x86，12 为 ARM64）。旧版 PowerShell 可改用 `Get-WmiObject`。Windows 10/11 仅在系统为 64 位且处理器为 x64 时选 `YierBubu-Setup-v136-Windows-x64-Offline.exe`，即使助手进程是 32 位也一样。只有 Windows 7 已安装 SP1 才选 Win7 包。
- **Mac**　查看「关于本机」的系统版本和芯片，或运行 `sw_vers -productVersion` 和 `sysctl -n hw.optional.arm64`。后者返回 `1` 时选 Apple 芯片版。Rosetta 下的 `uname -m` 可能显示 `x86_64`，仅在确认是 Intel 处理器后才选 x64 版。
- **银河麒麟**　从 `/etc/os-release` 确认发行版，再运行 `dpkg --print-architecture`。仅当结果为 `amd64` 且使用银河麒麟桌面 DEB 系统时安装。

1. 查询 [GitHub 最新正式版](https://api.github.com/repos/bubuyier520/yierbubu-releases/releases/latest)，读取 `tag_name` 和 `assets`。本表对应 `v136`。如果最新版本查询返回旧缓存，请重新查询或打开 [v136 正式版](https://github.com/bubuyier520/yierbubu-releases/releases/tag/v136)。如有更新版本，请先读取最新安装指南。
2. 按上表完整文件名精确匹配唯一一个 `state` 为 `uploaded` 的附件，使用它的 `browser_download_url`。版本标题、附件顺序、文件扩展名和校验清单都不能单独用来选包。跳过源码压缩包和校验文件。
3. 核对下载字节数与 `size`，并将本地 SHA-256 与同一附件 `digest` 中的哈希值比对。Windows 可用 `Get-FileHash`，Mac 可用 `shasum -a 256`，麒麟可用 `sha256sum`。旧版 Windows 缺少 `Get-FileHash` 时可用 `certutil -hashfile "安装包路径" SHA256`。
4. 系统不在表内、找不到唯一匹配的附件或校验失败时，停止安装并说明原因。请勿换用其他系统、架构或旧版本的包。

## Windows 10 / 11 x64 离线安装与断点续传

安装包内置 .NET 桌面运行时，下载后可离线安装。如果缓存仍显示旧版本，请使用页面顶部的 v136 直链，核对文件名为 `YierBubu-Setup-v136-Windows-x64-Offline.exe`，安装窗口显示 v136。

- **安装包大小** 106,227,765 字节
- **SHA-256** `750ca69e969fe0f6cbb18673f0732efcf9a95ab8c255ca30d53c8063a404db92`

### 用 PowerShell 下载并安装

下面的命令仅适用于 Windows 10 / 11 x64。其他系统请使用上表对应的安装包。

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
