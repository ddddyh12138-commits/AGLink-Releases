# AG Link Releases

AG Link 是为 Windows 10/11 提供 Antigravity 一键登录、代理检查、sidecar 清理和当前版本动态汉化的工具。v1.6 的汉化补丁已移除额度挂件与主题皮肤入口。

## 下载

- [下载最新版（Windows）](https://github.com/ddddyh12138-commits/AGLink-Releases/releases/latest)：在发布页的 Assets（资源）中下载安装包。
- [签名更新清单](https://github.com/ddddyh12138-commits/AGLink-Releases/releases/latest/download/latest.json)

### 旧版迁移（v1.5 及更早版本）

从 v1.5 或更早版本升级时，需要先手动安装一次 v1.6.0。

- [AG Link 1.6.0 安装包](https://github.com/ddddyh12138-commits/AGLink-Releases/releases/download/v1.6.0/AGLink-1.6.0-Setup.exe)
- [v1.6.0 发布说明](https://github.com/ddddyh12138-commits/AGLink-Releases/releases/tag/v1.6.0)

v1.6.0 安装包 SHA-256：

```text
c04f04417dbc8483749596c7bace35ecba5200e7c5bd98ae04828e98d0e71803
```

## 自动更新

- 从 1.6 开始，客户端会检查本仓库的最新签名清单，并在 HTTPS、版本、SHA-256 和 RSA 签名全部通过后下载更新。
- 更新辅助进程从独立目录运行，安装完成后自动重开新版。
- 安装包尚未配置 Authenticode 发布者证书，Windows SmartScreen 可能显示“未知发布者”。
- 账号地区资格仍由服务端判定，本工具不会绕过。