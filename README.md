# 家庭記帳（試用版）

可以加到 iPhone 主畫面的記帳 app。內容是前面討論的 UI，資料全部存在**這支手機的瀏覽器裡**（還沒有同步）。

## 先講清楚：目前能試什麼、不能試什麼

|			 可以試			 |				 還沒有 				|
|----------------------------|----------------------------------|
| 所有畫面與操作：記帳、轉帳、		**兩支手機之間同步**（需要接上
  攤提、帳戶趨勢圖、報表、月度		`budget-sync-server`，下一步才做）|
  收支表、分類與帳戶編輯、匯入
  匯出、App 鎖 				 
| 離線開啟（安裝後） 			 | 				雲端備份			    |

所以現在**每個人的手機各有一份獨立的資料**。試用期間請定期用「設定 → 匯入與匯出」匯出備份；iPhone 在儲存空間不足時，可能會清掉網頁的資料。

## 檔案

```
index.html              整個 app
manifest.webmanifest    讓手機把它當成 app
sw.js                   離線快取
icon-192.png icon-512.png apple-touch-icon.png
```

## 一、先在電腦上看（1 分鐘）

```bash
cd family-budget-pwa
python3 -m http.server 8080
```
瀏覽器開 `http://localhost:8080`。`localhost` 可以使用離線快取與 App 鎖。

## 二、部署到網路上，手機才能用（免費，擇一）

App 鎖與離線功能需要 **HTTPS**，所以手機要用網址開，不能直接開檔案。

### 方法 A：Cloudflare Pages（最簡單，不用 Git）
1. 註冊並登入 Cloudflare → Workers & Pages → Create → Pages → **Upload assets**。
2. 取一個專案名稱，把這個資料夾裡的檔案**全部拖進去**（`index.html` 要在最外層）→ Deploy。
3. 完成後會得到 `https://你的專案名.pages.dev`。

### 方法 B：GitHub Pages
1. 建一個新的 repository，把這些檔案上傳到根目錄。
2. Settings → Pages → Build and deployment → Deploy from a branch → `main`、`/ (root)` → Save。
3. 幾分鐘後網址是 `https://你的帳號.github.io/repo名稱/`。

> 網站上只有程式，**沒有任何個人資料**（資料在每支手機裡），所以網址被別人打開也看不到你的帳。不放心的話，專案名稱取難猜一點，或之後再用 Cloudflare Access 加一層登入。

## 三、加到 iPhone 主畫面
1. 用 **Safari** 開上面的網址。
2. 點下方的「分享」→「加入主畫面」→ 新增。
3. 之後從主畫面圖示開啟，就是全螢幕的 app。
4. 進入 設定 → App 鎖，設定密碼。

Android：用 Chrome 開啟，選單 →「安裝應用程式」或「加到主畫面」。

## 四、用自己的資料試
1. 設定 → 資料 → **清除所有記錄**（分類與帳戶會保留，要按兩次確認）。
2. 設定 → 分類與帳戶：把你的帳戶改成自己的。
3. 設定 → 匯入與匯出：下載範本，把舊資料整理成範本格式後匯入（先不勾「自動新增」，看檢查結果）。

## 五、更新版本
改完 `index.html` 重新上傳後，**把 `sw.js` 第 2 行的版本號加 1**（例如 `v1` → `v2`），手機才會抓到新版（關掉 app 再開一次）。

## 六、下一步
接上 `budget-sync-server`（SQLite 同步伺服器），讓兩支手機共用同一本帳。
