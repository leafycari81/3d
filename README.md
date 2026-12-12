# 3D 問路・指路練習（翰林八上 U5）

學生在 3D 小鎮中練習英文問路與指路的互動網頁。

- 簡單版：一個街區（Downtown），只走路。
- 進階版：三個區（Downtown、Riverside、Harbor），可搭捷運（Take the MRT to … Station.）和公車（Take Bus 30 / Bus 18 to …）。
- 任務一：跟著指示走（Go down / up the road for ___ blocks. / Turn left on… / Turn right at…）
- 任務二：幫遊客指路（自己組句子，看遊客能不能走到）
- 任務三：Where is it?（next to / across from / between / on the corner of）
- 闖關挑戰：關卡一（簡單版）任務一、二、三各 4 題，每題 5 分，共 60 分；自動升級關卡二（進階版地圖、混合題型）4 題，每題 10 分，共 40 分；滿分 100。完成後輸入班級、座號、英文名字領取證書。

## 用 GitHub Pages 上線

1. 登入 GitHub，按右上角「+」→「New repository」，取名（例如 `u5-directions-3d`），設為 **Public**，按「Create repository」。
2. 在新的 repository 頁面按「uploading an existing file」，把這個資料夾裡的檔案（`index.html`、`README.md`、`.nojekyll`）拖進去，按「Commit changes」。
   - `.nojekyll` 是隱藏檔，電腦上看不到也沒關係，只上傳 `index.html` 也能運作。
3. 到「Settings」→ 左側「Pages」→「Build and deployment」的 Source 選「Deploy from a branch」，Branch 選 `main`、資料夾 `/ (root)`，按「Save」。
4. 等 1～2 分鐘，網址會顯示在同一頁：`https://你的帳號.github.io/u5-directions-3d/`，把這個網址給學生即可。

## 注意

- 需要網路（3D 元件 three.js 從 cdnjs 載入）。
- 朗讀使用裝置內建語音：Man 為英國腔男聲、You 為較高的女聲。實際音色依電腦／平板的語音而定，若裝置沒有英國男聲，會用英國腔語音並把音調壓低。
- 得分與地圖會記在各自的瀏覽器裡，不會上傳。
