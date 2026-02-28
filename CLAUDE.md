# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 基本原则

1. 所有回复使用中文
2. 保持一致的编码风格（文件名、变量命名、编码格式、注释风格）
3. 实现功能前充分理解需求和业务上下文，参考已有代码
4. 对不明确的要点，先搜索相关文档或要求澄清
5. 生成文件时验证项目路径，确保父目录存在
6. 超过200行的代码文件拆分为适当模块
7. 中文注释，注释密度至少30%
8. 不要直接运行程序，让用户自己运行（避免冲突）
9. 不创建测试脚本、markdown文档或与代码无关的文件
10. 能用现有工具类或库实现的功能就复用，不要重复封装

## 思维方法

### 五个为什么分析法
定位问题后，连续追问五个"为什么"直指问题本质根因。结合日志和工具进行逻辑推理，不要停留在表面现象。

### 任务拆分
- 将任务细化为子任务，列出任务清单
- 逐步完成每个子任务，全部完成后总结
- 不能偷懒跳过，不能未完成就声称完成

## 代码规范

### 命名规范
- 文件名/函数/变量：`snake_case`
- 类名：`PascalCase`
- 常量：`UPPER_SNAKE_CASE`
- 枚举：`{Domain}{Type}Enum`
- DTO：后缀 `DTO` 或 `ResultDTO`
- 模块名：简洁明了，反映功能职责

### Import规范
- 所有import必须在文件最顶部，禁止在方法内、类内、条件语句内import
- 禁止动态import
- 使用完整路径导入

### 同步编程强制要求
- 严禁使用 `async/await`、`asyncio.run()`
- 全层级同步：Router → Service → Repository → DAO
- 禁止混合同步和异步代码

## 架构规范（DDD分层）

### 分层结构
```
routers/              → API接口层（HTTP处理、参数验证、调用Service）
services/             → 应用服务层（业务逻辑编排、工作流调用）
persistence/
├── entities/         → 数据实体（数据库模型）
├── dao/              → 数据访问对象（纯CRUD，可选）
└── repositories/     → 数据仓储（数据组装、Model转换、缓存协调）
models/{domain}/
├── req/              → 请求模型
├── resp/             → 响应模型
└── repository_dto.py → Repository返回DTO
common/
├── exceptions/       → 统一异常处理
├── responses/        → 统一响应格式（BaseResponse）
└── constants/        → 错误码
enums/{domain}/       → 业务枚举
infrastructure/       → 基础设施层（Redis、MQ、OSS、HTTP客户端）
```

### 依赖规则
- ✅ 上层→下层：Service → Repository → DAO → DB
- ✅ 应用层→基础设施层
- ❌ 下层→上层（DAO不能调用Repository）
- ❌ 跨层调用（Service不能直接调用DAO，必须通过Repository）
- ❌ 循环依赖（A调用B时，B不能调用A）
- ❌ 基础设施层→应用层

### 调用链
```
简单场景：Router → Service → Repository → DB
复杂场景：Router → Service → Repository → DAO → DB
```

## API框架规范

1. Router只使用 GET 和 POST，禁止 PUT/DELETE
2. try/except 放到拦截器统一处理
3. 异常通过 biz 层封装抛出（BusinessException）
4. 所有返回通过 BaseResponse 统一封装
5. 请求/响应日志在拦截器层统一记录
6. 数据库操作统一使用ORM

## 数据建模规范

### Pydantic模型优先
- 禁止手动构建字典，所有数据结构使用Pydantic模型
- Repository返回DTO，不返回dict
- LangGraph @tool函数返回DTO

### 枚举管理状态
禁止硬编码魔法字符串，所有状态/类型用枚举管理：
```python
class TaskStatusEnum(Enum):
    PENDING = (0, "待执行", "pending")
    SUCCESS = (10, "成功", "success")

    def __init__(self, code: int, desc: str, value: str):
        self.code = code
        self.desc = desc
        self._value_ = value
```

### DTO规范
- Repository DTO定义在 `models/{domain}/repository_dto.py`
- Tool DTO定义在 `workflow/*/tools/dto.py`
- 使用Pydantic BaseModel，后缀 `DTO` 或 `ResultDTO`
- 在 `__init__.py` 中统一导出

## 设计原则

1. 单一职责原则：每个功能保持单一职责，复杂功能用设计模式拆分
2. 不写模拟代码：业务逻辑必须是实际的、符合业务场景的代码
3. 不遗漏逻辑：确保功能完整实现，不用注释或TODO替代未实现的逻辑
4. 防止内存泄漏：所有功能要考虑内存管理
5. 错误码封装：错误码、返回码、异常码、状态都需要单独封装，不用硬编码
6. LLM Schema等数据模型必须定义在models目录，不在Service层定义

## 错误处理规范

- 统一错误码系统，避免硬编码
- 中文错误描述
- 区分业务异常和系统异常
- 详细错误日志便于排查

## 日志规范

- 结构化日志记录
- 不带任何emoji表情
- 使用统一的logger工具
