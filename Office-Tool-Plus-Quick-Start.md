# Quick installation of Office

Before start installation, do the following things:

- Uninstall your all Office products.
- Clear Office activation information (on activate page -> license management -> sub-menu -> clear activation).
- Reset Office settings (on toolbox page -> Restore Office settings to defaults).

**Before you start deploying Office, you need to determine how to activate your Office.**

If you have a valid license, select the product you purchased and install it, such as Microsoft 365 Family or Office 2019 Home Student.

> Why we need to choose 2016 Retail for 365? Because Visio Online Plan 2 is *VisioProRetail*, Project Online Desktop is *ProjectProRetail*.

> Later please login your Microsoft account to activate Office.

If you want to activate Office via KMS, you have two choices:

1. Install Office 2019/2021 volume product, you need to select Office 2019/2021 Perpetual Enterprise channel, Visio or Project is the same, select 2019/2021 volume edition.
2. Install Microsoft 365 Apps for enterprise. For Visio or Project, please select Retail edition, such as Visio Professional 2016 (VisioProRetail).

> No matter what you choose, later we will guide you on how to activate Office.

## Deploy Office

### Add Products

Now you should know how to select Office products, click add a product and select the product you want. If you want to add Visio or Project, just add product one more time.

### Select Applications

***Groove*** stands for **OneDrive for Business**. ***Lync*** stands for **Skype for Business**.

I have only one suggestion: choose any application you can understand, if you're not sure, try searching for it on Google.

### Add Language Packs

That's very easy to understand. Do not check **Deploy proofing tools only** if you don't know about it.

### Choose Architecture

For better compatibility, 32-bit of Office is suggested.

> For more information, visit [Choose between the 64-bit or 32-bit version of Office.](https://support.microsoft.com/en-us/office/choose-between-the-64-bit-or-32-bit-version-of-office-2dee7807-8f95-4d0c-b5fe-6c6f49b8d261)

### Choose Channel

**Current Channel** is the best choice for Microsoft 365 / Office 2016 / Office 2019/2021 (Retail), if you want to install Office 2019/2021 Volume, you must select Office 2019/2021 Perpetual Enterprise channel.

> For more information, visit [Overview of update channels for Microsoft 365 Apps](https://docs.microsoft.com/en-us/deployoffice/overview-update-channels)

`That's all, now you can deploy Office.`

## Activate Office

If you have a valid license, open Office application and login your Microsoft account to activate Office.

Want to activate Office via KMS? Please choose one to do:

<details>
<summary>Activate Office automatically</summary>

Open command box like that:

![command](https://www.coolhub.top/wp-content/uploads/2021/07/command-box.png)

Input the following commands, press <kbd>Enter</kbd> to process.

Activate Microsoft 365 (includes Visio and Project):
``` txt
/osppilbyid MondoVolume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

> Why we need to choose MondoVolume license for Microsoft 365? Because Office Mondo 2016 gives us access to all the features of Office, just like 365. So why not choose it and enjoy it?

Activate Office 2021:
``` txt
/osppilbyid ProPlus2021Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

Activate Visio 2021:
``` txt
/osppilbyid VisioPro2021Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
```

Activate Project 2021:
``` txt
/osppilbyid ProjectPro2021Volume /osppsethst:kms.loli.beer /osppsetprt:1688 /osppact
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

</details>

<details>
<summary>Activate Office manually</summary>

1. Install **Office 2019/2021 Volume** licenses, if you have Microsoft 365 installed, please install Office Mondo 2016 Volume license.
2. Set KMS host to **kms.loli.beer** and save.
3. Click **Activate** button.

> You must select a volume license to activate your Office.

> Why we need to choose MondoVolume license for Microsoft 365? Because Office 2016 Mondo gives us access to all the features of Office, just like 365. So why not choose it and enjoy it?

> For more KMS hosts, you can visit [KMS List](https://www.coolhub.top/tech-articles/kms_list.html).

</details>

## The End

Now everything is done. Enjoy your Office now!

If you have any questions, you can open a new issue and ask for answer.
