# 安装穿山甲 Chrome 扩展

[English](install-chrome.md) · [返回安装指南](install.zh-CN.md)

此指南适用于 **Chrome 120 或更新版本的桌面浏览器**。扩展只用于安装它的 Chrome 配置文件中的常规浏览流量。若要给其他浏览器或桌面应用建立连接，请选用对应的原生客户端。

1. 从 [GitHub Releases](https://github.com/yanmeillc/pangolin-vpn/releases) 打开包含 Chrome 安装包的正式发布，下载 `pangolin-chrome.zip`。如需校验，请用同一发布中的 `SHA256SUMS.txt`。
2. 把 ZIP 解压到可以长期保留的位置。在 Chrome 地址栏输入 `chrome://extensions`，开启「开发者模式」。
3. 选择「加载已解压的扩展程序」，选中**直接包含 `manifest.json` 的文件夹**。从工具栏的拼图菜单打开 Pangolin，也可以把它固定在工具栏。
4. 点「登录」，在穿山甲官网确认要授权的账号。返回扩展，选择可用线路并连接。以扩展显示的连接状态为准。

## 更新、卸载和注意事项

- 更新前先断开。将新版解压后的文件替换到原安装目录，在 Chrome 扩展管理页点击「重新加载」。
- 卸载前先断开，再选「移除」。不用的浏览器设备可以在[用户中心](https://pangolin.yanmeiai.com/user/)的设备管理页移除。
- 找不到清单时，核对所选文件夹是否直接包含 `manifest.json`。工作或学校管理的浏览器如禁止加载本地扩展，请联系管理员。
- 官网已确认授权但扩展仍提示登录时，确认授权页和扩展属于同一个 Chrome 配置文件，再重新打开扩展。
- 请勿在反馈中提供密码、验证码、备用码或订阅链接。

Chrome 的操作可参阅 [Google 扩展加载说明](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked)。连接或授权仍有问题时，请查看[故障排查](../support/troubleshooting.zh-CN.md)。
