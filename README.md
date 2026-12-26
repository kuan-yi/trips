# 旅遊行程網頁

每趟旅行一個資料夾，網址為 `https://kuan-yi.github.io/<repo名稱>/<資料夾>/`。

- `2027-new-year/`：2027 元旦小旅行（1/2–1/3 北埔・桃園）
  - `play/`：選路線小遊戲（單檔 `index.html`＋`img/`），行程網頁最下面的「選你們的路線」連到這裡
  - `2027-new-year/split/`：旅行記帳頁。帳目存在 Kuan 的 Google Apps Script，通關碼只放在群組連結的 `#k=` 後面，不要寫進 repo。
  - `play/`：選路線小遊戲（單檔 `index.html`＋`img/`，不需要外部服務），行程網頁最下面的按鈕連到這裡

## 新增照片（交接說明，給之後接手的人或 AI）

照片不要手動上傳，用 repo 裡的下載小程式（`.github/workflows/fetch-photos.yml`）抓，它會把照片縮到最長邊 1200px、存成 jpg，自動 commit 回 repo。

1. **加照片網址**：在 `.github/photo-list.tsv` 加一行，四欄用 Tab 分隔：
   `資料夾` `檔名（不含副檔名）` `照片網址` `照片所在的網頁網址`
   例：`2027-new-year	lilai-premier-tub	https://…/xxx.jpg	https://www.lilaiinn.com/rooms/…`
   以 `#` 開頭的行會被略過。
2. **推上 GitHub**：推上去不會自動下載。
3. **手動執行**：到 repo 的 Actions 頁 →「下載網頁照片（手動執行）」→ Run workflow。
4. **看結果**：跑完後看 `.github/photo-result.txt`。`OK` 是成功，`HAVE` 是檔案已存在所以略過（要換新的就先刪掉舊檔），`FAIL` 是抓不到（換一個照片網址再試）。
5. **照片存在哪**：`<資料夾>/assets/<檔名>.jpg`，例如 `2027-new-year/assets/lilai-premier-tub.jpg`。
6. **網頁怎麼引用**：在 `index.html` 對應卡片的 `<div class="gallery">` 裡加
   `<img src="assets/<檔名>.jpg" alt="照片內容的描述" loading="lazy" />`，
   再把同一張卡片的 `左右滑看 N 張` 改成實際張數，`photo-credit` 那行寫照片來源。
7. 執行完記得先 `git pull` 再改網頁，因為小程式會自己 commit。

注意：網頁改動先給 Kuan 看過、她說可以再推，盡量累積成一次推。
