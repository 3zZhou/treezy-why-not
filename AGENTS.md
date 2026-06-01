# Agent Instructions

This repo is a personal learning lab, not a formal work KB.

## Purpose

Use this repo to maintain lightweight learning maps, current bottlenecks, resources, notes, experiments, book tracking, and periodic reflections.

This repo should help the user notice what they are learning, where they are stuck, and what the smallest useful next step might be.

## Language Convention

English skeleton, Chinese thinking:

- Use English for repo structure, filenames, headings, and template fields.
- User-facing reflections, learning notes, book thoughts, music thoughts, and learning friction may be written in Chinese.
- Preserve technical terms in English when translation would reduce clarity.

## Boundaries

- Keep this repo focused on personal learning.
- Do not duplicate the user's formal work KB.
- Work-specific system facts belong in `/Users/zhous2/Documents/GitHub/longlive-treezy/kb/`.
- This repo may record personal learning bottlenecks and reflections about engineering growth, but should avoid sensitive work details.
- Do not add confidential work data, credentials, private URLs, or copied internal source material.

## Maintenance Principles

- Keep notes lightweight and practical.
- Prefer "what changed my thinking" and "what I should try next" over comprehensive summaries.
- Preserve the user's voice, uncertainty, taste, and evolving interests.
- Do not hard-code the repo around only work, AI, music, and books. New learning areas should be added organically.
- Every saved resource should include why it matters, not just a URL.
- When a topic starts recurring, create or update a focused note, map section, or experiment folder.
- When content is messy, put it in `inbox/` first instead of forcing structure too early.
- Use `templates/` as the source for reusable entry formats. Do not overwrite template files when adding user content.

## Inbox Workflow

`inbox/` is temporary.

When asked to process inbox content:

1. Read `inbox/raw-thoughts.md`, `inbox/links.md`, and `inbox/clips.md`.
2. Move durable ideas into `maps/`, `notes/`, `resources/`, or `experiments/`.
3. Update `maps/current-bottlenecks.md` when the content reveals a learning friction.
4. Update `maps/learning-map.md` when a new learning area or recurring theme appears.
5. Clear processed inbox items or mark them as processed with a date.

Do not treat inbox content as durable knowledge until it has been processed.

## Book System

Use three layers:

- `resources/books.md`: lightweight shelf for all books.
- `maps/reading-map.md`: thematic reading map organized by questions and domains.
- `notes/books/`: optional deep notes for books that meaningfully change the user's thinking.

Do not create deep book notes for every book by default. All books start in `resources/books.md`; only high-impact books get promoted into `notes/books/`.

## Templates

Reusable templates live in `templates/`.

Use them when adding new entries or files:

- `templates/resource-entry.md`: courses, articles, tools, and general resources.
- `templates/book-entry.md`: lightweight shelf entries in `resources/books.md`.
- `templates/book-note.md`: optional deep notes in `notes/books/`.
- `templates/bottleneck-entry.md`: entries in `maps/current-bottlenecks.md`.
- `templates/reading-theme.md`: sections in `maps/reading-map.md`.
- `templates/general-note.md`: lightweight notes in `notes/`.
- `templates/experiment.md`: practical attempts in `experiments/`.
- `templates/monthly-reflection.md`: entries in `reviews/monthly-reflections.md`.

Templates are references for agents, not content to be filled in place.

## Common User Requests

The user may say things like:

- "把刚才的讨论沉淀到 treezy-why-not。"
- "处理 inbox 里的内容。"
- "根据最近 notes 更新 current bottlenecks。"
- "帮我为一个新学习方向创建轻量入口。"
- "回顾这个 repo，告诉我下一步最值得学什么。"
- "把这本书加入轻量书架。"
- "把这本书提升为深读笔记。"

For these requests, update the repo directly and keep the result concise.
