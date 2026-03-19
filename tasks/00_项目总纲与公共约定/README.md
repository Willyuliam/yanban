# 研途灵伴 —— 项目总纲

## 1. 项目简介

研途灵伴是一个 Windows 桌面端考研学习陪伴系统，采用"桌面端 + 服务端 + 多智能体编排 + 管理后台"架构。

## 2. 整体架构

```
┌──────────────────────────────────────────────────────┐
│                    桌面端 (Electron + React)           │
│  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│  │ 主窗口   │ │ 悬浮窗    │ │ 桌面通知  │ │ 全局快捷键│ │
│  └────┬────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ │
│       └───────────┴────────────┴─────────────┘       │
│                        │ REST + WebSocket             │
├──────────────────────────────────────────────────────┤
│                    服务端 (FastAPI)                    │
│  ┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐┌───────┐  │
│  │ auth ││ conv ││ plan ││ wrong││review││  care  │  │
│  └──────┘└──────┘└──────┘└──────┘└──────┘└───────┘  │
│  ┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐┌───────┐  │
│  │agent ││ques  ││ mood ││ meal ││report││ state  │  │
│  └──────┘└──────┘└──────┘└──────┘└──────┘└───────┘  │
│  ┌────────────┐┌─────────────┐┌──────────────────┐   │
│  │course_ctx  ││course_memory││knowledge_advice  │   │
│  └────────────┘└─────────────┘└──────────────────┘   │
├──────────────────────────────────────────────────────┤
│                  AI 编排层                             │
│  ┌──────────┐┌──────┐┌──────┐┌──────┐┌──────────┐   │
│  │总控编排   ││学习规划││学科答疑││生活关怀││心理安抚   │   │
│  └──────────┘└──────┘└──────┘└──────┘└──────────┘   │
├──────────────────────────────────────────────────────┤
│              数据层 (MySQL + 文件存储)                  │
└──────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────┐
│              管理后台 (React + Ant Design)             │
│  题集管理 │ 菜单管理 │ 建议条目管理 │ Prompt配置       │
└──────────────────────────────────────────────────────┘
```

## 3. 技术栈总览

| 模块 | 技术 |
|------|------|
| 桌面端 | Electron + React + TypeScript + Vite + Ant Design + Zustand |
| 服务端 | Python 3.11+ / FastAPI + SQLAlchemy + Pydantic + APScheduler + PaddleOCR |
| 管理后台 | React + TypeScript + Vite + Ant Design |
| 数据库 | MySQL 8.0 |
| 实时通信 | WebSocket (FastAPI native) + REST API |
| AI | OpenAI 兼容 API (通用文本模型 + 学科问答模型 + 多模态模型) |
| 打包 | electron-builder (Windows) |

## 4. 项目目录结构约定

```
yanban/
├── desktop/                    # Electron 桌面端
│   ├── electron/               # Electron 主进程
│   │   ├── main.ts
│   │   ├── preload.ts
│   │   ├── windows/            # 窗口管理(主窗口、悬浮窗)
│   │   ├── shortcuts/          # 全局快捷键
│   │   ├── capture/            # 截图与屏幕采样
│   │   └── notification/       # 桌面通知
│   ├── src/                    # React 渲染进程
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── router/             # 路由
│   │   ├── pages/              # 页面
│   │   ├── components/         # 公共组件
│   │   ├── store/              # Zustand 状态
│   │   ├── services/           # API 调用层
│   │   ├── hooks/              # 自定义 hooks
│   │   ├── types/              # TypeScript 类型
│   │   └── utils/              # 工具函数
│   ├── package.json
│   ├── vite.config.ts
│   ├── electron-builder.yml
│   └── tsconfig.json
├── server/                     # FastAPI 服务端
│   ├── app/
│   │   ├── main.py             # FastAPI 入口
│   │   ├── core/               # 核心配置
│   │   │   ├── config.py       # 全局配置
│   │   │   ├── database.py     # 数据库连接
│   │   │   ├── security.py     # 鉴权工具
│   │   │   └── deps.py         # 依赖注入
│   │   ├── models/             # SQLAlchemy 模型 (按模块拆分)
│   │   ├── schemas/            # Pydantic 模型 (按模块拆分)
│   │   ├── api/                # 路由 (按模块拆分)
│   │   │   └── v1/
│   │   ├── services/           # 业务逻辑层 (按模块拆分)
│   │   ├── agents/             # 智能体实现
│   │   │   ├── orchestrator.py # 总控编排
│   │   │   ├── planner.py      # 学习规划
│   │   │   ├── tutor.py        # 学科答疑
│   │   │   ├── life_care.py    # 生活关怀
│   │   │   ├── mental.py       # 心理安抚
│   │   │   ├── router.py       # 模型路由
│   │   │   └── prompts/        # Prompt 模板
│   │   ├── tasks/              # 定时任务
│   │   └── utils/              # 工具函数
│   ├── alembic/                # 数据库迁移
│   ├── requirements.txt
│   └── alembic.ini
├── admin/                      # 管理后台
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── services/
│   │   └── types/
│   ├── package.json
│   └── vite.config.ts
└── tasks/                      # 任务描述文件(本目录)
```

## 5. 前后端接口通信约定

### REST API 统一响应格式
```json
{
  "code": 0,
  "message": "success",
  "data": { }
}
```
- `code`: 0 表示成功，非 0 表示错误
- `message`: 人类可读的消息
- `data`: 业务数据

### 错误码约定
| 范围 | 含义 |
|------|------|
| 0 | 成功 |
| 1000-1999 | 认证与权限错误 |
| 2000-2999 | 参数校验错误 |
| 3000-3999 | 业务逻辑错误 |
| 5000-5999 | 服务器内部错误 |

### 分页请求格式
```json
{ "page": 1, "page_size": 20, "filters": {}, "sort_by": "created_at", "sort_order": "desc" }
```

### 分页响应格式
```json
{ "items": [], "total": 100, "page": 1, "page_size": 20 }
```

### WebSocket 消息格式
```json
{
  "type": "chat_message | system_notify | care_remind | stream_chunk | stream_end",
  "conversation_id": 1,
  "persona": "main | study | life | mental",
  "payload": { }
}
```

补充约定：
- `stream_chunk` 只用于流式文本片段；
- `stream_end` 必须返回完整的持久化消息对象，前端直接落库与渲染，不自行拼装最终结构；
- 业务日期、提醒、免打扰、复习日期和日报周报边界统一按 `Asia/Shanghai` 解释，数据库 `DATETIME` 可使用 UTC 存储。

## 6. 认证方式

- 使用 JWT (JSON Web Token)
- 登录成功后返回 access_token 和 refresh_token
- 桌面端在所有 HTTP 请求 Header 中携带 `Authorization: Bearer <token>`
- WebSocket 连接时通过 query 参数 `?token=<access_token>` 鉴权
- access_token 过期后，客户端先调用 `POST /auth/refresh`（请求体传 `refresh_token`）换取新的 access_token，再重试 HTTP 请求或重连 WebSocket

## 7. 多智能体协议约定

### Agent 调用统一接口
每个 Agent 是一个 Python 类，统一实现以下接口：
```python
class BaseAgent:
    async def process(self, context: AgentContext) -> AgentResponse:
        """处理请求并返回结果"""
        pass
```

### AgentContext 结构
```python
class AgentContext:
    user_id: int
    conversation_id: int
    user_message: str
    images: list[str]           # 图片URL列表
    user_state: UserStateSnapshot
    conversation_history: list[Message]  # 最近N条消息
    extra: dict                 # 额外上下文(如跟课缓冲区)
```

### AgentResponse 结构
```python
class AgentResponse:
    text: str                   # 回复文本
    persona: str                # 前台角色标识
    agent_name: str             # 执行Agent名
    cards: list[CardPayload]    # 卡片列表，最终写入 message.payload.cards
    actions: list[ActionItem]   # 需用户确认的可选动作按钮
    side_effects: list[SideEffect]  # 无需用户确认的内部副作用
    stream: bool                # 是否流式输出
```

### 模型路由规则
| 任务类型 | 模型 | 配置键 |
|---------|------|--------|
| 总控编排/学习规划/生活关怀/心理安抚 | 通用文本模型 | MODEL_GENERAL |
| 学科文本问答 | 推理模型 | MODEL_REASONING |
| 截图答疑/多模态 | 多模态模型 | MODEL_MULTIMODAL |

## 8. 任务文件阅读指南

除本 README 外，默认还应同时阅读同目录下的 `实现补充规范.md`。该文件用于补齐卡片协议、异步任务、幂等、失败降级、后台认证和 Windows 稳定性等实现细节。

每个任务文件包含以下结构：
1. **模块定位**：该模块在系统中的角色
2. **依赖接口**：需要从其他模块获取的数据（以接口形式描述，不依赖具体实现）
3. **负责范围**：数据库表、API、业务逻辑的详细说明
4. **实现要求**：具体的编码要求和注意事项
5. **文件结构**：需要创建的文件列表
6. **验收标准**：该任务完成的判定条件
