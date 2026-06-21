# PWA 手机使用说明

## 重要说明

PWA 不能通过 `file://` 本地文件直接安装。需要用 `https://` 网站地址打开，或者在同一 Wi-Fi 下用电脑临时预览地址打开。

## 临时在手机查看

1. 在电脑上进入 `topik-grammar-site` 文件夹。
2. 启动本地预览服务：`python3 -m http.server 8724 --bind 0.0.0.0`
3. 手机和电脑连接同一个 Wi-Fi。
4. 手机浏览器打开：`http://电脑局域网IP:8724`

## 长期使用

把整个 `topik-grammar-site` 文件夹发布到 GitHub Pages、Vercel、Netlify 或 Cloudflare Pages。手机打开发布后的 `https://...` 地址后：

- iPhone Safari：分享按钮 -> 添加到主屏幕。
- Android Chrome：菜单 -> 安装应用 / 添加到主屏幕。

## 数据保存

熟练度、卡片修改内容会保存在当前设备浏览器里。手机和电脑默认不会自动同步。
