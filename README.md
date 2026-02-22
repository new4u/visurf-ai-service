# Visurf AI Service (分工 A)

> Rebel in Paradise AI Hackathon - Embedding & Skill Generation 服务

## 项目概述

为 Visurf Agent 提供两个核心 AI 服务：

1. **Embedding Service** - 文本向量化，用于语义相似度计算
2. **Skill Generation Service** - 根据导航路径生成 SKILL.md 文档

## 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                    Visurf AI Service                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────┐    ┌─────────────────────┐        │
│  │  Embedding API      │    │  SkillGen API       │        │
│  │  ─────────────────  │    │  ─────────────────  │        │
│  │  POST /embed        │    │  POST /generate-    │        │
│  │  POST /similarity   │    │       skill         │        │
│  │  POST /batch-embed  │    │                     │        │
│  └──────────┬──────────┘    └──────────┬──────────┘        │
│             │                          │                    │
│             └──────────┬───────────────┘                    │
│                        │                                    │
│                        ▼                                    │
│              ┌─────────────────┐                            │
│              │  AI Model Layer │                            │
│              │  (OpenAI /      │                            │
│              │   Transformers) │                            │
│              └─────────────────┘                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 技术要求

- **语言**: Python 3.10+ 或 Node.js 18+
- **框架**: FastAPI / Express
- **部署**: Docker

## API 规范

### API 1: Embedding Service

#### POST /embed

生成单条文本的 embedding 向量。

**请求:**
```json
{
  "text": "Learn React components and hooks",
  "model": "text-embedding-3-small"  // 可选
}
```

**响应:**
```json
{
  "embedding": [0.123, -0.456, 0.789, ...],  // 768 维向量
  "dimension": 768
}
```

#### POST /similarity

计算两个向量的余弦相似度。

**请求:**
```json
{
  "vector_a": [0.1, 0.2, 0.3, ...],
  "vector_b": [0.2, 0.3, 0.4, ...]
}
```

**响应:**
```json
{
  "similarity": 0.87  // 范围 [-1, 1]
}
```

#### POST /batch-embed

批量生成 embedding。

**请求:**
```json
{
  "texts": [
    "Learn React",
    "Learn TypeScript",
    "Build UI components"
  ]
}
```

**响应:**
```json
{
  "embeddings": [
    [0.1, 0.2, ...],
    [0.3, 0.4, ...],
    [0.5, 0.6, ...]
  ]
}
```

**限制:**
- 单次最多 100 条文本
- 响应时间 < 2 秒

---

### API 2: Skill Generation Service

#### POST /generate-skill

根据导航路径生成 SKILL.md 文档。

**请求:**
```json
{
  "path": ["start", "skill-a", "knowledge-1", "task-1", "goal"],
  "nodes": [
    { "id": "start", "label": "Start Point", "description": "Entry node" },
    { "id": "skill-a", "label": "Learn React", "description": "Master React basics" },
    { "id": "knowledge-1", "label": "Component Design", "description": "Learn component patterns" },
    { "id": "task-1", "label": "Build UI", "description": "Implement user interface" },
    { "id": "goal", "label": "Full Stack Dev", "description": "Become full stack developer" }
  ],
  "edges": [
    { "from": "start", "to": "skill-a", "cost": 1.0 },
    { "from": "skill-a", "to": "knowledge-1", "cost": 1.5 }
  ],
  "metadata": {
    "totalCost": 4.3,
    "successRate": 0.85,
    "lastVerified": "2026-02-22T10:00:00Z"
  }
}
```

**响应:**
```json
{
  "skillMd": "---\nname: path-start-to-goal\ndescription: Verified navigation path\n...",
  "callHash": "0x7f83b1657ff1fc53b92dc18148a1d65dfc2d4b1fa3d677284addd200126d9069",
  "scripts": []
}
```

**SKILL.md 输出格式:**
```markdown
---
name: path-start-to-goal
description: Verified navigation path
version: 1
confidence: 0.85
---

## Steps
1. Start Point — Entry node
2. Learn React — Master React basics
3. Component Design — Learn component patterns
4. Build UI — Implement user interface
5. Full Stack Dev — Become full stack developer

## Metadata
- Total cost: 4.3
- Success rate: 85%
- Last verified: 2026-02-22T10:00:00Z

## Call Hash
`0x7f83b1657ff1fc53b92dc18148a1d65dfc2d4b1fa3d677284addd200126d9069`
```

---

## 快速开始

### 方式 1: Docker (推荐)

```bash
# 构建镜像
docker build -t visurf-ai-service .

# 运行
docker run -p 3001:3001 -e OPENAI_API_KEY=sk-xxx visurf-ai-service
```

### 方式 2: 本地开发

```bash
# Python
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 3001

# Node.js
npm install
npm run dev
```

---

## 目录结构

```
visurf-ai-service/
├── README.md
├── openapi.yaml           # OpenAPI 规范
├── Dockerfile
├── docker-compose.yml
├── .env.example
│
├── src/                   # 源代码
│   ├── app.py             # 或 app.ts
│   ├── routes/
│   │   ├── embed.py
│   │   └── skill_gen.py
│   └── services/
│       ├── embedding.py
│       └── skill_generator.py
│
└── tests/
    ├── test_embed.py
    └── test_skill_gen.py
```

---

## 交付清单

| 交付物 | 格式 | 验收标准 |
|--------|------|---------|
| Embedding API | REST | 返回 768 维向量，响应 < 2s |
| Skill Gen API | REST | 输出标准 SKILL.md 格式 |
| API 文档 | Swagger UI | 可交互测试 |
| Docker 镜像 | Dockerfile | `docker build && docker run` 可用 |
| 单元测试 | pytest/jest | 覆盖率 > 80% |

---

## 与主系统的关联

```
主系统 (map-core)                    本服务
─────────────────                    ───────

planRoute() 需要语义距离  ──────────▶  /embed
  └─ 计算节点相似度                     └─ 返回向量

导航完成后              ──────────▶  /generate-skill
  └─ 生成可复用技能                     └─ 返回 SKILL.md
```

---

## 截止日期

**2026-02-25** 完成开发 + 测试

---

## 联系方式

如有问题请在 Issue 中提出。
