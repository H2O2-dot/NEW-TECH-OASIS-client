# NEW TECH OASIS · 客户端

Minecraft **1.21.1** · **NeoForge 21.1.268** · Java **21**

[![最新下载](https://img.shields.io/badge/下载-最新客户端-blue)](../../releases/latest)

## 下载完整客户端

完整客户端（约 **1.03 GB**，解压后即可使用 PCL 启动）在 Releases 页面：

**<https://github.com/H2O2-dot/NEW-TECH-OASIS-client/releases/latest>**

解压后目录为 `NEW TECH OASIS/`，双击其中的 `Plain Craft Launcher.exe` 即可启动。完整包 SHA-256：

```
8115B1C0C425D8A79124C17D2C72653C258C5652BBA2CD6E6BBCD31BCBD90286
```

> 完整包只作为 Release 附件发布，不提交到 Git 历史（体积超过 GitHub 的普通仓库限制）。

## 这个仓库里有什么

| 路径 | 内容 |
|---|---|
| `mods/` | **47 个客户端模组**，完整清单见 [MODLIST.md](MODLIST.md) |
| `config/` | 模组配置 + **FTB Quests 简体中文标准任务书**（`config/ftbquests/quests/`） |
| `global_packs/required_data/unified-crops/` | **作物互通数据包**：农夫乐事 / 农场与魅力 / 潘马斯的 9 组重复作物互通 |
| `licenses/` | 任务书上游（FTB Universal Questbook、Create Quests，均 MIT）的许可证 |

不包含：`.minecraft/assets`、`libraries`、缓存、日志、存档、Xaero 路径点、账号数据、`servers.dat`。这些由启动器重新生成或留在本地即可。

### 主要模组

- 机械动力（Create 6.0.10）+ 机械动力：汽鸣铁道（Steam 'n' Rails 1.8.1）
- 应用能源2（AE2 19.2.20）+ 通用机械（Mekanism 10.7.20.86）+ 通用机械：发电机
- 农夫乐事、潘马斯农场（Crops / Trees / Food Core / Food Extended）、
  农场与魅力、烛光晚餐、葡萄园等 Let's Do 系列
- 精妙存储 / 精妙背包、汤姆的简易存储、Create 物流
- 传送石碑、锦致装饰、Refurbished Furniture、Jade
- JEI、Xaero 小地图/世界地图、Sodium、Iris、Lithium、FerriteCore、ModernFix 等
- **FTB Quests 2101.1.42 + FTB Library 2101.1.41 + FTB Teams 2101.1.12**

### 任务书

**21 章、303 个任务、5 个奖励表**，章节分为：欢迎、入门起步、采矿与洞穴探索、农业与食物、下界、末地、建筑与装饰、附魔与酿造、机械动力（主流程 / 装备 / 工程项目）、机械动力：汽鸣铁道、农夫乐事、通用机械、应用能源2、精妙存储、精妙背包、汤姆的简易存储、便捷实用设施、锦致装饰、全章节收集。

- 简体中文：`config/ftbquests/quests/lang/zh_cn.snbt`（857 个语言条目已全部翻译）
- 英文回退：`en_us.snbt`
- 游戏内语言设为 **简体中文** 即显示中文版
- 获取任务书：OP 用 `/give @s ftbquests:book`，或服务端装 `.cd` 小模组后由玩家输入 `.cd`

任务书来自两个 MIT 项目：
[FTB Universal Questbook](https://github.com/Zatho-Volkith/ftb-universal-questbook) 与 [Create Quests](https://github.com/banks117/create-quests)，许可证见 `licenses/`。

### 作物互通数据包

`global_packs/required_data/unified-crops/` 是一个数据包，把洋葱、番茄、卷心菜、生菜、大麦、玉米、燕麦、水稻、草莓这 9 组重复作物加入共用标签，并让原本写死某一家作物的 41 个配方改用公共标签。

- **单人 / 本地世界**：放在客户端 `global_packs/required_data/` 即可生效
- **联机**：必须装在服务端 `world/datapacks/`（客户端不用装）
- 原版 `config/ftbquests` 和本数据包都没有修改模组 jar

### 服务端专用小模组（不在本客户端里）

以下两个是服务端专用（`displayTest=IGNORE_SERVER_VERSION`），客户端不需要安装，所以没有放入 `mods/`：

- `cdbook-1.0.0.jar`：玩家在聊天栏输入 `.cd` 自动获得一本 FTB 任务书（无需 OP，已有不重复给）
- `oasis-sidebar-1.0.0.jar`：原版计分板右侧信息栏（在线人数、生存天数、`.cd` 提示）

它们单独发布在服务端部署包/其他仓库中。

## 手动从本仓库安装

1. 安装 Minecraft 1.21.1 + NeoForge 21.1.268（Java 21）
2. 将本仓库的 `mods/`、`config/`、`global_packs/` 合并到
   `.minecraft/versions/1.21.1-NeoForge_21.1.268/`
3. 启动游戏（完整中文任务书会自动加载）
4. 进游戏/服务器后输入 `/give @s ftbquests:book` 并右键打开任务书

## 服务端需求

- 服务端也需要 **FTB Quests / FTB Library / FTB Teams**（与本客户端一致）
- 服务端 `world/datapacks/` 需安装 `unified-crops` 数据包，作物互通才会在联机中生效
- 如果要从 `.cd` 领取任务书，另装服务端 `cdbook` 模组

## 版权

- 本仓库中的模组 jar 版权归各自模组作者所有，仅按原许可证分发，未作修改；具体许可见各 jar 的 `META-INF` 与模组页面。
- 任务书配置按 MIT 许可证分发，保留上游版权与许可声明（见 `licenses/`）。
- 作物互通数据包为本项目自制的数据文件。
