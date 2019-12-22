# 部署 Office 说明

在这里，您可以管理当前已安装的 Office 产品和语言包。如果没有安装 Office，则可以进行全新安装。**由于微软限制，Office 仅可以安装在系统盘上。**

您可以在版本信息中查询当前每个通道上 Office 发布的版本以及发布日期。查询完毕后，您可以在下载或者安装时选择历史版本。默认安装最新版本。

## 目录

1. 安装模块说明
2. 通道设置说明
3. 全新安装说明
4. 增删产品/语言说明
5. Office 365 产品 ID 对照表
6. 安装文件说明
7. Office 配置说明

## 安装模块说明

Office 部署工具是微软官方发布的一个用于部署 Office 的工具，其中 Office Tool Plus 几乎支持其所有的参数设定。
Office Tool Plus 模块是我们自行编写的一个安装 Office 的小模块，虽然功能没有 Office 部署工具的全面，但是也可以确保 Office 可以顺利安装。

[Office 部署工具官方网站](https://aka.ms/ODT)

[Office 部署工具的配置选项](https://docs.microsoft.com/zh-cn/DeployOffice/configuration-options-for-the-office-2016-deployment-tool)

[Office 自定义工具](https://config.office.com)

**欲从 Windows 7 上安装 Office 2019 批量版，请务必使用 Office Tool Plus 模块！**

`当您使用 Office 部署工具安装时遇到无法解决的问题，不妨试一下 Office Tool Plus 安装模块哦！`

## 通道设置说明

`Office, Visio, Project 2019 批量版产品只支持安装在 Office 2019 企业长期版通道上，并且不可以与其他产品混装（比如 Office 365）`。
如果在安装了 Office 365 的同时也想使用 Visio 的话，请选择 Visio 2016 零售版或 2016 批量版（Project 同理）。

Office 2016/2019 (零售)/365 产品可以选择其他的通道（只要不是 Office 2019 企业长期版就完事了），推荐使用每月通道，不在乎新功能的办公人士可以选择半年通道。**如果您因为使用定向通道或者测试版通道而遇到 Office 出现问题的情况，请自行解决。**

## 全新安装说明

全新安装时，点击添加产品，选择一个自己想安装的产品。产品里可能会包含一个或者多个应用程序，如果您不希望安装这些应用程序，请将其取消勾选。**其中，Groove 代表 OneDrive for Business，Lync 代表 Skype for Business。**

全新安装时，如果不指定语言包，则 Office Tool Plus 会默认匹配系统语言。如果 Office 不能完全适配当前系统的语言，则会默认加装 [en-us] - English (US) 作为主要语言。
`当您添加语言时，请确保您选择了一个主要语言。`

全新安装时，**若您选择的是 Office 2019 批量版产品，请确保您的通道是 Office 2019 企业长期版通道，否则会无法正常安装！**Office 2019 零售版可以选择其他通道。

## 增删产品/语言说明

当您的计算机上已经安装 Office 时，您可以通过 Office Tool Plus 增删产品。

### 增加产品/语言

如果您需要增加产品或者语言，直接新增产品/语言，并按照自己的想法/要求直接选择即可。`注意：为了避免出现问题，请不要添加已安装的产品/语言。`

### 修改应用程序

如果您需要修改应用程序，请首先选中这个产品，然后将不需要的应用程序取消勾选，将需要添加的选上，然后开始部署即可。

### 卸载产品/语言

在列表中，勾选自己想卸载的产品/语言，随后通过开始部署按钮右侧的菜单，点击 *卸载选中的产品/语言* 即可。

## Office 365 产品 ID 对照表

```txt
Office 365 专业增强版	O365ProPlusRetail
Office 365 企业版 E3	O365ProPlusRetail
Office 365 企业版 E4	O365ProPlusRetail
Office 365 企业版 E5	O365ProPlusRetail
Office 365 中型		O365ProPlusRetail
Office 365 商业版	O365BusinessRetail
Office 365 商业高级版	O365BusinessRetail
Office 小型企业高级版	O365SmallBusPremRetail
Office 365 家庭版	O365HomePremRetail
Office 365 个人版	O365HomePremRetail
```

获取更多信息请访问 [Office 部署工具支持的产品 ID](https://docs.microsoft.com/zh-cn/office365/troubleshoot/administration/product-ids-supported-office-deployment-click-to-run)

## 安装文件说明

安装文件，顾名思义就是 Office 的安装包。Office Tool Plus 支持从微软的 Office CDN 服务器下载 Office 安装文件并制作成 ISO 文件。下载安装文件后，可以使用离线安装，也可以分享安装文件给其他用户，以便节省带宽或者减少时间耗费。

安装文件包含 Office, Visio 以及 Project，从 Office 2019 企业长期版通道下载的安装文件仅可以用来安装 Office 2019 批量版，其他通道的安装文件可以用于安装 Office 2016, 365 以及 2019 零售版。

若要下载 Office 安装文件，请根据自己的需要配置体系架构，通道，语言默认匹配系统语言。Office Tool Plus 默认设置好，您可以直接开始下载安装文件。

![下载安装文件](https://server.coolhub.top/OfficeTool/images/zh-cn/DownloadPanel.png)

### 获取更多信息请访问以下网站

[Office 365 的更新通道概述](https://docs.microsoft.com/zh-cn/DeployOffice/overview-of-update-channels-for-office-365-proplus)

[Office 365 更新历史记录](https://docs.microsoft.com/zh-cn/officeupdates/update-history-office365-proplus-by-date)

[Office 2019 更新频道概述](https://docs.microsoft.com/zh-cn/DeployOffice/office2019/update#update-channel-for-office-2019)

## 下载安装文件

Office Tool Plus 除了支持使用 Office 部署工具下载安装文件外，还内置了迅雷程序，方便用户快速下载 Office 安装文件。两者在基本功能上没有什么区别，`但仅有迅雷支持显示下载进度，支持设定速度限制以及支持单独设置代理。`如果迅雷下载出现了问题，请将引擎切换为 Office 部署工具。

### 迅雷下载限速设置

若要在使用迅雷下载时设置速度限制，请在下载时点击下载速度，随后即可在弹出来的提示框中设定限速。若要解除限速，请输入 0。

## Office 配置说明

`在部署页面的最右侧，可以呼出 Office 配置面板。`
Office Tool Plus 支持对 Office 的更新通道进行修改，也支持修改 Office 中显示的账户所有者。修改之后，点击保存以应用设置。

如果您的 Office 无法正常使用，可以在此处尝试修复 Office。

**Note：如果你点击了重新读取，左侧的产品和语言数据会重新载入，一些设置将会被重置为默认值。**

# 激活 Office 说明

若您使用本工具激活失败，首先检查自己操作是否有误，下方说明中有 Office 的激活步骤说明，若您确定您的操作无误但又无法激活 Office，建议检查系统是否有问题。激活成功后，Office 各项功能均可正常使用，可以登录微软账号。

## 目录

1. 安装证书（转换授权）
2. 激活证书（激活 Office）
3. 检查 KMS 可用性
4. 查询激活状态
5. 清除 Office 激活信息
6. 常见错误以及解决办法
7. GVLK 列表

## 安装证书

安装某个证书以后，即可使用对应该证书的密钥进行激活。
举个例子：比如要转换 Office 2016 Retail -> Office 2016 Volume，直接安装 Office 2016 Volume 许可证即可完成转换。
安装完成后，旧的证书并不会被覆盖，因此通过此操作可以做到多证书授权共存。

点击旁边的省略按钮可以自定义选择并安装证书。

`注意：只有当计算机上安装了基于 Click to Run 版本的 Office 时，OTP 才会读取 Office 证书并在下拉框中显示。否则 OTP 仅会显示内置的 Volume (批量版) 证书。`

## Office 激活方法以及步骤

`请注意：所有 Office 365 产品仅可通过登录账号激活，Office Tool Plus 仅支持管理激活，不负责激活。`

### 密钥在线激活步骤

`激活前，请确保您的密钥有效以及 Office 版本对应。`将密钥输入，并点击安装密钥，然后点击激活，Office 将成功激活。此过程亦可以在 Office 内完成。
激活成功后，Office 将会一直保持激活状态。

### 电话激活步骤

安装密钥，`确保其可以用于电话激活`。在安装密钥按钮的菜单中，点击查看安装 ID，使用此 ID 在微软提供的方式内获取 确认 ID，然后安装 确认 ID，若 确认 ID 和 安装 ID 对应，Office 即可成功离线激活。
激活成功后，Office 将会一直保持激活状态。

### KMS 激活步骤

激活前，请确保您的 Office 是批量版，如果不确定，请安装对应的 批量（Volume）证书，比如你要激活 Office 2016 就安装 Office 2016 Volume 证书，`然后设定一个 KMS 地址`，当一切配置无误、网络正常、服务器正常的情况下，点击激活按钮，Office 将会顺利激活。

`KMS 激活成功后，Office 会默认 7 天与服务器连接一次并自动续期，最大持续激活时间为 180 天。此步骤由 Windows 自行完成，无需人工干涉，也没有任何后台程序驻留。`

## 检测 KMS 可用性

输入一个 KMS 地址，然后在按钮菜单中点击检测 KMS 可用性。

一般情况下会返回如下的结果：
Connecting to 192.168.123.1:1688 ... successful
Sending activation request (KMS V4) 1 of 1  -> 03612-00206-524-247319-03-1100-14393.0000-2802018

其中 successful 表示可以正常连接到服务器，Sending activation request 则表示服务器可以正常响应激活请求。

如果检测没有返回结果或者返回的结果不完整，则表示此 KMS 服务器或者网络可能存在问题。

## 查询 Office 激活状态

点击 *显示激活信息* 可以查询已安装密钥的许可证的信息。
`当许可证状态为 ---已许可--- 时，表示 Office 已激活，其他所有的状态都是未激活。`

## Office 激活信息管理

### 卸载 Office 产品密钥

点击 *显示激活信息* 以查询已安装密钥的许可证的信息。

将不需要的授权的最后五位数密钥复制，将其粘贴到密钥框中，然后在按钮菜单中选择卸载密钥，即可清除此激活信息。

![卸载产品密钥](https://coolhub.top/wp-content/uploads/2019/11/卸载产品密钥.png)

### 清除 Office 产品密钥

在密钥管理的按钮菜单中，可以卸载所有密钥。
卸载所有密钥后，Office 会回到未激活的状态，您需要重新激活 Office。

### 清除 Office 许可证

在证书管理的按钮菜单中，可以清除所有许可证。
清除许可证后，第一次打开 Office 应用程序需要修复以重新安装默认的许可证。
或者您可以手动安装许可证，安装完毕后，可以重新激活 Office。

**清除激活状态会将密钥和证书一并清除。**

## 常见错误以及解决办法

错误代码：0xC004F074
错误原因：未知
解决办法：重装`原版`系统，并且`不再使用 KMS 破解软件激活 Windows`。

错误代码1：0x8007007B
错误原因：文件名、目录名或卷标语法不正确
错误代码2：0x8007232B
错误原因：DNS 名称不存在
错误代码3：0x8007000D
错误原因：数据无效
解决办法：在工具箱内修复 Office 的激活，然后再设定 KMS 服务器地址，再进行激活操作

错误提示：没有在此计算机上发现 Office 批量许可证
错误原因：没有安装 Office 批量许可证，无法使用 MAK 或者 KMS 激活
解决办法：安装 Office 批量许可证（Volume）

错误提示：软件授权服务报告许可证未安装
错误原因：这个许可证安装的是默认的密钥
解决办法：如果您正在尝试激活试用许可（伪 Office 365），此问题无需解决。
　　　　　否则，您应更换一个有效密钥。

错误提示：软件授权服务报告未找到产品 SKU
错误原因：许可证没有安装，或者密钥和证书不对应
解决办法：安装对应的授权证书，或者更换其他密钥
　　　　　如果您在安装证书过程中出现此错误，则应该按照下面的解决方法操作👇

错误提示1：发生未知错误
错误提示2：软件授权服务报告许可证使用失败
错误原因：Windows Insider 的 Bug，导致 Office 无法正常验证激活信息
解决办法：将 Software Protection 服务停止，然后将 C:\Windows\System32\spp\store_test\2.0 下的三个 (.dat) 文件删除（有一个隐藏的）。然后再重新进行一切激活操作

错误提示：An error occurred while making the connection.
　　　　　错误代码：-2147023838
错误原因：系统关键服务被禁用
解决办法：在“服务”中将 Windows Management Instrumentation 服务启用，启用后，再次尝试操作。

## GVLK 列表

使用 GVLK 之前，请确保您的 Office 为批量版
如您不知是否为批量版，请安装对应的 Volume 证书，然后再使用 GVLK
使用 KMS 激活必须要配置一个 KMS 服务器地址，否则无法激活 Office。

获取更多信息请访问 [用于 Office 2019 和 Office 2016 的 KMS 和基于 Active Directory 激活的 GVLK](https://docs.microsoft.com/zh-cn/DeployOffice/vlactivation/gvlks)

```txt
Office 2019 GVLK

Office Pro Plus 2019	NMMKJ-6RK4F-KMJVX-8D9MJ-6MWKP
Office Standard 2019	6NWWJ-YQWMR-QKGCB-6TMB3-9D9HK
Project Pro 2019		B4NPR-3FKK7-T2MBV-FRQ4W-PKD2B
Project Std 2019		C4F7P-NCP8C-6CQPT-MQHV9-JXD2M
Visio Pro 2019		9BGNQ-K37YR-RQHF2-38RQ3-7VCBB
Visio Std 2019		7TQNQ-K3YQQ-3PFH7-CCPPM-X4VQ2
Access 2019		9N9PT-27V4Y-VJ2PD-YXFMF-YTFQT
Excel 2019		TMJWT-YYNMB-3BKTF-644FC-RVXBD
Outlook 2019		7HD7K-N4PVK-BHBCQ-YWQRW-XW4VK
PowerPoint 2019	RRNCX-C64HY-W2MM7-MCH9G-TJHMQ
Publisher 2019		G2KWX-3NW6P-PY93R-JXK2T-C9Y9V
Skype for Business	NCJ33-JHBBY-HTK98-MYCV8-HMKHJ
Word 2019		PBX3G-NWMT6-Q7XBW-PYJGG-WXD33

Office 2016 GVLK

Office Pro Plus 2016	XQNVK-8JYDB-WJ9W3-YJ8YR-WFG99
Office Standard 2016	JNRGM-WHDWX-FJJG3-K47QV-DRTFM
Office Mondo 2016	HFTND-W9MK4-8B7MJ-B6C4G-XQBR2
Project Pro 2016		WGT24-HCNMF-FQ7XH-6M8K7-DRTW9
Project Std 2016		D8NRQ-JTYM3-7J2DX-646CT-6836M
Visio Pro 2016		69WXN-MBYV6-22PQG-3WGHK-RM6XC
Visio Std 2016		NY48V-PPYYH-3F4PX-XJRKJ-W4423
Access 2016		GNH9Y-D2J4T-FJHGG-QRVH7-QPFDW
Excel 2016		9C2PK-NWTVB-JMPW8-BFT28-7FTBF
OneNote 2016		DR92N-9HTF2-97XKM-XW2WJ-XW3J6
Outlook 2016		R69KK-NTPKF-7M3Q4-QYBHW-6MT9B
PowerPoint 2016	J7MQP-HNJ4Y-WJ7YM-PFYGF-BY6C6
Publisher 2016		F47MM-N3XJP-TQXJ9-BP99D-8K837
Skype for Business	869NQ-FJ69K-466HW-QYCP2-DDBV6
Word 2016		WXY84-JN2Q9-RBCCQ-3Q3J3-3PFJ6
```

### Office 365 Pro Plus Normal Key

DRNV7-VGMM2-B3G9T-4BF84-VMFTK

# 工具箱操作说明

工具箱里面包含了多种 Office 问题的解决方案，这些功能是根据用户反馈以及实际的操作中总结出来的经验。所以如果您遇到了一些无法解决的 Office 问题，不如尝试下工具箱，但我们并没有办法保证您的问题可以 100% 解决。`在某些问题严重的系统上，您可能需要通过重装系统才能解决问题。`

## 强制移除 Office 说明

**当您可以通过正常操作卸载 Office 时，请不要随意强制移除 Office！**仅当 Office 无法正常卸载时，才应该通过内置的工具/脚本强制删除 Office。此类脚本/工具均收集于微软官方网站，可放心使用！`执行过程中，请不要操作计算机，避免造成脚本/工具的卡顿。`

## 文档转换说明

文档转换需要计算机上安装最新版的 Office。如果您没有安装，则可能无法正常使用此功能！

转换文档原理为代替用户执行打开、另存为、关闭操作。但 Office Tool Plus 无法处理其他的消息，如果转换过程中出现了一些对话框，请手动处理，否则转换将不会继续。`建议将某些提示设置为不再提示。`

由于某些特殊原因，此功能的转换率并不是很高，所以请用户们不要太在意……

## 格式参照表

### Word

```
docx		Word 文档
docm		启用宏的 Word 文档
doc		Word 97-2003 文档
dotx		Word 模板
dotm		启用宏的 Word 模板
dot		Word 97-2003 模板
pdf		PDF 文件
xps		XPS 文档
mht, mhtml	单个文件网页
htm, html	网页
htm, html	筛选过的网页
rtf		RTF 格式
txt		纯文本
xml		Word XML 文档
xml		Word 2003 文档
docx		Strict Open XML 文档
odt		OpenDocument 文本
```

### PowerPoint

```
pptx	PowerPoint 演示文稿
pptm	启用宏的 PowerPoint 演示文稿
ppt	PowerPoint 97-2003 演示文稿
pdf	PDF 文档
xps	XPS 文档
potx	PowerPoint 模板
potm	PowerPoint 启用宏的模板
pot	PowerPoint 97-2003 模板
thmx	Office 主题
ppsx	PowerPoint 放映
ppsm	启用宏的 PowerPoint 放映
pps	PowerPoint 97-2003 放映
ppam	PowerPoint 加载项
ppa	PowerPoint 97-2003 加载项
xml	PowerPoint XML 演示文稿
mp4	MPEG-4 视频
wmv	Windows Media 视频
gif	GIF 可移植网络图形格式
jpg	JPEG 文件交换格式
png	PNG 可移植网络图形格式
tif	TIFF Tag 图像文件格式
bmp	设备无关位图
wmf	Windows 图元文件
emf	增强型 Windows 元文件
rtf	大纲/RTF 文件
pptx	PowerPoint 图片演示文稿
pptx	Strict Open XML 演示文稿
odp	OpenDocument 演示文稿
```

### Excel

```
xlsx		Excel 工作簿
xlsm		Excel 启用宏的工作簿
xlsb		Excel 二进制工作簿
xls		Excel 97-2003 工作簿
csv		CSV UTF-8 (逗号分隔)
xml		XML 数据
mht, mhtml	单个文件网页
htm, html	网页
xltx		Excel 模板
xltm		Excel 启用宏的模板
xlt		Excel 97-2003 模板
txt		文本文件 (制表符分隔)
txt		Unicode 文本
xml		XML 电子表格 2003
xls		Microsoft Excel 5.0/95 工作簿
csv		CSV (逗号分隔)
prn		带格式的文本文件 (空格分隔)
dif		DIF (数据交换格式)
slk		SYLK (符号连链接)
xlam		Excel 加载宏
xla		Excel 97-2003 加载宏
pdf		PDF 文档
xps		XPS 文档
xlsx		Strict Open XML 电子表格
ods		OpenDocument 电子表格
```
