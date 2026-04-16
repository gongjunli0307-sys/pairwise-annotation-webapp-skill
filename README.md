# Pairwise Annotation Webapp Skill

这个压缩包里包含一个可复用的 Codex skill：

```text
pairwise-annotation-webapp/
  SKILL.md
  agents/openai.yaml
  references/architecture.md
```

它用于帮助 agent 搭建或改造一个 Gradio 风格的两两比较标注网站，支持：

- 登录 / Homepage / Annotation 三段式流程
- 多标注者账号与数据集分配
- 版本化任务包
- 断点续标
- hidden duplicates / trap questions / swap 随机化
- 标注后 agreement 分析

## 一、安装位置

默认安装到本机 Codex skills 目录：

- Windows: `C:\Users\<你的用户名>\.codex\skills\`
- Linux / macOS: `~/.codex/skills/`

如果目标机器设置了 `CODEX_HOME`，则放到：

- `$CODEX_HOME/skills/`

最终目录结构应当是：

```text
~/.codex/skills/pairwise-annotation-webapp/
  SKILL.md
  agents/openai.yaml
  references/architecture.md
```

## 二、Windows 安装

1. 把 `pairwise-annotation-webapp-skill.zip` 拷到目标机器。
2. 打开 PowerShell。
3. 运行：

```powershell
$dst = "$HOME\\.codex\\skills"
New-Item -ItemType Directory -Force -Path $dst
Expand-Archive -LiteralPath ".\\pairwise-annotation-webapp-skill.zip" -DestinationPath $dst -Force
```

如果 zip 不在当前目录，把上面的路径改成真实路径。

## 三、Linux / macOS 安装

1. 把 `pairwise-annotation-webapp-skill.zip` 拷到目标机器。
2. 打开终端。
3. 运行：

```bash
mkdir -p ~/.codex/skills
unzip pairwise-annotation-webapp-skill.zip -d ~/.codex/skills
```

如果使用 `CODEX_HOME`：

```bash
mkdir -p "$CODEX_HOME/skills"
unzip pairwise-annotation-webapp-skill.zip -d "$CODEX_HOME/skills"
```

## 四、验证是否安装成功

确认目标目录存在：

```text
~/.codex/skills/pairwise-annotation-webapp/
```

并且其中至少有这几个文件：

- `SKILL.md`
- `agents/openai.yaml`
- `references/architecture.md`

装好后，重新开启一个新的 Codex / agent 会话，让它重新扫描本地 skills。

## 五、如何调用

在新的会话里直接显式提到 skill：

```text
用 $pairwise-annotation-webapp 帮我搭一个新的两两比较标注网站
```

或者：

```text
用 $pairwise-annotation-webapp 改造现有项目，加入多标注者分配、QC 和分析脚本
```

常见用法：

- 从零搭建一个标注网站
- 给已有 Gradio 项目加登录、homepage、断点续标
- 设计任务 JSON schema
- 生成 trap / duplicate / assigned_annotators
- 设计标注结果保存结构
- 增加 agreement analysis

## 六、迁移建议

如果你要在另一台服务器上直接复用这套模式，建议一起带上原项目里的这些设计思路：

- 配置集中在 `config.py`
- 离线任务生成脚本 `generate_tasks.py`
- 在线标注站点 `app.py`
- 标注后分析脚本 `analyze.py`
- 版本隔离目录：
  - `tasks/tasks_<version>.json`
  - `annotations/<version>/...`
  - `results/<version>/...`

## 七、注意事项

- 这个 skill 是“方法总结 + 复用指导”，不是完整现成网站模板。
- 如果新项目不是 A/B 二选一，而是分割、多选、打分、排序等任务，需要先改 task schema。
- 如果标注员和服务器跨国，图片加载速度可能主要受部署位置影响，而不是前端代码本身。

## 八、推荐提示词

可以直接复制下面这类请求：

```text
用 $pairwise-annotation-webapp 帮我做一个新的图像标注网站，任务是两两比较，要求有登录、分配数据集、断点续标、hidden duplicates、trap questions 和结果分析。
```

```text
用 $pairwise-annotation-webapp 分析我现有的 Gradio 标注项目，帮我改成多标注者并行分配和版本化任务结构。
```
