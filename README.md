# AstaPS 资源

这是供 AstaPS 使用的版本绑定资源数据。在原有 7.2.0 基线之上，角色、武器、怪物、场景点位、Ability（技能）和 Talent（天赋）已进行 7.3.0 运行时更新。

本次更新新增两名角色、一把武器、109 条怪物定义和 99 个大世界点位，并补齐它们的运行时依赖。覆盖范围与仍待补齐的定义见[更新说明](docs/runtime-7.2-update.md)、[更新清单](docs/runtime-7.2-manifest.json)及[校验结果](docs/runtime-7.2-validation.json)。

请将本仓库的内容放到服务端的 `resources/` 目录下，这样运行时才能按路径访问 `resources/BinOutput/`、`resources/ExcelBinOutput/`、`resources/ScriptSceneData/` 和 `resources/Server/` 等目录。

逆向分析证据、协议研究、样本指纹、可复现工具与研究记录位于 [RinoPaw/Genshin-Reverse](https://github.com/RinoPaw/Genshin-Reverse)。本仓库专注于服务端运行时实际读取的资源。
