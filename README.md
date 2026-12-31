# Codex 电子工程工具包 · v1.2.0

在同一台电脑上安装一次，就能在不同目录的嘉立创 EDA 专业版和 EasyEDA Pro 项目中使用五套 Skill。工具包包含用户级联动规则、五组设计规范、离线检查脚本和 PCB 分析所需的 Python 依赖。

**[下载 v1.2.0 离线安装包](https://github.com/billie257/Codex-EDA-Skill/raw/refs/heads/main/Codex-EDA-Toolkit-1.2.0.zip)**（59.3 MiB） · [保留的 v1.1.0](https://github.com/billie257/Codex-EDA-Skill/raw/refs/heads/main/Codex-EDA-Toolkit-1.1.0.zip)

直接下载上面的安装包即可。使用 GitHub 的 **Code → Download ZIP** 时，需要再解压仓库内的工具包。中文说明见包内的 `使用与迁移.md`。

## 五套 Skill 怎么协作

| Skill | 何时使用 | 负责内容 |
| --- | --- | --- |
| `eda-design-standards` | 设计和验收 | 器件来源、原理图可读性、PCB 布局布线、可制造性与交付检查 |
| [easyeda-eprj3](https://github.com/easyeda/easyeda-eprj3-skill) 2.2.13 | 处理 `.eprj3` 工程 | 库件与引脚、焊盘几何、离线增量处理、静态检查及网表比对 |
| [easyeda-cli](https://github.com/easyeda/easyeda-cli-skill/tree/0bbcd31e0903db6b4ca2db35129d8a68fea27bb0) | 使用桌面客户端 | 版本与模式检测、会话、原生操作、同步、DRC 与导出 |
| [easyeda-api](https://github.com/easyeda/easyeda-api-skill/releases/tag/v2.0.5) 2.0.5 | 查扩展接口或调试代码 | 本地 API 参考、类型、枚举与示例。使用前以已安装客户端的帮助和 `doc` 核实支持情况 |
| [easyeda-enhanced-pcb-skill](https://github.com/easyeda/easyeda-enhanced-pcb-skill/tree/2b890f45198f82c07c5e8ae7408d6e978fb16f31) | PCB 布局、布线及审查 | 通道预留、扇出、回流、载流、差分、时序及制造文件复核 |

同一工程的同一步只选一条写入路径。客户端接管时暂停离线改盘，复用已完成的检查。遇到超时先核实实际执行状态。默认使用 CLI 操作客户端。PCB 增强脚本的 CLI 快照入口只读。安装器不部署或启动 Run API Gateway，网关写入需要另行部署和授权。

## 五组设计规范

1. **原理图**　先梳理主线、支线、功能模块和跨模块连接。吸收[原理图增强 Skill](https://github.com/easyeda/easyeda-enhanced-schematic-skill) 的批量查库、功能分框和真实引脚定位方法，模块内就近直连，避免给每个引脚统一加短线与端口。未额外安装该 Skill。
2. **PCB 布局**　先确认板框、接口、按键、安装空间和锁定对象，按功能区预留布线通道，核对天线全层净空和晶振位置。
3. **PCB 布线**　按支路电流、回流路径和实际层叠核对线宽、过孔与参考平面，检查转角、折返、晶振保护及适用的差分和时序要求。
4. **可制造性**　逐位号记录器件来源、厂家型号、商城编号（若有）、库器件标识及符号和封装，复核生产规则与装配方向。
5. **交付验收**　结合实际任务核对网表、原生 DRC、未连接项、Gerber、BOM、贴片坐标和截图，报告检查范围、未验证项及会话状态。

**器件来源适用于所有版本和每个位号。** 放置前先搜索立创商城或嘉立创 EDA 器件库，阻容、连接器、开关、测试点、预留及不贴装件均须覆盖。同料可复用当次查库结果。只使用现有库件的配套符号和封装，按手册核实引脚、焊盘、极性及方向。查不到、配套不全、匹配存疑或需要换型时，暂停相关位号并请用户确认。禁止自建、改造、代填料号或用占位件补齐。先在原理图放库件，再同步 PCB。仅审查或优化 PCB 时保留现有设计，不重复导入。

## 安装或从旧版升级

准备 Codex、Node.js 18 或更高版本，以及带 venv 和 pip 的标准 CPython 3.13 x64。需要连接客户端时另行安装嘉立创 EDA 专业版或 EasyEDA Pro。本包不包含应用程序、Python 或 Node.js 本体，也不含个人配置与设计工程。

解压至较短的路径，进入 `Codex-EDA-Toolkit` 目录。在 PowerShell 或终端中预览、安装和校验五套 Skill。

```sh
node install.cjs --dry-run
node install.cjs
node install.cjs --check
```

在 Windows x64 的标准 CPython 3.13 环境中运行下面一条命令。它会校验包内 wheel、创建用户独立虚拟环境、离线安装固定依赖并运行 PCB 自检。多个 Python 版本共存时可以改用 `py -3.13 setup-python.py`。

```sh
python setup-python.py
```

- 依赖固定为 NumPy 2.6.0、SciPy 1.18.1、Shapely 2.2.0 和 Pillow 13.0.0。之后可单独运行 `python setup-python.py --check` 复查。
- 其他平台或 Python 版本需要 Python 3.12+ 和匹配的二进制包。联网安装可用 `python setup-python.py --online`。离线时在同平台联网机器上运行 `python -m pip download --only-binary=:all: -r requirements.txt -d offline-wheels`，复制后运行 `python setup-python.py --wheel-dir offline-wheels`。这些平台未实测。
- 用户目录默认为 `~/.codex`，也可用绝对路径 `CODEX_HOME` 指定。Skill 安装在 `skills/`，Python 环境在 `envs/eda-pcb-1.2.0/`。换电脑重新建环境，无需复制旧的虚拟环境。
- 安装器优先合并非空的 `AGENTS.override.md`，否则使用 `AGENTS.md`。支持全新安装和从已识别的 v1.0.0、v1.1.0 版本升级。保留标记段外的指令和已有的同文器件来源规则。遇到未知同名技能或修改过的受管段落会停止，避免覆盖手工修改。
- 已有且需要更新的文件先备份至用户目录下的 `backups/eda-v1.2.0-…/`。回退时移出新增的技能，按备份恢复旧规范并逐段合并全局规则，保留后续新增的个人要求。

安装完成后新开 Codex 会话，列表未刷新时重启 Codex。可以在任意工程中试用以下指令。

> 只读检查已保存的工程，不启动客户端。按模块列出原理图的孤立短线，检查 PCB 板边间距和直角、锐角走线，给出位号、网络、坐标和需要人工复核的原因。

也可在 `skills/eda-design-standards` 下直接运行两个只读脚本，按实际目录和板名替换参数。

```sh
node scripts/check-stubs.js --dir "<工程目录>"
node scripts/check-angles.js --dir "<工程目录>" --pcb PCB1
```

## 验证与校验值

在 Windows x64、Node.js 24.19.0 和 CPython 3.13.12 上测试。五套 Skill 通过结构校验，在两个空项目目录及一个既有工程目录中均被 Codex 识别为已启用的用户级技能。10 项迁移测试覆盖全新安装、旧版升级、重复运行、规则保留、冲突保护和损坏检测。独立环境通过 `pip check` 和 392 项 PCB 离线自检。自检使用合成数据，实板交付仍须按目标工程完成原生 DRC、连通性和制造文件复核。

用 PowerShell 校验下载文件，或用包内 `manifest.json` 核对解压后的文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Codex-EDA-Toolkit-1.2.0.zip
```

| 版本 | ZIP 的 SHA-256 |
| --- | --- |
| 1.2.0 | `68bcad39d720bfd710cd8ce0b42a124f953134f329363b5c8c4c4685755941f9` |
| 1.1.0 | `5122bf87b96b7968b44f00b61e8b2ec5cd320ca4653bdbee3cef73f50e96a134` |

## 上游来源与适配

分工表中的链接指向对应上游项目或固定版本。`easyeda-cli` 和 `easyeda-enhanced-pcb-skill` 保留 Apache-2.0 许可证，`easyeda-eprj3` 保留 MIT 许可证。`easyeda-api` 采用官方 v2.0.5 发布包。为适配 Codex，缩短了 `SKILL.md` 的触发描述，将 `compatibility` 移入 `metadata`，并按上游标记附 MIT 许可文本。接口资料和指令正文保持原样。Python wheel 保留各自的许可文件。自定义规范、全局联动规则和安装器由本工具包提供。
