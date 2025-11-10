# 后端代码风格与约定（codestyle.md）

本文件为后端（Flask + SQLite）代码编写与风格规范，便于保持代码可读性、可维护性与安全性。

---

## 一、总体约定
- 语言：代码注释与文档建议使用中文，函数/变量名使用英文（snake_case）。
- Python 版本：3.8+。
- 缩进：统一使用 **4 个空格**（PEP8 标准）。
- 行长：不超过 88 字符（参考黑名单工具 Black），如必须超过请合适换行。

---

## 二、项目结构（建议）
```
backend/
├─ app.py
├─ models.py        # 若使用 ORM，可放模型定义
├─ api/
│  ├─ auth.py
│  └─ contacts.py
├─ utils.py
├─ requirements.txt
└─ migrations/      # 若使用 Alembic / Flask-Migrate
```

---

## 三、命名规范
- 模块/文件名：小写，使用下划线分隔（如 `app.py`）。
- 变量、函数：`snake_case`（如 `init_db()`, `hash_pwd()`）。
- 类名：`PascalCase`（如 `User`, `Contact`）。
- 常量：全大写并用下划线（如 `DB_PATH`）。

---

## 四、代码风格（PEP8）
- 使用空格而不是制表符（Tab）。
- 在运算符两侧保留空格（`a = b + c`）。
- 函数之间保留一行空行；类之间保留两行空行。
- 尽量使用清晰的函数/模块划分，每个函数职责单一。

---

## 五、模块与函数设计
- 每个路由函数应尽量负责输入校验、权限校验、调用业务逻辑（Service 层）与返回结果，复杂逻辑应移出到 `utils` 或 `services`。
- 建议把数据库操作封装成独立函数或使用 SQLAlchemy 模型（提高可测试性）。
- 对重复的数据库连接使用上下文管理器封装。

示例（封装 DB 操作）：
```python
def get_db_connection():
    conn = sqlite3.connect(DB)
    conn.row_factory = sqlite3.Row
    return conn
```

---

## 六、错误处理与日志
- 使用 `try/except` 捕获可预见的异常并返回合适的 HTTP 状态码与简洁的错误信息。
- 不要将完整的异常堆栈返回给客户端；应写入日志（使用 `logging` 模块）。
- 在应用入口配置日志：
```python
import logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
```

---

## 七、输入校验与安全
- 对前端传入的数据进行严格校验（非空、类型、长度、格式）。
- 使用参数化查询或 ORM 避免 SQL 注入（本项目中使用 `?` 占位符合适）。
- 密码存储：不要直接用裸 SHA-256，建议 `werkzeug.security.generate_password_hash` / `check_password_hash`。
- 对敏感操作（修改/删除联系人）校验操作用户是否有权限（联系人属于该用户）。

---

## 八、API 设计风格
- 使用 RESTful 风格命名（`GET /contacts/<user_id>`、`POST /contacts`、`PUT /contacts/<id>`、`DELETE /contacts/<id>`）。
- 返回统一 JSON 格式，例如：
```json
{ "success": true, "data": ..., "error": null }
```
或者错误：
```json
{ "success": false, "error": "描述信息" }
```

---

## 九、依赖管理
- 使用 `requirements.txt` 或 `poetry` 管理依赖。
- 在项目根目录提供 `requirements.txt`（示例）：
```
flask
flask_cors
gunicorn
```

---

## 十、测试建议
- 编写单元测试覆盖关键函数（如密码验证、数据库操作）。
- 集成测试调用 API（使用 Flask `test_client`）模拟注册、登录、CRUD 流程。
- 在 CI 中加入 lint（flake8/black）与测试运行。

---

