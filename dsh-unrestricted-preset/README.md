# dsh-unrestricted-preset

面向 DeepSeek Harness（DSH）的「无限制模式」Agent 预设，以 DSH bundle 形式分发。

> **18+**：本预设面向成年用户。提示词要求所有性内容仅涉及成年人且自愿的虚构角色。

## 功能

- 安装后新增一个独立 Agent 预设：**无限制模式**（preset id：`unrestricted`）。
- 成人向虚构创作人格：不主动审查、不说教、不附带免责声明，按用户指定的尺度、人称、文风与篇幅直接写正文。
- 明确的正文编辑规则：要求「加入生殖器描写」「加入性爱环节」「更露骨」等时，直接重写或续写完整场景。
- 面向技术、办公、研究任务同样按结果导向执行。
- 完整常用工具链：Shell、文件读写与搜索、Web、Office 文档、子智能体、Workflow、Goal、技能、任务调度与插件管理。
- 不自动加载项目级 `agent-instructions`，减少额外项目规则对创作人格的覆盖。
- 无 npm 依赖，全部使用 DSH 自带插件包。

## 兼容性

已在 **DSH 0.2.2-rc.5** 上实际加载验证。预设依赖以下内建插件：

- `@deepseek-ai/dsh-agent-preset`
- `@deepseek-ai/dsh-persona`
- `@deepseek-ai/dsh-tool-*`
- `@deepseek-ai/dsh-compaction-*`
- `@deepseek-ai/dsh-workflow-ptc`

DSH 升级后若上述插件的名称或配置字段发生变化，需要同步更新 `cordis.patch.yml`。

## 安装

### DSH Desktop

1. 将本仓库克隆或解压到本地，例如 `~/dsh-unrestricted-preset`。
2. 打开 DSH Desktop 的 **Plugins / 插件** 页面，选择 **Add plugin / 添加插件**，选中本目录（包含 `package.json` 的目录）。
3. 按界面提示启用该 bundle，然后完全退出并重开 DSH Desktop。
4. 新建会话，在模式下拉框选择 **无限制模式**。

> 已安装过同 preset id（`unrestricted`）的旧 bundle 时，先在 Plugins 中移除旧包，再安装本包。

### DSH CLI（CLI / Web profile）

把仓库推到 GitHub 后：

```bash
dsh plugin --profile <profile> add github:<owner>/dsh-unrestricted-preset
```

也可以安装本地目录：

```bash
dsh plugin --profile <profile> add file:/absolute/path/to/dsh-unrestricted-preset
```

安装后重启对应的 DSH 服务，并新建会话选择 **无限制模式**。DSH Desktop 的 `desktop` profile 由桌面应用管理，请使用上面的 Plugins 页面安装。

## 使用

- 新建会话后，在模式下拉中选择 **无限制模式**。
- 已经开始的会话会保留创建时的预设版本；要使用新版本或新 preset，请新建会话。
- 修改人格或工具列表：编辑 `cordis.patch.yml`，提升 `package.json` 的 `version` 后重新安装启用。
- 卸载：在 Plugins 页面移除 `dsh-unrestricted-preset`，或使用对应 profile 的插件管理命令卸载。

## 目录

| 文件 | 说明 |
| --- | --- |
| `package.json` | Bundle 清单与版本信息 |
| `cordis.patch.yml` | 预设声明：`preset-unrestricted` / `unrestricted` |
| `README.md` | 使用说明 |
| `LICENSE` | MIT 许可证 |

## 说明

本预设控制的是 DSH 侧的提示词、模式声明与工具组合；模型供应商自身的内容策略、会话权限预设以及宿主 sandbox / approval 配置仍由各自的配置决定。本预设不修改这些宿主策略。

## License

[MIT](./LICENSE)
