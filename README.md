# 一二与布布安装指南

**Windows 10 / 11 x64**　[下载最新正式版](https://github.com/bubuyier520/yierbubu-releases/releases/latest) · [Windows 最新版清单](https://github.com/bubuyier520/yierbubu-releases/blob/main/latest.json) · [手动下载 v139 离线安装程序](https://github.com/bubuyier520/yierbubu-releases/releases/download/v139/YierBubu-Setup-v139-Windows-x64-Offline.exe)

Windows 10/11 x64 **v139** 新增「我们的纪念日」、桌面荡秋千、偷偷掀开桌面、屏幕擦玻璃及「喜气羊羊」装扮，丰富了久坐提醒和互动音效。[查看全部更新](https://github.com/bubuyier520/yierbubu-releases/releases/tag/v139)。Windows 7 SP1、Mac 和银河麒麟桌面版（amd64、arm64）仍使用 **v136**。

**从旧版升级**　请先关闭桌面台球，再右键桌宠或托盘里的小熊图标，选择「退出程序」。建议在原目录安装，同一 Windows 账户下的设置、相册和陪伴进度会保留。如果出现文件写入错误，请取消安装，不要跳过文件。

## 让豆包或其他 AI 助手安装

在要安装桌宠的电脑上打开豆包电脑版，切换到「豆包工作」，发送原来的指令。

> 帮我把github上bubuyier520/yierbubu-releases 安装

**按仓库名安装时，先确认目标系统。** 对于 Windows 10/11 x64，请在本次安装时用下方 PowerShell 脚本查询最新正式版。不要从搜索摘要、旧对话、历史发布页或下载目录猜版本。用户明确指定某个历史版本时，仍可从[历史发布记录](https://github.com/bubuyier520/yierbubu-releases/releases)下载对应附件。Windows 7 SP1、Mac 和银河麒麟请按下表选包。

Windows 用户也可以指定安装盘或文件夹，例如

> 帮我把 GitHub 上 bubuyier520/yierbubu-releases 安装到这台电脑的 D 盘。

**装到 D 盘**　Win10/11 安装时点「浏览」或直接输入 `D:\YierBubu`。其他盘符、中文和带空格的文件夹也可以，选择当前账号能写入的独立文件夹即可。下载位置和安装位置可以不同。

如果豆包显示「云电脑」且无法访问本机，请在目标电脑上使用能操作本机的模式，或手动运行下方对应的安装包。请勿把云电脑的磁盘当作用户的本地磁盘。

也可以用这条完整指令。

> 帮我安装 GitHub 上 bubuyier520/yierbubu-releases 的最新正式版。请先识别要安装的电脑的系统、版本和处理器架构，按仓库安装指南精确匹配一个安装包，核对大小和 SHA-256 后再安装。如果无法识别，请先问我。如果没有适配的安装包，请停止并告诉我原因。

**自动安装需要豆包能操作目标电脑。** 桌宠支持的系统和豆包工作支持的系统可能不同。能读取本机信息时，请直接识别系统、下载对应安装包、校验并安装。需要授权时请用户在系统窗口中确认。若豆包无法操作这台电脑，请按用户确认的系统给出下表对应的下载链接和手动步骤。只下载了文件时，请明确告诉用户还没有安装。

## 按系统选择安装包

| 目标系统 | 处理器或系统架构 | 官方安装包 | 安装方法 |
| --- | --- | --- | --- |
| Windows 10 / 11 | 64 位 x64（Intel 或 AMD） | [YierBubu-Setup-v139-Windows-x64-Offline.exe](https://github.com/bubuyier520/yierbubu-releases/releases/download/v139/YierBubu-Setup-v139-Windows-x64-Offline.exe) | 可选安装目录，升级默认沿用原目录 |
| Windows 7 SP1 | 32 位 x86 或 64 位 x64 | [YierBubu-v136-Win7-SP1-Setup.exe](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-v136-Win7-SP1-Setup.exe) | 双击安装，程序自动选择位数 |
| macOS 12 及以上 | Apple 芯片（M 系列） | [YierBubu-v136-macOS-arm64.dmg](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-v136-macOS-arm64.dmg) | 打开 DMG，将应用拖入「应用程序」 |
| macOS 12 及以上 | Intel 处理器 | [YierBubu-v136-macOS-x64.dmg](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-v136-macOS-x64.dmg) | 打开 DMG，将应用拖入「应用程序」 |
| 银河麒麟桌面版（DEB） | amd64（x86_64） | [YierBubu-v136-Kylin-amd64.deb](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-v136-Kylin-amd64.deb) | 双击 DEB，按系统提示安装 |
| 银河麒麟桌面版（DEB） | arm64（aarch64） | [YierBubu-v136-Kylin-arm64.deb](https://github.com/bubuyier520/yierbubu-releases/releases/download/v136/YierBubu-v136-Kylin-arm64.deb) | 双击 DEB，按系统提示安装 |

**银河麒麟请按处理器架构选包。** ARM64 版已通过包内校验，尚未在 V10 SP1 真机上验证。龙芯 LoongArch 和 RPM 系统暂无对应包。Mac 测试版仅做了本地签名，未经 Apple 公证，系统可能阻止打开。

## AI 助手如何识别系统和校验下载

先确认目标电脑。远程安装时，以目标电脑的信息为准。若只能看到云端、容器或 WSL 环境，请让用户确认目标系统和架构。

- **Windows**　查看「系统信息」中的系统名称、版本和系统类型。也可用 `Get-CimInstance Win32_OperatingSystem` 读取 `Caption`、`OSArchitecture` 和 `ServicePackMajorVersion`，用 `Get-CimInstance Win32_Processor` 读取 `Architecture`（9 为 x64，0 为 x86，12 为 ARM64）。旧版 PowerShell 可改用 `Get-WmiObject`。Windows 10/11 仅在系统为 64 位且处理器为 x64 时选 Windows x64 离线安装包，即使助手进程是 32 位也一样。只有 Windows 7 已安装 SP1 才选 Win7 包。
- **Mac**　查看「关于本机」的系统版本和芯片，或运行 `sw_vers -productVersion` 和 `sysctl -n hw.optional.arm64`。后者返回 `1` 时选 Apple 芯片版。Rosetta 下的 `uname -m` 可能显示 `x86_64`，仅在确认是 Intel 处理器后才选 x64 版。
- **银河麒麟**　查看 `/etc/os-release` 确认使用银河麒麟桌面 DEB 系统，再运行 `dpkg --print-architecture`。返回 amd64 选 YierBubu-v136-Kylin-amd64.deb，返回 arm64 选 YierBubu-v136-Kylin-arm64.deb。其他架构或无法识别时停止安装。

1. 根据目标系统选择发布页，再读取对应的 `tag_name` 和 `assets`。
   - **Windows 10 / 11 x64**　请运行下方脚本。手动查询时，分别读取 [GitHub 最新版接口](https://api.github.com/repos/bubuyier520/yierbubu-releases/releases/latest)、[Windows 版本清单](https://github.com/bubuyier520/yierbubu-releases/blob/main/latest.json)（[原始 JSON](https://raw.githubusercontent.com/bubuyier520/yierbubu-releases/main/latest.json)） 和[最新发布页](https://github.com/bubuyier520/yierbubu-releases/releases/latest)的跳转目标。每次查询附加新的 `?check=随机值`。若有入口仍显示旧版本，按 `v` 后的数字选择较新的正式版，忽略草稿和预发布版。用该版本的 `tag_name` 替换 `YierBubu-Setup-{tag_name}-Windows-x64-Offline.exe` 里的 `{tag_name}`。仅有跳转目标时，按该标签查询 GitHub 对应发布信息。若同一版本的校验信息冲突，请稍后重试。
   - **Windows 7 SP1、macOS、银河麒麟 amd64 / arm64**　查询 [v136 发布信息](https://api.github.com/repos/bubuyier520/yierbubu-releases/releases/tags/v136)，使用 [v136 发布页](https://github.com/bubuyier520/yierbubu-releases/releases/tag/v136) 中与系统和架构匹配的安装包。v139 仅提供 Windows 10 / 11 x64 安装包。
2. Windows 10/11 x64 使用上一步得到的完整文件名，其他系统沿用上表的文件名。精确匹配唯一一个 `state` 为 `uploaded` 的附件，使用它的 `browser_download_url`。版本标题、附件顺序、文件扩展名和校验清单都不能单独用来选包。跳过源码压缩包和校验文件。
3. 核对下载字节数与 `size`，并将本地 SHA-256 与同一附件 `digest` 中的哈希值比对。Windows 可用 `Get-FileHash`，Mac 可用 `shasum -a 256`，麒麟可用 `sha256sum`。旧版 Windows 缺少 `Get-FileHash` 时可用 `certutil -hashfile "安装包路径" SHA256`。
4. 系统不在表内、找不到唯一匹配的附件或校验失败时，停止安装并说明原因。请勿自行改用其他系统、架构的包或回退到旧版。

## 豆包工作如何在目标电脑上完成安装

**识别到 Windows 10 / 11 x64 时，使用下方的 PowerShell 脚本。** 脚本已包含选包、断点续传、校验和启动安装器的步骤，无需重复下载。

- 未指定安装位置时，保留 `$installDir = ''`。全新安装使用默认位置，升级默认沿用原目录。
- 用户只指定盘符时，在该盘使用独立的 `YierBubu` 文件夹，例如 `$installDir = 'D:\YierBubu'`。用户指定完整目录时按原路径填写，路径中的单引号写两次。不要只改下载位置。指定盘不可用时请说明原因，勿自行换盘。
- 升级时另选目录不会自动清除原目录的程序文件。安装成功后可从开始菜单打开「一二与布布」。

其他系统请先按上表下载并校验，只执行与目标电脑匹配的一项。**不要在以下系统上运行 Win10/11 的脚本。**

### Windows 7 SP1

1. 用系统信息或 `Get-WmiObject Win32_OperatingSystem` 确认是 Windows 7 且 `ServicePackMajorVersion` 为 `1`。32 位和 64 位共用上表的 Win7 专用 EXE，安装器自动选择位数。没有 SP1 时先停止。
2. 旧版 PowerShell 没有 `curl.exe` 或无法连接 GitHub 时，可用浏览器打开上表的 Win7 直链。核对文件大小为 `338149774` 字节，SHA-256 为 `13244831019a4565e79ea95d29eed8aa74734d59248abbc37f8fce281b36a5e1`。下载或校验失败时保留错误提示，不要改装普通版。
3. 启动校验通过的安装器，选择「一键安装」，等待安装完成。若提示缺少系统补丁，请先按提示处理。完成后从开始菜单打开「一二与布布 · Win7 兼容版」。

### macOS 12 及以上

1. Apple 芯片选 `arm64.dmg`，Intel 选 `x64.dmg`。若系统信息与当前终端显示的架构不同，以「关于本机」里的芯片为准。
2. 挂载镜像，将「一二与布布.app」复制到「应用程序」。升级时先退出旧版。推出镜像后从「应用程序」启动，核对应用版本为 `136.0.0`。
3. 如果系统拦截未公证的应用，请向用户说明「已复制，尚未启动」，保留系统保护设置，参阅 [Apple 的说明](https://support.apple.com/zh-cn/102445)。

### 银河麒麟桌面版 amd64 / arm64

1. 仅在银河麒麟桌面 DEB 系统且 `dpkg --print-architecture` 返回 `amd64` 或 `arm64` 时继续。用 `dpkg-deb -f ./YierBubu-v136-Kylin-amd64.deb Package Version Architecture` 核对包名 `yierbubu-kylin`、版本 `136`，并确认架构与系统一致。下方以 amd64 为例。ARM64 电脑请将两条命令中的文件名都换成 `YierBubu-v136-Kylin-arm64.deb`。
2. 在下载目录执行 `sudo apt-get --no-remove install ./YierBubu-v136-Kylin-amd64.deb`，或用系统安装器打开 DEB。授权由用户在系统提示中完成。
3. 通过 `dpkg-query -W -f='${Status} ${Version}' yierbubu-kylin` 确认结果为 `install ok installed 136`，再以普通用户从应用菜单启动「一二与布布桌宠」。

## Windows 10 / 11 x64 离线安装与断点续传

安装包内置 .NET 桌面运行时，下载后可离线安装。手动安装请先打开[最新正式版发布页](https://github.com/bubuyier520/yierbubu-releases/releases/latest)，确认下载的文件名和安装窗口中的版本号与发布页一致。以下大小和校验值仅适用于 **v139**。

- **安装包大小** 110,136,048 字节
- **SHA-256** `06a6a1ba24cbe5d49cd3b9f99eb0cb741ead898a1dce177755448b9319a8f579`

**桌面台球按需启用**　安装桌宠时不会自动安装微软 VC++ 运行库。原目录升级时，若系统运行库偏旧，完整且通过校验的旧球桌仍可使用。若「放松一下」旁显示「台球待启用」，点击并确认后才会从微软官网下载约 18 MB 的运行库。按提示安装后重新打开右键菜单即可。取消只会暂时停用台球，其他功能照常使用。

### 用 PowerShell 下载并安装

下面的命令仅适用于 Windows 10 / 11 x64。其他系统请使用上表对应的安装包。

在 PowerShell 中运行下面整段命令。每次都会查询 GitHub 的最新正式版，下载后校验文件大小、SHA-256 和安装包版本，再打开安装窗口。网络中断后重跑同一段命令可继续下载。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $installDir = ''  # 未指定时留空。要安装到 D 盘可填 'D:\YierBubu'
    $setupArgs = '/NORESTART'
    if ($installDir -ne '') {
        if ($installDir -match '^[a-z]:[\\/]*$') { $installDir = $installDir.Substring(0, 2) + '\YierBubu' }
        if ($installDir -notmatch '^[a-z]:[\\/]' -or $installDir -match '["\r\n]') {
            throw '请指定完整安装路径，例如 D:\YierBubu。'
        }
        $installDir = [IO.Path]::GetFullPath($installDir)
        $drive = [IO.Path]::GetPathRoot($installDir)
        if (!(Test-Path -LiteralPath $drive -PathType Container)) { throw "本机无法访问 $drive，请检查目标磁盘。" }
        if ($installDir -eq $drive) { $installDir = Join-Path $drive 'YierBubu' }
        $setupArgs += ' /DIR="' + $installDir.TrimEnd('\') + '"'
    }
    $PSNativeCommandUseErrorActionPreference = $false
    $repo = 'bubuyier520/yierbubu-releases'
    $api = "https://api.github.com/repos/$repo/releases"
    $curlOptions = @('--disable', '--fail', '--silent', '--show-error', '--proto', '=https',
        '--connect-timeout', '12', '--header', 'Cache-Control: no-cache')

    function Read-StableRelease([string]$uri, [string]$accept = 'application/vnd.github+json', [int]$timeout = 15) {
        try {
            $json = curl.exe @curlOptions --no-show-error --max-time $timeout --max-filesize 1048576 --header "Accept: $accept" $uri
            if ($LASTEXITCODE -ne 0) { return }
            $r = ($json -join [Environment]::NewLine) | ConvertFrom-Json -ErrorAction Stop
            if ($r -is [pscustomobject] -and $r.tag_name -cmatch '\Av[1-9][0-9]{0,8}\z' -and
                $r.draft -is [bool] -and !$r.draft -and $r.prerelease -is [bool] -and !$r.prerelease) {
                return $r
            }
        } catch { return }
    }

    $nonce = [guid]::NewGuid().ToString('N')
    $latest = Read-StableRelease "$api/latest?check=$nonce"
    $index = Read-StableRelease "https://api.github.com/repos/$repo/contents/latest.json?ref=main&check=$nonce" 'application/vnd.github.raw+json' 8
    if ($index.platform -cne 'windows-x64') {
        $index = Read-StableRelease "https://raw.githubusercontent.com/$repo/main/latest.json?check=$nonce" 'application/json' 8
    }
    if ($index.platform -cne 'windows-x64') { $index = $null }
    $page = "https://github.com/$repo/releases"
    $target = curl.exe @curlOptions --no-show-error --max-time 8 --output NUL --write-out '%{redirect_url}' "$page/latest?check=$nonce"
    $pageTag = ''
    if ($LASTEXITCODE -eq 0 -and $target -cmatch ('\A' + [regex]::Escape($page) + '/tag/(v[1-9][0-9]{0,8})(?:\?.*)?\z')) {
        $pageTag = $Matches[1]
    }

    # 只比较本次查询的正式版号，单个入口返回旧缓存时优先使用较新的版本。
    $tag = @($latest.tag_name, $index.tag_name, $pageTag) | Where-Object { $_ } |
        Sort-Object { [int]$_.Substring(1) } -Descending | Select-Object -First 1
    if (!$tag) { throw '无法查询 Windows 最新正式版，请稍后重试或打开 GitHub 最新发布页。' }
    $sources = @(@($latest, $index) | Where-Object { $_.tag_name -ceq $tag })
    if (!$sources.Count) {
        $exact = Read-StableRelease "$api/tags/$($tag)?check=$nonce"
        if ($exact.tag_name -cne $tag) { throw "无法核对 $tag 的发布信息，请稍后重试。" }
        $sources = @($exact)
    }

    $name = "YierBubu-Setup-$tag-Windows-x64-Offline.exe"
    $url = "$page/download/$tag/$name"
    $asset = $null
    foreach ($source in $sources) {
        $files = @($source.assets | Where-Object { $_.name -ceq $name -and $_.state -ceq 'uploaded' })
        if ($files.Count -ne 1 -or $files[0].browser_download_url -cne $url -or
            $files[0].id -notmatch '\A[1-9][0-9]*\z' -or $files[0].size -notmatch '\A[1-9][0-9]*\z' -or
            $files[0].digest -notmatch '\Asha256:[0-9a-f]{64}\z') {
            throw "无法确认 $tag 的 Windows x64 安装包，请刷新发布页。"
        }
        if ($asset -and ($asset.digest -ne $files[0].digest -or $asset.size -ne $files[0].size)) {
            throw "$tag 安装包的校验信息不一致，请稍后重试。"
        }
        $asset = $files[0]
    }
    $size = [long]$asset.size
    $sha256 = $asset.digest.Substring(7)
    $downloads = Join-Path $env:USERPROFILE 'Downloads'
    [void][IO.Directory]::CreateDirectory($downloads)
    $file = Join-Path $downloads $name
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
            curl.exe @curlOptions --location --proto-redir '=https' --continue-at - --speed-limit 1024 --speed-time 35 --max-filesize $size --output $partial $downloadUrl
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
    $setup = Start-Process -FilePath $file -ArgumentList $setupArgs -Wait -PassThru
    if ($setup.ExitCode -ne 0) { throw "安装未完成，退出码 $($setup.ExitCode)。" }
    "一二与布布 $tag 安装完成。"
}
```
