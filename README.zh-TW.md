<p align="center">
  <img src="assets/ame-logo.svg" alt="AME." width="480">
</p>

# AMExclusive

### Make Apple Music on Windows a “Pro” Hi-Fi Player

<p align="left">
  <a href="https://ko-fi.com/J1F02AL174"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="ko-fi"></a>
</p>

[English](README.md)

[官網](https://amexclusive.tgwgroup.ltd/zh/) · [使用文件](https://amexclusive.tgwgroup.ltd/zh/docs/) · [技術文章](https://tgwgroup.ltd/2026/11/11/about-amexclusive/) · [支持開發者](https://tgwgroup.ltd/2025/10/19/support-me/)

## 描述

AMExclusive（AME）是一個專為 Windows 版 Apple Music 設計的開源專案，旨在為 Apple Music 提供 WASAPI 獨佔音訊輸出以及強制最高音訊規格輸出的能力，並以此將 Apple Music 最佳化為一款在受支援硬體與設定下可實現 bit-perfect 輸出的「專業」Hi-Fi 音樂播放器。

## 開發與測試環境

- Windows 11 x64
- Windows 版 Apple Music 檔案版本 `1.6.4.90`
- 已驗證套件/框架版本 `1.1540.23042.0` x64
- Windows 版 Apple Music 檔案版本 `1.7.0.155`
- 已驗證套件/框架版本 `1.1792.39682.0` x64
- Windows 版 Apple Music 檔案版本 `1.7.3.57`
- 已驗證套件/框架版本 `1.1795.14598.0` x64

本專案僅在上述開發與測試版本中完成驗證，不保證在其他 Apple Music 版本上的運作效果。

## 功能特色

1. **WASAPI 獨佔輸出**  
   以獨佔模式直接向目前的 Windows 輸出裝置提交音訊，繞過一般共享模式下的 Windows 音訊混音路徑。

2. **強制最高音訊規格**  
   移除 Apple Music 原生「低頻寬自動降低音訊規格」的邏輯，在最高可用無損規格尚未就緒時繼續載入等待，而不是自動退回至較低的音訊規格。

3. **Bit-perfect 輸出**  
   在受支援的播放路徑中保留來源音訊規格，並將整數 PCM 直接提交給 WASAPI；當音源、輸出裝置與目標格式相符時，即可實現 bit-perfect 播放。

4. **可選取樣率與位元深度轉換以相容裝置**

   開啟相容開關後，會先嘗試原始取樣率的無損輸出；裝置不支援時，允許升／降取樣、位元深度轉換及 float32 輸出，並保留 WASAPI 獨佔與現有音質鎖定。例如，44.1 kHz/24-bit 與 96 kHz/24-bit 音源皆可轉換至僅支援 48 kHz/16-bit 的裝置。每個輸出格式都必須通過驅動程式的獨佔支援檢查與初始化，不會退回至共享模式。偵測涵蓋常見整數容器、float32、WAVEFORMATEX／EXTENSIBLE 格式宣告；裝置的混音取樣率亦僅作為候選項目，不能直接視為支援獨佔模式的依據。

   在 44.1 kHz 及以上（音源較低時以原始取樣率為準），優先保留音源精度，再依序嘗試 float32／24-bit、16-bit；同一精度群組先嘗試原始取樣率，再由最接近的較高取樣率嘗試，最後由高到低嘗試較低取樣率。較低頻寬的輸出為最後選擇。升取樣使用頻帶受限插值濾波器以抑制頻譜鏡像，降取樣則抑制混疊；降低位元深度使用 TPDF 抖動與飽和捨入。相容模式也允許本機 int32 音訊透過 Apple 解碼後的 float32 資料播放，不宣稱還原原始 int32 的 bit-perfect。轉換後的輸出會明確標示。關閉開關時則維持現有無損格式策略與 PCM 路徑。

## 建議設定

在 Apple Music 的 **設定 > 播放** 中：

- 關閉 **歌曲交互淡入淡出**。
- 關閉 **音效強化器**。
- 關閉 **音量平衡**。
- 開啟 **保真壓縮音訊**。
- 將保真壓縮音訊下方的兩項音訊規格皆設為 **高解析度保真壓縮（ALAC）**。
- 關閉 **杜比全景聲**。
- 開啟 **獨佔模式**。
- 在 **硬體緩衝區** 中輸入 `1`–`100` 毫秒的整數並點擊 **確定**。該數值會在下一首歌曲開啟獨佔輸出時套用。預設值為 `20` 毫秒，遇到播放問題時可嘗試調高數值。
- 如果驅動程式回報支援某個格式，播放卻異常，可分別為 **16bit 歌曲** 與 **24bit 歌曲** 覆寫輸出位元深度。輸入「有效位元數/容器位元數」（例如 `24/32`）並點擊 **確定**，留空並確定即可恢復自動選擇。有效位元數不得低於歌曲位元深度。設定自下次開啟歌曲起生效，並適用於所有裝置。相容模式仍可調整取樣率，但會保留指定的位元深度組合。
- 裝置無法播放原始規格時，可開啟 **裝置不支援原始規格時允許相容格式轉換**，下次開啟歌曲時生效。
- 關閉 **空間音效**。

使用獨立 DAC 與擴大機時，請將 Apple Music 應用程式內音量、Windows 輸出音量與 DAC 輸出音量維持在最大值，僅透過擴大機調整實際播放音量。使用 DAC/AMP 一體機時，請將 Apple Music 應用程式內音量與 Windows 輸出音量維持在最大值，透過 DAC/AMP 一體機的硬體音量控制調整實際播放音量。首次套用這些設定前，請先調低擴大機或 DAC/AMP 一體機的硬體音量，避免突然出現過高音壓。

## 編譯與安裝

### 使用 GitHub Actions 編譯

1. 開啟 [Actions → Build Setup](https://github.com/AntiOblivionis/AMExclusive/actions/workflows/build-setup.yml)。若要編譯自己的修改，請先 Fork 儲存庫，並在自己的儲存庫中啟用 Actions。
2. 點擊 **Run workflow**，選擇分支並執行。
3. 成功後，於該次執行的 **Artifacts** 中下載 **AMExclusive-Setup-x64**，解壓縮即可取得 `AMExclusive-Setup.exe`。

此工作流程僅支援手動觸發，會編譯 Windows x64 Release 並檢查安裝程式內嵌檔案，不會自動發布 Release。建置環境無須安裝 Apple Music：工作流程會從 NuGet 下載固定版本的 Microsoft Windows App SDK / WinUI 中繼資料套件，並在編譯前以固定 SHA-256 驗證 `Microsoft.UI.Xaml.winmd`。安裝 AMExclusive 的電腦仍須安裝 Apple Music。建置成品會保留 14 天，下載須登入 GitHub。

### 本機編譯

從原始碼編譯需要 Visual Studio 2022 或更新版本的 MSVC Build Tools、Windows 11 SDK、CMake 3.24 或更新版本以及 PowerShell。預設情況下，建置指令碼會從本機安裝的 Windows 版 Apple Music 讀取所需的 WinUI 中繼資料：

```powershell
cd mod
.\scripts\Build-Mod.ps1 -Configuration Release
```

若建置環境未安裝 Apple Music，也可以先準備獨立的中繼資料目錄再進行編譯：

```powershell
cd mod
.\scripts\Get-WinUIMetadata.ps1 -OutputDirectory .\build\winui-metadata
.\scripts\Build-Mod.ps1 -Configuration Release -WinUIMetadataDirectory .\build\winui-metadata
```

安裝程式輸出位置：

```text
mod\build\dist\AMExclusive-Setup.exe
```

安裝或升級時，執行 `AMExclusive-Setup.exe` 並選擇 `1`。隨後開啟 Apple Music，進入 **設定 > 播放**，開啟 **獨佔模式**。

解除安裝時，執行同一個安裝程式並選擇 `2`，或在 **Windows 設定 > 應用程式 > 已安裝的應用程式** 中解除安裝 **AMExclusive**。

## 程式碼簽章政策

AMExclusive 的音訊處理、元件間通訊與診斷記錄均在本機完成，程式本身不會主動建立網路連線。簽章職責與隱私權說明請見 [程式碼簽章政策](README.md#code-signing-policy)。

## 致謝

感謝 [LINUX DO 社群](https://linux.do/) 在專案開發與測試過程中提供的交流、支持與回饋。

本專案使用了以下開源專案：

- [MinHook](https://github.com/TsudaKageyu/minhook) — 提供 Windows x64/x86 API Hook 基礎能力。
- [rigtorp/SPSCQueue](https://github.com/rigtorp/SPSCQueue) — 提供即時音訊路徑所使用的單生產者、單消費者有界佇列。

感謝上述專案及其貢獻者。完整版本、版權與授權條款資訊請見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 授權與聲明

專案自行撰寫的原始碼採用 [MIT License](LICENSE)。第三方元件仍遵循其各自的上游授權條款，詳見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

AMExclusive 是一個獨立且非官方的開源專案，與 Apple Inc. 沒有任何關聯，亦未獲得其授權或背書。Apple Music 是 Apple Inc. 的商標。

本專案不保證在不同軟體、硬體、驅動程式或音訊裝置條件下皆能正常運作。使用本專案可能造成無法預期的後果，使用者須自行承擔相關風險。

本專案不分發 Apple 軟體、Apple 二進位檔案、解密後的媒體或 DRM-free 參考檔案，亦不提供用於繞過 DRM 保護的功能。
