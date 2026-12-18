# 華語上街去 Mandarin Street

一條臺灣商店街，十個可單獨使用的教學工具。預設範例中的店家、時刻、地圖與價格都是課堂虛構資料。

## 使用方式

1. 在首頁貼上課文、選程度，或選擇早餐店、火車站、失物招領後按「載入示範」。點選商店即可進入。若在工具頁更換課文，請按「依課文重填」，這會覆蓋該頁自訂欄位。
2. 01、02 產生簡報提示詞，請複製到合適的 AI 服務。03 用內建表情圖示或自備照片製作正反圖卡，未收錄詞語需手動提供圖像。04 以字串計數，另開官方網站確認詞義及等級。05 自訂項目和資訊，每行一筆。一般課文按句子分配，教師可將線索改成時間、地點等明確欄位。
3. 06 優先出現課文提到的題庫詞。07～10 使用可編輯的獨立資料，不會推算真實街道或車次。出題後有解答的工具會收起輸入區。選「修改教材」可重新出題。請先備份想保留的內容，切換工具後個別設定不保留。
4. 列印或另存 PDF 時，收起教師解答就只列印學生部分。TXT 與複製全文包含答案。印製前先預覽長文分頁。共用課文使用 sessionStorage，請在同一分頁開啟工具。

## 部署

- 另建一個公開 GitHub 儲存庫，建議取名 mandarin-street。把壓縮檔解開，直接把 index.html、tool1.html 到 tool10.html、streamlit_app.py、requirements.txt 放在根目錄。每一份 HTML 都有自己的程式碼，無須其他 JavaScript 檔案。請保留舊儲存庫。
- 在 Settings → Pages 選擇 Deploy from a branch，再選 main 和 / (root)，儲存。使用 Visit site 的網址。建議先用無痕視窗測試。
- 到 https://share.streamlit.io/ 建立應用，指定新儲存庫、main、streamlit_app.py。完成後把 index.html 中的 CLOUD = ""; 換成 CLOUD = "實際的完整 https 網址"; 並提交。首頁下方將出現 AI 生活任務編輯室連結。教材需自行貼到不同網站，兩站不交換資料。
- Streamlit 可直接產生兩種程度的任務單和 AI 提示詞。若另在 Secrets 設定 OPENAI_API_KEY，才會開啟付費文字生成。請勿把金鑰提交給 GitHub，公開盲測建議不設金鑰。使用付費功能前請限制存取、確認金額並移除個資。模型可用性依帳號而異。
- 本機測試可執行 python -m http.server 8000，在瀏覽器開啟 http://localhost:8000 。Python 工具先執行 pip install -r requirements.txt，再執行 streamlit run streamlit_app.py 。
- 另附的 StreetLinks.html 供教師自己整理繳交網址。它按 GitHub Pages 預設路徑計算，沒有上傳或驗證功能，請逐一檢查。免部署體驗版 MandarinStreet.html 與私人繳交資料都不用上傳。
