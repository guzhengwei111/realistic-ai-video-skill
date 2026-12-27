# Realistic AI Video Skill — AI 真人感人物视频实战 Skill

An agent skill for photorealistic AI portrait videos: an eye-and-expression formula, a four-view face-locking method, prompt templates, and a frame-by-frame acceptance checklist. Realism comes from gaze and micro-expression, not from piling on pores and oily shine.

一套实打实摸索出来的 AI 真人感人物视频做法：眼神神态公式、真人感标准、四视图锁脸法、提示词模板、成片验收清单。

## Install / 安装

```bash
git clone https://github.com/guzhengwei111/realistic-ai-video-skill.git
```

Point your agent at `SKILL.md` before generating a portrait video, or install the folder as a skill in tools that support skills (e.g. Muse).

把本文件夹作为 skill 安装到你的 AI 助手（Muse 等支持 skill 的工具），生成人物视频时让 AI 按 `SKILL.md` 的方法写提示词、生成并验收。

## Who it is for / 适合谁

Creators generating photorealistic portrait short videos (vertical 9:16, Douyin/TikTok style) whose characters keep looking "fake in a way you can't name".

想用 AI 生成真人感人物短视频（抖音竖屏等）、总觉得生成的人物“假、怪、说不上来”的人。

## Core ideas / 核心观点

- Realism is in the eyes: gaze needs an object, a motive, a trajectory — not pores and shine. 真实感看眼神神态，不靠堆毛孔油光。
- Keep the good looks. Deliberate imperfection reads faker, not realer. 好看是优点，必须保留，不故意搞不完美。
- Eye formula: relationship + motive + gaze change + micro-expression. 眼神公式：人物关系 ＋ 情境动机 ＋ 视线变化 ＋ 微表情。
- Check frames against the acceptance list before delivery; redo what fails. 交付前逐项抽帧核对，不合格打回。

## Contents / 目录

- `SKILL.md` — the method 方法本体
- `references/eye-and-expression.md` — eye & micro-expression handbook 眼神与微表情详细手册
- `references/four-view-lock-face.md` — four-view face-locking handbook 四视图锁脸详细手册
- `examples/prompt-examples.md` — copy-ready prompt examples 可直接套用的提示词示例

## Disclosure / 说明

Method only — no character images or account data. If you publish AI-generated video, label it as AI-generated. Results depend on the model you use; face consistency is not guaranteed.

本 skill 只分享方法，不含任何人物形象、图片或账号信息。发布 AI 生成视频请标注 AI 生成。生成效果受所用模型能力影响，锁脸等一致性不作保证。
