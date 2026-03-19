# 任务：WebSocket 实时通信联调

## 模块定位
确保桌面端 WebSocket 客户端与后端 WebSocket 端点的完整联调，覆盖连接管理、消息收发、流式回复和主动推送全链路。

## 前置依赖
- 02_桌面端项目脚手架 (ws.ts)
- 04_智能体编排与路由 (api/v1/ws.py)
- 02_聊天模块 (useChatStore)

## 联调要点

### 1. 连接建立
- 桌面端登录成功后自动建立 WebSocket 连接
- 连接 URL: `ws://localhost:8000/ws?token=<jwt_token>`
- 后端校验 token，失败则关闭连接
- 连接成功后前端状态更新 wsConnected = true

### 2. 消息收发协议

#### 客户端 → 服务端
```json
{
  "type": "chat_message",
  "conversation_id": 1,
  "content": "帮我讲讲这道题",
  "images": ["http://localhost:8000/uploads/xxx.jpg"]
}
```

```json
{
  "type": "ping"
}
```

#### 服务端 → 客户端
```json
{ "type": "stream_chunk", "conversation_id": 1, "persona": "study", "content": "这道题" }
{ "type": "stream_chunk", "conversation_id": 1, "persona": "study", "content": "考查的是" }
{ "type": "stream_end", "conversation_id": 1, "persona": "study",
  "message": {
    "id": 123,
    "role": "assistant",
    "persona": "study",
    "agent_name": "tutor",
    "content_type": "text",
    "content": "这道题考查的是极限的基本公式……",
    "payload": { "cards": [] },
    "actions": [{"action_key": "add_wrong_book", "label": "加入错题本"}],
    "images": [],
    "is_proactive": false,
    "created_at": "2026-03-14T10:30:00Z"
  }
}
```

```json
{ "type": "care_remind", "conversation_id": 3, "persona": "life",
  "care_type": "rest_remind", "content": "学习90分钟了，休息一下～",
  "actions": [{"action_key": "take_break", "label": "休息10分钟"}]
}
```

```json
{ "type": "system_notify", "content": "今日计划已生成", "route": "/plan" }
```

```json
{ "type": "pong" }
```

### 3. 心跳保活
- 客户端每 30 秒发送 `{"type": "ping"}`
- 服务端回复 `{"type": "pong"}`
- 超过 90 秒无 pong 则客户端触发重连

### 4. 断线重连
- 指数退避: 2s → 4s → 8s → 16s → 32s
- 最多重连 5 次
- 若 access token 已过期或服务端返回鉴权失败，先调用 `/auth/refresh` 获取新 access token，再重连
- 重连成功后重新订阅消息

### 5. 流式回复处理
前端处理流程：
1. 发送消息后设置 `isStreaming = true`
2. 收到 `stream_chunk` 时追加到 `streamingContent`
3. 收到 `stream_end` 时：
   - 直接使用 `message` 字段中的完整 Message 对象
   - 添加至消息列表
   - 清空 `streamingContent`
   - 设置 `isStreaming = false`
   - 处理 `message.actions` 和 `message.payload.cards`

### 6. 主动消息处理
前端收到 `care_remind` 时：
1. 根据 `persona` 找到对应会话
2. 创建 Message 对象添加到该会话
3. 更新会话的 unread_count(如当前不在该会话)
4. 触发桌面通知 (通过 Electron IPC)

## 测试场景清单

- [ ] 登录后 WebSocket 自动连接
- [ ] 发送文本消息并接收流式回复
- [ ] 流式回复中断后正常处理
- [ ] 切换会话后消息归属正确
- [ ] 收到主动关怀消息并显示
- [ ] 心跳保活正常
- [ ] 手动断网后自动重连
- [ ] token 过期后重新连接

## 验收标准
1. WebSocket 连接稳定
2. 消息收发格式与协议一致
3. 流式回复体验流畅
4. 主动消息正确归入会话
5. 断线重连生效
