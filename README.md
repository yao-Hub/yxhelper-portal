# YXHelper 下载页

`https://yxhelper.com` 的静态游戏助手下载页。

页面从 `https://yxhelper.com/api/games` 读取已开放的游戏助手和平台附件，不在前端保存密钥。

## 本地预览

```powershell
python -m http.server 8080
```

打开 `http://127.0.0.1:8080/`。

## 生产部署

将 `index.html` 和 `favicon.svg` 上传到：

```text
/var/www/yxhelper-portal
```
