# Codex EDA Skill

用 Codex 配合嘉立创 EDA 专业版或 EasyEDA Pro 进行原理图设计、PCB 布局布线、工程审查与制造文件导出。这个仓库提供个人整理的离线安装包，集成两套 EasyEDA 官方 Skill 和一套自定义电子工程设计规范。安装到当前用户后，多个项目可以共用。

**[下载 Codex-EDA-Toolkit-1.1.0.zip](https://github.com/billie257/Codex-EDA-Skill/raw/refs/heads/main/Codex-EDA-Toolkit-1.1.0.zip)** · 620,176 字节 · 支持全新安装及从 v1.0.0 升级

请直接下载上面的工具包。若使用 GitHub 的 **Code → Download ZIP**，需要先解压仓库，再解压里面的工具包。

## 三套 Skill 如何配合

| Skill | 主要职责 |
| --- | --- |
| [easyeda-cli](https://github.com/easyeda/easyeda-cli-skill/tree/0bbcd31e0903db6b4ca2db35129d8a68fea27bb0) | 检测桌面客户端，查询命令和 API，管理会话，等待写盘与画布同步，执行原生检查和导出。 |
| [easyeda-eprj3](https://github.com/easyeda/easyeda-eprj3-skill) 2.2.13 | 读取与生成 `.eprj3` 工程，处理器件库、符号和封装几何，执行离线检查和网表比对。 |
| `eda-design-standards` | 提供原理图、PCB 布局、PCB 布线、可制造性和交付审查五组规范。原理图按主线、支线、功能模块和跨模块连接组织。 |

全局规则按任务阶段分工。同一步只选一种写入方式，客户端操作和离线改盘分开执行。桥接脚本完成的工作直接复用，超时后先核对实际状态，避免重复创建器件或导线。

## 安装或升级

准备好 Codex 和 **Node.js 18 或更高版本**。安装脚本可离线运行，无需 `npm install`。需要操作客户端时，请另行安装嘉立创 EDA 专业版或 EasyEDA Pro。建议使用 **4.1.118 或更高版本**，以便使用原理图落盘和画布同步接口。压缩包不含客户端、运行环境和账号配置。

1. 解压 `Codex-EDA-Toolkit-1.1.0.zip`，进入含 `install.cjs` 的 `Codex-EDA-Toolkit` 目录。
2. 在此目录打开 PowerShell 或终端，先预览目标路径。

   ```sh
   node install.cjs --dry-run
   ```

3. 确认目标账户和目录正确后，执行安装及校验。

   ```sh
   node install.cjs
   node install.cjs --check
   ```

4. 新开 Codex 会话。若技能列表尚未刷新，重启 Codex。可先试用这条只读指令。

   > 列出当前可用的三套嘉立创 EDA Skill，说明它们各自的职责和安装路径，不启动客户端或打开工程。

安装位置默认为当前用户的 `~/.codex/skills`。如果设置了 `CODEX_HOME`，则使用该目录下的 `skills`。安装器会备份并更新用户级 `AGENTS.md` 中的电子工程段，已有非空 `AGENTS.override.md` 时优先更新该文件。

从 v1.0.0 升级会保留原有两套 Skill，新增 `easyeda-cli` 并更新联动规则。相同版本可以重复运行。遇到同名且内容不同的 Skill 或自行修改过的联动段落时，安装器会停止，请先备份并比较差异。迁移和回退步骤见包内的 `使用与迁移.md`。

## 使用示例

**优化原理图**

> 请先备份现有工程，按电源和信号主线整理原理图。把上拉、去耦和复位支路接回对应节点。保持电气连接与 PCB 不变，逐网比较修改前后的网表，导出截图。

**只读审查 PCB**

> 只检查已保存的本地工程，不启动客户端。检查器件距板边的间距、插拔空间、直角与锐角走线。按位号、网络和坐标列出待复核项。

自定义规范还附带两个只读检查脚本。在 `skills/eda-design-standards` 目录中运行，将路径和板名替换为实际值。

```sh
node scripts/check-stubs.js --dir "<工程目录>"
node scripts/check-angles.js --dir "<工程目录>" --pcb PCB1
```

第一个脚本列出同页孤立信号短线候选，第二个检查同层同网走线的转角和分支。离线结果需要结合实际图纸复核。生产前仍需完成客户端原生检查与制造资料核对。

## 文件校验

下载后可在 ZIP 所在目录用 PowerShell 计算 SHA-256。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Codex-EDA-Toolkit-1.1.0.zip
```

v1.1.0 的 SHA-256 为

```text
5122bf87b96b7968b44f00b61e8b2ec5cd320ca4653bdbee3cef73f50e96a134
```

压缩包内的 `manifest.json` 另列各文件的校验值。安装器会核对文件内容。

## 来源与许可

- `easyeda-cli` 采用 [上游提交 0bbcd31](https://github.com/easyeda/easyeda-cli-skill/commit/0bbcd31e0903db6b4ca2db35129d8a68fea27bb0)，随包保留 Apache-2.0 许可证。
- `easyeda-eprj3` 采用 [上游项目](https://github.com/easyeda/easyeda-eprj3-skill) 2.2.13，随包保留 MIT 许可证。

各上游组件适用其各自的许可证。自定义设计规范、安装器和联动规则由本工具包另行提供。
