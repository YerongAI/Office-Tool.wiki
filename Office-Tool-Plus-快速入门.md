# 欢迎使用 Office Tool Plus.

Office Tool Plus 是一个强大且实用的 Office 部署工具.

支持部署以下产品:

- Microsoft 365
- Office 2016, 2019, 2021
- Visio 2016, 2019, 2021 & Online Plan 2
- Project 2016, 2019, 2021 & Online Desktop Client

**在开始部署之前，你需要决定如何激活 Office**

如果您已购买 Office，安装您所购买的 Office 产品，例如 Office 2019 Pro Plus Volume 或 Office 2019 Home Student.

如果你没购买 Office，但是又想用？那就装 Microsoft 365 Apps for Enterprise，后面教你怎么激活。

Visio 和 Project 同理。

## 部署 Office

### 添加产品

现在你应该知道自己该选择什么产品了，添加产品并选择你所需要的产品即可，如果需要安装 Visio 或 Project，再加一个产品。

### 选择应用程序

***Groove*** 代表 **OneDrive for Business**. ***Lync*** 代表 **Skype for Business**.

我只有一个建议: 只选择你看得懂的应用程序，如果不确定，你可以自己去百度了解。

### 添加语言包

这很简单，就不用我啰嗦了。如果你不确定 **仅部署校对工具** 有啥用，那就不要勾选。

### 选择如何部署 Office

在部署页面的右边，有一个部署模式。

`如果你现在是全新安装 Office，建议使用下载后安装。` 其他时候，选择下载时安装即可。

### 选择体系结构

为了更好的兼容性，32 位 Office 是推荐的。

> 若要获取更多信息，请访问 [选择 64 位或 32 位版本的 Office](https://support.microsoft.com/zh-cn/office/%E9%80%89%E6%8B%A9-64-%E4%BD%8D%E6%88%96-32-%E4%BD%8D%E7%89%88%E6%9C%AC%E7%9A%84-office-2dee7807-8f95-4d0c-b5fe-6c6f49b8d261)

### 选择通道

**当前通道** 是 Microsoft 365 / Office 2016 / Office 2019 (Retail) 最佳的通道，如果你需要安装 Office 2019 批量版，那你必须选择 Office 2019 企业长期版通道.

> 若要获取更多信息，请访问 [Microsoft 365 应用版的更新通道概述](https://docs.microsoft.com/en-us/deployoffice/overview-update-channels)

`好了，设置完毕后，现在你就可以开始安装 Office 了`

## 激活 Office

如果你已经购买了 Office，打开一个 Office 应用程序并登录微软账号即可。

想要白嫖 Office？从以下三个步骤中选择一个进行操作：

### 自动激活

在 Office Tool Plus 中，按下 <kbd>Ctrl + P</kbd> 以打开命令面板，然后输入以下命令，回车以执行操作：

激活 Office, Visio 和 Project:

``` txt
/osppilbyid MondoVolume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

激活 Office 2019

``` txt
/osppilbyid ProPlus2019Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

激活 Visio 2019

``` txt
/osppilbyid VisioPro2019Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

激活 Project 2019

``` txt
/osppilbyid ProjectPro2019Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

### 手动激活 Office

1. 安装 **Office Mondo 2016 Volume** 许可证，你可以不选这个，但必须是 Volume 许可证。
2. 设置 KMS 主机为：kms.loli.beer，并保存设置。
3. 点击激活按钮，等待激活完成。

### 激活应用商店版本的 Office

1. 从[我们的网站](https://download.coolhub.top/Extensions/License_Packs/)下载许可证包
2. 从 Office Tool Plus 中安装你下载的许可证，在 *激活 -> 许可证管理 -> 安装许可证的子菜单 -> 安装其他许可证。*
3. 安装产品密钥，在压缩包中已附带。
4. 设置 KMS 主机为：kms.loli.beer，并保存设置。
5. 点击激活按钮，等待激活完成。

> 为什么我们要选择 Office 2016 Mondo Volume? 因为这是除了 Microsoft 365 之外最好的产品。

## 结语

现在，所有的事情都做完了，好好享受你的 Office 即可。

如果你有任何疑问，你可以提交一个 issue 以寻求帮助。
