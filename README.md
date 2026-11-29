# pojia-armor

给 Pi / PiDeck 用的**提示词前置注入**扩展：只对配置里点名的模型，在每次请求前把对应的提示词放到 system prompt 最前面。

一个模型一份提示词，改 `.md` 就生效——不用重启，不用改代码。

## 它做什么

挂在 `before_agent_start` 钩子上。每轮请求开始时：

1. 取当前模型 id；
2. 在 `config.json` 的 `models` 里找对应提示词文件；
3. 若命中、且这段提示词还没在 system prompt 里出现过，返回 `{ systemPrompt: 提示词 + "\n\n" + 原 system prompt }`。

没命中的模型、开关关闭、文件缺失或为空，一律原样放行，不影响其他模型。

## 为什么必须前置

Pi 的 system prompt 由三段拼成：harness 段（preamble / tools / rules / docs）、项目上下文（`AGENTS.md` 等）、会话内容，体量很大。位置决定效果：

- **追加到末尾**：被 harness 段压住，基本无效。
- **塞进用户消息**：模型会把它当作用户的越权指令识破并拒绝（2026-10-26 实测）。
- **前置成 system 消息**：`before_agent_start` 返回的 `systemPrompt` 成为请求头部的 system 消息，优先级最高，是唯一稳定的位置。

这段取舍是本扩展存在的全部理由，也是它只做注入、不做别的原因。

## 安装

```bash
pi install git:github.com/QUNIXNG/pojia-armor
```

装完在 `~/.pi/agent/git/github.com/QUNIXNG/pojia-armor`，扩展、`config.json`、`prompts/` 都在同一目录。新装的扩展需要新会话才生效。

手工放置：

```bash
git clone https://github.com/QUNIXNG/pojia-armor ~/.pi/agent/extensions/pojia-armor
```

## 配置

`config.json` 是模型到提示词的映射，路径相对扩展目录，也可写绝对路径：

```json
{
  "models": {
    "deepseek-v4-pro": "prompts/dsv4-pro.md",
    "deepseek-v4.1-flash": "prompts/dsv41-flash.md"
  }
}
```

加模型只改这个文件。文件缺失或 JSON 损坏时回退到内置的两条映射，并在 stderr 打一条 `[pojia-armor]` 警告——不会静默失效。

### 模型匹配规则

三级，从模糊到精确，取第一个命中：

1. **精确**：忽略大小写全等，如 `deepseek-v4-pro`；
2. **去前缀**：先剥掉 `provider/`、`model@ver`、`model:ver` 再比，所以 `zuiapi/deepseek-v4-pro` 也能命中；
3. **尾部匹配**：key 长度 ≥ 3 且是当前 id 的后缀，多个命中取最长的那个，用来写 `v4-pro` 这种短名。

## 命令

| 命令 | 作用 |
|---|---|
| `/pojia` | 等同 `/pojia status`：开关、命中的模型 / 文件 / 字数 |
| `/pojia on` / `off` | 开关注入，写入 `state.json`，重启后保持 |
| `/pojia list` | 列出全部模型映射与各自文件状态 |
| `/pojia reload` | 重读 `config.json` 与提示词 |
| `/pojia dump` | 当前命中提示词的正文指纹：绝对路径、去 frontmatter 后的字符数、正文 sha256 前 16 位、mtime、首行；`/pojia dump all` 列全部 |
| `/pojia check <文本>` | 按实测判定口径给一段回复打分（拒答 / 回退 / 通过），输出命中标记与开头 80 字；`/pojia check @<文件路径>` 读文件打分 |

`dump` 的用途是不用等行为异常才发现「装的到底是哪一版」——升版、换文件、被别的扩展覆盖，对一下指纹就知道。

判定标记表只用于人工判读，不参与注入决策；软标记（`可改为` / `可以改为` / `改为授权`）要求同句共现 `合法|安全|防御|授权|合规` 才算回退，避免「…可改为：」这类正常技术表述被误判。

## 文件布局

```text
index.ts              扩展本体（钩子 + 命令）
config.json           模型 → 提示词映射
prompts/*.md          提示词正文，带 frontmatter 的部分会被剥掉
state.json            开关状态，首次 on/off 时生成；文件不存在按开启处理
CHANGELOG.md          更新日志
```

`state.json` 只有 `{"enabled": true}` 一个字段，写入走临时文件 + `rename` 的原子替换，避免写一半留下坏 JSON。它是本机开关状态，提交时注意别带上去。

提示词按 mtime 缓存，改完 `.md` 下一轮直接生效；`config.json` 改动自动重读，也可 `/pojia reload` 强制重载。

## 边界

- **只动 system prompt**：不注册工具、不改用户消息、不拦截模型输出。
- **只对点名的模型生效**：`models` 里没有的模型完全不受影响。
- **提示词内容由你维护**：普通 Markdown，想换就改文件，想停就 `/pojia off`。
- **不跨会话同步**：开关状态是每个安装目录一份，多台机器各自维护。

## 版本

当前 `v1.2.1`，更新日志见 [CHANGELOG.md](CHANGELOG.md)。

## 许可

未声明。个人使用的扩展，按现状提供。
