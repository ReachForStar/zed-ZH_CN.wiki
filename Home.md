# Zed 简体中文汉化版 Wiki

本仓是 [zed-industries/zed](https://github.com/zed-industries/zed) 的社区汉化分支，提供完整简体中文界面与三平台安装包。改动以汉化与打包为主，另含少量 fork 侧缺陷修复与功能增强（如 fs watcher 健康检查、表格预览设置面板）；编辑器核心功能与上游保持一致，并定期合并上游 `main`。详细说明见仓库 [README](https://github.com/ReachForStar/zed-ZH_CN#readme)。

## 页面

- [安装与更新](安装与更新) — 三平台安装包、签名提示、deb / tar.gz 依赖、更新与卸载
- [常见问题](常见问题) — 官方版仍英文、deb 自动更新、更新说明空白、残留英文、提问入口
- [汉化与贡献](汉化与贡献) — 默认语言、切换方式、翻译文件结构、键校验、汉化口径与 PR 流程
- [发布流程](发布流程) — 版本号规则、标签触发、三平台产物、发布说明、与上游同步与维护口径

## 下载与安装

安装包在 [Releases](https://github.com/ReachForStar/zed-ZH_CN/releases) 页面：

- Linux：`zed-zh-cn_<版本>_amd64.deb`（`sudo apt install ./zed-zh-cn_<版本>_amd64.deb`）或 `zed-linux-x86_64.tar.gz`
- Windows：`Zed-x86_64.exe` 安装器
- macOS（Apple Silicon）：`Zed-aarch64.dmg`

三个平台均为未签名包，首次打开可能触发系统安全提示，处理方式见 [安装与更新](安装与更新)。

## 反馈与提问

- 安装、配置、使用问题 → [Discussions · Q&A](https://github.com/ReachForStar/zed-ZH_CN/discussions/categories/q-a)
- 尚未定型的想法 → [Discussions · Ideas](https://github.com/ReachForStar/zed-ZH_CN/discussions/categories/ideas)
- 缺陷、崩溃卡死、翻译问题、功能建议 → [新建议题](https://github.com/ReachForStar/zed-ZH_CN/issues/new/choose)，按对应表单填写版本、平台与复现步骤
- 版本公告 → [Discussions · Announcements](https://github.com/ReachForStar/zed-ZH_CN/discussions/categories/announcements)

## 与上游的关系

汉化版基于上游 `main` 定期合并，保留上游全部功能，另加简体中文文案、本仓的打包与更新通道，以及少量缺陷修复与功能增强。

维护口径：本仓库除汉化与打包等问题外，尽量修复提出的 bug（官方已修复的会通过合并进入本仓库）；有新想法也欢迎提出，可行的会尝试接入。所有改动随下一个版本的安装包一同发布。
