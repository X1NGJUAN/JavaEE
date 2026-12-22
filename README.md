# 🌸 次元收藏阁（OtakuHub）—— ACG模玩手办图鉴流转平台

> 《JavaEE企业级开发》期末课程设计项目  
> 基于 Spring Boot 4.1.11 + Java 21 + MySQL 8 + Vue 3 前后端分离架构开发的个人模玩手办图鉴与管理平台。

---

## ✨ 核心功能亮点

1. **双层权限隔离（游客层 / 管理层）**：
   - **游客模式（未登录）**：可自由浏览手办图鉴、查看 ECharts 数据看板、进行多条件搜索与百科联动，但无法新增、编辑或删除藏品。
   - **管理模式（已登录）**：解锁完整的手办发布、编辑、删除及个人资料管理权限。
2. **多条件检索与真实分页**：支持按手办名、所属番剧、角色名、制作厂商关键词模糊查询，并组合筛选稀有度（UR/SSR/SR/R）与收藏状态（想买/已预定/已入柜），联动 MySQL 真实分页。
3. **ECharts 数据可视化看板**：实时统计手办稀有度分布（环形图）与收藏状态概览（柱状图），数据变更自动刷新。
4. **本地图片上传与 QQ 风格头像裁剪**：支持手办实物图上传预览；个人头像上传集成 Canvas 圆形裁剪器（支持拖拽定位与滚轮缩放）。
5. **看板娘 DIY 装修（特色创新）**：支持自定义左右两侧看板娘立绘、调节透明度与缩放比例，结合浏览器 `IndexedDB` 实现本地无损大图永久持久化存储。
6. **开屏欢迎与分步新手引导**：内置 `el-tour` 分步引导，快速上手核心功能。

---

## 🛠️ 技术栈

- **后端**：Spring Boot 4.1.11、Java 21 (JDK 21 LTS)、Maven 3.9+、MyBatis-Plus
- **数据库**：MySQL 8（`utf8mb4` 字符集）
- **前端**：Vue 3、Element Plus、Axios、ECharts、IndexedDB

---

## 📁 目录结构

```text
OtakuHub/
├── backend/                  # Spring Boot 后端工程
│   ├── src/main/java/        # controller / service / mapper / entity / config
│   ├── src/main/resources/   # application.yml 配置文件及静态资源
│   └── pom.xml               # Maven 依赖管理
├── frontend/                 # 前端页面（index.html 及本地背景/Logo 资源）
├── sql/                      # 数据库初始化脚本





根据《JavaEE企业级开发》期末考核要求（README.md 需写明**项目简介、技术栈、目录结构、数据库初始化步骤、前后端启动方式与默认测试账号**），你可以直接复制下面这份模板，在项目根目录新建 `README.md` 粘贴保存即可：

```markdown
# 🌸 次元收藏阁（OtakuHub）—— ACG模玩手办图鉴流转平台

> 《JavaEE企业级开发》期末课程设计项目  
> 基于 Spring Boot 4.1.11 + Java 21 + MySQL 8 + Vue 3 前后端分离架构开发的个人模玩手办图鉴与管理平台。

---

## ✨ 核心功能亮点

1. **双层权限隔离（游客层 / 管理层）**：
   - **游客模式（未登录）**：可自由浏览手办图鉴、查看 ECharts 数据看板、进行多条件搜索与百科联动，但无法新增、编辑或删除藏品。
   - **管理模式（已登录）**：解锁完整的手办发布、编辑、删除及个人资料管理权限。
2. **多条件检索与真实分页**：支持按手办名、所属番剧、角色名、制作厂商关键词模糊查询，并组合筛选稀有度（UR/SSR/SR/R）与收藏状态（想买/已预定/已入柜），联动 MySQL 真实分页。
3. **ECharts 数据可视化看板**：实时统计手办稀有度分布（环形图）与收藏状态概览（柱状图），数据变更自动刷新。
4. **本地图片上传与 QQ 风格头像裁剪**：支持手办实物图上传预览；个人头像上传集成 Canvas 圆形裁剪器（支持拖拽定位与滚轮缩放）。
5. **看板娘 DIY 装修（特色创新）**：支持自定义左右两侧看板娘立绘、调节透明度与缩放比例，结合浏览器 `IndexedDB` 实现本地无损大图永久持久化存储。
6. **开屏欢迎与分步新手引导**：内置 `el-tour` 分步引导，快速上手核心功能。

---

## 🛠️ 技术栈

- **后端**：Spring Boot 4.1.11、Java 21 (JDK 21 LTS)、Maven 3.9+、MyBatis-Plus
- **数据库**：MySQL 8（`utf8mb4` 字符集）
- **前端**：Vue 3、Element Plus、Axios、ECharts、IndexedDB

---

## 📁 目录结构

```text
OtakuHub/
├── backend/                  # Spring Boot 后端工程
│   ├── src/main/java/        # controller / service / mapper / entity / config
│   ├── src/main/resources/   # application.yml 配置文件及静态资源
│   └── pom.xml               # Maven 依赖管理
├── frontend/                 # 前端页面（index.html 及本地背景/Logo 资源）
├── sql/                      # 数据库初始化脚本
│   └── JavaEE.sql            # otaku_db 建表与初始测试数据
├── .gitignore                # Git 忽略配置（过滤 target/、node_modules/ 等）
└── README.md                 # 项目说明文档
```

*(注：若你的项目采用前后端一体静态资源托管在 `resources/static/` 下，可按实际目录微调上方结构说明。)*

---

## 🗄️ 数据库初始化步骤

1. 确保本地已安装并启动 **MySQL 8** 服务。
2. 使用数据库客户端（Navicat / DBeaver / 命令行）执行 `sql/JavaEE.sql` 脚本：
   - 自动创建数据库 `otaku_db`（字符集 `utf8mb4`）
   - 创建核心表 `tb_figure`（手办周边信息表）并导入初始二次元测试数据
3. 检查后端 `application.yml`（或 `application.properties`）中的数据库连接配置（用户名、密码、端口 `3306`）与本地环境一致。

---

## 🚀 启动方式

### 1. 启动后端
```bash
cd backend
mvn clean spring-boot:run
```
或直接在 IntelliJ IDEA 中运行主启动类。后端默认运行在 `http://localhost:8080`。

### 2. 访问前端
- 若前端文件放置在后端 `src/main/resources/static/` 目录下，后端启动后直接浏览器访问：`http://localhost:8080/index.html`
- 若为独立前端目录，可使用 VS Code `Live Server` 或 Nginx 代理至后端接口后访问。

---

## 🔑 默认测试账号

- **账号**：`admin`
- **密码**：`123456`
- （也可在页面右上角点击 **【登录 / 注册】** 自行注册新账号体验）
│   └── JavaEE.sql            # otaku_db 建表与初始测试数据
├── .gitignore                # Git 忽略配置（过滤 target/、node_modules/ 等）
└── README.md                 # 项目说明文档
