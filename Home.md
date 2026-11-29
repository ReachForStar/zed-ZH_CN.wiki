# Zed 简体中文汉化版 Wiki

本仓是 [zed-industries/zed](https://github.com/zed-industries/zed) 的社区汉化分支，提供完整简体中文界面与三平台安装包。汉化只改界面文案与打包流程，编辑器核心功能与上游一致。

## 下载与安装

安装包在 [Releases](https://github.com/ReachForStar/zed-ZH_CN/releases) 页面：

- Linux：`zed-zh-cn_<版本>_amd64.deb`（`dpkg -i` 安装）或 `zed-linux-x86_64.tar.gz`
- Windows：`Zed-x86_64.exe` 安装器
- macOS（Apple Silicon）：`Zed-aarch64.dmg`

Linux 包需要系统自带 `libstdc++6`；`.deb` 会声明该依赖，`tar.gz` 需要系统已有。

## 反馈与提问

- 安装、配置、使用问题 → [Discussions · Q&A](https://github.com/ReachForStar/zed-ZH_CN/discussions/categories/q-a)
- 尚未定型的想法 → [Discussions · Ideas](https://github.com/ReachForStar/zed-ZH_CN/discussions/categories/ideas)
- 缺陷、崩溃卡死、翻译问题 → [新建议题](https://github.com/ReachForStar/zed-ZH_CN/issues/new/choose)，按对应表单填写版本、平台与复现步骤
- 版本公告 → [Discussions · Announcements](https://github.com/ReachForStar/zed-ZH_CN/discussions/categories/announcements)

## 本 Wiki 计划收录

- 安装与更新说明（各平台、更新通道）
- 常见问题（界面语言、字体、输入法、GPU 驱动）
- 汉化口径与贡献方式
- 发布流程与版本号规则

## 与上游的关系

汉化版基于上游 `main` 定期合并，保留上游全部功能，只新增简体中文文案与本仓的打包、更新通道特性。

维护口径：本仓库除汉化与打包等问题之外尽量修复提出的 bug，有新的想法也可以提出来，尝试接入进去，安装包留到下一个版本一同发布；如果官方已修复，会合并到仓库中，安装包留到下一个版本一同发布。
