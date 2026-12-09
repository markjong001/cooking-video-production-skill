# RunPod／ComfyUI：料理鏡頭安裝與核對

查核日期 2026-12-09。本文不會租機、下載權重或提交生成；先取得素材、模型與雲端使用授權。

## 來源與驗證界線

- [RunPod 官方文件](https://docs.runpod.io/)及[儲存類型](https://docs.runpod.io/pods/storage/types)。
- [ComfyUI 官方專案](https://github.com/Comfy-Org/ComfyUI)。
- [MiniMax H3 官方專案](https://github.com/MiniMax-AI/MiniMax-H3)及[官方整合指引](https://github.com/MiniMax-AI/awesome-minimax-h3-integration/blob/main/docs/run-h3-locally.md)。
- [Comfy-Org H3 封裝與下載](https://huggingface.co/Comfy-Org/MiniMax-H3)。模型與量化版本授權另核，本倉庫不附權重。

料理案例的既有 API 提交可確認 MiniMaxH3ImageToVideo、FL2VA INT8、單首圖、736×1312、124 幀、24fps、20 步。這是歷史配置，不是最低需求或品質保證。較早 MV 曾用 ComfyUI 0.30.0 準備 Ref2VA 多參考；不能推定目前料理環境同版。料理收據未保存可獨立核對的 ComfyUI commit／Python／PyTorch 鎖版，因此本頁不宣稱一鍵重現。實作前須讀實機 system_stats、節點 schema 和啟動日誌再記錄。

**未附可直接匯入的 GUI workflow JSON**。目前只提供已讀 API 送件結構的接線說明；class_type／inputs 字典不是含節點座標和 links 的 GUI JSON。不盲裝來源未核實的同名自訂節點。

## 準備與部署

1. 先保存可讀首圖、提示詞、分鏡與命名，核前鏡真實末態，再啟動付費環境。
2. 選官方／可信 ComfyUI 模板，核映像版本、CUDA／PyTorch、模型支援及帳戶實際費率。歷史曾用 RTX 4090 24GB 或 RTX PRO 4500 32GB，不代表所有尺寸與量化都可跑，也不是最低配置。
3. 核預付、Auto-Pay、儲存承諾與單台工作時窗，確認可用 Stop；記唯一建立意圖。結果不明先對帳，不自動重送。
4. 持久卷和 GPU 需能在同資料中心搭配。按實際權重總大小、下載暫存與輸出檢查剩餘空間，不編通用磁碟容量。確認掛載及 ComfyUI 根目錄，避免把資料放在容器臨時位置。
5. 從官方 Console 已驗證 Connect 入口開 ComfyUI，保留存取驗證；不要架無驗證的裸公開 UI。RUNNING 不代表模型已就緒。

## 必要模型與放置

路徑相對於自己確認的 ComfyUI 根目錄。從上列官方封裝下載對應檔，另核雜湊、版本與授權；不重下已驗證同檔。

| 元件 | 案例實際檔名 | 目錄 |
|---|---|---|
| FL2VA diffusion | minimax_h3_fl2va_pruned_int8_convrot.safetensors | models/diffusion_models/ |
| 文字編碼器 | qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors | models/text_encoders/ |
| 視訊 VAE | minimax_h3_video_vae_fp16.safetensors | models/vae/ |
| 音訊 VAE | minimax_h3_audio_vae_fp32.safetensors | models/vae/ |

案例 runtime 收據確認 registry 名稱存在，**未驗模型內容 SHA256**。名稱相同不代表位元相同。ResolutionSelector／ComfyMathExpression 出現在歷史圖中，但本次未核其套件來源與版本，不提供假安裝指令；可按已核實的合法尺寸和幀數直接填原生輸入。

## 單首圖料理鏡接線

1. LoadImage → MiniMaxH3ImageToVideo.first_frame。確認真正連線，不因圖上有縮放節點就假設已接。
2. UNETLoader 載 FL2VA；CLIPLoader 的 type=minimax。兩個 VAELoader 分別載視訊及音訊 VAE。
3. MiniMaxH3ImageToVideo 接 clip、視訊 vae、first_frame、完整 prompt、width／height／length，輸出 conditioning 與聯合 latent。
4. model → BasicGuider 及 BasicScheduler；conditioning → guider。RandomNoise、KSamplerSelect、scheduler sigmas、guider、latent → SamplerCustomAdvanced。案例 res_multistep、simple、20 steps，須再核實機 schema。
5. 同一採樣結果分別 → VAEDecode、VAEDecodeAudio，使用各自 VAE；images 和 audio → CreateVideo（24fps）→ SaveVideo（MP4）。不可漏接 audio。
6. 案例幀數對齊 17*n+5，124 幀為有效歷史例；不能任意以秒乘 fps 直接送。

FL2VA 可用首／尾條件，本案例只接單首圖，不是永久一圖規則。MV 的 Ref2VA／多參考需另核 Picture／Guide 與錨點，不套到每鏡料理；本頁未驗新的三錨點 JSON。

## 聲音、短測與停機

聲景寫具體同步動作音；適用提示段逐字保留 `non_diegetic_music: N/A`，正式配音後製另軌。提示是軟控制，出片須實聽原音有無配樂或人聲，ASR 空白不是證據。

先跑一個代表性短鏡，下載完整解碼，核人物、食物、動作及原音；只有短測可用且預付足夠才續批。保存提示、模型清單、輸出雜湊、有效片窗及聽審限制，不讓 GPU 長時間等文字審查。

全數下載備份校驗後停止精確 Pod，回讀官方終態及活動資源。停止不等於終止／刪除；網路卷等持久儲存仍可能計費，另核帳單與保留政策，不擅刪共用卷。費率依當時官方帳戶畫面，本文件不給固定報價。
