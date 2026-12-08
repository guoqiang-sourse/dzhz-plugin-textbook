# 教材助手

岱宗 DEX 插件。沿用「查教材 → 书架」的本地 PDF 导入、原生阅读器和阅读进度。

目前支持从阅读器当前页打开插件，保存本地页笔记，并单独授权小岱读取一次该页文字。授权有效期 3 分钟。原 PDF 和笔记留在设备上，向小岱提问时，授权页文字可随工具结果发给所选模型。文字提取需要 Android 15 及以上、且该页有文字层。

此版本需要宿主提供教材页桥接。有桥接的宿主中，打开书架里的本地 PDF，从阅读器顶栏进入「教材助手」。双指缩放及翻页沿用原阅读器。PDF 划线和扫描页讲解待接入阅读器与页图能力。

## 构建

打包签名使用 OpenSSL。Windows 没有 OpenSSL 时可用 Python 的 `cryptography` 包。

```sh
./gradlew :plugin:assembleDebug
python3 package.py plugin/build/outputs/apk/debug/plugin-debug.apk
```

生成的 ZIP 可通过岱宗插件页的「从文件安装」导入。首次打包生成的本地签名密钥用于后续升级，请保存在本机。
