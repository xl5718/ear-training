# 绝对音感练习（可安装网页 app）

随机音、巴赫复调声部、ABRSM 终止式三种听辨练习。装到主屏幕后全屏运行，第一次打开时会把钢琴采样和曲库存到本机（约 4 MB），之后断网也能用。

## 发布到 GitHub Pages（免费，大约 5 分钟）

1. 登录 GitHub，右上角 **+ → New repository**。名字随便取，比如 `ear-training`，选 **Public**，点 **Create repository**。
2. 在新仓库页面点 **uploading an existing file**，把这个文件夹里的**全部内容**（包括 `piano` 文件夹）拖进去，点 **Commit changes**。
3. 进仓库的 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main`、文件夹选 `/ (root)`，点 **Save**。
4. 等一两分钟，页面顶部会出现网址，形如 `https://你的用户名.github.io/ear-training/`。

## 装到设备上

- **iPhone / iPad**：用 Safari 打开网址 → 分享按钮 → **添加到主屏幕**。
- **Mac / Windows（Chrome 或 Edge）**：打开网址，地址栏右侧点 **安装** 图标。
- **Android（Chrome）**：菜单 → **安装应用**。

## MIDI 键盘

用 Chrome 或 Edge 打开时，页面顶部会有「连接 MIDI 键盘」按钮。电钢琴用 USB 连上电脑后点一下，就可以直接在琴上弹答案。电钢琴自己会发声，所以弹的时候不会再叠加采样声音。iPhone / iPad 的 Safari 不支持网页 MIDI，这个按钮不会出现。

## 小提示

- iPhone 的静音开关打开时，网页声音会被静音。
- 以后更新：把新文件重新上传覆盖，并把 `sw.js` 第一行附近的 `VERSION` 改个新值（比如 `ppt-v2`），已安装的 app 下次联网打开时就会更新。
- 来源：钢琴音色 Salamander Grand Piano（Alexander Holm，CC BY 3.0）；巴赫乐谱来自 KernScores / Humdrum（CCARH）。
