[English](Getting-Started) · [Deutsch](Getting-Started-de) · [Español (España)](Getting-Started-es) · [Español (Latinoamérica)](Getting-Started-la) · [Français](Getting-Started-fr) · [Italiano](Getting-Started-it) · [Polski](Getting-Started-pl) · [Português (Brasil)](Primeiros-Passos) · [Русский](Getting-Started-ru) · [日本語](Getting-Started-ja) · [简体中文](Getting-Started-zhs) · **繁體中文**

# 新手入門

## 下載

從 [Releases 頁面](https://github.com/mistersprinkles1/woth2-toybox/releases/latest)下載最新的 **WOTH2-Toybox-<version>-windows-x86_64.zip**。大約 160 MB，免費，支援 Windows 10 和 11。在 Linux 上，從同一個頁面下載 **WOTH2-Toybox-<version>-linux-x86_64.tar.gz**。

沒有電腦，或是在主機上玩？用網站：[woth2toybox.com](https://woth2toybox.com)。見 [網站和主機](Website-and-Consoles-zht)。

## 安裝

1. 在 zip 檔上按右鍵 › **解壓縮全部**。
2. 開啟資料夾，按兩下 **WOTH2 Toybox**。
3. 會跳出一張卡片問 **要安裝 Toybox 嗎？**
   - **安裝**：像其他程式一樣放進開始功能表和桌面。只要幾秒鐘，接著 Toybox 會重新開啟。之後你就可以刪掉下載的資料夾。
   - **現在不要**：這次從資料夾執行，下次再問。
   - **留在這裡**：從資料夾執行，以後不再問。

隨時可以從 **Windows 設定 › 應用程式 › 已安裝的應用程式** 解除安裝。不管怎樣，你的筆記和設定都會保留。

開著 Windows 11 的智慧型應用程式控制也能執行。zip 裡的程式只有官方的 Godot 和 Node.js 檔案，都有原廠的簽章，其他全是資料檔。

**Linux：** 解壓縮檔案，執行 **WOTH2 Toybox**。沒有安裝卡片。它直接在你解壓縮出來的資料夾裡執行。

## 第一次啟動

**1. 提示。** 一則大提示會說明 Toybox 是非官方的玩家自製工具。按 **我了解**。每次啟動都會顯示，直到你勾選 **不再顯示**。可以用 **設定 › 再次顯示提示** 讓它回來。提示上的 **加入 DISCORD** 會在瀏覽器中開啟 Toybox 的 Discord。提示不會關掉。

![啟動提示](images/notice.png)

**2. 尋找你的存檔。** Toybox 會自己找到你的 Way of the Hunter 2 存檔，位置在：

```
%LOCALAPPDATA%\WOTH2\Saved\SaveGames\Account_<number>\SaveData.nrgs
```

如果這台電腦上有不只一個 Steam 帳號在玩，它會用目前登入 Steam 的帳號的存檔。

如果找不到存檔，會出現 **找不到存檔檔案** 和三個按鈕：
- **選擇我的存檔檔案…**：選擇放在其他地方的存檔（.nrgs 或 .bak）。
- **我在主機上玩**：不用存檔也能使用：完整地圖、每個族群和需求地點、你的筆記和資訊百科。
- **再試一次**：重新尋找。

**3. 尋找遊戲。** Toybox 會從遊戲本身的檔案讀取地圖和資訊百科，所以會在你的 Steam 收藏庫裡找遊戲。如果找不到，會出現 **遊戲在哪裡？** 按 **尋找遊戲資料夾**，選擇名為「Way of the Hunter 2」的資料夾。想知道它在哪裡：在 Steam 裡對遊戲按右鍵 › 管理 › 瀏覽本機檔案。

**4. 第一次進入每張地圖。** 第一次開啟一張地圖時會顯示 *第一次進入新勞倫西亞：正在讀取遊戲檔案*，還有一條載入條。這只會發生一次。遊戲更新後可能會再出現。

**5. 只出現一次的卡片。** 你可能會看到一張介紹更新內容的卡片，還有一張叫 **幫忙改進戰利品評分** 的卡片，問你要不要分享你的擊殺。見 [設定](Settings-zht#幫忙改進戰利品評分)。

## 畫面

每個頁面都有頂端列：

| 按鈕 | 用途 |
|---|---|
| **地圖** | 狩獵地圖。見 [地圖](Map-zht)。 |
| **統計** | 用數字和圖表呈現你的狩獵日誌。見 [統計](Stats-zht)。 |
| **資訊百科** | 遊戲的百科，再加上戰利品、族群等等的運作方式。見 [資訊百科](Encyclopedia-zht)。 |
| **存檔** | 備份和存檔複本。見 [存檔](Saves-zht)。 |
| **挑戰** | 每日和每週挑戰，還有你的獎勵。見 [挑戰](Challenges-zht)。 |
| **排行榜** | 和其他 Toybox 獵人比一比。見 [排行榜](Leaderboard-zht)。 |
| **設定** | 所有選項。見 [設定](Settings-zht)。 |
| **重新整理** | 重新讀取存檔（F5）。遊戲執行中也能安全使用。 |
| **更新內容 · v1.3.1** | 每個版本改了什麼。數字是你目前用的版本。 |
| **遊戲內模組** | Toybox Stats，把你的狩獵手札放進遊戲裡的模組：下載並看看怎麼安裝，Windows 和 Steam Deck / Linux 都有。 |
| **Wiki** | 開啟這個 wiki。 |
| **Discord** | 在瀏覽器中開啟 Toybox 的 Discord。 |
| **意見回饋** | 回報錯誤、提出更正、需求或想法。 |
| **?** | 鍵盤和滑鼠操作（F1）。 |
| **☕**（最右邊的小杯子） | 支持 Toybox。它不會解鎖或買到任何東西。 |

遊戲執行時，頂端列會用紅字顯示 **遊戲執行中 · 只能檢視**。所有功能照常可用，只有「存檔」頁面的「載入」、「匯入存檔…」和「重新開始」要等遊戲關閉後才能用。

## 跟上遊戲進度

遊戲存檔時，Toybox 會發現新存檔並自己讀取（*遊戲已存檔。正在顯示新的存檔。*）。你可以在第二個螢幕上開著 Toybox 一邊玩。如果你想自己按，把 **設定 › 新存檔** 設成 **我按「重新整理」時**：有新存檔時「重新整理」按鈕會變成金色。

遊戲只有在存檔時才會寫入存檔檔案，所以新的捕獲要等你在遊戲裡下次存檔後才會出現。

## 更新

有新版本時，會出現一張卡片寫著 **新版本：X**：
- **立即更新**：下載新版本（大約 160 MB），裝好後重新開啟 Toybox。你的筆記、設定和存檔都會保留。
- **稍後**：下次啟動時再問。

在 Linux 上，卡片上是 **下載**：下載新檔案，解壓縮後蓋掉舊的。你的筆記、設定和存檔都會保留。

不想等到下次啟動？**設定 › 更新 › 檢查更新** 會馬上檢查。

更新後會顯示 *已更新到 X。* 如果出了問題，它會告訴你原因，你也可以自己從 [Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest) 下載新的 zip。

按頂端列的 **更新內容** 看看改了什麼。

## 東西存在哪裡

- 你的筆記、圖釘和設定都留在你的電腦上，放在 Toybox 自己的資料夾裡，從不放進你的遊戲存檔。
- 在「存檔」頁面做的複本放在 `%LOCALAPPDATA%\woth2-toybox\backups`。
- 想讓你的筆記也出現在別台電腦或手機上？開啟 [雲端儲存](Settings-zht#雲端儲存)。
