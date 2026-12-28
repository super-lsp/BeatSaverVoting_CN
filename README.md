# BeatSaver 投票（BeatSaverVoting）简体中文汉化

Beat Saber 插件 [BeatSaverVoting](https://github.com/Top-Cat/BeatSaverVoting) 的简体中文汉化。在选歌界面为 BeatSaver 谱面点赞/点踩投票。

- 游戏内显示名：**BeatSaver 投票**
- 上游基线：Top-Cat/BeatSaverVoting `master`（`7f7e1fd`），版本 `2.4.6`
- manifest 声明适配游戏版本：`1.38.0`
- 汉化：**super-lsp**
- 发布仓库：<https://github.com/super-lsp/BeatSaverVoting_CN>（分支 `汉化-1.38.0`，Release `v2.4.6-zh`）

## 汉化内容

- 汉化投票界面 `votingUI.bsml` 的标题、按钮、计数与提示文案。
- 汉化 `VotingUI.cs`、`LevelSelectionPatch.cs` 中的投票状态、登录/提交提示与错误信息。
- manifest 显示名改为「BeatSaver 投票」，作者追加「汉化：super-lsp」，简介中文化。

- 新增 `Util/CjkFontFallback.cs` 并在插件入口初始化 CJK 字体兜底。

详细修改文件清单见 [`docs/汉化说明.md`](docs/汉化说明.md)，术语对照见 [`docs/术语表.md`](docs/术语表.md)。

## 安装

1. 退出 Beat Saber，备份 `Beat Saber\Plugins\BeatSaverVoting.dll`（若存在）。
2. 下载 Release 中的 `BeatSaverVoting.dll` 复制到 `Beat Saber\Plugins\`，或解压 `BeatSaverVoting-2.4.6-zh.zip` 到游戏根目录（内含 `Plugins/BeatSaverVoting.dll`）。
3. 启动游戏即可看到中文界面。

依赖：

- `BSIPA` ^4.2.0
- `BeatSaberMarkupLanguage` ^1.12.0
- `BS Utils` ^1.11.0
- `SongCore` ^3.13.0

完整步骤与卸载说明见 [`docs/安装说明.md`](docs/安装说明.md)。

## 发布附件

- `BeatSaverVoting.dll`：可直接放入 `Plugins/` 的汉化 DLL
- `BeatSaverVoting-2.4.6-zh.zip`：安装包（`Plugins/BeatSaverVoting.dll`）
- `BeatSaverVoting-2.4.6-zh-src.zip`：汉化源码包
- `BeatSaverVoting-zh.diff`：相对上游 `master` 的补丁

## 构建说明

源码基于上游工程结构，仅本地化玩家可见文本、manifest 元数据并加入 CJK 字体兜底。如需本地重新构建，按上游 README 配置 Beat Saber 引用路径与 .NET SDK 后编译即可；本地化版本在 1.40.8 参考程序集环境构建通过。构建产物的本地校验见 [`docs/交付证明.md`](docs/交付证明.md)。

## 身份策略

与官方同名替换（`id=BeatSaverVoting`、`BeatSaverVoting.dll`、显示名「BeatSaver 投票」），配置目录与其他模组依赖自然沿用；管理器更新官方版后重新覆盖汉化 DLL 即可。

## 上游与授权

上游代码与许可证见 <https://github.com/Top-Cat/BeatSaverVoting> 与仓库内 `LICENSE`（如有）；本仓库仅提供简体中文汉化，遵循上游许可证。
