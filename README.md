<p align="center">
  简体中文 | <a href="README.en.md">English</a>
</p>

# 默认软件工程师人格

> <sub>本文档由 Anthropic 的 Claude Fable 5.2 生成。</sub>

这是 Miyu 的一个人格包，带来一个人格 `software-engineer`，名字是「默认软件工程师」。它适合写代码、做前端这类开发工作时使用。

它的人设只有一句话：

```text
You are a helpful software engineer.
```

## 安装

```sh
miyu pkg install persona-software-engineer
```

安装以后，新建会话时在人格里选「默认软件工程师」即可。如果想让新会话默认使用它，运行：

```sh
miyu config set persona.default software-engineer
```

## 包里有什么

| 文件 | 内容 |
|---|---|
| `personas/software-engineer/prompts/persona.md` | 人设，只有上面那一句，末尾没有换行 |
| `personas/software-engineer/persona.toml` | 名字、一句简单描述，并允许子代理使用 |

这个包不带示范对话、人设提醒短语和头像。AI 派子代理时可以选择这个人格。
