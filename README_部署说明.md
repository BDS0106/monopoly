# 家庭大富翁·三圈挑战（免费静态部署版）

本目录用于把现有游戏上传到 GitHub，并通过 Cloudflare Pages 或 GitHub Pages 发布。

## 文件

- `index.html`：从原始 `yyy49.html` 复制，游戏代码未改动。
- `.nojekyll`：避免 GitHub Pages 对文件做 Jekyll 处理。

## 重要：当前联机方式

本版本**保留原有 PeerJS / WebRTC 联机逻辑**，没有改造成服务器权威 WebSocket 架构，也没有自建信令或 TURN 服务。

源代码当前使用：
- PeerJS 公共信令服务器：`0.peerjs.com:443`
- STUN：`stun:stun.l.google.com:19302`
- PeerJS 提供的欧洲/美国 TURN 服务

因此：
- 静态网页托管本身不负责玩家之间的实时通信。
- 中国大陆玩家是否能成功创建房间、加入房间和保持连接，必须实际测试。
- 即使网页可以打开，也不代表 WebRTC 一定能连通。
- 房主仍需保持游戏页面运行；原有房主权威逻辑没有改变。
- 不承诺中国大陆网络下稳定可用。

## 部署方式 A：Cloudflare Pages

1. 在 GitHub 新建一个仓库，例如 `family-monopoly`。
2. 将本目录中的 `index.html` 和 `.nojekyll` 上传到仓库根目录。
3. 登录 Cloudflare，进入 **Workers & Pages**。
4. 选择 **Create application** → **Pages** → **Connect to Git**。
5. 授权并选择刚才的 GitHub 仓库。
6. Framework preset 选择 `None`。
7. Build command 留空；Build output directory 填 `/` 或 `.`（按控制台提示选择）。
8. 点击部署。完成后会获得一个 `*.pages.dev` 网址。

## 部署方式 B：GitHub Pages

1. 将本目录中的 `index.html` 和 `.nojekyll` 上传到 GitHub 仓库根目录。
2. 打开仓库 **Settings** → **Pages**。
3. 在 Build and deployment 中选择 **Deploy from a branch**。
4. Branch 选择 `main`，目录选择 `/(root)`，保存。
5. 等待 GitHub Pages 发布并使用页面显示的网址。

## 家人测试清单

建议先让两台不同网络的设备测试：

1. 两台设备都使用系统浏览器打开网页（Chrome / Edge / Safari）。
2. 设备 A 选择创建房间，复制四位房号或邀请链接。
3. 设备 B 选择加入好友，输入房号。
4. 测试双方是否都能看到状态更新、轮流操作。
5. 测试切后台、刷新、断网后重新连接。

若失败，请记录：
- 两台设备所在网络（家庭宽带 / 手机流量 / 公司 Wi-Fi）
- 房主是否成功显示房号
- 加入方停留在哪条连接提示
- 浏览器控制台是否出现 PeerJS / WebRTC 错误

## 后续升级建议

如果大陆网络测试不稳定，再考虑自建 PeerServer / TURN，或迁移到服务器权威 WebSocket。仅更换网页托管平台不能解决信令和 WebRTC 穿透问题。
