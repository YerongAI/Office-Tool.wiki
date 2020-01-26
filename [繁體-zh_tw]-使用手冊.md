####

> 這些說明都可以在 Office Tool Plus 程式中查閱（在每個功能頁的右上角「說明」）

# 部署

本功能所提供的功能是部署 Office，讓您能便利的管理 Office 各項隱藏設定。若您尚未安裝 Office，也可以進行全新安裝。

*如果需要相關繁體中文教學，請至 [Cotpear Office Tool 目錄](https://www.cotpear.com/p/office-tool-taiwan-official-website.html)，尋找你需要的說明。*

## 主要功能說明

1. 全新安裝 Office
2. 查詢版本資訊
3. 安裝模組
4. 變更產品、語言
5. Office 365 各項產品識別碼對照表
6. 下載安裝文件
7. Office 設定（管理設定）

## 全新安裝 Office

在部署全新安裝時，請在左側介面中，點選「新增產品」，點選後即會看到選擇產品欄，請選擇您想要安裝的產品名稱。另外，由於 Microsoft 的關係，Office 無法修改安裝位址。**請注意，某些產品名稱是一樣的，但識別碼是不同的，請再三確認。**
如果您不希望安裝產品中的某項應用程式，請在選擇欄位下方將該應用程式取消勾選。
**另外，Groove 代表 OneDrive for Business，Lync 代表 Skype for Business。**

`請注意：若您安裝的產品是 Office 2019 大量授權版，請確保您選取的頻道為 Office 2019 永久企業版，否則安裝將會失敗。（其他產品不受限此限制）`

### 選擇安裝語言

在部署全新安裝時，Office Tool Plus 會自動讀取您電腦的使用語言，並使用該語言為 Office 進行安裝。若 Office 完全不支援您電腦的使用語言，Office Tool Plus 將會以 [en-us] - English (US) 作為安裝語言。
若您想要安裝其他語言，請在右側介面中點選「新增語言套件」，並在隨後顯示的畫面中選擇語言（`新增的語言套件類型至少需要一個是選擇「完整」，否則安裝可能會失敗`）。

### 頻道設定

Office 2019, Visio 2019, Project 2019 大量授權版產品僅可以安裝《Office 2019 長期企業版》頻道，並且不可以與其他產品同時存在（安裝）。（其他版本不受限）
如果安裝了 Office 365，也同時想使用 Visio 的話，請選擇 Visio 2016 一般販售版或大量授權版。（Project  同）

若您不在意 Office 每次更新帶來的新功能，建議您選擇半年通道，除此之外，我們推薦您使用每月通道。
**另外，如果您因為使用了任何測試版通道而遭遇 Office 錯誤，請自行承擔。 **

## 查詢版本資訊

您可以點選《版本資訊》中的「查詢版本編號」來查詢各個頻道中的 Office 版本、Office 發布日期。查閱完畢後，您可以在下載安裝文件、安裝 Office 時設定指定版本（預設設定最新版本）。

## 安裝模組
---

Office Tool Plus 提供了多樣式的安裝模組，提供您不同的安裝需求。

### Office 部署工具

Office 部署工具是微軟給予企業部署的工具，Office Tool Plus 大多的功能都是依靠此工具來編寫的。

### Office Tool Plus

Office Tool Plus 模組是我們自己所編寫的小模組，其目的是為了略過 Office 部署工具的某些限制。雖然功能沒有像 Office 部署工具那麼全面，但也可以使 Office 能正常安裝。

**如果您要在 Windows 7 上安裝 Office 2019 大量授權版，請務必使用 Office Tool Plus 模組！**

#### Office Tool Plus 模組中不支援的功能

- 不支援安裝完成後新增工具列捷徑
- 不支援記錄功能（及選項設定）
- 不支援設定管理器
- 不支援設定更新截止時間
- 不支援變更架構
- 不支援強制更新
- 不支援移除現有的 MSI 版本的 Office
- 不支援安裝與先前 MSI 版本的相同的語言

---

當您在使用 Office 部署工具時遭到問題，也不妨使用 Office Tool Plus 模組嘗試安裝喔！

[Office 部署工具概觀↗](https://aka.ms/ODT)

[Office 部署工具的設定選項↗](https://docs.microsoft.com/zh-tw/DeployOffice/configuration-options-for-the-office-2016-deployment-tool#product-element)

[Office 部署設定工具↗](https://config.office.com)


## 變更產品、語言

當您的電腦中已安裝 Office，則您就可以使用 Office Tool Plus 來新增或移除產品。

### 新增產品、語言

如果您需要多個產品或語言，請直接在該功能區點選「新增」，依照您的想法設定該視窗所顯示的內容即可。`請注意：為了避免發生錯誤，請不要重複安裝任何產品、語言。`

### 修改產品（應用程式）

如果您安裝了包含數個應用程式的產品（例如 Office 365，包含了 Word, PowerPoint, Excel, Outlook  等產品），當您需要解除安裝某個應用程式，請先選取該產品，再取消選取該應用程式，然後點選「開始部署」即可。

### 移除產品、語言套件

勾選您想解除安裝的產品或語言，再點選「開始部署」按鈕旁的「更多功能」（下三角形）按鈕，點選「解除安裝已選取的產品/語言」即可。

## Office 365 各項產品識別碼對照表

```
Office 365 專業增強版	O365ProPlusRetail
Office 365 企業版 E3	O365ProPlusRetail
Office 365 企業版 E4	O365ProPlusRetail
Office 365 企業版 E5	O365ProPlusRetail
Office 365 中型企業版	O365ProPlusRetail
Office 365 商務版	O365BusinessRetail
Office 365 商務進階版	O365BusinessRetail
Office 365 商務基本版	O365SmallBusPremRetail
Office 365 家庭版	O365HomePremRetail
Office 365 個人版	O365HomePremRetail
```

更多資訊請查看 [隨選即用的 Office 部署工具所支援的產品識別碼↗](https://docs.microsoft.com/zh-tw/office365/troubleshoot/administration/product-ids-supported-office-deployment-click-to-run)

## 下載安裝文件

在這項功能裡，我們提供下載 Office 的離線安裝檔，連線 Microsoft Office CDN 伺服器下載安裝文件。您可以在下載之後將檔案製作成 ISO 映像檔、分享給其他人，節省數據消耗及時間。

### 如何下載？

請點選介面右側《安裝文件管理》中的「選擇檔案」按鈕旁的「更多功能」（下三角形）按鈕，再點選「下載安裝文件」。點選後即會看到相關設定，請依照您的想法設定下載內容（頻道、架構、語言等）。Office Tool Plus 已預設下載您電腦使用的語言，

![下載安裝文件說明圖](https://server.coolhub.top/otp/config/zh-tw/img/下載安裝文件說明圖.png)

### 下載引擎

Office Tool Plus 除了支援《Office 部署工具》下載安裝檔案之外，我們也有提供《迅雷》下載引擎，加快下載速度。這兩種下載引擎並沒有多大的差別，但《Office 部署工具》下載時**不會顯示下載進度**、**不支援下載限速**、**設定代理**。`請注意：如果《迅雷》引擎在下載時發生問題，請嘗試使用《Office 部署工具》進行下載。`

#### 設定迅雷限速

若要在迅雷下載時設定限速，請在點選「開始」後，在下載進度條的正下方，點選速度數字，即會顯示限速設定，請依您的需求設置。若要解除限速，輸入 0 即可。

![設定迅雷限速說明圖](https://server.coolhub.top/otp/config/zh-tw/img/限速說明圖.png)

### 更多資訊請查看以下網站

[Office 365 專業增強版更新通道的概觀↗](https://docs.microsoft.com/zh-tw/DeployOffice/overview-of-update-channels-for-office-365-proplus)

[Office 365 專業增強版的更新歷程記錄↗](https://docs.microsoft.com/zh-tw/officeupdates/update-history-office365-proplus-by-date)

[Office 2019 的更新通道↗](https://docs.microsoft.com/zh-cn/DeployOffice/office2019/update#update-channel-for-office-2019)

## Office 設定（管理設定）

在這項功能裡，我們提供對《Office 更新頻道》進行修改、修改 Office 帳戶所有者、修復 Office，結束修改後請記得儲存。

*提醒您：如果您點選了「重新讀取」，部署功能頁所有的 Office 資料將會重新載入。某些設定會重置為預設值。*

### 如何開啟功能表

請將鼠標移動到部署功能頁的最右側，即可顯示 Office 管理設定。（鼠標移動至下方說明圖的所圈畫的紅色框框中）

![Office 設定（管理設定）說明圖](https://server.coolhub.top/otp/config/zh-tw/img/Office%20%E8%A8%AD%E5%AE%9A%EF%BC%88%E7%AE%A1%E7%90%86%E8%A8%AD%E5%AE%9A%EF%BC%89%E8%AA%AA%E6%98%8E%E5%9C%96.png)

### 重新讀取

當您`左鍵`點選「重新讀取」後，部署功能頁中的所有數據將會重新載入，某些設定將會被**重設為預設值**；當您`右鍵`「重新讀取」後，部署功能頁中的所有數據將會**清空且不再自動讀取**，這個功能常用於建立 ISO 檔案時使用。

# 授權

*如果您在啟用時失敗，請先確認您的操作是否有誤。若您十分確定您的操作無誤，建議您檢查您的系統是否有曾經使用盜版 KMS 啟用工具（等），若確實如此，請重灌您的系統。*

*如果需要更多繁體中文教學，請至 [Cotpear Office Tool 目錄](https://www.cotpear.com/p/office-tool-taiwan-official-website.html)，尋找你需要的說明。*

## 主要功能說明

1. 安裝授權
2. 啟用 Office
3. 檢查 KMS 可用性
4. 查詢 Office 啟用狀態
5. 清除 Office 啟用訊息
6. 常見錯誤及解決辦法
7. GVLK 密鑰列表

## 安裝授權

授權是指讓 Office 知道你接下來要啟用哪個產品，當您安裝授權後，即可使用該授權的金鑰啟用 Office。
例如：Office 2016 Retail -> Office 2016 Volume，請直接安裝 Office 2016 Volume 授權即可完成授權轉換（舊授權 ( Office 2016 Retail ) 並不會刪除，因此可以達到多授權啟用）。

### 如何安裝？

請選擇《授權管理》中您要的產品授權，並在選擇完成後，點選「安裝授權」。

`請注意：Office Tool Plus 僅在您是 C2R 安裝版的 Office 時，才會讀取 Office 授權並在選擇欄位中顯示。其他安裝版的 Office 則僅會顯示 Volume 大量授權版授權。`

## 啟用 Office

啟用 Office 有許多種方式，皆可以在 Office Tool Plus 中完成。`請注意，Office 365 產品只可以通過登入帳戶啟用。`

### 金鑰啟用

這個功能必須要擁有網際網路連線，請在《金鑰管理》中（點開摺疊），輸入您購買的 Office 啟用金鑰，並點選「安裝金鑰」，右側將會顯示啟用的過程及啟用結果。**請注意，產品、授權必須與您的金鑰相對應。**

### 電話啟用

這個功能您必須擁有電話（手機），請在《金鑰管理》中（點開摺疊），輸入您在電話中所聽到的數字，並點選「安裝確認識別碼」（在「安裝金鑰」按鈕旁的「更多功能」（下三角形）），右側將會顯示啟用的過程及啟用結果，當您的確認識別碼與安裝識別碼成功對應時， Office 將成功啟用。**請注意，產品、授權必須與您輸入的相對應。**

您可以撥打以下電話取得確認識別碼：

```
大量授權啟用中心（付費電話）	02 8771 7276
大量授權啟用中心（免付費電話）	00800 2468 1668
產品啟動中心			00800 2468 1668
產品啟動中心			0800 008 833#2
```

### KMS 啟用

首先，請先確認您安裝的 Office 版本是大量授權版，如果您不確定，建議您可以先安裝《大量授權版》的授權 (Volume)。然後在《KMS 管理》中，輸入您企業的 KMS 位址，並點選「設定伺服器位址」，右側將會顯示啟用的過程及設定結果。最後，請點選畫面下方的「啟用」按鈕。

若您一切設定無誤、網路、 伺服器正常的情況下，Office 將會順利啟用。

**KMS 啟用成功後，Office 預設 7 天與 KMS 伺服器進行一次確認授權，最大持續啟用時間為 180 天，此操作為 Microsoft 進行操作，無須人工干涉，也無任何後台程式駐留。**

`P.S. Office Tool Plus 並無提供任何免費 KMS 伺服器（盜版伺服器），Office Tool Plus 邀請您一同支持正版。`

### 檢測 KMS 可用性

當您不清楚您企業的 KMS 伺服器是否有繼續作用，則您可以在《KMS 管理》中輸入 KMS 位址，然後在「設定伺服器位址」按鈕旁的「更多功能」（下三角形）按鈕點選「檢測 KMS 可用性」，右側將會顯示檢測的過程及結果。

#### 檢測結果解說

當您的 KMS 伺服器處於正常狀態，且電腦可以連線，則會顯示以下類似結果：

```
Connecting to 192.168.123.1:1688 ... successful
Sending activation request (KMS V4) 1 of 1 -> 03612-00206-524-247319-03-1100-14393.0000-2802018
```

第一行 "**successful**" 代表電腦可正常連線至伺服器。
第二行 "**Sending activation request**" 代表伺服器可正常回應啟用請求。

如果檢測沒有返回結果或者返回的結果不完整，代表此 KMS 伺服器或您的網際網路可能存在問題。

### 查詢 Office 啟用狀態

當您不清楚您的 Office 啟用狀態時，您可以點選畫面下方的「顯示啟用資訊」，點選後將在右側顯示查詢的結果。
若《授權狀態》顯示 **  ---已授權--- **，則代表您的 Office 已成功取得授權。其餘狀態皆是尚未取得授權。

### Office 啟用管理

#### 移除 Office 產品金鑰

若您需要移除不需要的授權時，請點選畫面下方的「顯示啟用資訊」，確認您需要移除的授權，並複製該授權的《產品金鑰的最後5個字元》。將產品金鑰的最後5個字元貼上到《金鑰管理》中（點開摺疊），並點選「移除金鑰」，右側將會顯示移除的過程及結果。**或是點選移除所有金鑰，即可讓 Office 復原到尚未啟用的狀態**。

![移除 Office 產品金鑰說明圖](https://server.coolhub.top/otp/config/zh-tw/img/移除金鑰說明圖.png)

#### 清除 Office 啟用狀態

若您因某些原因需要清除 Office 啟用狀態，請點選《金鑰管理》（點開摺疊），然後點選「安裝金鑰」按鈕旁的「更多功能」（下三角形）按鈕，點選「清除啟用狀態」，右側將會顯示清除的過程及結果。`請注意，此操作將移除產品金鑰和授權。`

*成功移除後，Office 需要進行修復，請依照畫面步驟進行修復（恢復原授權）。修復完成後，您必須重新啟用 Office。*

### 常見錯誤及解決辦法

錯誤代碼：0xC004F074
錯誤原因：未知
解決方法：重新安裝 `原版` Windows 系統，並且 `不使用任何 KMS 破解軟體啟用 Windows`。

錯誤代碼：0x8007007B
錯誤原因：檔案名稱、目錄名稱或磁碟區標籤語法錯誤。

錯誤代碼：0x8007232B
錯誤原因：DNS 名稱不存在。
解決方法：請檢查是否設定了一個有效的 KMS 位址。

錯誤代碼：0x8007000D
錯誤原因：資料不正確。
解決方法：請至工具箱功能頁使用「修復 Office 無法正常啟用」功能，然後再重新設定 KMS 位址、操作。

錯誤代碼：0xC004F069
錯誤提示：軟體授權服務報告指出找不到產品 SKU。
錯誤原因：授權證書可能尚未安裝，或者金鑰並未與證書對應。
解決方法：安裝與產品金鑰相對應的授權證書，或更換產品金鑰與授權證書相符。

錯誤代碼：0xC004E015
錯誤提示：軟體授權服務報告指出授權使用失敗。
錯誤原因：這是 Microsoft Windows Insider 的系統錯誤導致，讓 Office 啟用精靈無法驗證授權。
解決方法：將 Software Protection 服務停止，再將 C:\Windows\System32\spp\store_test\2.0 中的三個 (.dat)檔案刪除（有一個是隱藏的）。然後再嘗試啟用。

錯誤代碼：-2147023838
錯誤提示：無法啟動服務，可能因為服務已停用，或它沒有相關的啟用裝置。
錯誤原因：系統關鍵服務遭停用。
解決方法：在系統「服務管理」中把 Windows Management Instrumentation 服務啟用。啟用後再嘗試啟用。

錯誤提示：沒有在此電腦上發現 Office 大量授權證書。
錯誤原因：沒有安裝 Office 大量授權證書，無法使用 MAK 或 KMS 啟用。
解決方法：安裝 Office  大量授權證書 (Volume)。

錯誤提示：軟體授權服務報告指出未安裝授權。
錯誤原因：這個授權證書安裝的是預設金鑰（尚未啟用）
解決方法：如果您正在嘗試啟用試用版金鑰，是正常的，否則，您必須更換您的產品金鑰。

### GVLK 密鑰列表

若您要使用 GVLK 密鑰，必須確保您擁有的 Office 為大量授權版，如您不知是否為大量授權版，請安裝對應的 Volume 證書，然後再使用 GVLK 密鑰。
另外，在使用 KMS 啟用時，一定要設定一個 KMS 伺服器位置，否則無法啟用 Office。

[Office 2019 和 Office 2016 的 KMS 和 Active Directory 啟用所適用的 GVLK↗](https://docs.microsoft.com/zh-tw/DeployOffice/vlactivation/gvlks)

#### Office 2019 大量授權金鑰 (GVLK)（KMS 專用）

```
Office 專業增強版 2019	NMMKJ-6RK4F-KMJVX-8D9MJ-6MWKP
Office 標準版 2019	6NWWJ-YQWMR-QKGCB-6TMB3-9D9HK
Project 專業版 2019	B4NPR-3FKK7-T2MBV-FRQ4W-PKD2B
Project 標準版 2019	C4F7P-NCP8C-6CQPT-MQHV9-JXD2M
Visio 專業版 2019	9BGNQ-K37YR-RQHF2-38RQ3-7VCBB
Visio 標準版 2019	7TQNQ-K3YQQ-3PFH7-CCPPM-X4VQ2
Access 2019		9N9PT-27V4Y-VJ2PD-YXFMF-YTFQT
Excel 2019		TMJWT-YYNMB-3BKTF-644FC-RVXBD
Outlook 2019		7HD7K-N4PVK-BHBCQ-YWQRW-XW4VK
PowerPoint 2019		RRNCX-C64HY-W2MM7-MCH9G-TJHMQ
Publisher 2019		G2KWX-3NW6P-PY93R-JXK2T-C9Y9V
商務用 Skype 2019	NCJ33-JHBBY-HTK98-MYCV8-HMKHJ
Word 2019		PBX3G-NWMT6-Q7XBW-PYJGG-WXD33
```

#### Office 2016 大量授權金鑰 (GVLK)（KMS 專用）

```
Office 專業增強版 2016	XQNVK-8JYDB-WJ9W3-YJ8YR-WFG99
Office 標準版 2016	JNRGM-WHDWX-FJJG3-K47QV-DRTFM
Office Mondo 2016	HFTND-W9MK4-8B7MJ-B6C4G-XQBR2
Project 專業版 2016	YG9NW-3K39V-2T3HJ-93F3Q-G83KT
Project 標準版 2016	GNFHQ-F6YQM-KQDGJ-327XX-KQBVC
Visio 專業版 2016	PD3PC-RHNGV-FXJ29-8JK7D-RJRJK
Visio 標準版 2016	7WHWN-4T7MP-G96JF-G33KR-W8GF4
Access 2016		GNH9Y-D2J4T-FJHGG-QRVH7-QPFDW
Excel 2016		9C2PK-NWTVB-JMPW8-BFT28-7FTBF
OneNote 2016		DR92N-9HTF2-97XKM-XW2WJ-XW3J6
Outlook 2016		R69KK-NTPKF-7M3Q4-QYBHW-6MT9B
PowerPoint 2016		J7MQP-HNJ4Y-WJ7YM-PFYGF-BY6C6
Publisher 2016		F47MM-N3XJP-TQXJ9-BP99D-8K837
商務用 Skype 2016	869NQ-FJ69K-466HW-QYCP2-DDBV6
Word 2016		WXY84-JN2Q9-RBCCQ-3Q3J3-3PFJ6
```

#### Office 365 預設金鑰（預設）

```
Office 365 專業增強版	DRNV7-VGMM2-B3G9T-4BF84-VMFTK
```

## 工具箱

本頁面所提供的功能可以為您簡單處理 Office 的錯誤，這些功能都是根據使用者回報與實際操作總結出來的修復方式。因此如果您遇到了無法解決的 Office 錯誤，不妨可以試試。

*如果需要相關繁體中文教學，請至 [Cotpear Office Tool 目錄](https://www.cotpear.com/p/office-tool-taiwan-official-website.html)，尋找你需要的說明。*

## 主要功能說明

1. 修復...
	修復 Office 文件圖示
	修復 Office 無法正常啟用
	修復 VBS 文件關聯
	修復 Office 無法安裝的情況
2. 強制移除 Office
3. 還原 Office 預設文件範本
4. 轉換檔案類型

## 修復...

如果您的 Office 遭遇以下問題：修復 Office 文件圖示、修復 Office 無法正常啟用、修復 VBS 文件關聯、修復 Office 無法安裝的情況，則您可以點選介面左側中該問題標題（點開摺疊），點選「修復」。
`請注意：我們無法保證您的問題可以完全修復，在某些問題嚴重的系統上，您可能需要重新安裝您的系統。`

## 強制移除 Office

如果您無法透過正常程序移除 Office 的話，則您可以嘗試使用此功能，請點選介面左側中的《強制移除 Office》（點開摺疊），選擇您的 Office 版本，再點選「開始」。*這個功能所提供的批次處理文件，均收集自 Microsoft 網站，請放心使用！*
`執行批次處理文件時，請勿操作您的電腦，以免造成系統運算。`
`請注意：當您可以使用正常程序解除安裝 Office 的話，請不要隨意使用此功能，以免發生未知的問題。`

## 轉換檔案類型

如果您需要變更文件的檔案類型，請點選右側的應用程式標題（您文件的類型），依照畫面指示設定副檔名、匯入文件。完成設定後點選「開始」即可。`請注意，此功能為簡化 Office 應用程式內建的《變更檔案類型》，代替您執行開啟檔案、另存新檔、關閉等操作，因此您必須安裝最新版的 Office (Office 2016 以上)。如果在轉換的過程中出現了某些視窗，請您手動處理，否則轉換將會暫停。`

By 開發者：由於某些特殊原因，此功能的轉換率並不是很高，所以請使用者們不要太在意......

## 文件格式參照表

### Word

```
docx 		Word 文件 
docm 		啟用巨集 Word 文件 
doc 		Word 97-2003 文件 
dotx 		Word 範本 
dotm 		啟用巨集 Word 範本 
dot 		Word 97-2003 範本 
pdf 		PDF 
xps 		XPS 文件 
mht, mhtml	單一檔案網頁 
htm, html 	網頁
htm, html 	已篩選的網頁 
rtf 		RTF 格式 
txt 		純文字 
xml 		Word XML 文件
xml 		Word 2003 文件
docx 		Strict Open XML 文件 
odt		OpenDocument 文字	       
```

### Excel

```
xlsx 		Excel 活頁簿 
xlsm 		Excel 啟用巨集的活頁簿 
xlsb 		Excel 二進位活頁簿 
xls 		Excel 97-2003 活頁簿 
csv 		CSV UTF-8 (逗號分隔) 
xml 		XML 資料 
mht, mhtml 	單一檔案網頁 
htm, html 	網頁 
xltx 		Excel 範本 
xltm 		Excel 啟用巨集的範本 
xlt 		Excel 97-2003 範本 
txt 		文字檔 (Tab 字元分隔) 
txt 		Unicode 文字 
xml 		XML 試算表 2003 
xls 		Microsoft Excel 5.0/95 活頁簿 
csv 		CSV (逗號分隔) 
prn 		格式化文字 (空白分隔) 
dif 		DIF (資料交換格式) 
slk 		SYLK (Symbolic Link) 
xlam 		Excel 增益集 
xla 		Excel 97-2003 增益集 
pdf 		PDF 
xps 		XPS 文件 
xlsx 		Strict Open XML 試算表 
ods 		OpenDocument 試算表
```

### PowerPoint

```
pptm		PowerPoint 啟用巨集的簡報
ppt		PowerPoint 97-2003 簡報
pdf		PDF
xps		XPS 文件
potx		PowerPoint 範本
potm		PowerPoint 啟用巨集的範本 
pot		PowerPoint 97-2003 範本
thmx		Office 佈景主題
ppsx		PowerPoint 播放檔
ppsm		PowerPoint 啟用巨集的播放檔
pps		PowerPoint 97-2003 播放檔
ppam		PowerPoint 增益集
ppa		PowerPoint 97-2003 增益集
xml		PowerPoint XML 簡報
mp4		Mpeg-4 視訊
wmv		Windows Media Video
gif		GIF 圖形交換格式
jpg		JPEG 檔案交換格式
png		可攜式網路圖形格式
tif		TIF 格式檔
bmp		與裝置無關點陣圖
wmf		Windows 中繼檔
emf		Windows 增強型中繼檔
rtf		大綱/RTF 檔
pptx		PowerPoint 圖片簡報
pptx		Strict Open XML 簡報
odp		OpenDocument 簡報
```
