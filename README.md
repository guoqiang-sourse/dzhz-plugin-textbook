# 教材助手

岱宗 DEX 插件。沿用「查教材 → 书架」的本地 PDF 导入、原生阅读器和阅读进度。

0.2.0 需要包含教材阅读器接口的配套 Android 宿主，可使用[岱宗 6.5.0-beta.2](https://github.com/xjtu-dzhz/dzhz/releases/tag/v6.5.0-beta.2)。打开岱宗「查教材 → 书架」，再打开本地 PDF 或线上图片教材。

- 点阅读器顶栏的「问小岱」，当前页图会进入可编辑的聊天草稿。宽屏平板右侧打开小岱，窄屏使用原有的小岱面板。页图在手动发送后才会交给当前视觉模型。
- 点笔形图标进入触控笔批注模式。批注按账号、书和页保存在本机。
- 本地 PDF 可以从阅读器打开「教材助手」记录整页笔记，也可以一次性授权小岱读取当前页文字。授权有效期 3 分钟，文字提取需要 Android 15 及以上和 PDF 文字层。

分屏方式、入口名称和默认提问由签名清单里的 `dex.readerAssistant` 声明。

## 构建

打包签名使用 OpenSSL。Windows 没有 OpenSSL 时可用 Python 的 `cryptography` 包。

```sh
./gradlew :plugin:assembleDebug
python3 package.py plugin/build/outputs/apk/debug/plugin-debug.apk
```

生成的 ZIP 可通过岱宗插件页的「从文件安装」导入。首次打包生成的本地签名密钥用于后续升级，请保存在本机。
