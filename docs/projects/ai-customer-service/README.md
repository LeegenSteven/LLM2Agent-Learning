# AI 客服助手 · 多 Agent 智能问诊系统

来源为广州小滴科技有限公司的飞书文档。 [查看原文](https://dqej47nflyz.feishu.cn/wiki/W87YwmTsSim3lxkxSXicRHcrnbp)

## **智能问诊客服系统 - 技术文档**

![配图 1](assets/image-01.png)

### **目录**

1. \[项目背景\]
2. \[整体架构\]
3. \[关键技术栈\]
4. \[多智能体工作流程\]
5. \[关键代码解析\]
6. \[记忆系统设计\]
7. \[数据库设计\]
8. \[会话隔离机制\]
9. \[部署与运行\]

---

### **项目背景**

#### **多Agent项目：智能问诊AI客服系统**

#### **项目简介**

智能问诊客服系统是一个基于 LangChain 1.0.3 + LangGraph 1.0.2 构建的多智能体问诊助手系统，通过自然语言交互实现导诊、咨询、诊断建议等功能。

#### **核心功能**

- ✅ **多智能体协作**：私人问诊顾问（supervisor）、体检员、药师四个智能体协同工作

- ✅ **长短期记忆**：基于 PostgreSQL 的双层记忆系统

- ✅ **文档管理**：PDF上传、智能提取信息

- ✅ **用户认证**：JWT Token 认证

- ✅ **会话管理**：多会话支持、历史记录查询

- ✅ **联网搜索**：集成 Tavily 搜索工具

- ✅ **LangSmith 追踪**：完整的可观测性支持

---

### **整体架构**

#### **系统分层架构**

```
┌─────────────────────────────────────────────────────────┐
│                    前端 (Vue 3)                         │
│              (聊天窗口、登录、文档上传)                   │
└─────────────────────────────┬───────────────────────────┘
                              │ HTTP + SSE
┌─────────────────────────────▼───────────────────────────┐
│                 FastAPI 后端层                          │
│  ┌─────────┐  ┌────────┐  ┌───────────┐  ┌──────────┐  │
│  │ Auth    │  │ Chat   │  │ Conv Mgmt │  │ Docs    │  │
│  │ Router  │  │ Router │  │ Router    │  │ Router   │  │
│  └─────────┘  └────────┘  └───────────┘  └──────────┘  │
└─────────────────────────────┬───────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────┐
│              LangGraph 多智能体层                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │        中心工作流                           │  │
│  │                  ┌─────┐                        │  │
│  │           ┌──────┤Super│───────┐               │  │
│  │           │      └─┬───┘       │               │  │
│  │           ▼        ▼          ▼               │  │
│  │       ┌────────┐ ┌──────┐ ┌────────┐          │  │
│  │       │Examiner│ │Doctor│ │Pharmacist│        │  │
│  │       └────────┘ └──────┘ └────────┘          │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────┬───────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────┐
│                    存储层                                │
│  ┌────────────┐ ┌───────────────────┐ ┌─────────────┐  │
│  │   MySQL    │ │     PostgreSQL    │ │   Uploads   │  │
│  │  (用户)    │ │ (3个独立数据库)   │ │   (PDF)     │  │
│  └────────────┘ └───────────────────┘ └─────────────┘  │
└─────────────────────────────────────────────────────────┘
```

**项目为练习Agent项目文档**

**[AI应用开发项目实战知识库-详解版](https://dqej47nflyz.feishu.cn/wiki/Y3HvwOEXRiV1jQklORicXxmJnLb)** **需要更适合 更详细 的适合写到简历的完整Agent项目 ，带完整简历写法，代码，流程讲解，面试问答，点击这个链接**

#### **数据库布局**

<table>
<tr><td rowspan="1" colspan="1">数据库</td><td rowspan="1" colspan="1">用途</td><td rowspan="1" colspan="1">核心表</td></tr>
</table>

| **MySQL (medical\_assistant)** | 用户认证 | users |

| **PostgreSQL (smart\_short)** | 短期记忆（LangGraph Checkpoint） | checkpoints（系统表） |

| **PostgreSQL (smart\_long)** | 长期记忆（用户数据） | stores（系统表） |

| **PostgreSQL (smart\_session)** | 会话管理 | conversations, medical\_documents |

<br>

---

### **关键技术栈**

#### **后端技术栈**

<table>
<tr><td rowspan="1" colspan="1">技术</td><td rowspan="1" colspan="1">版本</td><td rowspan="1" colspan="1">用途</td></tr>
<tr><td rowspan="1" colspan="1">FastAPI</td><td rowspan="1" colspan="1">0.135.3</td><td rowspan="1" colspan="1">Web 框架</td></tr>
<tr><td rowspan="1" colspan="1">Uvicorn</td><td rowspan="1" colspan="1">0.34.0</td><td rowspan="1" colspan="1">ASGI 服务器</td></tr>
<tr><td rowspan="1" colspan="1">LangChain</td><td rowspan="1" colspan="1">1.0.3</td><td rowspan="1" colspan="1">LLM 应用框架</td></tr>
<tr><td rowspan="1" colspan="1">LangChain Core</td><td rowspan="1" colspan="1">1.2.26</td><td rowspan="1" colspan="1">核心组件</td></tr>
<tr><td rowspan="1" colspan="1">LangChain OpenAI</td><td rowspan="1" colspan="1">1.1.12</td><td rowspan="1" colspan="1">OpenAI 兼容接口</td></tr>
<tr><td rowspan="1" colspan="1">LangGraph</td><td rowspan="1" colspan="1">1.0.2</td><td rowspan="1" colspan="1">Agent 工作流编排</td></tr>
<tr><td rowspan="1" colspan="1">LangGraph Checkpoint</td><td rowspan="1" colspan="1">3.0.1</td><td rowspan="1" colspan="1">检查点基础组件</td></tr>
<tr><td rowspan="1" colspan="1">LangGraph Checkpoint PostgreSQL</td><td rowspan="1" colspan="1">3.0.5</td><td rowspan="1" colspan="1">PostgreSQL 检查点实现</td></tr>
<tr><td rowspan="1" colspan="1">SQLAlchemy</td><td rowspan="1" colspan="1">2.0.36</td><td rowspan="1" colspan="1">ORM</td></tr>
<tr><td rowspan="1" colspan="1">PyMySQL</td><td rowspan="1" colspan="1">1.1.1</td><td rowspan="1" colspan="1">MySQL 驱动</td></tr>
<tr><td rowspan="1" colspan="1">Psycopg (Binary)</td><td rowspan="1" colspan="1">3.2.3</td><td rowspan="1" colspan="1">PostgreSQL 驱动</td></tr>
<tr><td rowspan="1" colspan="1">Psycopg Pool</td><td rowspan="1" colspan="1">3.2.4</td><td rowspan="1" colspan="1">PostgreSQL 连接池</td></tr>
<tr><td rowspan="1" colspan="1">PyPDF</td><td rowspan="1" colspan="1">5.1.0</td><td rowspan="1" colspan="1">PDF 文档处理</td></tr>
<tr><td rowspan="1" colspan="1">python-jose</td><td rowspan="1" colspan="1">3.3.0</td><td rowspan="1" colspan="1">JWT 认证</td></tr>
<tr><td rowspan="1" colspan="1">bcrypt</td><td rowspan="1" colspan="1">4.2.1</td><td rowspan="1" colspan="1">密码加密</td></tr>
<tr><td rowspan="1" colspan="1">python-dotenv</td><td rowspan="1" colspan="1">1.0.1</td><td rowspan="1" colspan="1">环境变量管理</td></tr>
<tr><td rowspan="1" colspan="1">Tavily Python</td><td rowspan="1" colspan="1">0.5.0</td><td rowspan="1" colspan="1">联网搜索 API</td></tr>
<tr><td rowspan="1" colspan="1">DashScope</td><td rowspan="1" colspan="1">1.22.0</td><td rowspan="1" colspan="1">阿里云百炼 LLM</td></tr>
</table>

---

### **多智能体工作流程**

#### **智能体角色分工**

<table>
<tr><td rowspan="1" colspan="1">角色</td><td rowspan="1" colspan="1">职责</td><td rowspan="1" colspan="1">工具</td></tr>
</table>

| **私人顾问 (Supervisor)** | 导诊、路由决策、闲聊、引导 | search\_web |

| **体检员 (Examiner)** | 收集基本信息、症状、病史、引导上传文档 | search\_web, save\_user\_info, save\_medical\_info |

| **主治医生 (Doctor)** | 诊断、制定治疗方案、开药建议 | search\_web, save\_medical\_info |

| **药师 (Pharmacist)** | 用药指导、药品咨询、副作用、替代方案 | search\_web, save\_medical\_info |

<br>

#### **工作流路由规则**

```
用户消息
    ↓
【Supervisor】←────────┐
    ↓                  │
【路由决策】            │
    ↓                  │
┌─────────────────────────────────────────┐
│ 决策分支                               │
├─────────────────────────────────────────┤
│ 1. 新用户/基本信息不全 → 体检员        │
│ 2. 有症状但信息不足 → 体检员            │
│ 3. 信息已收集完整 → 主治医生            │
│ 4. 药品相关问题 → 药师                  │
│ 5. 简单问候/不确定 → 顾问自己处理      │
│ 6. 子智能体处理完 → 顾问总结收尾        │
└─────────────────────────────────────────┘
    ↓
【子智能体执行】
    ↓
【结束】
```

---

### **关键代码解析**

#### **1. 状态定义 (\[agents/state.py\]**

```python
from typing import TypedDict, List, Optional, Annotated
from langgraph.graph.message import add_messages


class MedicalAgentState(TypedDict):
    """医疗智能体系统的共享状态"""
    
    # 消息列表（自动累积！核心设计）
    messages: Annotated[list, add_messages]
    
    # 用户 ID
    user_id: str
    
    # 会话线程 ID
    thread_id: str
    
    # 医疗文档列表
    medical_documents: List
    
    # 诊断结果（来自主治医生）
    diagnosis: Optional[str]
    
    # 处方信息（来自药师）
    prescription: Optional[str]
    
    # 下一步要执行的节点
    next: Optional[str]
```

**核心设计：**

- `Annotated[list, add_messages]`：这是 LangGraph 的核心机制，表示多个节点返回消息时，会自动追加而不是覆盖历史

#### **2. 主工作流图构建 (\[agents/multi\_agent.py\]**

<br>

```python
from langgraph.graph import StateGraph, END
from app.agents.state import MedicalAgentState
from app.agents.memory import (
    init_memory_system,
    get_short_term_memory,
    get_long_term_memory
)
from app.agents.supervisor import supervisor_node
from app.agents.medical_examiner import medical_examiner_node
from app.agents.attending_doctor import attending_doctor_node
from app.agents.pharmacist import pharmacist_node


def create_medical_agent_system():
    """创建医疗智能体系统（中心辐射式架构）"""
    
    # 初始化记忆系统
    init_memory_system()
    checkpointer = get_short_term_memory()  # PostgresSaver
    store = get_long_term_memory()          # PostgresStore
    
    # 构建图
    builder = StateGraph(MedicalAgentState)
    
    # 添加所有节点
    builder.add_node("supervisor", supervisor_node)
    builder.add_node("attending_doctor", attending_doctor_node)
    builder.add_node("medical_examiner", medical_examiner_node)
    builder.add_node("pharmacist", pharmacist_node)
    
    # 设置入口
    builder.set_entry_point("supervisor")
    
    # 添加条件路由（Supervisor 决策下一步）
    builder.add_conditional_edges(
        "supervisor",
        lambda state: state.get("next", "__end__"),
        {
            "attending_doctor": "attending_doctor",
            "medical_examiner": "medical_examiner",
            "pharmacist": "pharmacist",
            "__end__": END
        }
    )
    
    # 所有子节点处理完直接结束（一问一答模式）
    builder.add_edge("attending_doctor", END)
    builder.add_edge("medical_examiner", END)
    builder.add_edge("pharmacist", END)
    
    # 编译图（传入检查点和存储）
    graph = builder.compile(checkpointer=checkpointer, store=store)
    
    return graph
```

#### **3. Supervisor 路由节点 (\[agents/supervisor.py\]**

```python
def supervisor_node(state: MedicalAgentState):
    """私人医疗顾问 = 监督者 + 导诊"""
    
    # 1. 获取 LLM 和记忆
    model = get_model()
    messages = state["messages"]
    user_id = state["user_id"]
    store = get_long_term_memory()
    
    # 2. 获取用户长期记忆（个人信息、医疗历史）
    user_context = get_user_long_memory(user_id, store)
    
    # 3. 构建路由提示词
    memory_section = ""
    if user_context:
        memory_section = f"\n=== 用户历史信息 ===\n{user_context}\n=== 历史信息结束 ==="
    
    route_prompt = ROUTE_PROMPT.format(memory_section=memory_section)
    route_messages = [SystemMessage(content=route_prompt)] + messages
    
    # 4. LLM 路由决策
    route_response = model.invoke(route_messages)
    route_text = route_response.content.strip().lower()
    
    # 5. 解析路由结果
    valid_routes = ["medical_examiner", "attending_doctor", "pharmacist", "supervisor"]
    next_node = "supervisor"
    for r in valid_routes:
        if r in route_text:
            next_node = r
            break
    
    print(f"[路由决策] LLM决策结果: {route_text} -> {next_node}")
    
    # 6. 路由到其他智能体，或者自己处理
    if next_node != "supervisor":
        return {"next": next_node}
    
    # 7. 自己处理（问候、闲聊、导诊）
    agent = create_agent(
        model=model,
        tools=[search_web],
        system_prompt=SUPERVISOR_PROMPT.format(memory_section=memory_section)
    )
    
    config = {"configurable": {"user_id": user_id, "thread_id": state["thread_id"]}}
    response = agent.invoke({"messages": messages}, config=config)
    
    # 8. 添加角色前缀
    if response["messages"] and isinstance(response["messages"][-1], AIMessage):
        last_msg = response["messages"][-1]
        if not last_msg.content.startswith("【私人医疗顾问】"):
            last_msg.content = "【私人医疗顾问】\n" + last_msg.content
    
    return {
        "messages": response["messages"],
        "next": "__end__"
    }
```

#### **4. 记忆系统核心 (\[agents/memory.py\]**

```python
from psycopg_pool import ConnectionPool
from langgraph.checkpoint.postgres import PostgresSaver
from langgraph.store.postgres import PostgresStore
from app.config.settings import settings


# 全局变量 - 延迟初始化
short_term_pool = None
long_term_pool = None
short_term_memory = None  # PostgresSaver
long_term_memory = None   # PostgresStore


def init_memory_system():
    """初始化记忆系统（连接池模式）"""
    global short_term_pool, long_term_pool, short_term_memory, long_term_memory
    
    if short_term_memory is None:
        # 短记忆连接池（对话历史）
        short_term_pool = ConnectionPool(
            conninfo=settings.POSTGRES_SHORT_TERM_URL,
            min_size=2,
            max_size=10,
            kwargs={
                "autocommit": True,
                "prepare_threshold": 0,
                "keepalives": 1,
                "keepalives_idle": 30,
                "keepalives_interval": 10,
                "keepalives_count": 3
            }
        )
        short_term_memory = PostgresSaver(short_term_pool)
        short_term_memory.setup()
        
        # 长记忆连接池（用户信息）
        long_term_pool = ConnectionPool(
            conninfo=settings.POSTGRES_LONG_TERM_URL,
            min_size=2,
            max_size=10,
            kwargs={...}
        )
        long_term_memory = PostgresStore(long_term_pool)
        long_term_memory.setup()


def get_user_long_memory(user_id: str, store=None) -> str:
    """获取用户的长期记忆（个人信息、医疗历史等）"""
    if store is None:
        store = get_long_term_memory()
    
    user_info = []
    
    # 获取用户基本信息（按字段去重）
    preferences = store.search(("user_preferences", user_id))
    if preferences:
        pref_dict = {}
        for item in preferences:
            key_parts = item.key.split('|') if '|' in item.key else [item.key]
            item_id = key_parts[-1]
            pref_dict[item_id] = item.value
        
        pref_text = "\n".join([
            f"{value.get('key')}: {value.get('value')}"
            for value in pref_dict.values()
        ])
        user_info.append("【用户基本信息】\n" + pref_text)
    
    # 获取用户医疗历史（按类别分组）
    medical_history = store.search(("user_medical_history", user_id))
    if medical_history:
        medical_by_category = {}
        for item in medical_history:
            category = item.value.get("category", "unknown")
            content = item.value.get("content", "")
            if category not in medical_by_category:
                medical_by_category[category] = []
            medical_by_category[category].append(content)
        
        history_lines = []
        for category, contents in medical_by_category.items():
            if len(contents) == 1:
                history_lines.append(f"{category}: {contents[0]}")
            else:
                items_text = "\n".join([f"  {i+1}. {c}" for i, c in enumerate(contents)])
                history_lines.append(f"{category}:\n{items_text}")
        
        medical_text = "\n".join(history_lines)
        user_info.append("【医疗历史】\n" + medical_text)
    
    return "\n\n".join(user_info) if user_info else ""
```

**记忆命名空间设计：**

- `("user_preferences", user_id)`：用户基本信息（姓名、年龄、性别等）
- `("user_medical_history", user_id)`：医疗历史（过敏史、手术史、症状等）
- `("user_medical_records", user_id, type)`：医疗文档（诊断、处方等）

#### **5. 聊天 API (\[api/chat.py\]**

```python
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from app.database.postgres import get_postgres_db
from app.api.auth import get_current_user
from app.agents.multi_agent import create_medical_agent_system


@router.post("/send")
async def send_message(
    request: ChatRequest,
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_postgres_db)
):
    # 1. 更新会话信息
    conversation = db.query(Conversation).filter(
        Conversation.id == request.thread_id
    ).first()
    if conversation:
        conversation.last_message = request.message[:50] + ("..." if len(request.message) > 50 else "")
        conversation.last_active = datetime.now()
        db.commit()
    
    # 2. 创建智能体系统
    graph = create_medical_agent_system()
    
    # 3. 构建初始状态
    initial_state = {
        "messages": [HumanMessage(content=request.message)],
        "user_id": request.user_id,
        "thread_id": request.thread_id,
        "medical_documents": [],
        "next": None
    }
    
    # 4. 配置参数（Checkpoint 和 Store 配置）
    config = {
        "configurable": {
            "user_id": request.user_id,
            "thread_id": request.thread_id
        }
    }
    
    # 5. 调用智能体系统（短记忆自动保存到 PostgresSaver）
    result = graph.invoke(initial_state, config=config)
    
    # 6. 返回响应
    assistant_content = ""
    if result.get("messages"):
        assistant_content = result["messages"][-1].content
    
    return JSONResponse(
        content={
            "success": True,
            "message": assistant_content
        },
        status_code=200
    )
```

---

### **记忆系统设计**

#### **双层记忆架构**

<table>
<tr><td rowspan="1" colspan="1">层级</td><td rowspan="1" colspan="1">存储</td><td rowspan="1" colspan="1">技术实现</td><td rowspan="1" colspan="1">内容</td><td rowspan="1" colspan="1">生命周期</td></tr>
</table>

| **短期记忆** | PostgreSQL (smart\_short) | PostgresSaver | 对话历史、图状态 | 会话级（thread\_id） |

| **长期记忆** | PostgreSQL (smart\_long) | PostgresStore | 用户信息、医疗历史、偏好 | 用户级（永久） |

<br>

#### **连接池配置**

<br>

```python
ConnectionPool(
    conninfo=settings.POSTGRES_SHORT_TERM_URL,
    min_size=2,            # 最小连接数
    max_size=10,           # 最大连接数
    kwargs={
        "autocommit": True,  # 自动提交
        "prepare_threshold": 0,  # 禁用预编译（避免连接池缓存冲突）
        "keepalives": 1,      # 启用连接保活
        "keepalives_idle": 30,  # 空闲 30 秒后开始探测
        "keepalives_interval": 10,  # 每 10 秒探测一次
        "keepalives_count": 3    # 最多探测 3 次
    }
)
```

---

### **数据库设计**

<br>

#### **MySQL (medical\_assistant)**

<br>

##### **表：users**

<table>
<tr><td rowspan="1" colspan="1">字段</td><td rowspan="1" colspan="1">类型</td><td rowspan="1" colspan="1">说明</td></tr>
<tr><td rowspan="1" colspan="1">id</td><td rowspan="1" colspan="1">INT</td><td rowspan="1" colspan="1">主键</td></tr>
<tr><td rowspan="1" colspan="1">username</td><td rowspan="1" colspan="1">VARCHAR(64)</td><td rowspan="1" colspan="1">用户名（唯一）</td></tr>
<tr><td rowspan="1" colspan="1">password</td><td rowspan="1" colspan="1">VARCHAR(256)</td><td rowspan="1" colspan="1">密码（bcrypt 加密）</td></tr>
<tr><td rowspan="1" colspan="1">email</td><td rowspan="1" colspan="1">VARCHAR(256)</td><td rowspan="1" colspan="1">邮箱</td></tr>
<tr><td rowspan="1" colspan="1">created_at</td><td rowspan="1" colspan="1">TIMESTAMP</td><td rowspan="1" colspan="1">创建时间</td></tr>
</table>

<br>

#### **PostgreSQL (smart\_session)**

<br>

##### **表：conversations**

<table>
<tr><td rowspan="1" colspan="1">字段</td><td rowspan="1" colspan="1">类型</td><td rowspan="1" colspan="1">说明</td></tr>
<tr><td rowspan="1" colspan="1">id</td><td rowspan="1" colspan="1">VARCHAR(64)</td><td rowspan="1" colspan="1">会话 ID（主键）</td></tr>
<tr><td rowspan="1" colspan="1">user_id</td><td rowspan="1" colspan="1">VARCHAR(64)</td><td rowspan="1" colspan="1">用户 ID</td></tr>
<tr><td rowspan="1" colspan="1">title</td><td rowspan="1" colspan="1">VARCHAR(256)</td><td rowspan="1" colspan="1">会话标题</td></tr>
<tr><td rowspan="1" colspan="1">last_message</td><td rowspan="1" colspan="1">VARCHAR(512)</td><td rowspan="1" colspan="1">最后消息摘要</td></tr>
<tr><td rowspan="1" colspan="1">last_active</td><td rowspan="1" colspan="1">TIMESTAMP</td><td rowspan="1" colspan="1">最后活跃时间</td></tr>
<tr><td rowspan="1" colspan="1">created_at</td><td rowspan="1" colspan="1">TIMESTAMP</td><td rowspan="1" colspan="1">创建时间</td></tr>
</table>

<br>

##### **表：medical\_documents**

<table>
<tr><td rowspan="1" colspan="1">字段</td><td rowspan="1" colspan="1">类型</td><td rowspan="1" colspan="1">说明</td></tr>
<tr><td rowspan="1" colspan="1">id</td><td rowspan="1" colspan="1">VARCHAR(64)</td><td rowspan="1" colspan="1">文档 ID（主键）</td></tr>
<tr><td rowspan="1" colspan="1">user_id</td><td rowspan="1" colspan="1">VARCHAR(64)</td><td rowspan="1" colspan="1">用户 ID</td></tr>
<tr><td rowspan="1" colspan="1">filename</td><td rowspan="1" colspan="1">VARCHAR(256)</td><td rowspan="1" colspan="1">文件名</td></tr>
<tr><td rowspan="1" colspan="1">document_type</td><td rowspan="1" colspan="1">VARCHAR(64)</td><td rowspan="1" colspan="1">文档类型（病历本/体检报告等）</td></tr>
<tr><td rowspan="1" colspan="1">file_path</td><td rowspan="1" colspan="1">VARCHAR(512)</td><td rowspan="1" colspan="1">文件路径</td></tr>
<tr><td rowspan="1" colspan="1">upload_time</td><td rowspan="1" colspan="1">TIMESTAMP</td><td rowspan="1" colspan="1">上传时间</td></tr>
<tr><td rowspan="1" colspan="1">extracted_data</td><td rowspan="1" colspan="1">JSON</td><td rowspan="1" colspan="1">提取的结构化数据</td></tr>
</table>

---

### **会话隔离机制**

#### **三层隔离设计**

<table>
<tr><td rowspan="1" colspan="1">层级</td><td rowspan="1" colspan="1">字段</td><td rowspan="1" colspan="1">存储位置</td><td rowspan="1" colspan="1">用途</td></tr>
<tr><td rowspan="1" colspan="1">1</td><td rowspan="1" colspan="1">user_id</td><td rowspan="1" colspan="1">所有表</td><td rowspan="1" colspan="1">用户级隔离</td></tr>
<tr><td rowspan="1" colspan="1">2</td><td rowspan="1" colspan="1">thread_id</td><td rowspan="1" colspan="1">PostgresSaver Checkpoint</td><td rowspan="1" colspan="1">会话级隔离（对话历史）</td></tr>
<tr><td rowspan="1" colspan="1">3</td><td rowspan="1" colspan="1">namespace</td><td rowspan="1" colspan="1">PostgresStore</td><td rowspan="1" colspan="1">数据分类隔离</td></tr>
</table>

#### **LangGraph Checkpoint 工作原理**

```
用户发送消息
    ↓
graph.invoke(initial_state, config={"configurable": {"thread_id": "xxx"}})
    ↓
[1] 从 PostgresSaver 读取 thread_id 对应的 checkpoint（对话历史）
    ↓
[2] 执行工作流（修改状态）
    ↓
[3] 自动保存 checkpoint 回 PostgresSaver
    ↓
返回结果
```

---

**[AI应用开发项目实战知识库-详解版](https://dqej47nflyz.feishu.cn/wiki/Y3HvwOEXRiV1jQklORicXxmJnLb)** **更适合 更详细 的适合写到简历的完整Agent项目 ，带完整简历写法，代码，流程讲解，面试问答**

### **总结**

智能医疗客服系统是一个完整的生产级 LangGraph 应用，展示了：

1. ✅ **多智能体协作**：中心辐射式架构，职责清晰

2. ✅ **双层记忆系统**：PostgresSaver + PostgresStore

3. ✅ **会话管理**：多会话支持、历史记录、Checkpoint

4. ✅ **工具调用**：联网搜索、信息保存

5. ✅ **文档处理**：PDF上传、智能提取

6. ✅ **生产级连接池**：PostgreSQL 连接池配置

<br>

<br>
