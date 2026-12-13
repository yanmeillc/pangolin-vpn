# Install the Pangolin Chrome extension

[简体中文](install-chrome.zh-CN.md) · [Back to installation](install.md)

This guide is for **desktop Chrome 120 or later**. The extension applies to regular browsing in the Chrome profile where it is installed. Choose the appropriate native app to connect other browsers or desktop apps.

1. Open a release containing the Chrome package under [GitHub Releases](https://github.com/yanmeillc/pangolin-vpn/releases) and download `pangolin-chrome.zip`. To verify it, use `SHA256SUMS.txt` from the same release.
2. Extract the ZIP to a folder you can keep. Enter `chrome://extensions` in Chrome and turn on **Developer mode**.
3. Select **Load unpacked** and choose the folder that directly contains `manifest.json`. Open Pangolin from the puzzle-piece menu in the toolbar and pin it if you want.
4. Choose **Sign in** and confirm the account on the official Pangolin website. Return to the extension, pick an available server and connect. Check the connection status in the extension.

## Updates, removal and things to check

- To update, disconnect, extract the new files into the original extension folder and select **Reload** in Chrome’s extensions page.
- To uninstall, disconnect and select **Remove**. You can also remove an old browser device under Devices in the [User Center](https://pangolin.yanmeiai.com/user/).
- If Chrome cannot find the manifest, check that you selected the folder that directly contains `manifest.json`. If a workplace or school policy blocks local extensions, contact the browser administrator.
- If Pangolin still asks you to sign in after confirming on the website, check that authorization happened in the same Chrome profile and reopen the extension.
- Keep passwords, verification codes, recovery codes and subscription links out of reports.

See [Google’s instructions for loading an extension](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked) or [Pangolin troubleshooting](../support/troubleshooting.md).
