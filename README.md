# 后端 README — Contact Manager (Flask + SQLite)

本说明针对项目后端 `app.py`（基于 Flask）的使用、API 接口、部署与注意事项。适用于开发与测试环境。

## 目录
- 概要
- 运行前准备
- 启动与开发
- API 列表与示例
- 数据库说明
- 常见问题排查
- 部署建议
- 安全建议

## 概要
后端基于 Flask 框架实现 RESTful 风格的 API，使用 sqlite 文件作为数据存储（`db.sqlite`），并启用 CORS 以允许前端跨域请求。主要功能包括用户注册/登录及联系人（contacts）的增删改查。

## 运行前准备
1. 确保系统安装 Python 3.8+。
2. 建议创建并激活虚拟环境：
```bash
python3 -m venv venv
source venv/bin/activate
```
3. 安装依赖（如果没有 requirements 文件，可手动安装）：
```bash
pip install flask flask_cors
```

## 启动与开发
在项目后端目录（包含 `app.py`）下运行：
```bash
python app.py
```
默认监听 `0.0.0.0:5500`（在当前代码中 `app.run(debug=True, port=5500)`）。注意 `debug=True` 仅用于开发环境，生产环境应关闭。

首次启动会调用 `init_db()` 自动创建数据库文件和表（位于上级目录的 `db.sqlite`，代码中 DB 路径为 `../db.sqlite`）。

## API 列表（概要）
> 基础路径：`http://<server>:5500`

- `POST /register`  
  请求 JSON：`{ "username": "alice", "password": "pass" }`  
  成功响应：`{ "msg": "Registration successful" }`（201）

- `POST /login`  
  请求 JSON：`{ "username": "alice", "password": "pass" }`  
  成功响应：`{ "user_id": 1 }`（200）

- `POST /contacts`  
  请求 JSON：`{ "user_id": 1, "name": "Bob", "phone": "123", "email": "a@b.com" }`  
  成功响应：`{ "msg": "Contact added successfully" }`（201）

- `GET /contacts/<user_id>`  
  响应：联系人数组 `[{ "id":1, "name":"Bob", "phone":"123", "email":"a@b.com" }, ...]`（200）

- `PUT /contacts/<contact_id>`  
  请求 JSON：`{ "name":"New", "phone":"456", "email":"x@y.com" }`  
  成功响应：`{ "msg": "Contact updated successfully" }`（200）

- `DELETE /contacts/<contact_id>`  
  成功响应：`{ "msg": "Contact deleted successfully" }`（200）

- `GET /contacts/count/<user_id>`  
  响应：`{ "total": 5 }`（200）

## 数据库说明
- 默认数据库文件路径为 `../db.sqlite`（相对于 `app.py` 的上级目录）。表结构：
  - `users(id, username, password)` — 密码以 SHA-256 哈希后存储（建议改为更安全的哈希方案）
  - `contacts(id, user_id, name, phone, email)`

## 常见问题排查
- **数据库未创建**：检查 `init_db()` 是否被调用，检查文件夹权限，确认 `DB` 路径是否正确。
- **连接失败（前端无法访问）**：检查 `API_URL`（前端）是否正确；检查防火墙或服务器端口是否开放；查看后端日志与浏览器 Network 请求返回码。
- **用户注册提示重复**：`username` 列被设置为 UNIQUE，重复注册会抛出 `IntegrityError`。
- **PUT/DELETE 无效**：确认传入的 `contact_id` 存在且接口路径正确。




