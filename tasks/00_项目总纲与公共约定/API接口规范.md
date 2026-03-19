# API 接口规范总览

本文件定义所有后端 API 端点，是前后端开发的唯一接口契约。

## 基础信息

- Base URL: `http://localhost:8000/api/v1`
- WebSocket: `ws://localhost:8000/ws?token=<jwt_token>`
- 认证: JWT Bearer Token (Header: `Authorization: Bearer <token>`)
- 内容类型: `application/json` (文件上传使用 `multipart/form-data`)
- 业务时间语义: 当前版本统一以 `Asia/Shanghai` 作为业务时区；用户填写的 `wake_up/sleep/免打扰`、`snapshot_date`、`scheduled_date`、日报周报日期边界均按该时区计算；数据库内部 `DATETIME` 可使用 UTC 存储

---

## 1. 认证模块 `/api/v1/auth`

| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | /auth/register | 注册 | 否 |
| POST | /auth/login | 登录 | 否 |
| POST | /auth/refresh | 刷新token | 否（请求体传 refresh_token） |
| GET | /auth/me | 获取当前用户信息 | 是 |
| PUT | /auth/password | 修改密码 | 是 |

### POST /auth/login
```json
// Request
{ "username": "string", "password": "string" }
// Response.data
{ "access_token": "string", "refresh_token": "string", "token_type": "bearer", "expires_in": 3600 }
```

### POST /auth/refresh
```json
// Request
{ "refresh_token": "string" }
// Response.data
{ "access_token": "string", "token_type": "bearer", "expires_in": 3600 }
```

---

## 2. 用户画像模块 `/api/v1/profile`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /profile | 获取用户画像 |
| PUT | /profile | 更新用户画像 |
| GET | /profile/preference | 获取用户偏好 |
| PUT | /profile/preference | 更新用户偏好 |
| POST | /profile/onboarding | 首次建档 |
| GET | /profile/state | 获取当前状态快照 |

### POST /profile/onboarding
```json
// Request
{
  "target_score": "380",
  "target_major": "计算机科学",
  "exam_subjects": ["数学", "英语", "政治", "专业课"],
  "current_stage": "foundation",
  "daily_study_hours": 8.0,
  "weak_subjects": ["数学"],
  "schedule_preference": { "wake_up": "07:00", "sleep": "23:00" },
  "care_style": "gentle",
  "diet_preference": ["高蛋白"],
  "diet_taboo": ["辛辣"],
  "budget_level": "medium"
}
// Response.data: UserProfile + UserPreference 完整信息
```

---

## 3. 会话聊天模块 `/api/v1/chat`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /chat/conversations | 获取会话列表 |
| POST | /chat/conversations | 创建会话 |
| GET | /chat/conversations/{id}/messages | 获取历史消息(分页) |
| POST | /chat/conversations/{id}/messages | 发送消息(HTTP备用) |
| POST | /chat/conversations/{id}/action | 执行消息可选动作 |

### WebSocket 消息发送

约定：
- `stream_chunk` 只负责流式文本片段；
- `stream_end` 必须返回完整持久化消息对象，前端不得自行猜测最终消息结构；
- 凡需写入聊天记录的服务端主动推送，推荐返回同样结构的完整 `message` 对象。

```json
// 客户端 → 服务端
{
  "type": "chat_message",
  "conversation_id": 1,
  "content": "帮我讲解这道数学题",
  "images": []
}
// 服务端 → 客户端 (流式)
{
  "type": "stream_chunk",
  "conversation_id": 1,
  "persona": "study",
  "content": "这道题..."
}
// 服务端 → 客户端 (流式结束)
{
  "type": "stream_end",
  "conversation_id": 1,
  "message": {
    "id": 123,
    "role": "assistant",
    "persona": "study",
    "agent_name": "tutor",
    "content_type": "text",
    "content": "这道题考查的是极限的基本公式……",
    "payload": { "cards": [] },
    "actions": [
      { "action_key": "add_wrong_book", "label": "加入错题本" },
      { "action_key": "add_review", "label": "加入并安排复习" }
    ],
    "images": [],
    "is_proactive": false,
    "created_at": "2026-03-14T10:30:00Z"
  }
}
```

### POST /chat/conversations/{id}/action
```json
// Request
{ "message_id": 123, "action_key": "add_wrong_book", "params": {} }
// Response.data
{ "success": true, "result_message": "已加入错题本" }
```

---

## 4. 学习计划模块 `/api/v1/plan`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /plan/phase | 获取当前阶段计划 |
| POST | /plan/phase/generate | 生成阶段计划 |
| GET | /plan/weekly | 获取本周计划 |
| GET | /plan/daily | 获取今日计划 |
| GET | /plan/daily/{date} | 获取指定日期计划 |
| POST | /plan/daily/generate | 生成/重新生成今日计划 |
| PUT | /plan/task/{id} | 更新任务状态 |
| POST | /plan/task/{id}/complete | 标记任务完成 |
| POST | /plan/adjust | 手动触发计划调整 |

### GET /plan/daily
```json
// Response.data
{
  "plan_date": "2026-03-14",
  "total_planned_hours": 8.0,
  "actual_study_hours": 3.5,
  "completion_rate": 43.75,
  "tasks": [
    {
      "id": 1,
      "task_type": "new_learn",
      "subject": "数学",
      "title": "高等数学第三章-微分",
      "planned_minutes": 90,
      "priority": 8,
      "status": "completed",
      "sort_order": 1
    }
  ],
  "adjustment_reason": null
}
```

---

## 5. 学习模式模块 `/api/v1/study-session`

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /study-session/start | 开始学习 |
| POST | /study-session/{id}/end | 结束学习 |
| GET | /study-session/current | 获取当前学习会话 |
| GET | /study-session/history | 历史学习记录 |

### POST /study-session/start
```json
// Request
{ "session_type": "general" }
// Response.data
{ "id": 1, "start_time": "2026-03-14T09:00:00", "session_type": "general" }
```

---

## 6. 跟课上下文模块 `/api/v1/course-context`

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /course-context/start | 开始跟课 |
| POST | /course-context/{id}/frame | 上传关键帧 |
| POST | /course-context/{id}/note | 添加课堂笔记 |
| GET | /course-context/{id}/buffer | 获取当前上下文缓冲区 |
| POST | /course-context/{id}/end | 结束跟课 |

### POST /course-context/{id}/frame
```
Content-Type: multipart/form-data
- image: 关键帧图片文件
- captured_at: 采样时间
```

---

## 7. 课堂记忆模块 `/api/v1/course-memory`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /course-memory | 获取课堂记忆列表(分页) |
| GET | /course-memory/{id} | 获取详细记忆 |
| POST | /course-memory/generate | 生成课堂摘要(跟课结束时) |

---

## 8. 学科问答模块 `/api/v1/qa`

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /qa/ask | 文本提问 |
| POST | /qa/screenshot | 截图答疑 |

### POST /qa/screenshot
```
Content-Type: multipart/form-data
- image: 截图文件
- question: 可选的附加问题
- course_context_id: 可选 跟课上下文ID
```

---

## 9. 题集与小测模块 `/api/v1/quiz`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /quiz/sets | 获取题集列表 |
| GET | /quiz/sets/{id}/questions | 获取题集题目 |
| POST | /quiz/start | 开始小测 |
| POST | /quiz/{id}/submit | 提交答案 |
| GET | /quiz/{id}/result | 获取小测结果 |
| POST | /quiz/generate | 生成针对性小测(基于错题知识点) |

### POST /quiz/start
```json
// Request
{ "source": "question_set", "question_set_id": 1, "knowledge_points": [], "wrong_question_ids": [], "count": 10 }
// source 取值: question_set(从题集抽题) | knowledge_point(按知识点筛选) | wrong_review(从错题发起)
// Response.data
{ "quiz_session_id": 1, "questions": [ { "id": 1, "content": "...", "options": [...], "question_type": "single_choice" } ] }
```

---

## 10. 错题本模块 `/api/v1/wrong-book`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /wrong-book | 错题列表(分页+筛选) |
| GET | /wrong-book/{id} | 错题详情 |
| POST | /wrong-book | 手动添加错题 |
| PUT | /wrong-book/{id}/mastery | 更新掌握度 |
| POST | /wrong-book/{id}/retry | 发起再练 |
| GET | /wrong-book/stats | 错题统计 |

### GET /wrong-book?subject=数学&mastery_max=60&page=1
```json
// Response.data
{
  "items": [
    {
      "id": 1, "subject": "数学", "knowledge_points": ["极限"],
      "content": "求lim...", "mastery": 30, "wrong_count": 3,
      "is_repeated_wrong": true, "next_review_at": "2026-03-15"
    }
  ],
  "total": 42, "page": 1, "page_size": 20
}
```

---

## 11. 复习推荐模块 `/api/v1/review`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /review/today | 获取今日待复习列表 |
| GET | /review/upcoming | 获取未来待复习列表 |
| POST | /review/{id}/complete | 完成复习任务 |
| POST | /review/{id}/skip | 跳过复习任务 |

### POST /review/{id}/complete
```json
// Request
{ "is_correct": true, "review_note": "这次答对了" }
// Response.data
{ "mastery_before": 40, "mastery_after": 65, "next_review_date": "2026-03-21" }
```

---

## 12. 情绪记录模块 `/api/v1/mood`

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /mood | 提交情绪记录 |
| GET | /mood/today | 获取今日情绪 |
| GET | /mood/history | 情绪历史(分页) |
| GET | /mood/trend | 最近N天情绪趋势 |

### POST /mood
```json
// Request
{
  "mood_score": 4,
  "keywords": ["焦虑", "压力大"],
  "content": "今天模考成绩不理想",
  "is_tired": false, "is_anxious": true, "is_irritable": false,
  "affects_study": true
}
```

---

## 13. 饮食模块 `/api/v1/meal`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /meal/menu | 获取可选菜单(支持标签筛选) |
| POST | /meal/record | 记录一餐 |
| GET | /meal/record/today | 获取今日饮食记录 |
| GET | /meal/recommend | 获取饮食推荐 |

### GET /meal/recommend?meal_type=lunch
```json
// Response.data
{
  "recommendations": [
    { "menu_id": 1, "name": "番茄鸡蛋面", "reason": "学习强度较高，推荐高蛋白易消化的午餐", "tags": ["高蛋白","清淡"] }
  ]
}
```

---

## 14. 主动关怀模块 `/api/v1/care`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /care/rules | 获取关怀规则列表(管理用) |
| GET | /care/history | 关怀记录历史 |

主动关怀主要通过 WebSocket 推送，不由前端轮询。以下为推送格式示例，其中 `content` 由对应 Agent 即时生成，**不是固定文案**：
```json
// 服务端 → 客户端
{
  "type": "care_remind",
  "care_type": "rest_remind",
  "content": "（由对应 Agent 即时生成，示例：你已经专注学了一个半小时了，起来活动活动吧~）",
  "actions": [
    { "action_key": "take_break", "label": "休息10分钟" },
    { "action_key": "continue", "label": "继续学习" }
  ]
}
```

---

## 15. 状态分析与知识建议 `/api/v1/state`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /state/snapshot/latest | 获取最新状态快照 |
| GET | /state/snapshot/history | 状态快照历史 |
| GET | /state/advice/matched | 获取当前匹配的建议 |

---

## 16. 报告模块 `/api/v1/report`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /report/daily | 获取今日总结 |
| GET | /report/daily/{date} | 获取指定日期总结 |
| GET | /report/weekly | 获取本周周报 |
| GET | /report/weekly/{week_start} | 获取指定周周报 |
| POST | /report/daily/generate | 触发生成日总结 |
| POST | /report/weekly/generate | 触发生成周报 |

---

## 17. 截图与OCR模块 `/api/v1/ocr`

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /ocr/recognize | 纯OCR识别(不走问答) |
| POST | /ocr/upload | 上传图片获取URL |

---

## 18. 管理后台 `/api/v1/admin`

| 方法 | 路径 | 说明 |
|------|------|------|
| CRUD | /admin/question-sets | 题集管理 |
| CRUD | /admin/question-items | 题目管理 |
| CRUD | /admin/meal-menus | 菜单管理 |
| CRUD | /admin/advice-items | 知识建议条目管理 |
| CRUD | /admin/prompt-templates | Prompt模板管理 |
| CRUD | /admin/care-rules | 关怀规则管理 |
| GET | /admin/users | 用户列表 |
| GET | /admin/stats | 基础统计 |
