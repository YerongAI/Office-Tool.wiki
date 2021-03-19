## 什么是应用商店版本的 Office？他和 Click-to-Run 的区别是什么？

- 应用商店版本的 Office 没有 Click-to-Run 服务组件。
- 从应用商店获取更新。
- 组件包含所有语言包，无需额外安装。
- 可以很方便的安装/卸载组件。

但是与此同时，它也有以下缺点：

- 安装包非常大，仅基本包就 3GB 左右，全家桶几乎 10GB.
- 仅能在支持 UWP 应用的 Windows 10 上安装。
- 如果需要使用 KMS 激活，需要自行安装许可证，无法像 Click-to-Run 那样操作。

作为对比，Click-to-Run 版本的 Office 的全家桶安装包仅有 3GB 左右，这是为什么？

因为 Click-to-Run 版本的 Office 语言包是可以自定义的，也就是说，它不会把所有的语言包都安装，仅包含中文一个语言包的话，也就是 300MB 左右的事情。

## 下载应用商店版本的安装包

打开网站：[https://store.rg-adguard.net/](https://store.rg-adguard.net/)

输入这个链接并点击 √ 进行搜索：https://www.microsoft.com/en-us/p/word/cfq7ttc0k7c7

搜索结果应该是一个比较长的列表，在这里我们首先要寻找的是 appxbundle 文件，而不是 BlockMap 文件。

**从列表的最底部找到 Microsoft.Office.Desktop.**，它是最基础的包，是一定要下载并安装的。然后你才能够下载并安装其他应用程序。

不确定应该下载哪个？仔细看，一个产品有三个版本，最后一个是最新版，我们只需要下载这个即可。

如果你直接点击无反应，可以先右键，再选择 *链接另存为...*

## 激活

如果你有正版授权，直接登录你的微软账号或者输入密钥即可。

需要使用其他激活方法？请参照[快速入门](https://github.com/YerongAI/Office-Tool/wiki/Office-Tool-Plus-%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)文章。