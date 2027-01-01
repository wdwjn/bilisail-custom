# BiliSail 自定义更新仓库

这个仓库不存放 BiliSail 的整份源码，只放两样东西：

- `patches/custom.patch`：现在这份定制功能相对于上游正式版的补丁。
- `.github/workflows/custom-apk.yml`：自动拉取上游正式版、应用补丁、编译并发布测试 APK 的流程。

## 第一次开通（只需要做一次）

1. 在 GitHub 新建一个空仓库，例如 `bilisail-custom`。  
   想用 App 内更新检查的话，仓库要设为 **Public**；设为 Private 时，App 无法用未登录的请求读取 Release，只能手动到 GitHub 下载。
2. 把这个文件夹里的内容上传到这个仓库的默认分支（`master` 或 `main`）。如果电脑上装了 Git，可以在本文件夹执行：
   ```bash
   git init
   git add .
   git commit -m "Add custom BiliSail build workflow"
   git branch -M master
   git remote add origin https://github.com/<你的账号>/bilisail-custom.git
   git push -u origin master
   ```
   推完后确认仓库的默认分支是 `master`（Settings → General → Default branch）；每日定时构建只会在默认分支上运行。
3. 打开仓库的 **Settings → Secrets and variables → Actions → New repository secret**：
   - Name 填 `CUSTOM_ANDROID_KEYSTORE_BASE64`
   - Secret 填交付给你的 `keystore.base64.txt` 文件中的那一整行内容  
   这个密钥就是现在手机上测试包使用的签名，**以后每次构建都要用它**。不要把它写进仓库文件，也不要换一个新的密钥，否则新 APK 无法覆盖旧测试包，会要求卸载重装。
4. 打开仓库的 **Actions** 页面。如果是 fork 来的仓库，先点启用 workflow。

## 日常怎么更新

- 仓库默认每天北京时间上午自动检查上游最新 **正式版**；有新版且补丁能套用时，会自动生成一个新的 Release，APK 名称为 `BiliSail-<版本>-android-arm64.apk`。
- 也可以到 **Actions → Build custom BiliSail APK → Run workflow** 手动运行：
  - `upstream_tag` 留空：用上游最新稳定版。
  - 想重打当前版本：勾选 `force_build`。
  - 想用某个指定版本：填写例如 `v1.3.5+2`。
- 新 APK 出现在仓库的 **Releases** 里，下载后直接覆盖安装即可。包名和签名不变时，登录状态和本地屏蔽记录会保留。
- 如果只是要重新编译自己刚改过的补丁，推送到仓库就会自动触发构建并覆盖对应版本的 Release 附件。

## 应用内更新检查

定制 APK 会把“检查更新”的地址改为**本仓库的 Releases**，不再指向官方 BiliSail 仓库，避免误装官方包导致定制功能丢失。

由于当前安装的是测试包（`dev.bilisail.bilisail.test`），上游的自动安装功能只认正式直装包 `dev.bilisail.bilisail`，所以应用内发现更新后仍会引导到 Release 页面下载，安装时再点一次系统确认。这是 Android 安装权限的限制，不影响更新检查和下载。

## 什么时候会失败

- 上游更新如果改到了补丁涉及的同一段代码，GitHub Actions 会报补丁冲突并停止，不会发布半成品 APK。这时需要把 `patches/custom.patch` 更新到新版本后重新推送。没有冲突时不需要人工处理。
- 如果发布 Release 时报 `403` 或 `Resource not accessible by integration`，到仓库 **Settings → Actions → General → Workflow permissions**，选 **Read and write permissions** 后重新运行。

当前补丁已按上游 `v1.3.5+2` 适配；第一次运行默认使用的正式版也是它。
