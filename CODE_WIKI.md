# 心理健康AI助手 · Code Wiki

> 项目代号：`ai-vue`
> 技术栈：Vue 3 + Vite 7 + Element Plus 2 + Pinia 3 + Vue Router 4 + ECharts 6 + wangEditor 5
> 后端基座（反向代理目标）：`http://159.75.169.224:1235`
> 文档版本：v1.0（基于仓库当前 commit）

---

## 目录

1. [项目概览](#1-项目概览)
2. [技术栈与依赖](#2-技术栈与依赖)
3. [目录结构](#3-目录结构)
4. [整体架构](#4-整体架构)
5. [入口与启动流程](#5-入口与启动流程)
6. [路由系统](#6-路由系统)
7. [状态管理（Pinia）](#7-状态管理pinia)
8. [HTTP 请求层](#8-http-请求层)
9. [模块详解](#9-模块详解)
   - 9.1 [布局组件](#91-布局组件)
   - 9.2 [通用组件](#92-通用组件)
   - 9.3 [后台管理模块](#93-后台管理模块)
   - 9.4 [前台用户模块](#94-前台用户模块)
   - 9.5 [鉴权模块](#95-鉴权模块)
10. [API 接口清单](#10-api-接口清单)
11. [关键流程图](#11-关键流程图)
12. [项目运行与构建](#12-项目运行与构建)
13. [约定与编码规范](#13-约定与编码规范)

---

## 1. 项目概览

「心理健康AI助手」是一个面向 C 端用户与运营/管理人员的 Web 端系统，主要能力包括：

- **AI 心理咨询对话**：基于流式（SSE）的 AI 心理陪伴对话，支持多会话管理、情绪实时分析与风险提示。
- **情绪日记**：用户记录每日情绪评分、主要情绪、触发因素、睡眠与压力水平，并提供情绪花园等可视化反馈。
- **知识库**：面向 C 端的心理健康科普文章列表与详情浏览。
- **管理后台**：面向管理员（`userType=2`）的数据分析、咨询记录查看、情绪日志管理、知识文章 CRUD 与发布。

页面分为 3 个一级布局：

| 路径前缀 | 布局组件 | 用户类型 |
| --- | --- | --- |
| `/` | [FrontendLayout.vue](file:///workspace/src/components/FrontendLayout.vue) | 普通用户 / 游客 |
| `/back` | [BackendLayout.vue](file:///workspace/src/components/BackendLayout.vue) | 管理员（`userType=2`） |
| `/auth` | [AuthLayout.vue](file:///workspace/src/components/AuthLayout.vue) | 公开（登录/注册） |

---

## 2. 技术栈与依赖

来源：[package.json](file:///workspace/package.json)

### 2.1 核心运行时依赖

| 包名 | 版本 | 用途 |
| --- | --- | --- |
| `vue` | ^3.5.25 | 视图框架 |
| `vue-router` | ^4.6.4 | 路由 |
| `pinia` | ^3.0.4 | 状态管理 |
| `element-plus` | ^2.13.3 | UI 组件库 |
| `@element-plus/icons-vue` | ^2.3.2 | Element Plus 图标 |
| `axios` | ^1.13.6 | HTTP 客户端 |
| `echarts` | ^6.0.0 | 数据可视化（仪表盘图表） |
| `@wangeditor/editor` | ^5.1.23 | 富文本编辑器内核 |
| `@wangeditor/editor-for-vue` | ^5.1.12 | wangEditor 的 Vue 3 适配 |
| `@microsoft/fetch-event-source` | ^2.0.1 | SSE 流式请求（AI 心理对话） |

### 2.2 开发依赖

| 包名 | 用途 |
| --- | --- |
| `vite` ^7.3.1 | 构建/开发服务器 |
| `@vitejs/plugin-vue` ^6.0.2 | Vue SFC 编译 |
| `sass` ^1.97.3 | SCSS 预编译 |
| `eslint` / `eslint-plugin-vue` / `@vue/eslint-config-prettier` | 代码规范 |
| `prettier` ^3.8.1 | 格式化 |

### 2.3 npm scripts

```jsonc
{
  "dev": "vite",          // 启动开发服务器
  "build": "vite build",  // 生产构建
  "preview": "vite preview" // 本地预览构建产物
}
```

---

## 3. 目录结构

```text
/workspace
├── index.html                       # HTML 入口
├── package.json                     # 依赖与脚本
├── vite.config.js                   # Vite 配置（含 @ 别名与 /api 代理）
├── README.md                        # 默认 Vite 模板说明（未自定义）
└── src
    ├── main.js                      # 应用引导：注册 ElementPlus、Router、Pinia、Icons
    ├── App.vue                      # 根组件，仅承载 <router-view>
    ├── style.css                    # 全局样式 reset 与基础排版
    ├── api
    │   ├── admin.js                 # 后台相关 HTTP 接口
    │   └── frontend.js              # 前台相关 HTTP 接口
    ├── assets
    │   ├── images/                  # 静态图片（情绪图标、机器人 logo 等）
    │   └── vue.svg
    ├── components                   # 通用 / 布局组件
    │   ├── AuthLayout.vue
    │   ├── BackendLayout.vue
    │   ├── FrontendLayout.vue
    │   ├── Navbar.vue               # 后台顶部导航（含折叠、个人中心下拉）
    │   ├── Sidebar.vue              # 后台侧边栏（来自 router meta）
    │   ├── PageHead.vue             # 通用页面标题 + 右侧按钮 slot
    │   ├── TableSearch.vue          # 通用搜索表单（input/select）
    │   ├── ArticleDialog.vue        # 后台知识文章新增/编辑弹窗
    │   ├── RichTextEditor.vue       # wangEditor 二次封装
    │   └── HelloWorld.vue           # 模板示例，未使用
    ├── config
    │   └── index.js                 # 全局常量（如 fileBaseUrl）
    ├── router
    │   └── index.js                 # 路由表 + 全局前置守卫
    ├── store
    │   └── admin.js                 # Pinia store（侧边栏折叠状态）
    ├── utils
    │   └── request.js               # Axios 实例 + 拦截器
    └── views                        # 页面级组件（与路由一一对应）
        ├── home.vue                 # /
        ├── frontendKnowledge.vue    # /knowledge
        ├── articleDetail.vue        # /knowledge/article/:id
        ├── consultation.vue         # /consultation
        ├── emotionDiary.vue         # /emotion-diary
        ├── MarkdownRenderer.vue     # AI 回复的简易 Markdown 渲染
        ├── login.vue                # /auth/login
        ├── register.vue             # /auth/register
        ├── dashboard.vue            # /back/dashboard
        ├── knowledge.vue            # /back/knowledge
        ├── consultations.vue        # /back/consultations
        └── emotional.vue            # /back/emotional
```

---

## 4. 整体架构

### 4.1 分层视图

```text
┌─────────────────────────────────────────────────────────┐
│                       index.html                        │
│                       src/main.js                       │
│  · 创建 Vue App · 注册 ElementPlus · Pinia · Router    │
│  · 全局注册 Element Plus 图标                           │
└───────────────────────────┬─────────────────────────────┘
                            │
                ┌───────────▼───────────┐
                │       App.vue         │
                │     <router-view/>    │
                └───────────┬───────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
  /auth/* (AuthLayout)  /* (FrontendLayout)  /back/* (BackendLayout)
   login / register     home / knowledge /    dashboard / knowledge
                        consultation /        consultations / emotional
                        emotion-diary
        │                   │                   │
        ▼                   ▼                   ▼
   表单+跳转逻辑     流式 AI 对话 / 列表   表格 / 图表 / 富文本
        │                   │                   │
        └───────────────────┴───────────────────┘
                            │
                ┌───────────▼───────────┐
                │     src/api/*.js      │
                │  (admin / frontend)   │
                └───────────┬───────────┘
                            │
                ┌───────────▼───────────┐
                │   utils/request.js    │
                │  axios + 拦截器       │
                │  /api → 后端 1235     │
                └───────────┬───────────┘
                            │
                ┌───────────▼───────────┐
                │   后端服务（外部）    │
                │  http://159.75.169... │
                └───────────────────────┘
```

### 4.2 关键设计

- **单 SPA 多布局**：通过 3 个 Layout 组件各自挂载 `<router-view>`，将路由树拆为 3 段。
- **鉴权分层**：
  - 路由层：[router/index.js](file:///workspace/src/router/index.js#L107-L135) 的 `beforeEach` 守卫负责基于 `userInfo.userType`（1 普通用户 / 2 管理员）做强制跳转。
  - 请求层：[utils/request.js](file:///workspace/src/utils/request.js) 自动注入 `token` 头，统一处理 401（code=-1）跳登录。
- **AI 对话流**：使用 SSE 协议（`@microsoft/fetch-event-source`）实现打字机式流式回复，详见 [consultation.vue](file:///workspace/src/views/consultation.vue#L368-L440)。
- **数据可视化**：管理后台 [dashboard.vue](file:///workspace/src/views/dashboard.vue) 用 ECharts 渲染情绪趋势 / 咨询活动 / 用户活跃度 3 张图。
- **配置外置**：跨域代理目标、文件基础 URL 等写在 [vite.config.js](file:///workspace/vite.config.js) 与 [config/index.js](file:///workspace/src/config/index.js) 中。

---

## 5. 入口与启动流程

### 5.1 [index.html](file:///workspace/index.html)

```html
<div id="app"></div>
<script type="module" src="/src/main.js"></script>
```

### 5.2 [src/main.js](file:///workspace/src/main.js)

1. `createApp(App)` 创建根应用。
2. `createPinia()` 注入状态管理。
3. 遍历 `@element-plus/icons-vue` 全部图标并 `app.component(key, component)` 全局注册。
4. 依次 `app.use(...)` 挂载 ElementPlus、Router、Pinia。
5. `app.mount('#app')` 挂载到 `#app`。

### 5.3 [App.vue](file:///workspace/src/App.vue)

极简根组件，仅 `<router-view/>`，所有页面切换由路由驱动。

### 5.4 Vite 代理

[vite.config.js](file:///workspace/vite.config.js)：

- 别名 `@` → `src`
- 开发期 `/api/**` 代理到 `http://159.75.169.224:1235`
- 全局 `baseURL='/api'`（见 [request.js](file:///workspace/src/utils/request.js#L7)），避免在源码中硬编码后端域名。

---

## 6. 路由系统

源文件：[router/index.js](file:///workspace/src/router/index.js)

### 6.1 路由总览

| 路径 | 组件 | meta | 说明 |
| --- | --- | --- | --- |
| `/auth/login` | [login.vue](file:///workspace/src/views/login.vue) | title:登录 | 登录页 |
| `/auth/register` | [register.vue](file:///workspace/src/views/register.vue) | title:注册 | 注册页 |
| `/` | [home.vue](file:///workspace/src/views/home.vue) | - | 前台首页 |
| `/knowledge` | [frontendKnowledge.vue](file:///workspace/src/views/frontendKnowledge.vue) | - | 前台知识库列表 |
| `/knowledge/article/:id` | [articleDetail.vue](file:///workspace/src/views/articleDetail.vue) | - | 文章详情（`props: true`） |
| `/consultation` | [consultation.vue](file:///workspace/src/views/consultation.vue) | - | AI 心理咨询 |
| `/emotion-diary` | [emotionDiary.vue](file:///workspace/src/views/emotionDiary.vue) | - | 情绪日记 |
| `/back`（→ `/back/dashboard`） | [dashboard.vue](file:///workspace/src/views/dashboard.vue) | title:数据分析 icon:PieChart | 数据分析 |
| `/back/knowledge` | [knowledge.vue](file:///workspace/src/views/knowledge.vue) | title:知识文章 icon:ChatLineSquare | 后台文章管理 |
| `/back/consultations` | [consultations.vue](file:///workspace/src/views/consultations.vue) | title:咨询记录 icon:Message | 咨询会话管理 |
| `/back/emotional` | [emotional.vue](file:///workspace/src/views/emotional.vue) | title:情绪日志 icon:User | 情绪日志管理 |

### 6.2 路由守卫（`beforeEach`）

```text
1. 读取 localStorage.token / localStorage.userInfo
2. 有 token：
   · userType=2（管理员）：
     - 访问 /back/* → 放行
     - 否则 → /back/dashboard
   · userType=1（普通用户）：
     - 访问 /back/* 或 /auth/* → /
     - 否则 → 放行
3. 无 token：
   - 访问 /back/* → /auth/login
   - 其他 → 放行
```

注意：守卫对 `/back/*` 做了**强权限**校验；对前台页面只阻挡已登录用户再次进入 `/auth/*` 与 `/back/*`，未登录前台仍可访问。

---

## 7. 状态管理（Pinia）

源文件：[store/admin.js](file:///workspace/src/store/admin.js)

当前仅有一个 store：

```js
useAdminStore = defineStore('admin', () => {
  const isCollapse = ref(false)         // 侧边栏折叠状态
  const toggleCollapse = () => isCollapse.value = !isCollapse.value
  return { isCollapse, toggleCollapse }
})
```

**消费方**：

- [Sidebar.vue](file:///workspace/src/components/Sidebar.vue#L37)：`isCollapse` 控制菜单宽度（64 / 264px）。
- [Navbar.vue](file:///workspace/src/components/Navbar.vue#L60)：`toggleCollapse` 切换。

未使用持久化插件，每次刷新会重置为 `false`。

---

## 8. HTTP 请求层

源文件：[utils/request.js](file:///workspace/src/utils/request.js)

### 8.1 实例配置

- `baseURL: '/api'`
- `timeout: 5000` ms
- 由 Vite 代理转发到 `http://159.75.169.224:1235`

### 8.2 请求拦截器

- 读取 `localStorage.token`，若有则 `config.headers['token'] = token`。

### 8.3 响应拦截器（业务状态码约定）

| 业务 `code` | 处理 |
| --- | --- |
| `200` | 直接返回 `data.data`（剥壳） |
| `-1` | 视为登录过期：清除 `token`/`userInfo`，**非登录接口**强制 `window.location.href='/auth/login'`；登录接口则提示后 reject |
| 其它 | `ElMessage.error` + reject |
| 网络错误 | `ElMessage.error('网络错误...')` + reject |

### 8.4 约定

所有接口统一返回 `{ code, data, msg }`，业务数据封装在 `data.data`，因此业务代码取到的是 `data.data`（例如 `login(formData).then(data => data.token)`）。

---

## 9. 模块详解

### 9.1 布局组件

#### 9.1.1 [BackendLayout.vue](file:///workspace/src/components/BackendLayout.vue)
- 组合 [Sidebar.vue](file:///workspace/src/components/Sidebar.vue) + [Navbar.vue](file:///workspace/src/components/Navbar.vue)。
- `el-container > el-aside(Sidebar) | el-container(el-header Navbar + el-main router-view)`。
- 顶部 74px，主区白底带 padding。

#### 9.1.2 [FrontendLayout.vue](file:///workspace/src/components/FrontendLayout.vue)
- 上：导航条（左 Logo + 品牌名；右路由链接 + 登录/退出按钮）。
- 中：`<router-view/>`。
- 下：版权页脚。
- `onMounted` 中读取 `token` 决定 `isLoggedIn`，影响 `AI咨询` / `情绪日记` 链接与登录态按钮。

#### 9.1.3 [AuthLayout.vue](file:///workspace/src/components/AuthLayout.vue)
- 左右两栏：
  - 左：品牌色（绿色）渐变 + 标语 + 机器人 Logo。
  - 右：白底承载 `<router-view/>`（即 login/register 之一）。

---

### 9.2 通用组件

#### 9.2.1 [Navbar.vue](file:///workspace/src/components/Navbar.vue)
- 左侧：`Expand` 折叠按钮 + 当前路由 `meta.title`。
- 右侧：头像 + `admin` + 下拉（个人中心/设置/退出登录）。
- 退出登录：`ElMessageBox.confirm` 确认 → 调用 `logout` → 清除 localStorage → 跳转 `/auth/login`。

#### 9.2.2 [Sidebar.vue](file:///workspace/src/components/Sidebar.vue)
- 顶部品牌区 + `el-menu`（从 `router.options.routes[0].children` 动态读取）。
- `selectMenu` 当前实现存在 bug（重复 push 路径），保留原状。
- 折叠/展开受 `useAdminStore().isCollapse` 控制。

#### 9.2.3 [PageHead.vue](file:///workspace/src/components/PageHead.vue)
- 简单页头：`title` prop + 右侧按钮 slot (`#buttons`)。
- 典型用法：`<page-head title="知识文章"><template #buttons>...</template></page-head>`。

#### 9.2.4 [TableSearch.vue](file:///workspace/src/components/TableSearch.vue)
- 配置驱动的搜索表单：
  - `formItem: [{ comp, prop, label, placeholder, options? }]`
  - `comp` 支持 `input` / `select`。
  - 默认响应式列宽 `xs:24 sm:12 md:8 lg:6 xl:4`。
- 事件：`search(formData)`（查询 / 重置都会触发，方便后端分页重置）。

#### 9.2.5 [RichTextEditor.vue](file:///workspace/src/components/RichTextEditor.vue)
- 基于 `@wangeditor/editor-for-vue` 的 Vue 3 二次封装。
- Props：`modelValue`（v-model）、`placeholder`、`maxCharCount`、`showWordCount`、`toolbarKeys`、`minHeight`。
- Emits：`update:modelValue` / `change`（含 `{ html, text }`） / `created`（传入 editor 实例）。
- 暴露方法：`getHtml / getText / setHtml / clear / insertText / focus / editor`。
- 自定义了字号、字体、配色板、行高菜单配置。
- 卸载前 `editor.destroy()` 防内存泄漏。

#### 9.2.6 [ArticleDialog.vue](file:///workspace/src/components/ArticleDialog.vue)
- 文章新增/编辑共用弹窗（`isEdit = !!article?.id`）。
- 表单字段：`title / categoryId / summary / tagArray / coverImage / content`。
- 封面处理：
  - 校验 ≤2MB 且必须 `image/*`。
  - 首次上传通过 `crypto.randomUUID()` 生成 `businessId`（关联到 `file/upload`）。
  - 上传后 `imageUrl = fileBaseUrl + fileRes.filePath`。
- 提交：
  - 新增：`createArticle({ ...formData, id: businessId, tags: tagArray.join(',') })`
  - 编辑：`updateArticle(article.id, submitData)`
- 成功 `emit('success')` 让父组件刷新列表。

---

### 9.3 后台管理模块

> 入口：登录后 `userType=2` 进入 `/back/dashboard`，所有后台页均使用 [BackendLayout.vue](file:///workspace/src/components/BackendLayout.vue)。

#### 9.3.1 [dashboard.vue](file:///workspace/src/views/dashboard.vue) — 数据分析
- 调用 [getAnalyticsOverview](file:///workspace/src/api/admin.js#L65-L67) 拉取一次大盘数据。
- 顶部 4 张统计卡（总用户 / 情绪日志 / 咨询会话 / 平均情绪分）。
- 3 张 ECharts 图：
  - 情绪趋势分析（双轴折线：平均情绪评分 + 记录数）。
  - 咨询活动统计（柱状：会话数 + 参与用户数）。
  - 用户活跃度趋势（多线：活跃 / 新增 / 日记用户 / 咨询用户）。

#### 9.3.2 [knowledge.vue](file:///workspace/src/views/knowledge.vue) — 知识文章管理
- 顶部 [PageHead](file:///workspace/src/components/PageHead.vue) + 「新增」按钮。
- 搜索：[TableSearch](file:///workspace/src/components/TableSearch.vue)，含标题 / 分类 / 状态。
- 表格列：标题 / 分类 / 作者 / 阅读量 / 更新时间 / 操作。
- 状态值：`0 草稿`、`1 已发布`、`2 ?`（数据中出现但语义未确认）。
- 操作：
  - 编辑：调用 `getArticleDetail` 回填，弹 [ArticleDialog](file:///workspace/src/components/ArticleDialog.vue)。
  - 发布 / 下线：`changeArticleStatus(id, { status })`。
  - 删除：`deleteArticle(id)`。
- 分类来源：`categoryTree`，既用于弹窗下拉，也用于列表显示（`categoryMap`）。

#### 9.3.3 [consultations.vue](file:///workspace/src/views/consultations.vue) — 咨询记录
- 表格列：用户头像（昵称） / 会话标题 / 最后消息预览 / 消息数 / 时间 / 操作。
- 「详情」：调用 `getSessionDetail(sessionId)` 获取消息列表，弹窗中按 `senderType`（1 用户 / 2 AI）区分气泡颜色。

#### 9.3.4 [emotional.vue](file:///workspace/src/views/emotional.vue) — 情绪日志
- 搜索：用户ID / 情绪评分范围。
- 列表：用户ID / 头像 / 记录日期 / 情绪评分（el-rate 展示）/ 生活指标 / 触发因素 / 日记内容 / 操作。
- 详情弹窗：用户信息、情绪状态、日记内容、**AI 情绪分析结果**（`aiData = JSON.parse(row.aiEmotionAnalysis)`）含：主要情绪、强度（progress）、风险等级、情绪性质、建议、风险描述、改善建议列表。
- 工具函数：
  - `getEmotionTagType` / `getAiEmotionTagType` / `getEmotionScoreColor` / `getRiskLevelTagType` / `getRiskLevelText`。

---

### 9.4 前台用户模块

#### 9.4.1 [home.vue](file:///workspace/src/views/home.vue)
- 渐变 hero 区：左侧标题 + 描述 + 两个 CTA 按钮（按钮未绑事件，保留 UI 占位），右侧机器人图。
- 高度 `calc(100vh - 285px)`，适配不同视口。

#### 9.4.2 [consultation.vue](file:///workspace/src/views/consultation.vue) — AI 心理对话
- 布局：左 320px 侧栏 + 右弹性聊天区。
- 侧栏包含：
  - AI 助手信息卡（呼吸光晕 + 绿点 + 在线状态）。
  - **情绪花园**：当前情绪名 + 评分圆环 + 强度点 + 建议 + 改善行动 + 风险提醒。
  - **会话历史**：列表 + 删除按钮。
- 主区：
  - 顶部栏（新建会话按钮）。
  - 消息列表（用户右侧、AI 左侧）；AI 回复使用 [MarkdownRenderer](file:///workspace/src/views/MarkdownRenderer.vue)。
  - 输入区（多行 textarea + 字数计数 + Enter 发送 / Shift+Enter 换行）。
- 关键交互：
  - `createNewFrontendSession()` 生成一个 `status='TEMP'` 的临时会话。
  - `sendMessage()`：若临时会话，先 `startSession`（首条消息作为 `initialMessage` + 标题）拿到真实 `sessionId`；否则直接 `startAIResponse`。
  - `startAIResponse(sessionId, userMessage)`：使用 `fetchEventSource('/api/psychological-chat/stream', { ... })` 流式接收：
    - `onopen`：校验 `Content-Type === 'text/event-stream'`，否则提示。
    - `onmessage`：持续累加 `payload.data.content` 到当前 AI 消息；事件名 `done` 终止并 `loadSessionEmotion` 拉取情绪分析；`code !== 200` 走 `handleError`。
    - `onError` / `onClose`：触发情绪分析。
- 工具：
  - `formatMessageContent(content)` 简单 `\n` → `<br>`。
  - `formatTime(isoString)` 智能显示「刚刚 / N分钟前 / N小时前 / N天前 / 具体日期」。

#### 9.4.3 [MarkdownRenderer.vue](file:///workspace/src/views/MarkdownRenderer.vue)
- 自实现的极简 Markdown 渲染器：代码块、行内代码、加粗、斜体、标题、链接、列表、引用、分割线、换行。
- 通过先转义 `<` `>` 避免 XSS，再回插标签。
- 区分 `isAiMessage` 风格（蓝色色调）。

#### 9.4.4 [emotionDiary.vue](file:///workspace/src/views/emotionDiary.vue) — 情绪日记
- 三段卡片：
  1. 情绪评分（1-10，自定义文案：绝望崩溃 → 极致幸福）。
  2. 主要情绪：8 张情绪图标（开心/惊讶/兴奋/平静/悲伤/焦虑/困惑/疲惫），点击选中。
  3. 详细记录：情绪触发因素、感想、睡眠质量（1-5）、压力水平（1-5）、重置 / 提交。
- 提交：`addEmotionDiary` → 成功 toast + 重置表单。

#### 9.4.5 [frontendKnowledge.vue](file:///workspace/src/views/frontendKnowledge.vue) — 知识库
- 顶部渐变 hero。
- 双栏：
  - 左侧「推荐阅读」：按 `readCount desc` 取前 5。
  - 右侧文章列表（封面 + 标题 + 分类 tag + 作者 + 日期 + 阅读数）。
- 分页（`size=5`）。
- 跳转：`/knowledge/article/:id`。

#### 9.4.6 [articleDetail.vue](file:///workspace/src/views/articleDetail.vue)
- `props: { id: String }`（由路由 `:id` 经 `props: true` 注入）。
- 顶部 hero + 信息卡（分类、日期、标题、摘要、作者、阅读数）。
- 正文：基础 Markdown 转 HTML（加粗 / 斜体 / 换行），样式自带 h1-h6、ul/ol/li 渲染。
- 标签：使用 `articleDetail.tagArray` 渲染 `el-tag` 列表。

---

### 9.5 鉴权模块

#### 9.5.1 [login.vue](file:///workspace/src/views/login.vue)
- 表单：用户名/邮箱 + 密码。
- 校验：均为必填。
- 成功后：
  - 存 `localStorage.token` + `localStorage.userInfo`。
  - `userType === 2` → `/back/dashboard`，否则 → `/`。

#### 9.5.2 [register.vue](file:///workspace/src/views/register.vue)
- 表单：用户名 / 邮箱 / 昵称 / 手机号 / 密码 / 确认密码。
- `gender=0`，`userType=1` 写死为普通用户。
- 调用 [register](file:///workspace/src/api/frontend.js#L3-L5) → 提示成功 → 跳转登录。

> 备注：register 中 `register(formData).then(({ data }) => ...)` 与响应拦截器约定不一致（拦截器已返回 `data.data`，这里又解构 `data`）。这是代码中实际存在的小 bug，调用方可能拿到 `undefined`，导致 `if (!data)` 误判成功。

---

## 10. API 接口清单

> 所有接口基于 `/api` 前缀，实际域名由 `vite.config.js` 代理。

### 10.1 后台接口 — [api/admin.js](file:///workspace/src/api/admin.js)

| 函数 | Method | 路径 | 用途 |
| --- | --- | --- | --- |
| `login(data)` | POST | `/user/login` | 登录 |
| `logout()` | POST | `/user/logout` | 退出登录 |
| `categoryTree()` | GET | `/knowledge/category/tree` | 分类树 |
| `articlePage(params)` | GET | `/knowledge/article/page` | 文章分页 |
| `getArticleDetail(id)` | GET | `/knowledge/article/{id}` | 文章详情 |
| `createArticle(data)` | POST | `/knowledge/article` | 创建文章 |
| `updateArticle(id, data)` | PUT | `/knowledge/article/{id}` | 更新文章 |
| `changeArticleStatus(id, data)` | PUT | `/knowledge/article/{id}/status` | 改状态（发布/下线） |
| `deleteArticle(id)` | DELETE | `/knowledge/article/{id}` | 删除文章 |
| `uploadFile(file, businessInfo)` | POST | `/file/upload` | 通用文件上传（multipart） |
| `consultationsPage(params)` | GET | `/psychological-chat/sessions` | 咨询会话分页 |
| `getSessionDetail(sessionId)` | GET | `/psychological-chat/sessions/{sessionId}/messages` | 会话消息列表 |
| `getEmotionalPage(params)` | GET | `/emotion-diary/admin/page` | 后台情绪日志分页 |
| `deleteEmotional(id)` | DELETE | `/emotion-diary/admin/{id}` | 删除情绪日志 |
| `getAnalyticsOverview()` | GET | `/data-analytics/overview` | 后台数据大盘 |

### 10.2 前台接口 — [api/frontend.js](file:///workspace/src/api/frontend.js)

| 函数 | Method | 路径 | 用途 |
| --- | --- | --- | --- |
| `register(data)` | POST | `/user/add` | 注册 |
| `startSession(data)` | POST | `/psychological-chat/session/start` | 创建会话 |
| `getSessionList(params)` | GET | `/psychological-chat/sessions` | 会话列表（与后台共用） |
| `deleteSession(sessionId)` | DELETE | `/psychological-chat/sessions/{sessionId}` | 删除会话 |
| `getSessionMessages(sessionId)` | GET | `/psychological-chat/sessions/{sessionId}/messages` | 历史消息 |
| `getSessionEmotion(sessionId)` | GET | `/psychological-chat/session/{sessionId}/emotion` | 会话情绪分析 |
| `addEmotionDiary(data)` | POST | `/emotion-diary` | 新增情绪日记 |
| `getKnowledgeList(params)` | GET | `/knowledge/article/page` | 知识文章列表 |
| `getKnowledgeDetail(articleId)` | GET | `/knowledge/article/{articleId}` | 知识文章详情 |

### 10.3 流式接口（不走 axios）

| 路径 | 协议 | 用途 |
| --- | --- | --- |
| `POST /api/psychological-chat/stream` | SSE (`text/event-stream`) | AI 心理对话流式回复 |

请求头：`Content-Type: application/json`、`Token`、`Accept: text/event-stream`。
请求体：`{ sessionId, userMessage }`。
事件类型：`done` 标识流结束；其它事件体为 `{ code, data:{ content }, msg }`。

---

## 11. 关键流程图

### 11.1 登录与权限分流

```text
访问任意路径
   │
   ▼
router.beforeEach
   │
   ├─ 无 token ─► /back/* ? ── 是 ─► /auth/login
   │                          └ 否 ─► next()
   │
   └─ 有 token
        │
        ├─ userType=2 (管理员)
        │     ├─ /back/* ? ─ 是 ─► next()
        │     │              └ 否 ─► /back/dashboard
        │
        └─ userType=1 (普通用户)
              ├─ /back/* 或 /auth/* ? ─ 是 ─► /
              │                          └ 否 ─► next()
```

### 11.2 AI 对话流

```text
用户输入 sendMessage()
   │
   ├─ 临时会话 ─► startNewSession(message) ─► startSession(...)
   │                                            │
   │                                  ◄──────────┘
   │                                  sessionId & status
   │                                            │
   └────── 推入用户消息到 messages ◄─────────────┘
                              │
                              ▼
                    startAIResponse(sessionId, msg)
                              │
                              ▼
              fetchEventSource(/api/psychological-chat/stream)
                              │
              onmessage ── 累加 content 到当前 AI 消息
              onmessage(event='done') ─► 终止 + loadSessionEmotion
              onClose / onError ─► loadSessionEmotion / 错误提示
```

### 11.3 文章新增 / 编辑

```text
点击「新增」 ─► dialogVisible=true ─► ArticleDialog 弹窗
                                   │
                                   │ 填写表单
                                   ▼
                          beforeUpload 校验 (image/*, <2MB)
                                   │
                                   ▼
                  uploadFile (multipart) ─► 后端返回 filePath
                                   │
                                   ▼
                  imageUrl = fileBaseUrl + filePath
                  formData.coverImage = filePath
                                   │
                                   ▼
            提交 ─► 新增：createArticle({...formData, id: businessId})
                    编辑：updateArticle(id, submitData)
                                   │
                                   ▼
                  emit('success') ─► 父组件 handleSearch() 刷新
```

---

## 12. 项目运行与构建

### 12.1 环境要求
- Node.js 18+（vite 7 推荐 20+）
- npm / pnpm / yarn 任一

### 12.2 本地开发

```bash
# 安装依赖
npm install

# 启动开发服务器（默认 http://localhost:5173 ）
npm run dev
```

> 默认代理目标为 `http://159.75.169.224:1235`，如需更换，修改 [vite.config.js](file:///workspace/vite.config.js#L14-L21)。

### 12.3 生产构建

```bash
npm run build      # 产物输出到 dist/
npm run preview    # 本地预览构建结果
```

### 12.4 必要的后端依赖

前端无后端代码，必须能访问以下服务（已硬编码在配置中）：

| 资源 | 地址 | 用途 |
| --- | --- | --- |
| 后端 API | `http://159.75.169.224:1235`（通过 `/api` 代理） | 全部业务接口 |
| 文件服务 | `http://159.75.169.224:1235` | 图片 / 封面的静态根（见 `fileBaseUrl`） |

### 12.5 登录测试账号

仓库未提供测试账号，需要从后端获取。登录后 `userType`：

- `1` → 普通用户，进入 `/`
- `2` → 管理员，进入 `/back/dashboard`

---

## 13. 约定与编码规范

### 13.1 命名 & 风格
- 文件命名：组件用 `PascalCase.vue`（如 `ArticleDialog.vue`），视图层用 `camelCase.vue`（如 `consultation.vue`），但实际混用 `pageHead.vue` / `login.vue` 等，引用时注意大小写。
- 组件统一使用 Vue 3 `<script setup>`。
- 状态管理以 Composition API 函数式 store 写法。
- 样式以 `lang="scss" scoped` 为主，全局仅在 `style.css` 中做 reset。

### 13.2 路由 / 权限
- 后台路由全部以 `/back` 开头，前台以 `/` 开头，鉴权以 `/auth` 开头。
- 路由 `meta.title` / `meta.icon` 用于后台侧边栏生成。
- 路由守卫是唯一的权限边界，前端不做菜单级细粒度控制。

### 13.3 接口调用
- 所有普通 HTTP 接口走 `@/utils/request`。
- 业务错误处理集中在响应拦截器；业务代码无需重复 try/catch。
- AI 流式对话绕过 axios，直接用 `fetchEventSource`。

### 13.4 鉴权 Token
- 存储：`localStorage.token`（注意：XSS 风险，敏感场景建议迁移到 httpOnly cookie）。
- 注入：请求拦截器统一写入 `headers['token']`。
- 失效：响应拦截器 `code === -1` 时清除并跳转登录。

### 13.5 富文本 / Markdown
- 后台使用 [RichTextEditor](file:///workspace/src/components/RichTextEditor.vue)（wangEditor）写文章。
- 前台 AI 回复使用 [MarkdownRenderer](file:///workspace/src/views/MarkdownRenderer.vue) 渲染（自实现）。

---

### 附录 A · 全局常量

| 名称 | 来源 | 值 |
| --- | --- | --- |
| `fileBaseUrl` | [config/index.js](file:///workspace/src/config/index.js) | `http://159.75.169.224:1235` |
| API `baseURL` | [utils/request.js](file:///workspace/src/utils/request.js) | `/api`（代理到 `http://159.75.169.224:1235`） |
| `userType=1` | 登录返回 / 路由守卫 | 普通用户 |
| `userType=2` | 登录返回 / 路由守卫 | 管理员 |
| 文章状态 | 业务 | `0 草稿 / 1 已发布 / 2 ?` |
| 风险等级 | 业务 | `0 正常 / 1 关注 / 2 预警 / 3 危机` |

### 附录 B · 已知问题 / 待优化

1. [Sidebar.vue](file:///workspace/src/components/Sidebar.vue#L39-L43) `selectMenu` 内 `router.push(key)` 后又 `router.push(\`${path}/${index}\`)`，路径拼接异常。
2. [register.vue](file:///workspace/src/views/register.vue#L79-L88) 与响应拦截器返回约定不一致，应直接 `register(formData).then(() => ...)`。
3. [dashboard.vue](file:///workspace/src/views/dashboard.vue) 未在组件卸载时 `chart.dispose()`，存在 ECharts 内存泄漏风险。
4. 路由守卫只校验 `userType`，未做接口级 401 之外的细粒度权限。
5. Token 存于 `localStorage`，XSS 风险高，建议改 httpOnly cookie。
6. 全局错误处理仅在响应拦截器中处理业务 `code`，缺少全局 `errorHandler`（组件渲染异常 / 异步错误）。

---

> 文档结束。如需进一步深入某个模块（例如把 AI 对话状态机单独画图、把后台管理细化到字段级别），请告知。
