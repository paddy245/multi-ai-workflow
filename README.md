# Multi-AI Workflow / 多AI协作工作流

A personal productivity system that orchestrates multiple AI models
as a team, each handling a specific role in the pipeline.

## Workflow Overview

| AI | Role |
|---|---|
| Claude | Research, task breakdown, information structuring |
| ChatGPT | Copywriting, scripts, strategy output |
| Gemini | Image understanding, multimodal tasks |
| Grok | Trending topics, fresh angles, real-time context |

## Tech Stack

- **Claude Code** + NVIDIA NIM API (Llama series)
- Custom base URL configuration for cost-efficient local coding
- Prompt templates for each model's designated role

## Core Logic

Complex tasks are decomposed into sub-tasks that match each
model's capability boundary, then executed sequentially to
complete workflows no single model handles well alone.

## Results

- ~70% reduction in token costs vs. commercial APIs
- 2-3 hours saved daily on repetitive tasks
- Applied across content creation and code development pipelines