> [!IMPORTANT]
> **本仓库保留 v1.1 拆分版，供旧存档和历史查阅。** 剧本、卿族政治和局势已合并到 [《东周列国-春秋（BC636）》](https://github.com/organization-chunqiu-for-ck3/Chunqiu)。新开局请从整合仓库构建，只启用对应母版和一个整合子模组。请勿与旧分模组叠加。

# 春秋列国志 · 卿族政治

国君与卿族都能参与公卿议政。选择征讨对象、候选官员、受封者或待收回的采邑，再看各家如何投票。议案的赞成与反对按家势计算，家族利益和与当事人的关系会改变立场。

- **朝议与先例**　任卿、发兵、收邑各自积累先例。公室自行出师可以邀请盟友，越过朝议也要承担战败的政治后果。
- **仕途与家族**　个人功绩、举荐、任官、影响力、立储与共治。家族庄园和个人仕途分别处理。
- **公私军**　索贡战与征服战采用不同的动员规则。各家有自己的军队和军费。

前636年冬开局，在「卿族朝议」中选择「共议军国」。符合条件的角色可从屏幕右侧打开「公卿议政」，快捷键为 Alt+F1。「举贤任能」另管个人仕途。

### v1.1 的复国与接纳

开局有 28 个故国的 47 家卿族怀有[复国志向](src/common/house_aspirations/cq_restoration.txt)，其中楚廷有 24 家。朝贡国保留自己的朝议。失去君位并归入胜国的家族才按三成家势议政。

- 灭国公室、参战诸家与失国家族相互仇视。失国家族前二十年拒收灭国之君的兵书，并更倾向反对其提案。之后宿怨逐年减轻。开局旧案从开局日起计时，旧仇不会转给后来征服该国的新君。
- 家族传承故国宣称。符合条件的直属卿族可用[举兵复国](src/common/decisions/cq_restoration.txt)起事，同一故国的卿族可以响应。
- 只有受折减的卿族能为本家提出[请求接纳](src/common/character_interactions/cq_restoration.txt)。可右键主君，或通过决议及名册呈请。主君可拒绝，或付 25 影响力交朝议表决。赞成家势须超过反对，通过只恢复该家在本国的家势。

### 战时如何动员卿族

索贡或抵御索贡时，主攻和主守双方的国君都可以在「公卿议政」顶部点「议召卿族参战」，也可通过同名决议进入。多线作战时可切换战事。查看不收费，提交表决消耗 25 影响力。议案获准后发出军书，诸卿各自决定是否应召。同一方在同一场战争中只能议召一次。

对外征服、灭国或强制附庸时，双方符合条件的卿族在开战时直接参战。内战与二王并立不适用。详见[战争分类与资格](src/common/scripted_triggers/cq_wartime.txt)和[战时议案](src/events/cq_wartime.txt)。

查阅 [各国初始议事先例](reference/cq_power.psv)、[官职配置](reference/cq_council.psv) 和 [议政窗口](src/gui/cq_council.gui)。

## 依赖与加载顺序

适用于 CK3 1.21.2 和 [《大梦春秋III》](https://steamcommunity.com/sharedfiles/filedetails/?id=3828404105) 1.21.2.1。请把母版放在播放集最上方，再按下表从上到下启用所选模块。

| 模块 | 依赖关系 | 目录 |
| --- | --- | --- |
| [春秋列国志 · 前636年冬](https://github.com/organization-chunqiu-for-ck3/Chunqiu-Scenario) | 必需 | `cq_scenario` |
| 春秋列国志 · 卿族政治 | 可选 | `cq_politics` |
| [春秋列国志 · 局势](https://github.com/organization-chunqiu-for-ck3/Chunqiu-Situations) | 可选 | `cq_situations` |

卿族政治与局势可以分别启用，同时启用可让霸主救援接入朝议、军书和战后贡献结算。完整组合中，局势要排在卿族政治之后。

请将所选模块一起更新，为拆分版新建播放集和新存档。不要同时启用《春秋列国志（BC636）》整合版。前770年开局沿用母版的卿议与局势，推进到前636年也不会切换制度。两个开局共用汉地地图。[大梦春秋 V3 Fix](https://github.com/organization-chunqiu-for-ck3/Chunqiu-fix) 面向前770年剧本，与本套件有同路径文件，请放在另一播放集。

## 构建与安装

每个选用的仓库都要单独构建。使用 **Python 3.10 或更高版本**，只需标准库。在本仓库根目录运行下列命令。

```powershell
python -B build.py
```

构建器读取已安装的 CK3 和工坊母版，校验上游文件，在本地复原 13 项差量，输出共 136 个模块文件。若未找到 Steam 库，可将下例路径换成本机实际目录。

```powershell
python -B build.py --parent "E:/Steam/steamapps/workshop/content/1158310/3828404105" --game "E:/Steam/steamapps/common/Crusader Kings III/game"
```

1. 关闭游戏和启动器。将 `dist/mod/cq_politics/` 与 `dist/mod/cq_politics.mod` 一起复制到文档目录下的 `Paradox Interactive/Crusader Kings III/mod/`。
2. 重新打开启动器，按上表启用模组，选择前636年冬开局。
3. 若提示上游版本不匹配，请核对提示中的具体文件和母版版本。若输出目录已有其他版本，可用 `--out` 指向一个新的空目录。

## 源码与校验

- [src](src) 存放可编辑的 CK3 脚本及本模块资源。[reference](reference) 是供查证的资料，修改资料表不会自动改写脚本。
- [module.json](module.json) 记录输出清单、散列值与上游差量。差量中的区间在去除 UTF-8 BOM、统一 LF 后按字符位置取值，左闭右开，字符串表示新增内容。
- `python -B build.py --check` 在内存中校验。试改现有 `src` 文件可用 `python -B build.py --dev --out dist/test`，仍会核对上游与差量结果。
- 文件有按加载顺序覆盖的兼容定义。请保留各模块目录与描述符，避免直接把三个源码目录合并。

感谢《大梦春秋III》制作组。此项目是玩家制作的子模组，使用时仍需安装游戏与母版。
