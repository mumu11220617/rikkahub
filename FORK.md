# 个人 fork 说明

本仓库是 [rikkahub/rikkahub](https://github.com/rikkahub/rikkahub) 的个人 fork，仅用于给自己构建安装包。

- 上游采用 **AGPL-3.0**，本 fork 继续沿用同一许可；版权归上游作者所有。
- 与上游项目及其作者**没有任何隶属或合作关系**。
- 修改内容：新增个人构建流水线 `.github/workflows/build-apk.yml`、移除上游面向私密 secrets 的两条流水线。应用功能代码与上游保持一致。

## 构建

Actions → **Build APK** → Run workflow（或直接 push 到 master）。
产物出现在 [Releases](https://github.com/mumu11220617/rikkahub/releases) 的 `apk-latest` 标签下。

手机安装请选 `*-arm64-v8a-release.apk`。

## 签名

`signing/rikkahub-fork.b64` 是本 fork 的签名密钥（自签名，10 年有效期）。
**不要用来发布到应用商店**，也不要把 keystore 用到别的项目上。
