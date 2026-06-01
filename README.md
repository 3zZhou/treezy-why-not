# treezy-why-not

A personal learning lab for engineering judgment, AI workflows, music production, books, worldview, and whatever feels worth trying.

This is not a formal work KB and not a link dump. It is a lightweight place for AI agents to help organize learning friction, resources, notes, experiments, and reflections.

## Language Convention

English skeleton, Chinese thinking:

- English for structure, filenames, headings, and template fields.
- Chinese is welcome for actual thoughts, reflections, notes, and learning friction.
- Keep technical terms in English when they are clearer.

Example:

```md
## Current bottleneck
我对 distributed systems 里的 consistency 还没有形成稳定直觉。

## Smallest useful next step
Read the DDIA chapters on replication and compare them with a real system I am working around, without copying sensitive work facts here.
```

## How To Use This Repo

Use chat as the primary entrypoint. Use `inbox/` when there are messy links, excerpts, or raw thoughts to process later.

Common agent commands:

```text
把刚才的讨论沉淀到 treezy-why-not。
处理 inbox 里的内容。
根据最近 notes 更新 current bottlenecks。
帮我为一个新学习方向创建轻量入口。
回顾这个 repo，告诉我下一步最值得学什么。
把这本书加入轻量书架。
把这本书提升为深读笔记。
```

## Structure

```text
inbox/       Temporary raw thoughts, links, and clips.
maps/        Living maps for learning areas, bottlenecks, and reading themes.
notes/       Lightweight notes and optional deep book notes.
resources/   Courses, books, articles, and tools worth tracking.
experiments/ Practical attempts, workflows, and learning exercises.
reviews/     Low-pressure monthly reflections.
templates/   Reusable formats for future agents.
```

## Templates

Reusable templates live in `templates/`. They are references for future agents and should not be overwritten when adding real content.

Use them to create consistent entries for books, resources, bottlenecks, reading themes, notes, experiments, and monthly reflections.

## Boundary With Work KB

Work-specific system facts belong in:

```text
/Users/zhous2/Documents/GitHub/longlive-treezy/kb/
```

This repo can record personal learning bottlenecks and engineering growth reflections, but should not duplicate confidential work knowledge or internal source material.
