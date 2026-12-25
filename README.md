# Plumira 公开页面与安装包

这个仓库托管 Plumira 的公开页面（隐私政策 / 用户协议）与 Windows、Android 安装包发布。

## 下载

| 平台 | 推荐方式 | 备用 |
| --- | --- | --- |
| Windows 10 / 11（64 位） | [Microsoft Store](https://apps.microsoft.com/detail/9NRCXNZ6DJ6P) | [Plumira-Setup-1.4.2.exe](https://github.com/Sakata-Makoro/plumira/releases/download/v1.4.2/Plumira-Setup-1.4.2.exe) |
| Android 7.0+ | [Plumira-Android-1.4.2.apk](https://github.com/Sakata-Makoro/plumira/releases/download/v1.4.2/Plumira-Android-1.4.2.apk) | — |

- Windows 备用安装包未做代码签名，下载时 Windows SmartScreen 可能提示；建议优先使用 Microsoft Store 版本。
- Android APK 使用发布签名（证书 CN=Plumira）。安装时需要允许浏览器或文件管理器“安装未知应用”；以后同一签名的版本可以直接覆盖升级。
- 本仓库只发布安装包与公开页面，应用源码不公开。

## 1.4.2 更新

- 支持导入 DeepSeek 聊天记录（chat_sessions JSON / 导出 ZIP，包含思考内容与图片附件）
- 新增「导出 DeepSeek 格式」ZIP
- 原有 Plumira 备份导入 / 导出继续保留

## 页面

- 官网：https://sakata-makoro.github.io/plumira/
- 隐私政策：https://sakata-makoro.github.io/plumira/privacy.html
- 用户协议：https://sakata-makoro.github.io/plumira/terms.html
- 支持邮箱：3586974892@qq.com
