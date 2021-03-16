# Welcome to use Office Tool Plus.

Office Tool Plus is a powerful and useful tool to deploy Office.

Supports custom deployment and activation of the following products:

- Microsoft 365
- Office 2016, 2019, 2021
- Visio 2016, 2019, 2021 & Online Plan 2
- Project 2016, 2019, 2021 & Online Desktop Client

**Before you start deploying Office, you need to determine how to activate your Office.**

If you have a vaild license, select the product you purchased and install it, such as Office 2019 Pro Plus Volume or Office 2019 Home Student.

If you have not purchased any products, just select **Microsoft 365 Apps for Enterprise**, later we will guide you on how to activate Office.

Visio and Project is the same. if you don't know how to choose Visio and Project, select *VisioProRetail* or *ProjectProRetail*.

## Deploy Office

### Add Products

Now you should know how to select Office products, click add a product and select the product you want. If you want to add Visio or Project, just add product one more time.

### Select Applications

***Groove*** stands for **OneDrive for Business**. ***Lync*** stands for **Skype for Business**.

I have only one suggestion: choose any application you can understand, if you're not sure, try searching for it on Google.

### Add Language Packs

That's very easy to understand. Do not check **Deploy proofing tools only** if you don't know about it.

### Choose How to Deploy Office

You can find **Deploy mode** in the right panel.

`For a new installation, install after download is suggested.` Otherwise, install while downloading is suggested.

### Choose Architecture

For better compatibility, 32-bit of Office is suggedted.

> For more information, visit [Choose between the 64-bit or 32-bit version of Office.](https://support.microsoft.com/en-us/office/choose-between-the-64-bit-or-32-bit-version-of-office-2dee7807-8f95-4d0c-b5fe-6c6f49b8d261)

### Choose Channel

**Current Channel** is the best choice for Microsoft 365 / Office 2016 / Office 2019 (Retail), if you want to install Office 2019 Volume, you must select Office 2019 Perpetual Enterprise channel.

> For more information, visit [Overview of update channels for Microsoft 365 Apps](https://docs.microsoft.com/en-us/deployoffice/overview-update-channels)

`That's all, now you can deploy Office.`

## Activate Office

If you have a vaild license, open Office application and login your Microsoft account to activate Office.

Want to use Office for FREE? Please choose one to do:

### Activate Office automatically

Press <kbd>Ctrl + P</kbd> to open command line, then input the following commands, press <kbd>Enter</kbd> to process.

Activate Office, Visio and Project using Mondo 2016 licenses:

``` txt
/osppilbyid MondoVolume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

Activate Office 2019:
``` txt
/osppilbyid ProPlus2019Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

Activate Visio 2019:
``` txt
/osppilbyid VisioPro2019Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

Activate Project 2019:
``` txt
/osppilbyid ProjectPro2019Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

### Activate Office manually

1. Install **Office 2016 Mondo Volume** licenses (you can choose other licenses, but it MUST be volume edition).
2. Set KMS host to **kms8.MSGuides.com** and save.
3. Click **Activate** button.

### Activate MS Store edition of Office

1. Download licenses packs from [our official website](https://download.coolhub.top/Extensions/License_Packs/)
2. Install other licenses by Office Tool Plus, on Activate -> License management -> submenu of Install licenses.
3. Install key, it is attached on ZIP archive.
4. Set KMS host to **kms8.MSGuides.com** and save.
5. Click **Activate** button.

> Why we choose Office 2016 Mondo Volume? It's the best license besides Office 365.

## The End

Now everything is done. Enjoy your Office now!

If you have any questions, you can open a new issue and ask for answer.
