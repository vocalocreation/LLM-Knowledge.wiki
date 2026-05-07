Welcome to the LLM-Knowledge wiki!
## 这是一份我整理的关于LLM基础知识的存档
graph TD
    %% 样式定义
    classDef input fill:#e8f5e9,stroke:#4caf50,stroke-width:2px,color:#1b5e20
    classDef output fill:#f8fafc,stroke:#94a3b8,stroke-width:2px,color:#334155
    classDef agent fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,rx:22,ry:22,color:#1e40af
    classDef note fill:#fefce8,stroke:#facc15,stroke-width:1px,stroke-dasharray: 4 4,color:#854d0e
    classDef final fill:#f0fdf4,stroke:#22c55e,stroke-width:2px,color:#166534

    %% 节点定义
    Doc["📄 需求文档 (用户输入)"]:::input
    Analyze("🤖 Analyze Agent<br/>(Gemini / Claude)"):::agent
    
    TestDoc["📄 测试用例文档"]:::output
    DB["🗄️ 数据库结构"]:::output
    Note1["💡 注：可加入反思模块<br/>(确保需求理解正确)"]:::note
    
    Instructor("🤖 Instructor Agent"):::agent
    Note2["💡 注：完全由 Agent 决定测试步骤"]:::note
    
    Steps["📋 测试用例具体流程<br/>(Step by step)"]:::output
    
    Test("🤖 Test Agent<br/>(负责搭建 Test 环境)"):::agent
    Report["📊 测试报告"]:::output
    Revise("🤖 Revise Agent"):::agent
    
    Result["✅ 可用系统"]:::final

    %% 连线逻辑
    Doc --> Analyze
    Analyze --> TestDoc
    Analyze --> DB
    
    TestDoc -.-> Note1
    
    TestDoc --> Instructor
    DB --> Instructor
    Instructor -.-> Note2
    
    Instructor --> Steps
    Steps --> Test
    
    %% 测试与修复循环
    Test -->|执行测试并生成| Report
    Report -->|存在失败用例| Revise
    Revise -->|修改代码后返回测试| Test
    
    %% 最终输出
    Test ===>|直到测试用例 100% 通过| Result
