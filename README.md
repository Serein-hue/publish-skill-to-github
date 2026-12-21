# publish-skill-to-github

把本地的 Codex 或 Agent Skill 文件夹、ZIP 压缩包发布到新的 GitHub 仓库。你提供 Skill、目标 GitHub 用户名或组织名，以及希望的仓库可见性，Codex 按这些要求准备文件、创建仓库并验证发布结果。

## 能做什么

- **检查发布内容**。解包并定位 `SKILL.md`，检查引用文件以及可能误传的凭据、私有资料和无关文件。
- **创建仓库并推送**。默认以 Skill 名称作为仓库名，也可以指定名称。将 `SKILL.md` 放在仓库根目录，保留配套文件的相对路径。
- **核对发布结果**。检查仓库归属、可见性、默认分支、提交及文件，然后返回仓库链接。如果你只要求检查或打包，流程会在本地交付后结束。

## 安装到 Codex

有 Git 时，在终端运行下面的命令，把 Skill 安装到用户级目录。

```sh
git clone https://github.com/Serein-hue/publish-skill-to-github.git ~/.agents/skills/publish-skill-to-github
```

也可以下载 [ZIP](https://github.com/Serein-hue/publish-skill-to-github/archive/refs/heads/main.zip)，解压后将目录命名为 `publish-skill-to-github`，放到 `~/.agents/skills/`。确认 `SKILL.md` 直接位于该 Skill 目录下。只在单个项目中使用时，可将目录放到项目的 `.agents/skills/` 下。如果 Codex 没有显示这个 Skill，请重启 Codex。详见 [Codex Skills 官方文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)。

## 使用方法

1. 提供一个 Codex 能读取的 Skill 文件夹或 ZIP。
2. 明确目标 GitHub 用户名或组织名，以及公开（Public）或私有（Private）。如果想自定义仓库名，也一起指定。
3. 确认当前 GitHub 账号有权在目标账号或组织下创建仓库并推送。通过命令行发布时，需要 Git 和已登录的 GitHub CLI。可以用 `gh auth status` 检查登录状态，首次登录可运行 `gh auth login`。

在 Codex 中可以这样说，记得替换示例中的账号名。

> 用 $publish-skill-to-github 检查我上传的 choose-figure-style.zip，在我的 GitHub 账号 YOUR-USERNAME 下新建公开仓库 choose-figure-style，把 Skill 推上去，完成后发我仓库链接。

如果还没决定是否发布，可以先说「用 $publish-skill-to-github 检查这个 ZIP，列出适合发布的文件和需要处理的问题，先只做本地检查」。

完整流程见 [SKILL.md](SKILL.md)。
