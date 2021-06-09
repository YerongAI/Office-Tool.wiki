# 快速安装 Office

开始安装之前，请做好以下事项：

- 卸载当前的 Office.
- 清除当前的 Office 激活信息 (在激活页面 -> 许可证管理 -> 子菜单 -> 清除激活信息).
- 重置 Office 为默认设置 (在工具箱页面 -> 重置 Office 设置为默认值).

**开始部署 Office 之前，你需要决定你将如何激活你的 Office.**

如果你已经购买了 Office 或者有正版授权，例如 Microsoft 365 家庭版或 Office 2019 家庭学生版，安装你买的版本即可。

如果你想使用 KMS 激活，请务必安装批量版产品，例如 Office 专业增强版 2021 - 批量版，稍后我们将会教你如何激活。

Visio 和 Project 同理。

## 部署 Office

### 添加产品

上面说了，该怎么加就怎么加。如果需要 Visio 或 Project，再添加一个产品即可。

### 应用程序

***Groove*** 代表 **OneDrive for Business**. ***Lync*** 代表 **Skype for Business**.

最简单的建议：只选择你看得懂的程序，如果想知道更多，你可以尝试去 Google 或 Bing 搜索。

### 添加语言

这个就很简单了，加就行。如果不了解功能，不要选中**仅部署校对工具**。

### 选择体系结构

为了获得更好的兼容性，建议选择 32 位的 Office.

> 获取更多信息请访问[选择 64 位或 32 位版本的 Office](https://support.microsoft.com/zh-cn/office/%e9%80%89%e6%8b%a9-64-%e4%bd%8d%e6%88%96-32-%e4%bd%8d%e7%89%88%e6%9c%ac%e7%9a%84-office-2dee7807-8f95-4d0c-b5fe-6c6f49b8d261)

### 通道

**当前通道** 是 Microsoft 365 / Office 2016 / Office 2019/2021 (Retail) 的默认通道，也是建议选择的通道。如果你需要安装 Office 2019/2021 批量版，你必须选择 Office 2019/2021 企业长期版通道。

> 获取更多信息请访问 [Microsoft 365 应用版的更新通道概述](https://docs.microsoft.com/zh-cn/deployoffice/overview-update-channels)

`现在，你可以开始部署 Office 了。`

## 激活 Office

如果你有正版许可，直接打开 Office 应用程序并登录微软账号即可。

针对 KMS 激活，请在以下两者中选择一种方式执行。推荐优先选择自动激活：

<details>
<summary>自动激活 Office</summary>

像这样，打开命令框：

![command](https://www.coolhub.top/wp-content/uploads/2021/05/command-box.png)

在下列命令中选择并输入，然后回车执行：

激活 Office 2021:
``` txt
/osppilbyid ProPlus2021Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

激活 Visio 2021:
``` txt
/osppilbyid VisioPro2021Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

激活 Project 2021:
``` txt
/osppilbyid ProjectPro2021Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

激活 Office 2019:
``` txt
/osppilbyid ProPlus2019Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

激活 Visio 2019:
``` txt
/osppilbyid VisioPro2019Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

激活 Project 2019:
``` txt
/osppilbyid ProjectPro2019Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

针对 Windows 7/8 的专用激活代码：
``` txt
/osppilbyid MondoVolume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```
</details>

<details>
<summary>手动激活 Office</summary>

1. 安装 **Office 2019/2021 Volume** 许可证。
2. 设置 KMS 主机为 **kms.loli.beer** 并保存设置。
3. 点击**激活**按钮。

> 你必须选择批量版许可证才能通过 KMS 激活 Office.

</details>

## 结束

All done, 现在你可以好好享受你的 Office 了。

如果有任何其他问题，你可以提交一个 Issue.
