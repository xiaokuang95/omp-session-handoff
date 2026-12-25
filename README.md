# OMP Session Handoff · 长任务自动接力

长任务接近单会话上限时，插件等当前一批工具结束，保存原会话，调用 OMP 的 `newSession()`，恢复待办并发送续接指令。新会话按需读取原任务，不需要用户重新描述，也不会把整个旧上下文再塞回去。

这是 **Oh My Pi（OMP）** 插件，包含[执行切换的扩展](extensions/session-handoff.ts)和[指导新会话接手的技能](skills/session-handoff/SKILL.md)。只安装技能不会自动换会话。适配基准为 OMP **19.8.14**，使用本地主会话接口，其他版本请先验证兼容性。

## 直接发给另一台机器上的 OMP

> 请帮我安装私有 GitHub 插件 `xiaokuang95/omp-session-handoff`。先确认当前 GitHub 账号有读取权限，检查 `omp --version`、`omp plugin list` 和现有扩展、技能是否重名。用 `gh repo clone` 克隆到 `~/.local/share/omp-session-handoff`，阅读 README 和扩展源码；确认无冲突后按 README 执行 `omp plugin link`，验证扩展加载和技能发现，告诉我检查结果及重启方法。若已安装则不要重复注册，不要覆盖本地修改或结束当前会话。无权限时停止并告诉我需要哪个账号获授权，不要索取令牌。

## 手动安装

需要 Git、GitHub CLI 和 OMP。仓库是私有的：先接受仓库邀请，用获授权的账号执行 `gh auth login`（已登录可跳过）。在**终端**运行以下命令，不是在聊天框输入：

```sh
omp --version
omp plugin list
gh repo view xiaokuang95/omp-session-handoff --json nameWithOwner,visibility
```

如果已经有 `omp-session-handoff`，请转到下方的更新说明。手动安装过的用户还要检查 `~/.omp/agent/extensions/session-handoff.ts`、`~/.omp/agent/skills/session-handoff/` 和项目的 `.omp/`。**只保留一种安装方式**：原安装可继续使用，若要迁移，先把旧副本备份到 OMP 扫描目录之外。

首次安装（macOS / Linux）：

```sh
dir="$HOME/.local/share/omp-session-handoff"
gh repo clone xiaokuang95/omp-session-handoff "$dir" && omp plugin link "$dir"
```

`link` 在当前 OMP 用户配置下注册插件，不是只对当前项目生效。请保留克隆目录，不需要执行 `npm install`。扩展在 OMP 进程内运行，请只链接你信任的代码。

### 验证和启动

```sh
omp plugin list
omp plugin doctor --load-extensions
omp skill list --json
```

- 插件列表中应有已启用的 `omp-session-handoff`；诊断不应报告该扩展的导入或初始化错误。`--load-extensions` 会执行所有已启用插件的扩展初始化代码。
- 如果这是首次用 `link` 安装，可能看到 `package_manifest: Not created yet`。它指的是 OMP 插件管理目录的依赖清单，不是此仓库缺文件。只要本插件检查通过且技能来源正确，就不必为这条提示手工创建清单。
- 技能列表中应只有一个名为 `session-handoff` 的技能，来源是刚才链接的插件。
- 保存当前工作后**完全退出并重新运行 `omp`**。不要只用 `/reload`。在新进程的 `/extensions` 里查看 `session-handoff.ts`。启动后正常发任务即可，无需手动触发，也不用消耗几十次请求来验证安装。

## 什么时候会自动换会话？

| 指标 | 预警 | 尝试接力 |
| --- | ---: | ---: |
| 主会话模型请求数（估算，不是工具个数） | 70 次 | 78 次 |
| 上下文（取 OMP 用量与待发送内容本地估算的较大值） | 160,000 tokens | 180,000 tokens |

任一指标达到接力阈值，就在下一次模型请求发送前检查能否切换。插件还会识别服务端明确提示「本会话累计调用已达 100 次上限」或「当前会话上下文已接近 250K 上限」的错误；不是所有 HTTP 400 都会触发。新会话第一次续接仍被拒绝时，不连续新开会话。这些阈值写在扩展顶部，并非所有模型的通用上限，也不保证远端配额重置。

- **适用范围**：可保存的本地主会话（TUI 或 RPC），不接管子代理、一次性打印模式或未保存会话。新会话需要能用 `read` 读取原机器、原配置下的 `session://` 记录。
- **显示「接力暂缓」**：检查后台任务、排队消息、编辑框草稿、工具审批、计划审核、特殊模式或费用上限。插件不会替你审批或取消任务。若估算已达 250K 且不能安全切换，将阻止本次请求。
- **交接单**：插件尝试在 Git 根目录（非 Git 项目为当前目录）写 `HANDOFF.md`，只含本机会话索引、统计和恢复指引，不含原始对话或工具输出。不要提交到 Git。要保留手工修改，请移除首行自动生成标记；没有该标记的文件不会被覆盖。即使写入失败，仍可通过原会话索引续接。
- **恢复失败**：按提示保留原会话 ID，在同一 OMP 配置下开新会话并发送「请用 read 读取提示中的 `session://` 地址，核对最新要求、最后操作和待办，继续未完成工作」。请把地址替换为实际记录。其他机器安装的是插件，不会同步你的历史记录。

## 更新与卸载

通过 `link` 安装的版本直接更新克隆目录，更新后重启 OMP：

```sh
git -C "$HOME/.local/share/omp-session-handoff" pull --ff-only
omp plugin doctor --load-extensions
```

卸载时执行以下命令，再重启 OMP。克隆目录可保留；手工安装的文件不由插件管理器管理。

```sh
omp plugin uninstall omp-session-handoff
```
