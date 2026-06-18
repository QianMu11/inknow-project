# 知墨 API 清单（桌宠需要对接的接口）

> 基础 URL：`http://localhost:8080`
> 认证方式：JWT Bearer Token + X-Tenant-ID 请求头

---

## 知识库管理

```
POST   /api/v1/knowledge-bases                    创建知识库
GET    /api/v1/knowledge-bases                     获取知识库列表
GET    /api/v1/knowledge-bases/:id                 获取知识库详情
PUT    /api/v1/knowledge-bases/:id                 更新知识库
DELETE /api/v1/knowledge-bases/:id                 删除知识库
```

## 文件上传（桌宠核心）

```
POST /api/v1/knowledge-bases/:id/knowledge/file   上传文件创建知识
    - 支持格式：PDF、DOCX、DOC、XLSX、XLS、PPTX、PPT、MD、TXT、CSV、JSON、XML、YAML、图片
    - FormData 上传，字段：file, tag_id（可选）
    - 后端异步处理：docreader 解析 → 切片 → 向量化
    - 支持重复检测

POST /api/v1/knowledge-bases/:id/knowledge/url     从 URL 创建知识
```

## AI 问答（桌宠核心）

```
POST /api/v1/knowledge-chat/:session_id            基于知识库问答（SSE 流式）
    - 请求体：{ query, knowledge_base_ids }
    - 响应：text/event-stream 流式返回

POST /api/v1/agent-chat/:session_id                Agent 智能问答（SSE 流式）
    - 支持工具调用

POST /api/v1/knowledge-search                      纯知识搜索（无 LLM）
    - 请求体：{ query, knowledge_base_ids }
```

## 会话管理

```
POST   /api/v1/sessions                            创建会话
GET    /api/v1/sessions/:id                         获取会话详情
GET    /api/v1/messages/:session_id/load            获取消息历史
```

## 认证

```
POST /api/v1/auth/register                         注册
    - 请求体：{ username, email, password }
POST /api/v1/auth/login                            登录
    - 响应：{ token, user }
```

---
