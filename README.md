# 圣诞记忆树

一个可互动的圣诞网页贺卡，包含旋转粒子圣诞树、月份切换、照片挂件和背景音乐。

## 本地预览

直接打开 `aibo-christmas.html`，或使用任意静态网页服务器打开项目目录。

## GitHub Pages

仓库根目录的 `index.html` 会跳转到 `aibo-christmas.html`。将仓库推送到 GitHub 后，可在仓库设置中启用 Pages，并选择从 `main` 分支的根目录发布。

## 添加内容

- 月份照片放在 `assets/images/`，然后在 `aibo-christmas.html` 的 `MONTHS` 数组中填写相对路径。
- 背景音乐放在 `assets/music/`，在页面的 `<audio>` 音源路径中指定文件名。音量目前设为 8%，并循环播放。
- 圣诞留言板的小纸条可在脚本顶部的 `NOTES` 数组中编辑；每张纸条有 `title` 和 `text`。

音乐来源及许可信息请保留在项目中：

- Soft Piano Christmas Song for a Peaceful Holiday — Clavier-Music, Pixabay: https://pixabay.com/music/christmas-soft-piano-christmas-song-for-a-peaceful-holiday-250840/
- 使用遵循 Pixabay Content License: https://pixabay.com/service/license-summary/
