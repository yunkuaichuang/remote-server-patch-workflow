# Remote Server Patch Workflow

Change code on a server you cannot reach directly: verify the live baseline, use anchored edits that survive shifting lines, trace with runtime evidence, and verify before claiming success.

## What's inside

- `SKILL.md` — the skill itself: rules and workflow an AI agent (or a human) can follow step by step.
## Example

Your local copy differs from the server file. Regenerate the patch from the current server state instead of sending a patch that re-applies an existing hunk.

## Usage

Copy `SKILL.md` into your agent's skills directory, or paste its contents into your agent's instructions, then ask the agent to follow it for the task at hand.

```bash
git clone https://github.com/yunkuaichuang/remote-server-patch-workflow.git
```

## License

MIT — see [LICENSE](LICENSE).

---

# Remote Server Patch Workflow（中文说明）

在无法直连的服务器上改代码：先核对线上基线，用锚定文本的替换避免行号漂移，用运行时证据追踪，验收后再宣称成功。

## 内容

- `SKILL.md` — 技能本体：AI 代理（或人）可逐步执行的规则与工作流。
## 示例

本地副本与服务器文件不一致时，按服务器现状重新生成补丁，不要发送包含已存在改动的补丁。

## 使用

把 `SKILL.md` 放入你的代理技能目录，或将其内容粘贴进代理指令，然后让代理按它执行对应任务。

```bash
git clone https://github.com/yunkuaichuang/remote-server-patch-workflow.git
```

## 许可证

MIT — 见 [LICENSE](LICENSE)。

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=remote-server-patch-workflow).
