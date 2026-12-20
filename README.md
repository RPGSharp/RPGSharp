# RPGSharp

项目目标:对于 `RPG Maker MV` 编辑器的增强，可视为 RPG Maker MV 的超集。程序中表示为 `RPGSharp`，本项目亦可叫 `RPG#`<!-- RPG++++ -->。

## 项目背景

我朋友一直喜欢玩《重装机兵》，但觉得里面的剧情不完美、并不符合预期，希望有机会重新塑造一个自己的游戏。而我与他一样，虽觉得游戏结局不完美但也算有趣。直到他后来找到我，希望我们重制《重装机兵》，于是我们先尝试了 `RPG Maker MV`，但其编辑器不开源、不免费且插件系统不尽人意，最终导致项目搁浅。后来听说出了 `RPG Maker Unite`，于是又尝试并抱有很大期望，但其引擎未能与 `Unity` 良好结合导致卡顿频频、问题不断，并且 Unity 后来与 Unity 中国分家（二次搁浅~）。最终我决定自己写一个类似的游戏编辑器来解决我们的问题，并将 TA 取名为 `RPG#`。

## 功能与设计概要

编辑器基于 `Blazor`（Photino.Blazor 桌面宿主 + BootstrapBlazor）实现，目前仅考虑扩展 RPG Maker MV 编辑器功能，即对于 RPG Maker MV编辑器中已有的功能将不动，对于后续扩展的功能将放在RPGSharp中。主要想法：

- 该项目能够读写标准的 RPG Maker MV 项目
- 对于本项目，其数据应该存放在数据库中，而不是和 RPG Maker MV 混合使用 json 数据。即数据库中存储 RPGSharp 数据，并且其能读写 RPG Maker MV 中 json 数据，但不能增加、删除字段，且不能修改字段类型。而 RPG Maker MV 仅支持读写其自己的 json 数据。
- 该项目使用有限的侵入式的方式来做扩展，具体行为：在 RPG Maker MV 的标准项目的 index.html 中注入 js 脚本的方式。
- 该项目考虑使用自己维护的 js 渲染库，而不是 pixi.js，但如果您不考虑使用 RPGSharp 的扩展功能，而是使用 RPG Maker MV 自带的方式发布、部署，则也可以回退到 pixi.js。

| 模块                      | 功能                                |
| ------------------------- | ----------------------------------- |
| `RPGSharp.Editor`         | 编辑器实现（仅桌面端）              |
| `RPGSharp.Editor.Plugins` | 编辑器插件支持（选择性实现）        |
| `RPGSharp.Engine`         | 引擎抽象与必要实现                  |
| `RPGSharp.Entities`       | 引擎实体                            |
| `RPGSharp.Repositories`   | 数据库支持（SQLite + EF Core）      |
| `RPGSharp.Bases`          | 基础支持                            |
| `RPGSharp.Standards`      | 对于需要使用 .net standard 2.0 的库 |
| `RPGSharp.Test`           | 测试用例                            |

## 使用方式

- 通过 RPG Maker MV 创建一个新项目
- 打开 RPGSharp 软件，并在软件中通过打开 RPG Maker MV 新项目工程文件中的`Game.rpgproject`。*RPGSharp 将自动注入相关 js 代码*
- 享受游戏创作之旅

## 环境

- .NET 11 SDK 或更高版本
- Windows（桌面端）
- 构建文档站可选安装 [mdBook](https://rust-lang.github.io/mdBook/)

## 文档

```bash
mdbook build docs
mdbook serve docs --open
```

文档站源码位于 `docs/src/`。

## 相关仓库

- [ucoco](https://github.com/RPGSharp/ucoco)：RPGSharp 所维护的 js 渲染库，其基于cocos2d-html5，js 名称为：ucoco.js
- [pixi2ucoco](https://github.com/RPGSharp/pixi2ucoco)：支持 RPG Maker MV 标准项目中的 pixi.js 切换到 ucoco.js，js 名称：pixi2ucoco.js
- [RPGSharp](https://github.com/RPGSharp/RPGSharp)：RPGSharp 本体仓库

## 开源协议

本项目发布于 [MIT License](https://opensource.org/license/mit) 协议下，更多信息请参阅 [LICENSE](./LICENSE)。项目中所使用的第三方库遵守其各自的许可证，并与本项目兼容。
