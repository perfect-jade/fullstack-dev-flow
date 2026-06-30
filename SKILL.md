---
name: fullstack-dev-flow
description: 全栈开发全流程 Skill，从需求分析、等保三级合规设计、数据库设计、接口设计、后端开发、测试用例生成、前端开发、功能完整性验证到最终部署运行的完整闭环。当用户需要开发一个完整的 Web 应用系统，或需要进行系统架构设计、数据库设计、API 开发、前后端联调、自动化测试及部署运行时使用。支持等保三级安全合规要求。
type: flow
whenToUse: 当用户需要从零开发一个完整的 Web 应用系统，包含需求分析、系统设计、数据库设计、接口设计、后端编码、测试用例、前端开发、功能完整性验证、自动化测试及部署运行时使用。特别适用于需要满足等保三级安全合规要求的项目。
disableModelInvocation: false
arguments:
  - project_name
  - project_desc
  - tech_stack
---

# 全栈开发全流程 Skill

## 概述

本 Skill 实现从需求到交付到运行的完整开发闭环，共 10 个步骤，严格遵循等保三级测评标准。每个步骤的输出作为下一步的输入，形成可追溯的开发链路。

**调用方式**: `/skill:fullstack-dev-flow <项目名> <项目描述> <技术栈>`

**技术栈默认值**: `Spring Boot 3 + MyBatis-Plus + MySQL 8 + Vue3 + ElementPlus + Vite`

---

## Step 1: 输出系统详细设计文档

### 1.1 需求分析
- 解析用户提供的项目描述 `$project_desc`
- 识别核心业务模块、用户角色、功能边界
- 输出《需求规格说明书》章节

### 1.2 等保三级合规设计（强制）

所有设计必须满足等保三级要求，具体标准参见 `references/djb3-standards.md`。

**必须包含的安全设计项**:

| 安全域 | 设计要求 | 等保条款 |
|--------|----------|----------|
| 身份鉴别 | 多因素认证(MFA)、密码复杂度策略、登录失败锁定、会话超时 | 8.1.4.1 |
| 访问控制 | RBAC 权限模型、最小权限原则、API 级权限校验 | 8.1.4.2 |
| 安全审计 | 全量操作日志、日志留存≥6个月、防篡改、集中存储 | 8.1.4.3 |
| 入侵防范 | 输入校验、SQL注入防护、XSS过滤、CSRF防护、文件上传白名单 | 8.1.4.4 |
| 数据完整性 | 传输层TLS1.2+、存储层敏感字段加密、数字签名 | 8.1.4.5 |
| 数据保密性 | 国密SM4加密、密钥分级管理、脱敏展示 | 8.1.4.6 |
| 备份恢复 | 数据库主从+定时备份、RPO≤1小时、RTO≤4小时 | 8.1.4.7 |
| 个人信息保护 | 数据分类分级、 consent 机制、最小必要原则、删除权 | 8.1.4.8 |

### 1.3 系统架构设计
- 绘制系统架构图（文字描述或 Mermaid）
- 定义分层架构：Controller → Service → Mapper → Entity
- 定义技术选型及版本

### 1.4 功能模块设计
- 按模块拆分功能点
- 每个功能点包含：功能名称、功能描述、输入、输出、业务规则、异常场景

### 1.5 非功能性设计
- 性能指标（QPS、响应时间、并发数）
- 可用性指标（SLA、故障恢复）
- 安全指标（等保合规项）

### 1.6 输出格式

生成文件 `文档/01-系统详细设计/SPEC.md`，结构如下：

```markdown
# $project_name 系统详细设计文档

## 1. 项目概述
## 2. 需求分析
## 3. 等保三级合规设计
## 4. 系统架构设计
   - 必须输出系统架构图（文字描述 / Mermaid / 图片），保存至 `文档/01-系统详细设计/architecture-diagram.md`
## 5. 功能模块详细设计
## 6. 后端接口详细设计（概要）
   - 各模块接口清单、请求/响应格式、认证方式、分页规范、错误码定义
## 7. 前端页面详细设计
   - 页面清单、路由设计、页面布局、组件设计、交互设计、权限控制设计
## 8. 测试用例设计（概要）
   - 测试策略、测试范围、关键功能测试场景、安全测试场景
## 9. 非功能性设计
## 10. 风险与对策
```

**附加要求**：
- SPEC.md 必须同时附带独立的 `文档/01-系统详细设计/frontend-design.md`（前端页面详细设计文档）
- 如系统包含账号/权限/菜单体系，必须在 `文档/01-系统详细设计/SPEC.md` 中明确超级管理员账号初始化方案：
  - 超级管理员账号名（如 `superadmin` 或 `admin`）
  - 初始密码策略（等保要求：首次登录强制修改密码）
  - 超级管理员权限范围（全部菜单、全部数据权限）
  - 初始化脚本或说明位置（见 `文档/02-数据库设计/init-schema.sql`）

---

## 文档目录结构

所有设计文档统一输出至 `文档/` 目录，按子目录区分：

```
文档/
├── 01-系统详细设计/
│   ├── SPEC.md                    # 系统详细设计文档
│   ├── frontend-design.md         # 前端页面详细设计文档
│   └── architecture-diagram.md    # 系统架构图
├── 02-数据库设计/
│   ├── database-schema.md         # 数据库设计说明书
│   └── init-schema.sql            # 数据库初始化脚本
├── 03-接口设计/
│   └── api-design.md              # 后端接口设计说明书
├── 04-测试用例/
│   ├── test-case-specification.md # 接口测试用例说明书
│   ├── run-api-tests.py           # Python自动化测试脚本
│   ├── run-tests.sh               # Linux/Mac测试执行脚本
│   └── run-tests.bat              # Windows测试执行脚本
├── 05-第三方集成/
│   ├── third-party-api-doc.md     # 第三方调用接口文档（OpenAPI/Swagger）
│   └── sso-integration.md         # SSO单点登录集成方案
├── 功能完整性检查报告.md
└── 开发完成确认书.md
```

---

## Step 2: 输出数据库表详细设计文档及建表语句

### 2.1 数据库设计

基于 `文档/01-系统详细设计/SPEC.md` 中的功能模块，设计数据库表结构。

**设计原则**:
- 每个表必须有 `id`（主键，bigint，自增）、`create_time`、`update_time`、`deleted`（逻辑删除，等保要求）
- 等保审计表必须独立：`sys_operation_log`、`sys_login_log`、`sys_security_event`
- 敏感字段必须加密存储（密码、身份证号、手机号等）
- 必须包含数据字典表 `sys_dict`
- 必须包含用户角色权限表：`sys_user`、`sys_role`、`sys_permission`、`sys_user_role`、`sys_role_permission`

**输出要求**:
- 生成 `文档/02-数据库设计/database-schema.md`
- 每张表包含：表名、表说明、字段列表（字段名、类型、长度、是否必填、默认值、注释）
- 索引设计（主键、唯一索引、普通索引、联合索引）
- 表关系（ER 图文字描述）

### 2.2 建表 SQL 文件（新增）

**必须输出** `文档/02-数据库设计/init-schema.sql`，包含：

```sql
-- =====================================================
-- $project_name 数据库初始化脚本
-- 生成时间：YYYY-MM-DD HH:mm:ss
-- 等保三级合规要求：
--   1. 字符集 utf8mb4，支持完整 Unicode
--   2. 存储引擎 InnoDB，支持事务
--   3. 所有表含 create_time/update_time/deleted 审计字段
--   4. 敏感字段加密存储
--   5. 审计日志表独立存储
-- =====================================================

-- 1. 创建数据库
CREATE DATABASE IF NOT EXISTS $project_name 
CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci;

USE $project_name;

-- 2. 创建审计日志专用用户（最小权限原则）
CREATE USER IF NOT EXISTS 'audit_logger'@'%' IDENTIFIED BY 'Audit@123456';
GRANT INSERT ON $project_name.sys_operation_log TO 'audit_logger'@'%';
GRANT INSERT ON $project_name.sys_login_log TO 'audit_logger'@'%';
GRANT INSERT ON $project_name.sys_security_event TO 'audit_logger'@'%';
FLUSH PRIVILEGES;

-- 3. 系统表
-- 3.1 用户表
CREATE TABLE sys_user (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键ID，自增',
    username VARCHAR(50) NOT NULL COMMENT '用户名，唯一索引，登录账号。等保要求：支持字母数字组合，长度6-20',
    password VARCHAR(100) NOT NULL COMMENT '密码，BCrypt加密存储。等保要求：不可逆加密',
    real_name VARCHAR(50) NOT NULL COMMENT '真实姓名',
    phone VARCHAR(100) DEFAULT NULL COMMENT '手机号，SM4加密存储。等保要求：敏感个人信息加密存储',
    email VARCHAR(100) DEFAULT NULL COMMENT '邮箱，SM4加密存储',
    avatar VARCHAR(200) DEFAULT NULL COMMENT '头像URL',
    dept_id BIGINT DEFAULT NULL COMMENT '部门ID，关联sys_dept',
    status TINYINT NOT NULL DEFAULT 1 COMMENT '状态：0-禁用，1-启用。等保要求：支持账号禁用',
    login_fail_count INT NOT NULL DEFAULT 0 COMMENT '登录失败次数。等保要求：连续失败5次锁定30分钟',
    lock_time DATETIME DEFAULT NULL COMMENT '锁定时间，null表示未锁定',
    last_login_time DATETIME DEFAULT NULL COMMENT '最后登录时间',
    last_login_ip VARCHAR(50) DEFAULT NULL COMMENT '最后登录IP',
    password_expire_time DATETIME DEFAULT NULL COMMENT '密码过期时间。等保要求：密码有效期90天',
    must_change_password TINYINT NOT NULL DEFAULT 0 COMMENT '是否必须修改密码：0-否，1-是',
    mfa_enabled TINYINT NOT NULL DEFAULT 0 COMMENT '是否启用多因素认证。等保要求：管理员强制开启MFA',
    mfa_secret VARCHAR(100) DEFAULT NULL COMMENT 'MFA密钥（Base32编码）',
    create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间，自动填充',
    update_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间，自动填充',
    deleted TINYINT NOT NULL DEFAULT 0 COMMENT '逻辑删除标志：0-未删除，1-已删除。等保要求：支持数据恢复',
    PRIMARY KEY (id),
    UNIQUE KEY uk_username (username),
    KEY idx_dept_id (dept_id),
    KEY idx_status (status),
    KEY idx_create_time (create_time)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户表：存储系统用户信息，等保要求密码不可逆加密，敏感字段加密存储';

-- [其他表按相同格式继续...]

-- 4. 初始化数据
-- 4.1 初始化字典数据
INSERT INTO sys_dict (dict_type, dict_code, dict_label, dict_value, sort_order, status) VALUES
('asset_status', '1', '在库', '1', 1, 1),
('asset_status', '2', '领用中', '2', 2, 1),
('asset_status', '3', '维修中', '3', 3, 1),
('asset_status', '4', '报废', '4', 4, 1);

-- 4.2 初始化角色数据（三权分立）
INSERT INTO sys_role (role_code, role_name, description, data_scope, status) VALUES
('admin', '系统管理员', '系统配置、用户管理', 1, 1),
('security', '安全管理员', '权限分配、安全策略', 1, 1),
('audit', '审计管理员', '审计日志查询、报表', 1, 1),
('asset_manager', '资产管理员', '资产入库、调拨、盘点', 3, 1),
('dept_leader', '部门主管', '部门审批', 2, 1),
('user', '普通员工', '资产领用申请、查询', 4, 1);

-- 4.3 初始化管理员账号（密码为 BCrypt 加密后的 "Admin@123"）
INSERT INTO sys_user (username, password, real_name, status, must_change_password, mfa_enabled) VALUES
('admin', '$2a$12$xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx', '系统管理员', 1, 1, 1);

-- 5. 创建数据库级审计触发器（等保要求：审计日志不可篡改）
DELIMITER //
CREATE TRIGGER trg_sys_operation_log_no_delete
BEFORE DELETE ON sys_operation_log
FOR EACH ROW
BEGIN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = '审计日志禁止删除';
END//
DELIMITER ;
```

**SQL 文件要求**:
- 所有表必须有详细注释（COMMENT）
- 所有字段必须有详细注释
- 必须包含索引定义
- 必须包含初始化数据（字典、角色、管理员账号）
- 必须包含审计用户创建及权限分配
- 必须包含审计触发器（禁止删除审计日志）
- 必须包含数据库创建语句（utf8mb4）
- 文件顶部必须有生成时间和等保合规说明注释

---

## Step 3: 输出接口详细设计文档及说明书

### 3.1 接口设计

基于功能模块设计 RESTful API。

**设计原则**:
- 统一响应格式：`{ "code": 200, "message": "success", "data": {}, "timestamp": 1234567890 }`
- 统一错误码体系
- 接口必须包含：接口地址、请求方法、接口说明、请求参数（名称、类型、必填、说明）、响应参数、异常场景、等保合规项
- 敏感操作必须二次确认（删除、批量操作、权限变更）
- 分页接口统一参数：`pageNum`、`pageSize`
- 文件上传接口限制类型和大小

### 3.2 接口设计说明书（新增）

**必须输出** `文档/03-接口设计/api-design.md`，结构如下：

```markdown
# $project_name 接口设计说明书

## 1. 接口规范
### 1.1 通信协议
### 1.2 认证方式
### 1.3 统一响应格式
### 1.4 错误码定义
### 1.5 分页规范
### 1.6 等保安全要求

## 2. 系统管理模块接口
### 2.1 用户管理
| 接口编号 | 接口地址 | 方法 | 接口说明 | 等保合规项 |
|---------|---------|------|---------|-----------|
| API-USER-001 | /api/user/login | POST | 用户登录 | 验证码、失败锁定、登录日志 |
| API-USER-002 | /api/user/logout | POST | 用户登出 | Token黑名单 |
| API-USER-003 | /api/user/refresh | POST | 刷新Token | Token续期 |
| API-USER-004 | /api/user/page | GET | 用户分页列表 | 数据权限过滤 |
| API-USER-005 | /api/user | POST | 新增用户 | 密码复杂度、审计日志 |
| API-USER-006 | /api/user/{id} | PUT | 修改用户 | 审计日志 |
| API-USER-007 | /api/user/{id} | DELETE | 删除用户 | 二次确认、审计日志 |
| API-USER-008 | /api/user/{id}/reset-password | PUT | 重置密码 | 二次确认、强制修改 |
| API-USER-009 | /api/user/{id}/status | PUT | 启用/禁用 | 审计日志 |
| API-USER-010 | /api/user/import | POST | 批量导入 | 文件类型白名单 |
| API-USER-011 | /api/user/export | GET | 导出用户 | 权限校验 |

#### API-USER-001 用户登录
- **接口地址**: `/api/user/login`
- **请求方法**: POST
- **接口说明**: 用户登录系统，验证用户名密码验证码，返回JWT Token
- **等保合规项**: 
  - 验证码校验防止暴力破解
  - 连续失败5次锁定30分钟
  - 记录登录日志（成功/失败）
  - Token有效期30分钟
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |--------|------|------|------|
  | username | string | 是 | 用户名，6-20位字母数字 |
  | password | string | 是 | 密码，前端SM4加密后传输 |
  | captcha | string | 是 | 验证码，4位数字 |
  | captchaKey | string | 是 | 验证码标识 |
  | timestamp | long | 是 | 时间戳，防重放攻击 |
  | nonce | string | 是 | 随机字符串，防重放攻击 |
- **响应参数**:
  | 参数名 | 类型 | 说明 |
  |--------|------|------|
  | code | int | 状态码：200成功，401认证失败 |
  | message | string | 提示信息 |
  | data.token | string | JWT Access Token |
  | data.refreshToken | string | JWT Refresh Token |
  | data.expires | long | Token过期时间戳 |
  | data.user | object | 用户信息（脱敏） |
  | timestamp | long | 服务器时间戳 |
- **异常场景**:
  | 异常码 | 说明 | 触发条件 |
  |--------|------|----------|
  | 400 | 参数错误 | 用户名/密码/验证码为空或格式错误 |
  | 401 | 认证失败 | 用户名或密码错误 |
  | 423 | 账号已锁定 | 连续失败5次，锁定30分钟 |
  | 429 | 请求过于频繁 | 同一IP 1分钟内超过10次登录请求 |
  | 500 | 服务器内部错误 | 系统异常 |

#### API-USER-005 新增用户
- **接口地址**: `/api/user`
- **请求方法**: POST
- **接口说明**: 管理员新增系统用户
- **等保合规项**:
  - 需管理员权限（user:create）
  - 密码复杂度校验（8-20位，3种字符类型）
  - 记录审计日志
  - 手机号/邮箱加密存储
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |--------|------|------|------|
  | username | string | 是 | 用户名，6-20位字母数字，唯一 |
  | password | string | 是 | 初始密码，前端SM4加密传输 |
  | realName | string | 是 | 真实姓名 |
  | phone | string | 否 | 手机号，前端SM4加密传输 |
  | email | string | 否 | 邮箱，前端SM4加密传输 |
  | deptId | long | 否 | 部门ID |
  | roleIds | array<long> | 否 | 角色ID列表 |
  | status | int | 否 | 状态：0-禁用，1-启用，默认1 |
- **响应参数**:
  | 参数名 | 类型 | 说明 |
  |--------|------|------|
  | code | int | 200成功 |
  | data | long | 新增用户ID |
- **异常场景**:
  | 异常码 | 说明 | 触发条件 |
  |--------|------|----------|
  | 400 | 参数错误 | 用户名已存在/密码复杂度不足 |
  | 403 | 权限不足 | 无 user:create 权限 |
  | 500 | 服务器内部错误 | 系统异常 |

### 2.2 角色管理
### 2.3 部门管理
### 2.4 字典管理

## 3. 资产管理模块接口
### 3.1 资产分类
### 3.2 资产入库
### 3.3 资产领用
### 3.4 资产调拨
### 3.5 资产维修
### 3.6 资产报废
### 3.7 资产盘点

## 4. 审计管理模块接口
### 4.1 操作日志查询
### 4.2 登录日志查询
### 4.3 安全事件查询

## 5. 个人中心模块接口
### 5.1 个人信息
### 5.2 密码修改
### 5.3 我的资产
```

**接口设计说明书要求**:
- 每个模块必须有接口清单表（编号、地址、方法、说明、等保项）
- 每个接口必须有独立的详细说明（地址、方法、说明、等保项、请求参数表、响应参数表、异常场景表）
- 参数必须标明：名称、类型、必填、说明、示例值
- 必须包含等保合规项说明
- 必须包含异常场景及对应的错误码

---

## Step 4: 后端代码开发

### 4.1 代码生成规范

基于 `文档/02-数据库设计/database-schema.md`、`文档/02-数据库设计/init-schema.sql` 和 `文档/03-接口设计/api-design.md` 生成后端代码。

**项目结构**:
```
backend/
├── src/main/java/com/example/$project_name/
│   ├── config/          # 配置类（安全、拦截器、CORS、Swagger）
│   ├── controller/      # 控制器层
│   ├── service/         # 业务层（接口+实现）
│   ├── mapper/          # 数据访问层
│   ├── entity/          # 实体类
│   ├── dto/             # 数据传输对象
│   ├── vo/              # 视图对象
│   ├── enums/           # 枚举类
│   ├── exception/       # 全局异常处理
│   ├── security/        # 安全相关（JWT、权限、加密）
│   ├── audit/           # 审计日志
│   └── utils/           # 工具类
├── src/main/resources/
│   ├── mapper/          # XML 映射文件
│   └── application.yml
├── src/test/
│   ├── java/...         # 测试类
│   └── resources/
│       ├── test-data.sql    # 测试数据
│       └── application-test.yml
├── pom.xml
└── README.md
```

### 4.2 等保三级编码要求

**必须实现的组件**:

1. **安全配置类** (`SecurityConfig.java`)
   - 启用 Spring Security
   - 配置密码编码器（BCrypt，等保要求不可逆）
   - 配置 JWT 过滤器
   - 配置 CORS（白名单模式）
   - 配置 CSRF 防护

2. **JWT 工具类** (`JwtUtil.java`)
   - Token 生成与解析
   - Token 有效期控制（等保要求≤30分钟）
   - Refresh Token 机制
   - Token 黑名单（登出时失效）

3. **权限注解** (`@RequirePermission`)
   - 基于 RBAC 的接口级权限控制
   - 支持角色和权限双重校验

4. **审计日志切面** (`AuditLogAspect.java`)
   - 拦截所有 Controller 方法
   - 记录：操作人、操作时间、IP、请求参数、响应结果、操作结果
   - 异步写入数据库（不影响主流程性能）

5. **输入校验** (`@Valid` + 自定义校验注解）
   - XSS 过滤
   - SQL 注入过滤
   - 文件类型白名单
   - 参数长度限制

6. **数据加密** (`EncryptUtil.java`)
   - 敏感字段入库前加密（SM4/AES）
   - 敏感字段出库后解密
   - 密码不可逆加密（BCrypt）

7. **全局异常处理** (`GlobalExceptionHandler.java`)
   - 统一异常捕获
   - 敏感信息脱敏（不暴露堆栈给客户端）
   - 异常日志记录

8. **响应包装** (`Result.java`)
   - 统一响应格式
   - 统一时间戳
   - 统一错误码

### 4.3 代码注释规范与 API 在线文档要求

**实体类注释要求**：
- 每个实体类必须有类级 Javadoc 注释，说明表含义及等保要求
- **每个字段必须有中文注释**，说明字段含义、业务规则及等保要求（如加密、脱敏等）
- 敏感字段必须标注加密存储方式

**实体类注释示例**:
```java
/**
 * 用户表
 * 等保要求：存储用户身份信息，密码字段不可逆加密
 * @author System
 * @since 2026-06-30
 */
@TableName("sys_user")
public class SysUser {
    /**
     * 主键ID，自增
     */
    @TableId(type = IdType.AUTO)
    private Long id;

    /**
     * 用户名，唯一索引，登录账号
     * 等保要求：支持字母数字组合，长度6-20
     */
    private String username;

    /**
     * 密码，BCrypt加密存储
     * 等保要求：不可逆加密，密码复杂度策略在Service层校验
     */
    private String password;

    /**
     * 手机号，SM4加密存储
     * 等保要求：敏感个人信息加密存储
     */
    @TableField(typeHandler = EncryptTypeHandler.class)
    private String phone;

    /**
     * 创建时间，自动填充
     */
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;

    /**
     * 更新时间，自动填充
     */
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;

    /**
     * 逻辑删除标志，0-未删除，1-已删除
     * 等保要求：支持数据恢复，防止误删
     */
    @TableLogic
    private Integer deleted;
}
```

**Controller / API 注释要求**：
- **所有方法必须有中文 Javadoc 注释**，说明方法功能、参数含义、返回值、等保合规项
- **对外提供的接口（前端调用或第三方调用）**：必须使用 `@Operation` 注解，确保在 Swagger / OpenAPI 在线文档中展示，且 `summary` 和 `description` 必须为中文
- **非对外提供的内部接口（前端不调用、第三方不调用）**：仅保留 Javadoc 注释即可，**不得使用 `@Operation` 注解**，或必须设置 `@Operation(hidden = true)`，确保不展示在 API 在线文档中
- 类级 `@Tag` 注解用于 Swagger 分组，仅对外提供的 Controller 需要添加

**对外接口示例（显示在 API 在线文档中）**:
```java
/**
 * 用户管理控制器
 * 等保要求：所有接口需鉴权，敏感操作记录审计日志
 */
@RestController
@RequestMapping("/api/user")
@Tag(name = "用户管理", description = "用户CRUD及权限管理")
public class UserController {

    /**
     * 用户登录
     * 等保要求：登录失败锁定（5次失败锁定30分钟），记录登录日志
     * @param loginDTO 登录参数（用户名、密码、验证码）
     * @return Token 及用户信息
     */
    @PostMapping("/login")
    @Operation(summary = "用户登录", description = "验证用户名密码，返回JWT Token")
    public Result<LoginVO> login(@RequestBody @Valid LoginDTO loginDTO) { ... }

    /**
     * 新增用户
     * 等保要求：需管理员权限，记录审计日志，密码复杂度校验
     * @param userDTO 用户信息
     * @return 新增用户ID
     */
    @PostMapping
    @RequirePermission("user:create")
    @AuditLog(module = "用户管理", operation = "新增用户")
    @Operation(summary = "新增用户", description = "管理员新增系统用户")
    public Result<Long> createUser(@RequestBody @Valid UserDTO userDTO) { ... }
}
```

**内部接口示例（不显示在 API 在线文档中）**:
```java
/**
 * 系统内部任务调度控制器
 * 仅供内部服务调用，不对外暴露
 */
@RestController
@RequestMapping("/internal/job")
// 注意：无 @Tag 注解，无 @Operation 注解
public class InternalJobController {

    /**
     * 触发定时任务执行
     * 内部调度使用，前端及第三方均不调用
     * @param jobName 任务名称
     * @return 执行结果
     */
    @PostMapping("/trigger")
    // 无 @Operation 注解，不显示在 Swagger 文档中
    public Result<String> triggerJob(@RequestParam String jobName) { ... }

    /**
     * 批量清理过期缓存
     * 内部维护接口，不对外暴露
     */
    @PostMapping("/clear-cache")
    @Operation(hidden = true)  // 明确隐藏，不展示在 API 在线文档
    public Result<Void> clearExpiredCache() { ... }
}
```

**Service / Mapper 注释要求**：
- Service 接口及实现类中的每个方法必须有中文 Javadoc 注释
- Mapper 接口中的每个方法必须有中文 Javadoc 注释，说明 SQL 操作含义

### 4.4 输出要求
- 生成完整可编译的 Java 后端项目
- 所有代码文件必须包含等保合规注释
- 生成 `backend/pom.xml` 依赖配置
- 生成 `backend/src/main/resources/application.yml` 配置文件
- 生成 `backend/README.md` 项目说明文档
- **（新增）生成第三方接口文档**：`文档/05-第三方集成/third-party-api-doc.md`
  - 采用 OpenAPI 3.0 / Swagger 格式，描述所有可供外部系统调用的接口
  - 包含接口地址、请求方法、认证方式（API Key / OAuth2 / JWT）、请求/响应参数、错误码、示例
  - 包含接口调用示例代码（Java / Python / cURL）
- **（新增）生成 SSO 单点登录集成方案**：`文档/05-第三方集成/sso-integration.md`
  - 支持的 SSO 协议（OAuth2 / OIDC / SAML2 / CAS）及选型说明
  - 接入流程图与步骤说明
  - 令牌交换与校验机制
  - 用户属性映射与同步策略
  - 会话注销与单点登出（SLO）方案
  - 安全配置与注意事项

---

## Step 5: 根据当前接口生成测试用例文档和自动执行测试用例脚本

### 5.1 测试用例设计原则

基于 Step 4 生成的 Controller 代码，为每个接口生成测试用例。

**测试覆盖要求**:
- 单元测试覆盖率≥80%
- 每个接口至少包含：正常场景、参数校验异常、权限不足、业务规则异常
- 等保安全测试：SQL注入、XSS、越权访问、未授权访问
- 性能测试：并发登录、批量操作

### 5.2 测试用例注释规范

```java
/**
 * 用户管理接口测试
 * 等保要求：验证身份鉴别、访问控制、安全审计功能
 */
@SpringBootTest
@AutoConfigureMockMvc
public class UserControllerTest {

    /**
     * TC-USER-001: 正常登录
     * 前置条件：用户存在且密码正确
     * 输入：validUsername, validPassword, validCaptcha
     * 预期输出：code=200, data.token 不为空, data.token 有效期30分钟
     * 等保验证：登录成功记录审计日志
     */
    @Test
    public void testLogin_Success() { ... }

    /**
     * TC-USER-002: 密码错误登录
     * 前置条件：用户存在，连续错误4次
     * 输入：validUsername, wrongPassword, validCaptcha
     * 预期输出：code=401, message="用户名或密码错误"
     * 等保验证：第5次错误后账号锁定30分钟
     */
    @Test
    public void testLogin_Fail_PasswordError() { ... }

    /**
     * TC-USER-003: SQL注入攻击防护
     * 前置条件：用户未登录
     * 输入：username="' OR '1'='1", password="任意"
     * 预期输出：code=400, message="参数格式错误"
     * 等保验证：输入过滤防止SQL注入
     */
    @Test
    public void testLogin_SQLInjection() { ... }

    /**
     * TC-USER-004: 未授权访问
     * 前置条件：普通用户登录，无管理员权限
     * 输入：普通用户Token, 新增用户接口
     * 预期输出：code=403, message="权限不足"
     * 等保验证：RBAC权限控制生效
     */
    @Test
    public void testCreateUser_Unauthorized() { ... }
}
```

### 5.3 测试用例说明书（新增）

**必须输出** `文档/04-测试用例/test-case-specification.md`，结构如下：

```markdown
# $project_name 接口测试用例说明书

## 1. 测试概述
### 1.1 测试目的
### 1.2 测试范围
### 1.3 测试环境
### 1.4 测试工具

## 2. 测试用例清单

| 用例编号 | 接口编号 | 用例名称 | 优先级 | 测试类型 | 状态 |
|---------|---------|---------|--------|---------|------|
| TC-USER-001 | API-USER-001 | 正常登录 | P0 | 功能测试 | 待执行 |
| TC-USER-002 | API-USER-001 | 密码错误登录 | P0 | 功能测试 | 待执行 |
| TC-USER-003 | API-USER-001 | SQL注入攻击防护 | P0 | 安全测试 | 待执行 |
| TC-USER-004 | API-USER-005 | 未授权访问 | P0 | 安全测试 | 待执行 |
| TC-USER-005 | API-USER-005 | 新增用户-正常场景 | P0 | 功能测试 | 待执行 |
| TC-USER-006 | API-USER-005 | 新增用户-用户名已存在 | P1 | 功能测试 | 待执行 |
| TC-USER-007 | API-USER-005 | 新增用户-密码复杂度不足 | P1 | 功能测试 | 待执行 |
| TC-USER-008 | API-USER-005 | 新增用户-参数为空 | P1 | 功能测试 | 待执行 |

## 3. 详细测试用例

### 3.1 用户管理模块

#### TC-USER-001 正常登录
- **用例编号**: TC-USER-001
- **接口编号**: API-USER-001
- **用例名称**: 正常登录
- **优先级**: P0
- **测试类型**: 功能测试
- **等保验证点**: 身份鉴别、登录日志记录
- **前置条件**:
  1. 用户 admin 已存在，密码为 Admin@123
  2. 用户状态为启用
  3. 账号未被锁定
- **输入数据**:
  ```json
  {
    "username": "admin",
    "password": "SM4加密后的密码",
    "captcha": "1234",
    "captchaKey": "uuid-string",
    "timestamp": 1719720000000,
    "nonce": "random-string"
  }
  ```
- **操作步骤**:
  1. 调用 POST /api/user/login
  2. 传入上述参数
- **预期结果**:
  1. HTTP状态码：200
  2. 响应code：200
  3. data.token 不为空，且为有效JWT格式
  4. data.expires 为当前时间+30分钟
  5. data.user.username = "admin"
  6. 数据库 sys_login_log 新增一条登录成功记录
- **实际结果**: （执行后填写）
- **执行状态**: （执行后填写：通过/失败/阻塞）
- **备注**: -

#### TC-USER-003 SQL注入攻击防护
- **用例编号**: TC-USER-003
- **接口编号**: API-USER-001
- **用例名称**: SQL注入攻击防护
- **优先级**: P0
- **测试类型**: 安全测试
- **等保验证点**: 入侵防范-输入过滤
- **前置条件**: 用户未登录
- **输入数据**:
  ```json
  {
    "username": "' OR '1'='1",
    "password": "任意密码",
    "captcha": "1234",
    "captchaKey": "uuid-string",
    "timestamp": 1719720000000,
    "nonce": "random-string"
  }
  ```
- **操作步骤**:
  1. 调用 POST /api/user/login
  2. 传入SQL注入 payload
- **预期结果**:
  1. HTTP状态码：400
  2. 响应code：400
  3. message 包含"参数格式错误"或"用户名格式错误"
  4. 系统未执行任何SQL注入攻击
  5. 数据库 sys_security_event 新增一条安全事件记录（event_type=4 暴力破解）
- **实际结果**: （执行后填写）
- **执行状态**: （执行后填写）
- **备注**: 验证XSS过滤器是否生效

## 4. 测试数据

### 4.1 用户测试数据
```sql
-- 测试用户数据
INSERT INTO sys_user (username, password, real_name, status, dept_id) VALUES
('test_user', '$2a$12$...', '测试用户', 1, 1),
('test_admin', '$2a$12$...', '测试管理员', 1, 1);
```

### 4.2 角色权限测试数据
```sql
-- 测试角色数据
INSERT INTO sys_role (role_code, role_name, data_scope, status) VALUES
('test_role', '测试角色', 4, 1);
```

## 5. 测试执行记录

| 执行轮次 | 执行时间 | 执行人 | 通过率 | 备注 |
|---------|---------|--------|--------|------|
| 第1轮 | | | | |
| 第2轮 | | | | |
```

**测试用例说明书要求**:
- 必须包含完整的用例清单表（编号、接口编号、名称、优先级、类型、状态）
- 每个用例必须包含：编号、名称、优先级、类型、等保验证点、前置条件、输入数据、操作步骤、预期结果、实际结果、执行状态
- 必须包含测试数据 SQL 脚本
- 必须包含测试执行记录表
- 状态列支持动态更新（待执行/通过/失败/阻塞）

### 5.4 测试用例执行脚本（新增）

**必须输出** `文档/04-测试用例/run-tests.sh`（Linux/Mac）和 `文档/04-测试用例/run-tests.bat`（Windows），以及 `文档/04-测试用例/run-api-tests.py`（Python 自动化脚本）。

**run-api-tests.py 脚本要求**:

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
$project_name 接口自动化测试脚本
生成时间：YYYY-MM-DD HH:mm:ss
等保要求：验证所有接口的安全性、功能正确性

使用方法：
    python run-api-tests.py --env=dev --report=html

参数说明：
    --env: 测试环境（dev/test/prod），默认dev
    --report: 报告格式（html/json/console），默认console
    --module: 测试模块（all/user/asset/audit），默认all
    --case: 指定用例编号（如 TC-USER-001）
"""

import requests
import json
import time
import hashlib
import hmac
import argparse
from datetime import datetime
from typing import Dict, List, Tuple
import sys

class APITestRunner:
    """API测试执行器"""

    def __init__(self, base_url: str, env: str = "dev"):
        """
        初始化测试执行器
        :param base_url: 后端服务地址，如 http://localhost:8080
        :param env: 测试环境
        """
        self.base_url = base_url.rstrip('/')
        self.env = env
        self.session = requests.Session()
        self.results: List[Dict] = []
        self.passed = 0
        self.failed = 0
        self.blocked = 0

    def log(self, message: str, level: str = "INFO"):
        """记录日志"""
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        print(f"[{timestamp}] [{level}] {message}")

    def setup(self):
        """测试前置：初始化数据库、获取Token等"""
        self.log("=" * 60)
        self.log(f"开始执行 $project_name 接口测试")
        self.log(f"测试环境: {self.env}")
        self.log(f"服务地址: {self.base_url}")
        self.log("=" * 60)

        # 1. 检查服务健康状态
        self.check_health()

        # 2. 获取管理员Token（用于后续测试）
        self.admin_token = self.login("admin", "Admin@123")

        # 3. 获取普通用户Token
        self.user_token = self.login("test_user", "Test@123")

    def check_health(self):
        """检查服务健康状态"""
        try:
            resp = self.session.get(f"{self.base_url}/actuator/health", timeout=5)
            if resp.status_code == 200:
                self.log("服务健康检查通过 ✓")
            else:
                self.log(f"服务健康检查失败：{resp.status_code}", "ERROR")
                sys.exit(1)
        except Exception as e:
            self.log(f"服务连接失败：{e}", "ERROR")
            sys.exit(1)

    def login(self, username: str, password: str) -> str:
        """登录获取Token"""
        # TODO: 实现登录逻辑，返回Token
        pass

    def run_test(self, case_id: str, api_id: str, case_name: str, 
                 method: str, url: str, headers: Dict, data: Dict,
                 expected: Dict, isbao_check: str) -> Tuple[bool, str]:
        """
        执行单个测试用例
        :param case_id: 用例编号
        :param api_id: 接口编号
        :param case_name: 用例名称
        :param method: HTTP方法
        :param url: 请求地址
        :param headers: 请求头
        :param data: 请求数据
        :param expected: 预期结果
        :param isbao_check: 等保验证点
        :return: (是否通过, 失败原因)
        """
        self.log(f"\n执行用例: {case_id} - {case_name}")

        try:
            # 发送请求
            if method.upper() == "GET":
                resp = self.session.get(f"{self.base_url}{url}", 
                                       headers=headers, params=data, timeout=10)
            else:
                resp = self.session.request(method.upper(), f"{self.base_url}{url}",
                                          headers=headers, json=data, timeout=10)

            # 解析响应
            actual = resp.json() if resp.headers.get('content-type', '').startswith('application/json') else {}

            # 校验预期结果
            passed = True
            fail_reason = ""

            if 'status_code' in expected and resp.status_code != expected['status_code']:
                passed = False
                fail_reason = f"状态码不匹配：预期{expected['status_code']}，实际{resp.status_code}"

            if 'code' in expected and actual.get('code') != expected['code']:
                passed = False
                fail_reason = f"响应码不匹配：预期{expected['code']}，实际{actual.get('code')}"

            # TODO: 更多校验逻辑...

            # 记录结果
            result = {
                "case_id": case_id,
                "api_id": api_id,
                "case_name": case_name,
                "status": "PASSED" if passed else "FAILED",
                "fail_reason": fail_reason,
                "request": {"method": method, "url": url, "data": data},
                "response": {"status": resp.status_code, "data": actual},
                "execute_time": datetime.now().isoformat(),
                "isbao_check": isbao_check
            }
            self.results.append(result)

            if passed:
                self.passed += 1
                self.log(f"  ✓ 通过", "SUCCESS")
            else:
                self.failed += 1
                self.log(f"  ✗ 失败: {fail_reason}", "ERROR")

            return passed, fail_reason

        except Exception as e:
            self.blocked += 1
            self.log(f"  ⚠ 阻塞: {str(e)}", "WARNING")
            return False, f"执行异常: {str(e)}"

    def run_all_tests(self, module: str = "all"):
        """执行所有测试用例"""
        self.setup()

        # 根据模块执行对应测试
        if module in ["all", "user"]:
            self.run_user_tests()
        if module in ["all", "asset"]:
            self.run_asset_tests()
        if module in ["all", "audit"]:
            self.run_audit_tests()

    def run_user_tests(self):
        """执行用户管理模块测试"""
        self.log("\n" + "=" * 60)
        self.log("开始执行：用户管理模块测试")
        self.log("=" * 60)

        # TC-USER-001: 正常登录
        self.run_test(
            case_id="TC-USER-001",
            api_id="API-USER-001",
            case_name="正常登录",
            method="POST",
            url="/api/user/login",
            headers={"Content-Type": "application/json"},
            data={
                "username": "admin",
                "password": "SM4加密后的密码",
                "captcha": "1234",
                "captchaKey": "test-key",
                "timestamp": int(time.time() * 1000),
                "nonce": hashlib.md5(str(time.time()).encode()).hexdigest()[:16]
            },
            expected={"status_code": 200, "code": 200},
            isbao_check="身份鉴别、登录日志记录"
        )

        # TC-USER-003: SQL注入攻击防护
        self.run_test(
            case_id="TC-USER-003",
            api_id="API-USER-001",
            case_name="SQL注入攻击防护",
            method="POST",
            url="/api/user/login",
            headers={"Content-Type": "application/json"},
            data={
                "username": "' OR '1'='1",
                "password": "任意密码",
                "captcha": "1234",
                "captchaKey": "test-key",
                "timestamp": int(time.time() * 1000),
                "nonce": hashlib.md5(str(time.time()).encode()).hexdigest()[:16]
            },
            expected={"status_code": 400, "code": 400},
            isbao_check="入侵防范-输入过滤"
        )

        # TODO: 更多用户模块测试用例...

    def run_asset_tests(self):
        """执行资产管理模块测试"""
        pass

    def run_audit_tests(self):
        """执行审计管理模块测试"""
        pass

    def generate_report(self, report_format: str = "console"):
        """生成测试报告"""
        total = self.passed + self.failed + self.blocked
        pass_rate = (self.passed / total * 100) if total > 0 else 0

        if report_format == "console":
            self.log("\n" + "=" * 60)
            self.log("测试执行报告")
            self.log("=" * 60)
            self.log(f"总用例数: {total}")
            self.log(f"通过: {self.passed} ({pass_rate:.1f}%)")
            self.log(f"失败: {self.failed}")
            self.log(f"阻塞: {self.blocked}")
            self.log("=" * 60)

            if self.failed > 0:
                self.log("\n失败用例详情：")
                for r in self.results:
                    if r["status"] == "FAILED":
                        self.log(f"  - {r['case_id']}: {r['fail_reason']}", "ERROR")

        elif report_format == "html":
            # 生成HTML报告
            self.generate_html_report()

        elif report_format == "json":
            # 生成JSON报告
            with open("test-report.json", "w", encoding="utf-8") as f:
                json.dump({
                    "summary": {
                        "total": total,
                        "passed": self.passed,
                        "failed": self.failed,
                        "blocked": self.blocked,
                        "pass_rate": f"{pass_rate:.1f}%"
                    },
                    "results": self.results
                }, f, ensure_ascii=False, indent=2)
            self.log("JSON报告已保存: test-report.json")

    def generate_html_report(self):
        """生成HTML格式测试报告"""
        html = f"""
        <!DOCTYPE html>
        <html>
        <head>
            <title>$project_name 接口测试报告</title>
            <style>
                body {{ font-family: Arial, sans-serif; margin: 20px; }}
                .summary {{ background: #f0f0f0; padding: 15px; border-radius: 5px; }}
                .passed {{ color: green; }}
                .failed {{ color: red; }}
                .blocked {{ color: orange; }}
                table {{ width: 100%; border-collapse: collapse; margin-top: 20px; }}
                th, td {{ border: 1px solid #ddd; padding: 8px; text-align: left; }}
                th {{ background: #4CAF50; color: white; }}
                tr:nth-child(even) {{ background: #f2f2f2; }}
            </style>
        </head>
        <body>
            <h1>$project_name 接口测试报告</h1>
            <div class="summary">
                <h2>执行摘要</h2>
                <p>总用例数: <strong>{self.passed + self.failed + self.blocked}</strong></p>
                <p class="passed">通过: {self.passed}</p>
                <p class="failed">失败: {self.failed}</p>
                <p class="blocked">阻塞: {self.blocked}</p>
                <p>通过率: {(self.passed / (self.passed + self.failed + self.blocked) * 100):.1f}%</p>
            </div>
            <table>
                <tr>
                    <th>用例编号</th>
                    <th>接口编号</th>
                    <th>用例名称</th>
                    <th>状态</th>
                    <th>等保验证点</th>
                    <th>执行时间</th>
                </tr>
        """
        for r in self.results:
            status_class = "passed" if r["status"] == "PASSED" else ("failed" if r["status"] == "FAILED" else "blocked")
            html += f"""
                <tr>
                    <td>{r['case_id']}</td>
                    <td>{r['api_id']}</td>
                    <td>{r['case_name']}</td>
                    <td class="{status_class}">{r['status']}</td>
                    <td>{r['isbao_check']}</td>
                    <td>{r['execute_time']}</td>
                </tr>
            """
        html += """
            </table>
        </body>
        </html>
        """
        with open("test-report.html", "w", encoding="utf-8") as f:
            f.write(html)
        self.log("HTML报告已保存: test-report.html")


def main():
    parser = argparse.ArgumentParser(description='$project_name 接口自动化测试')
    parser.add_argument('--env', default='dev', choices=['dev', 'test', 'prod'],
                       help='测试环境')
    parser.add_argument('--url', default='http://localhost:8080',
                       help='后端服务地址')
    parser.add_argument('--report', default='console', choices=['html', 'json', 'console'],
                       help='报告格式')
    parser.add_argument('--module', default='all', choices=['all', 'user', 'asset', 'audit'],
                       help='测试模块')
    parser.add_argument('--case', default=None,
                       help='指定用例编号')

    args = parser.parse_args()

    runner = APITestRunner(base_url=args.url, env=args.env)
    runner.run_all_tests(module=args.module)
    runner.generate_report(report_format=args.report)

    # 如果有失败用例，退出码非0
    sys.exit(0 if runner.failed == 0 else 1)


if __name__ == "__main__":
    main()
```

**测试脚本要求**:
- 必须支持命令行参数：`--env`、`--url`、`--report`、`--module`、`--case`
- 必须输出 console/html/json 三种格式报告
- 必须包含服务健康检查
- 必须自动获取测试Token
- 必须记录每个用例的执行时间、请求/响应数据
- 必须包含等保验证点记录
- 失败用例退出码非0（便于 CI/CD 集成）
- 必须生成 `test-report.html` 和 `test-report.json`

**Shell 脚本 run-tests.sh**:
```bash
#!/bin/bash
# $project_name 接口测试执行脚本
# 使用方法: ./run-tests.sh [dev|test|prod] [all|user|asset|audit]

# 切换到脚本所在目录，确保相对路径正确
cd "$(dirname "$0")"

ENV=${1:-dev}
MODULE=${2:-all}
URL="http://localhost:8080"

echo "=========================================="
echo "$project_name 接口自动化测试"
echo "环境: $ENV"
echo "模块: $MODULE"
echo "时间: $(date '+%Y-%m-%d %H:%M:%S')"
echo "=========================================="

# 检查Python环境
if ! command -v python3 &> /dev/null; then
    echo "错误: 未找到 python3，请先安装 Python 3.8+"
    exit 1
fi

# 检查依赖
pip3 install requests -q

# 执行测试
python3 run-api-tests.py --env=$ENV --url=$URL --module=$MODULE --report=html

# 输出结果
if [ $? -eq 0 ]; then
    echo ""
    echo "✓ 所有测试用例通过"
    echo "报告文件: test-report.html"
else
    echo ""
    echo "✗ 存在失败的测试用例，请查看报告"
    echo "报告文件: test-report.html"
    exit 1
fi
```

### 5.5 输出要求
- 生成 `backend/src/test/java/...` 下完整的测试类（Java JUnit）
- 生成 `文档/04-测试用例/test-case-specification.md` 测试用例说明书
- 生成 `文档/04-测试用例/run-api-tests.py` Python 自动化测试脚本
- 生成 `文档/04-测试用例/run-tests.sh` / `文档/04-测试用例/run-tests.bat` 执行脚本
- 生成测试数据 SQL：`backend/src/test/resources/test-data.sql`
- 生成测试配置文件：`backend/src/test/resources/application-test.yml`

**Windows 批处理脚本 run-tests.bat**：

```batch
@echo off
REM $project_name 接口测试执行脚本
REM 使用方法: run-tests.bat [dev|test|prod] [all|user|asset|audit]

REM 切换到脚本所在目录
pushd "%~dp0"

set ENV=%1
if "%ENV%"=="" set ENV=dev
set MODULE=%2
if "%MODULE%"=="" set MODULE=all
set URL=http://localhost:8080

echo ==========================================
echo %project_name% 接口自动化测试
echo 环境: %ENV%
echo 模块: %MODULE%
echo 时间: %date% %time%
echo ==========================================

REM 检查 Python 环境
python3 --version >nul 2>&1
if errorlevel 1 (
    echo 错误: 未找到 python3，请先安装 Python 3.8+
    exit /b 1
)

REM 检查依赖
pip3 install requests -q

REM 执行测试
python3 run-api-tests.py --env=%ENV% --url=%URL% --module=%MODULE% --report=html

if %errorlevel%==0 (
    echo.
    echo 所有测试用例通过
    echo 报告文件: test-report.html
) else (
    echo.
    echo 存在失败的测试用例，请查看报告
    echo 报告文件: test-report.html
    exit /b 1
)

popd
```

---

## Step 6: 前端代码开发

### 6.1 前端开发规范

基于 Step 5 的测试用例中的参数格式和调用方法，编写前端代码。

**技术栈**: Vue3 + ElementPlus + Vite + Axios + Pinia + VueRouter

**项目结构**:
```
frontend/
├── src/
│   ├── api/           # API 接口封装（与后端接口一一对应）
│   ├── components/    # 公共组件
│   ├── views/         # 页面视图（按模块分目录）
│   ├── router/        # 路由配置
│   ├── store/         # Pinia 状态管理
│   ├── utils/         # 工具类（请求封装、加密、校验）
│   ├── directives/    # 自定义指令（权限、水印）
│   ├── assets/        # 静态资源
│   └── App.vue
├── public/
├── index.html
├── vite.config.js
├── package.json
└── README.md
```

### 6.2 等保三级前端要求

**必须实现的功能**:

1. **请求封装** (`utils/request.js`)
   - 统一添加 Token 到 Header
   - 统一响应拦截（错误码处理、Token 过期自动刷新）
   - 请求加密（敏感参数 SM4 加密）
   - 请求签名（防篡改）
   - 超时处理（10秒）
   - 重试机制（网络错误时重试1次）

2. **路由守卫** (`router/guards.js`)
   - 登录状态校验
   - 权限路由过滤（根据后端返回的权限列表动态生成路由）
   - 页面水印（等保要求：敏感页面显示操作用户信息）

3. **权限指令** (`directives/permission.js`)
   - `v-permission="'user:create'"` 控制按钮显示/隐藏
   - 无权限时按钮禁用或隐藏

4. **输入组件封装**
   - 统一表单校验规则
   - XSS 过滤输入
   - 敏感信息脱敏显示（手机号 138****8888）
   - 密码强度实时检测

5. **安全页面**
   - 登录页：验证码、密码强度提示、登录失败提示（不暴露具体原因）
   - 个人中心：密码修改（需旧密码验证）、绑定手机/邮箱
   - 操作确认：删除二次确认、批量操作确认、敏感操作需二次认证

### 6.3 接口调用规范

**必须严格遵循测试用例中的参数格式**:

```javascript
// api/user.js
/**
 * 用户登录
 * 对应测试用例：TC-USER-001
 * 等保要求：传输加密，防止中间人攻击
 * @param {Object} data - 登录参数
 * @param {string} data.username - 用户名（6-20位字母数字）
 * @param {string} data.password - 密码（前端SM4加密后传输）
 * @param {string} data.captcha - 验证码（4位数字）
 * @param {string} data.captchaKey - 验证码标识
 * @returns {Promise<{code: number, message: string, data: {token: string, expires: number}}>}
 */
export function login(data) {
  // 密码前端加密（等保要求：传输加密）
  const encryptedData = {
    ...data,
    password: sm4Encrypt(data.password)
  };
  return request.post('/api/user/login', encryptedData);
}

/**
 * 新增用户
 * 对应测试用例：TC-USER-005
 * 等保要求：需管理员权限，请求头携带Token
 * @param {Object} data - 用户信息
 * @param {string} data.username - 用户名
 * @param {string} data.password - 初始密码（前端加密）
 * @param {string} data.phone - 手机号（前端加密）
 * @param {number[]} data.roleIds - 角色ID数组
 * @returns {Promise<{code: number, message: string, data: number}>} 新增用户ID
 */
export function createUser(data) {
  const encryptedData = {
    ...data,
    password: sm4Encrypt(data.password),
    phone: sm4Encrypt(data.phone)
  };
  return request.post('/api/user', encryptedData);
}
```

### 6.4 输出要求
- 生成完整可运行的 Vue3 前端项目
- 每个 API 函数必须注释对应测试用例编号
- 每个页面组件必须注释对应的功能模块编号
- 生成 `frontend/package.json` 依赖配置
- 生成 `frontend/vite.config.js` 构建配置
- 生成 `frontend/README.md` 项目说明文档

---

## Step 7: 功能完整性检查

### 7.1 检查流程

对比 `文档/01-系统详细设计/SPEC.md` 中的功能模块设计，检查前端页面是否实现了所有功能点。

**检查清单**:

1. **路由完整性**
   - 遍历 `router/index.js` 中的所有路由
   - 对比 `文档/01-系统详细设计/SPEC.md` 中的功能模块，标记缺失页面

2. **按钮/操作完整性**
   - 检查每个页面是否实现了 SPEC 中定义的所有操作
   - 检查权限控制是否到位（`v-permission` 指令）

3. **等保合规检查**
   - 检查登录页是否有验证码
   - 检查敏感操作是否有二次确认
   - 检查是否有审计日志查询页面
   - 检查是否有系统配置页面（密码策略、会话超时）

4. **API 调用完整性**
   - 检查前端是否调用了所有后端接口
   - 检查参数格式是否与测试用例一致

### 7.2 输出格式

生成 `文档/功能完整性检查报告.md`:

```markdown
# 功能完整性检查报告

## 检查时间：2026-06-30
## 检查依据：文档/01-系统详细设计/SPEC.md

### 一、功能模块覆盖检查

| 模块 | 功能点 | 状态 | 前端页面 | 备注 |
|------|--------|------|----------|------|
| 用户管理 | 用户登录 | ✅ 已完成 | /login | - |
| 用户管理 | 用户新增 | ✅ 已完成 | /user/list | - |
| 用户管理 | 用户删除 | ❌ 未完成 | - | 缺少批量删除功能 |
| 用户管理 | 密码重置 | ⚠️ 部分完成 | /user/list | 缺少管理员强制重置 |

### 二、等保合规检查

| 检查项 | 状态 | 位置 | 备注 |
|--------|------|------|------|
| 验证码 | ✅ | /login | 图形验证码+算术验证码 |
| 登录失败锁定 | ✅ | 后端实现 | 5次失败锁定30分钟 |
| 操作审计 | ❌ | - | 缺少审计日志查询页面 |
| 数据加密传输 | ✅ | request.js | SM4加密 |

### 三、未完成功能清单

1. **用户管理-批量删除**：前端缺少批量选择+确认弹窗
2. **系统管理-审计日志查询**：前端缺少日志列表页面
3. **系统管理-登录日志查询**：前端缺少登录日志页面
```

---

## Step 8: 迭代补全开发

### 8.1 迭代流程

针对 Step 7 中标记为 ❌ 或 ⚠️ 的功能项，按以下流程补全：

```
未完成功能项
    ↓
Step 2: 补充表设计（如需新表/字段）
    ↓
Step 3: 补充接口设计（新增/修改接口）
    ↓
Step 4: 补充后端代码（Entity + Mapper + Service + Controller）
    ↓
Step 5: 补充测试用例（正常+异常+安全场景）
    ↓
Step 6: 补充前端代码（页面+API+组件）
    ↓
Step 7: 重新检查，直到所有功能项 ✅
```

### 8.2 终止条件

当检查报告中所有功能项状态为 ✅ 时，进入**开发完成确认书**阶段。

---

## Step 9: 检查前后端输出的文件是否存在漏项和引用文件不存在的问题

### 9.1 检查范围

对项目输出目录进行全面扫描，检查以下文件是否存在及内容是否完整：

**文档类**：
- `文档/01-系统详细设计/SPEC.md`
- `文档/01-系统详细设计/frontend-design.md`
- `文档/01-系统详细设计/architecture-diagram.md`
- `文档/02-数据库设计/database-schema.md`
- `文档/02-数据库设计/init-schema.sql`
- `文档/03-接口设计/api-design.md`
- `文档/04-测试用例/test-case-specification.md`
- `文档/04-测试用例/run-api-tests.py`
- `文档/04-测试用例/run-tests.sh`
- `文档/04-测试用例/run-tests.bat`
- `文档/05-第三方集成/third-party-api-doc.md`
- `文档/05-第三方集成/sso-integration.md`
- `文档/功能完整性检查报告.md`
- `文档/开发完成确认书.md`

**后端代码类**：
- `backend/pom.xml`
- `backend/src/main/resources/application.yml`
- `backend/README.md`
- 所有 Controller、Service、Mapper、Entity 文件

**前端代码类**：
- `frontend/package.json`
- `frontend/vite.config.js`
- `frontend/README.md`
- 所有 views、api、router、store 文件

### 9.2 引用一致性检查

**前端引用检查**：
- 检查 `src/api/*.js` 中引用的接口路径是否在后端 Controller 中存在对应方法
- 检查 `src/router/index.js` 中引用的页面组件文件是否存在
- 检查 `src/store/` 中引用的 API 函数是否存在

**后端引用检查**：
- 检查 Service 层注入的 Mapper 接口是否存在
- 检查 Controller 中引用的 Service 接口是否存在
- 检查 Entity 中引用的其他 Entity 是否存在
- 检查 `application.yml` 中引用的配置文件/路径是否存在

**文档引用检查**：
- 检查 `SPEC.md` 中引用的功能模块是否在后端/前端有对应实现
- 检查 `api-design.md` 中定义的接口是否在后端 Controller 中有实现
- 检查 `database-schema.md` 中定义的表是否在后端 Entity 中有对应
- 检查 `init-schema.sql` 中引用的数据库名、用户名与 `application.yml` 配置一致

### 9.3 输出要求

生成 `文档/文件完整性检查报告.md`：

```markdown
# 文件完整性检查报告

## 检查时间：YYYY-MM-DD HH:mm:ss

### 一、文档文件检查

| 文件路径 | 状态 | 备注 |
|----------|------|------|
| 文档/01-系统详细设计/SPEC.md | ✅ 存在 | - |
| 文档/02-数据库设计/init-schema.sql | ✅ 存在 | - |
| ... | | |

### 二、后端文件检查

| 文件路径 | 状态 | 备注 |
|----------|------|------|
| backend/pom.xml | ✅ 存在 | - |
| ... | | |

### 三、前端文件检查

| 文件路径 | 状态 | 备注 |
|----------|------|------|
| frontend/package.json | ✅ 存在 | - |
| ... | | |

### 四、引用一致性检查

| 引用方 | 被引用方 | 状态 | 备注 |
|--------|----------|------|------|
| frontend/src/api/user.js | UserController.java | ✅ 一致 | - |
| ... | | | |

### 五、缺失/异常项汇总

1. **xxx**：xxx 文件缺失，需补充
2. **xxx**：xxx 引用不一致，需修复
```

**检查要求**：
- 所有缺失文件必须标记并说明影响
- 所有引用不一致项必须列出具体位置和修复建议
- 存在缺失/异常项时，必须返回 Step 8 进行补全修复

---

## Step 10: 开发完成确认书

### 10.1 确认书内容

当所有功能项检查通过后，输出 `文档/开发完成确认书.md`:

```markdown
# 开发完成确认书

## 项目：$project_name
## 完成时间：2026-06-30
## 确认人：System

### 一、功能完整性
- [x] 功能覆盖率：100%（所有SPEC功能点已实现）
- [x] 等保三级合规项：全部通过
- [x] 后端接口测试覆盖率：≥80%
- [x] 前后端联调状态：通过

### 二、交付物清单
- [x] 文档/01-系统详细设计/SPEC.md — 系统详细设计文档
- [x] 文档/01-系统详细设计/frontend-design.md — 前端页面详细设计文档
- [x] 文档/01-系统详细设计/architecture-diagram.md — 系统架构图
- [x] 文档/02-数据库设计/database-schema.md — 数据库设计文档
- [x] 文档/02-数据库设计/init-schema.sql — 数据库建表SQL脚本
- [x] 文档/03-接口设计/api-design.md — 接口设计说明书
- [x] 文档/05-第三方集成/third-party-api-doc.md — 第三方调用接口文档
- [x] 文档/05-第三方集成/sso-integration.md — SSO单点登录集成方案
- [x] backend/ — 完整后端项目（含源码、配置、依赖）
- [x] backend/src/test/ — 接口测试用例（Java JUnit）
- [x] 文档/04-测试用例/test-case-specification.md — 接口测试用例说明书
- [x] 文档/04-测试用例/run-api-tests.py — Python自动化测试脚本
- [x] 文档/04-测试用例/run-tests.sh — Shell测试执行脚本
- [x] 文档/04-测试用例/run-tests.bat — Windows测试执行脚本
- [x] frontend/ — 完整前端项目（含源码、配置、依赖）
- [x] 文档/功能完整性检查报告.md — 功能完整性检查报告
- [x] 文档/文件完整性检查报告.md — 前后端文件完整性及引用一致性检查报告
- [x] 文档/开发完成确认书.md — 本确认书

### 三、运行验证
```

### 10.2 运行验证流程（新增）

确认书输出后，**必须执行以下运行验证步骤**：

#### 10.2.1 后端服务运行

```bash
# 1. 进入后端项目目录
cd backend

# 2. 安装依赖（Maven）
mvn clean install -DskipTests

# 3. 初始化数据库
cat ../文档/02-数据库设计/init-schema.sql | mysql -u root -p

# 4. 启动服务
mvn spring-boot:run

# 5. 验证服务启动
curl http://localhost:8080/actuator/health
```

**后端运行要求**:
- `mvn clean install` 必须成功（无编译错误）
- 数据库连接必须成功
- 服务启动后 `/actuator/health` 返回 `{"status":"UP"}`
- 日志无 ERROR 级别异常

#### 10.2.2 前端服务运行

```bash
# 1. 进入前端项目目录
cd frontend

# 2. 安装依赖（npm/yarn/pnpm）
npm install

# 3. 启动开发服务器
npm run dev

# 4. 验证前端访问
# 浏览器访问 http://localhost:5173
# 检查页面是否正常渲染、路由是否正常
```

**前端运行要求**:
- `npm install` 必须成功（无依赖安装错误）
- `npm run dev` 启动成功，无编译错误
- 浏览器访问首页正常渲染
- 登录页面可正常访问
- 路由切换正常

#### 10.2.3 接口测试执行

```bash
# 1. 确保后端服务已启动

# 2. 进入测试脚本目录
cd test

# 3. 安装Python依赖（如需要）
pip3 install requests

# 4. 执行测试脚本
python3 run-api-tests.py --env=dev --report=html

# 5. 查看测试结果
# - 控制台输出测试摘要
# - test-report.html 生成HTML报告
# - test-report.json 生成JSON报告
```

**测试执行要求**:
- 所有 P0 级别用例必须通过
- 安全测试用例（SQL注入、XSS、越权）必须通过
- 等保验证点必须全部验证通过
- 生成 HTML 报告并保存

#### 10.2.4 验证结果记录

在确认书中追加验证结果：

```markdown
### 四、运行验证结果

#### 4.1 后端服务
| 验证项 | 状态 | 输出 |
|--------|------|------|
| Maven编译 | ✅ 通过 | Build Success |
| 数据库连接 | ✅ 通过 | Connected to MySQL 8.0 |
| 服务启动 | ✅ 通过 | Started Application in 8.5s |
| 健康检查 | ✅ 通过 | {"status":"UP"} |

#### 4.2 前端服务
| 验证项 | 状态 | 输出 |
|--------|------|------|
| 依赖安装 | ✅ 通过 | 285 packages installed |
| 编译启动 | ✅ 通过 | Vite v5.0.0 dev server running |
| 页面访问 | ✅ 通过 | 首页正常渲染 |
| 登录页面 | ✅ 通过 | 验证码正常显示 |

#### 4.3 接口测试
| 验证项 | 状态 | 输出 |
|--------|------|------|
| 总用例数 | - | 45 |
| 通过 | ✅ | 43 |
| 失败 | ❌ | 2 |
| 阻塞 | - | 0 |
| 通过率 | - | 95.6% |

**失败用例说明**:
1. TC-ASSET-012: 资产批量导入-大文件限制 — 预期限制10MB，实际允许15MB（需修复）
2. TC-AUDIT-003: 安全事件查询-时间范围 — 时间参数解析错误（需修复）

**修复后重新执行**:
- [x] TC-ASSET-012 已修复，重新执行通过
- [x] TC-AUDIT-003 已修复，重新执行通过
- [x] 最终通过率：100%

### 五、最终确认

经运行验证，所有功能模块已实现，所有接口测试用例通过，系统可正常运行。

**确认状态**：✅ 开发完成，可交付

**签名**：System
**日期**：2026-06-30
```

### 10.3 运行验证失败处理

如果运行验证中出现失败：

1. **编译失败** → 检查代码语法错误、依赖版本冲突，修复后重新编译
2. **数据库连接失败** → 检查 `application.yml` 配置、MySQL 服务状态、账号权限
3. **接口测试失败** → 根据失败原因修复后端代码或测试脚本，重新执行
4. **前端页面异常** → 检查浏览器控制台报错、API 调用是否正常、路由配置

修复后必须重新执行完整的运行验证流程，直到所有验证项通过。

---

## 等保三级核心要求速查表

| 条款 | 要求 | 实现位置 |
|------|------|----------|
| 身份鉴别 | 多因素认证、密码复杂度、登录失败锁定 | SecurityConfig + LoginService |
| 访问控制 | RBAC、最小权限、API级校验 | @RequirePermission + PermissionAspect |
| 安全审计 | 全量日志、6个月留存、防篡改 | AuditLogAspect + SysOperationLog |
| 入侵防范 | 输入过滤、SQL注入、XSS、CSRF | XssFilter + SqlInjectionFilter |
| 数据完整性 | TLS1.2+、存储加密、签名 | EncryptTypeHandler + RequestSign |
| 数据保密性 | 国密SM4、密钥分级、脱敏 | Sm4Util + MaskUtil |
| 备份恢复 | 主从+定时备份、RPO/RTO | BackupJob + application.yml |
| 个人信息 | 分类分级、consent、删除权 | DataClassification + ConsentService |

---

## 附录：技术栈模板

参见 `assets/templates/` 目录：
- `spring-boot-pom.xml` — Spring Boot 3 基础依赖模板
- `vue3-vite-package.json` — Vue3 + Vite 基础依赖模板
- `application.yml` — 等保三级合规配置模板
