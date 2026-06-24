# Cloudreve Code Wiki

## 项目概述

Cloudreve 是一款支持多家云存储驱动的开源公有云文件系统，采用 Go + Gin + ent (后端) 和 React + Redux + Material-UI (前端) 构建。

**项目地址**: https://github.com/cloudreve/cloudreve

**技术栈**:
- 后端: Go 1.25+ / Gin / ent ORM
- 前端: React / Redux / Material-UI / TypeScript
- 数据库: SQLite, MySQL, PostgreSQL, MSSQL
- 缓存: Redis / Memory

---

## 项目架构

```
cloudreve/
├── application/          # 应用入口与常量定义
├── ent/                  # ORM 模型定义 (ent schema)
├── middleware/           # Gin 中间件
├── pkg/                  # 核心功能包
│   ├── auth/            # 认证相关
│   ├── balancer/       # 负载均衡
│   ├── cache/          # 缓存驱动
│   ├── cluster/        # 集群节点管理
│   ├── conf/           # 配置管理
│   ├── downloader/     # 离线下载 (Aria2/qBittorrent)
│   ├── filemanager/    # 文件管理器
│   │   ├── driver/    # 存储驱动适配器
│   │   ├── chunk/     # 分片上传
│   │   ├── encrypt/   # 加密
│   │   └── fs/        # 文件系统抽象
│   ├── hashid/         # HashID 工具
│   ├── logging/        # 日志
│   ├── queue/          # 任务队列
│   ├── serializer/     # API 响应序列化
│   ├── task/           # 任务管理
│   ├── webdav/         # WebDAV 协议实现
│   └── util/           # 工具函数
├── routers/            # 路由定义
│   └── controllers/    # 控制器
├── service/            # 业务逻辑层
│   ├── admin/         # 管理后台
│   ├── basic/         # 基础服务
│   ├── callback/      # 回调处理
│   ├── explorer/      # 文件浏览/操作
│   ├── node/          # 节点管理
│   ├── oauth/         # OAuth 集成
│   ├── setting/       # 设置管理
│   ├── share/         # 分享功能
│   └── user/          # 用户管理
├── inventory/          # 依赖注入容器
└── assets @           # 前端子模块
```

---

## 核心模块详解

### 1. 应用入口 (application/)

#### application.go

主入口文件，定义 `Server` 接口和 `server` 结构体。

**关键结构体**:

```go
type Server interface {
    Start() error
    PrintBanner()
    Close()
}

type server struct {
    dep         dependency.Dep      // 依赖注入容器
    logger      logging.Logger     // 日志实例
    dbClient    *ent.Client        // 数据库客户端
    config      conf.ConfigProvider // 配置提供者
    server      *http.Server       // HTTP 服务器
    pprofServer *http.Server       // 性能分析服务器
    kv          cache.Driver      // KV 缓存
    mailQueue   email.Driver      // 邮件队列
}
```

**启动流程**:
1. 初始化 Gin (调试/生产模式)
2. 初始化缓存 (Redis/Memory)
3. 初始化数据库连接
4. 锁定系统初始化
5. 初始化 OneDrive 凭证
6. 注册定时任务
7. 初始化邮件队列
8. 启动各类任务队列
9. 启动节点池
10. 初始化路由并启动 HTTP 服务器

**运行模式**:
- `MasterMode`: 主节点模式，运行完整功能
- `SlaveMode`: 从节点模式，仅处理文件传输和下载任务

---

### 2. 路由层 (routers/)

#### router.go

基于 Gin 框架的路由初始化，支持 Master 和 Slave 两种模式。

**主要路由组**:

| 路由组 | 说明 |
|--------|------|
| `/api/v1` | 主 API 路由 |
| `/dav` | WebDAV 路由 |
| `/fs` | 文件服务路由 |
| `/slave` | 从节点通信路由 |

**关键中间件**:
- `SignRequired`: 请求签名验证
- `CurrentUser`: 获取当前登录用户
- `LoginRequired`: 登录验证
- `IsAdmin`: 管理员验证
- `WebDAVAuth`: WebDAV 认证
- `CORS`: 跨域支持

#### controllers/

控制器层，处理 HTTP 请求并调用 Service 层。

| 文件 | 职责 |
|------|------|
| `admin.go` | 管理后台 API |
| `callback.go` | 存储回调处理 |
| `directory.go` | 目录操作 |
| `file.go` | 文件操作 |
| `share.go` | 分享功能 API |
| `user.go` | 用户认证 API |
| `upload.go` | 上传处理 |
| `viewer.go` | 文件预览 |

---

### 3. 中间件层 (middleware/)

#### auth.go - 认证中间件

```go
// 请求签名验证
func SignRequired(authInstance auth.Auth) gin.HandlerFunc

// 获取当前登录用户
func CurrentUser() gin.HandlerFunc

// 登录验证
func LoginRequired() gin.HandlerFunc

// WebDAV 认证
func WebDAVAuth() gin.HandlerFunc

// 上传会话验证
func UseUploadSession(policyType types.PolicyType) gin.HandlerFunc

// 管理员验证
func IsAdmin() gin.HandlerFunc
```

#### common.go - 通用中间件

- 请求日志记录
- 错误处理
- 请求ID生成

#### session.go - 会话管理

- Session 存储与读取
- Flash 消息

#### file.go - 文件相关中间件

- 上传进度追踪
- 文件类型检测

#### frontend.go - 前端相关中间件

- 静态文件服务
- SPA 支持

#### share_preview.go - 分享预览中间件

- 外链有效性验证
- 访问权限检查

---

### 4. 服务层 (service/)

#### explorer/ - 文件浏览服务

| 文件 | 说明 |
|------|------|
| `entity.go` | 文件实体操作 |
| `file.go` | 文件操作 (上传/下载/删除/复制/移动) |
| `upload.go` | 上传处理逻辑 |
| `viewer.go` | 文件预览处理 |
| `metadata.go` | 元数据提取 |
| `workflows.go` | 工作流处理 |
| `response.go` | API 响应构建 |

#### user/ - 用户服务

- 用户注册/登录
- 密码重置
- 用户组管理
- WebDAV 账号管理

#### admin/ - 管理后台服务

- 系统设置
- 用户管理
- 存储策略管理
- 节点管理
- 任务管理
- 分享管理

#### share/ - 分享服务

- 创建分享链接
- 分享权限管理
- 分享有效期

#### node/ - 节点服务

- 节点注册
- 节点状态监控
- 节点通信

#### oauth/ - OAuth 服务

- OneDrive OAuth
- 其他 OAuth 提供商集成

#### setting/ - 设置服务

- 系统配置读写
- 存储策略配置

#### callback/ - 回调服务

- 阿里云 OSS 回调
- 其他云存储回调处理

#### basic/ - 基础服务

- 站点信息
- 验证码
- 邮箱验证

---

### 5. 数据模型层 (ent/)

使用 ent ORM 定义所有数据模型。

#### 主要实体

| 实体 | 说明 |
|------|------|
| `User` | 用户 |
| `Group` | 用户组 |
| `File` | 文件记录 |
| `Folder` | 目录记录 |
| `Share` | 分享记录 |
| `StoragePolicy` | 存储策略 |
| `Node` | 节点 |
| `Task` | 任务 |
| `D DavAccount` | WebDAV 账号 |
| `UploadSession` | 上传会话 |
| `thumb_task` | 缩略图任务 |

#### schema/ 目录

定义 ent schema 文件:
- `user.go`, `group.go`, `file.go`, `folder.go`
- `share.go`, `storage_policy.go`, `node.go`
- `task.go`, `davaccount.go`, `directlink.go`

---

### 6. 存储驱动 (pkg/filemanager/driver/)

存储策略适配器接口定义在 `driver/handler.go`:

```go
type Handler interface {
    Put(ctx context.Context, file *fs.UploadRequest) error      // 上传
    Delete(ctx context.Context, files ...string) ([]string, error) // 删除
    Open(ctx context.Context, path string) (*os.File, error)   // 打开文件
    LocalPath(ctx context.Context, path string) string         // 本地路径
    Thumb(ctx context.Context, expire *time.Time, ext string, e fs.Entity) (string, error) // 缩略图
    Source(ctx context.Context, e fs.Entity, args *GetSourceArgs) (string, error) // 获取外链
    Token(ctx context.Context, uploadSession *fs.UploadSession, file *fs.UploadRequest) (*fs.UploadCredential, error) // 获取上传凭证
    CancelToken(ctx context.Context, uploadSession *fs.UploadSession) error // 取消上传
    CompleteUpload(ctx context.Context, session *fs.UploadSession) error // 完成上传
    List(ctx context.Context, base string, onProgress ListProgressFunc, recursive bool) ([]fs.PhysicalObject, error) // 列出文件
    Capabilities() *Capabilities // 获取驱动能力
    MediaMeta(ctx context.Context, path, ext, language string) ([]MediaMeta, error) // 提取媒体元数据
}
```

#### 已实现的存储驱动

| 驱动 | 路径 | 说明 |
|------|------|------|
| Local | `driver/local/` | 本地存储 |
| OneDrive | `driver/onedrive/` | OneDrive (包括世纪互联版) |
| S3 | `driver/s3/` | S3 兼容协议 (AWS S3, MinIO 等) |
| OSS | `driver/oss/` | 阿里云 OSS |
| COS | `driver/cos/` | 腾讯云 COS |
| OBS | `driver/obs/` | 华为云 OBS |
| KS3 | `driver/ks3/` | 金山云 KS3 |
| Qiniu | `driver/qiniu/` | 七牛 Kodo |
| Upyun | `driver/upyun/` | 又拍云 |
| Remote | `driver/remote/` | 远程节点存储 |

#### Capabilities 驱动能力

```go
type Capabilities struct {
    StaticFeatures        *boolset.BooleanSet  // 静态功能开关
    MaxSourceExpire      time.Duration        // 最大外链有效期
    MinSourceExpire      time.Duration        // 最小外链有效期
    MediaMetaSupportedExts []string           // 支持提取元数据的文件扩展名
    MediaMetaProxy       bool                 // 是否代理提取元数据
    ThumbSupportedExts   []string             // 支持缩略图的文件扩展名
    ThumbSupportAllExts  bool                 // 是否支持所有文件缩略图
    ThumbMaxSize         int64                // 缩略图最大尺寸
    ThumbProxy           bool                 // 是否代理生成缩略图
    BrowserRelayedDownload bool               // 是否通过浏览器中转下载
}
```

---

### 7. 文件系统 (pkg/filemanager/fs/)

核心文件对象定义。

#### fs.go

```go
// PhysicalObject 物理文件对象
type PhysicalObject struct {
    Name      string    // 文件名
    Path      string    // 存储路径
    Size      int64     // 文件大小
    ModTime   time.Time // 修改时间
    IsFolder  bool      // 是否为目录
}

// UploadRequest 上传请求
type UploadRequest struct {
    FileName    string            // 文件名
    FileSize    int64             // 文件大小
    SavePath    string            // 保存路径
    VirtualPath string            // 虚拟路径
    Policy      *ent.StoragePolicy // 存储策略
    Parent      *ent.Folder       // 父目录
    UID         uint              // 用户ID
}

// UploadSession 上传会话
type UploadSession struct {
    UID         uint
    Policy      *ent.StoragePolicy
    FileName    string
    FileSize    int64
    SavePath    string
    VirtualPath string
    Parent      uint
    Key         string
    Credential  *UploadCredential
    LifeTime    time.Time
    callback    string
}
```

#### dbfs/ - 数据库文件系统

实现基于数据库的文件操作逻辑。

---

### 8. 集群管理 (pkg/cluster/)

#### node.go - 节点接口

```go
type Node interface {
    fs.StatelessUploadManager
    ID() int
    Name() string
    IsMaster() bool
    CreateTask(ctx context.Context, taskType string, state string) (int, error)
    GetTask(ctx context.Context, id int, clearOnComplete bool) (*SlaveTaskSummary, error)
    CleanupFolders(ctx context.Context, folders ...string) error
    AuthInstance() auth.Auth
    CreateDownloader(ctx context.Context, c request.Client, settings setting.Provider) (downloader.Downloader, error)
    Settings(ctx context.Context) *types.NodeSetting
}
```

#### pool.go - 节点池

管理所有可用节点，支持负载均衡。

---

### 9. 离线下载 (pkg/downloader/)

#### downloader.go - 下载器接口

```go
type Downloader interface {
    Add(urls []string, options Options) error
    GetTasks() ([]Task, error)
    GetTask(id string) (*Task, error)
    Cancel(id string) error
    Delete(id string) error
}
```

#### aria2/ - Aria2 集成

支持 Aria2 RPC 协议进行离线下载。

#### qbittorrent/ - qBittorrent 集成

支持 qBittorrent WebUI 协议。

#### slave/ - 从节点下载

处理从节点的文件下载任务。

---

### 10. WebDAV (pkg/webdav/)

完整的 WebDAV 协议实现，支持所有存储策略。

**主要文件**:
- `webdav.go` - WebDAV 服务端
- `file.go` - 文件操作
- `lock.go` - 锁机制
- `prop.go` - 属性处理
- `xml.go` - XML 解析

---

### 11. 缓存 (pkg/cache/)

#### driver.go - 缓存接口

```go
type Driver interface {
    Get(key string) (interface{}, bool)
    Set(key string, value interface{}) error
    SetNX(key string, value interface{}) (bool, error)
    Delete(key string) error
    Exists(key string) bool
    Incr(key string) (int64, error)
    GetMulti(keys ...string) ([]interface{}, bool)
    SetMulti(map[string]interface{}) error
    Clear() error
    Persist(path string) error
}
```

#### redis.go - Redis 驱动

生产环境推荐使用，支持分布式缓存。

#### memo.go - 内存驱动

开发/小规模部署使用，数据存储在内存中。

---

### 12. 配置管理 (pkg/conf/)

#### types.go - 配置结构

```go
type System struct {
    Mode          SysMode  // master/slave
    Listen        string   // 监听地址
    Debug         bool     // 调试模式
    SessionSecret string   // Session 密钥
    GracePeriod   int      // 优雅关闭超时
    ProxyHeader   string   // 代理头
    LogLevel      string   // 日志级别
    Pprof         string   // pprof 地址
}

type Database struct {
    Type        DBType   // sqlite/mysql/postgres/mssql
    User        string
    Password    string
    Host        string
    Name        string
    DBFile      string   // SQLite 数据库文件
    Port        int
    Charset     string
    DatabaseURL string   // 支持 DATABASE_URL
}

type Redis struct {
    Network       string
    Server        string
    Password      string
    DB            string
    UseTLS        bool
    TLSSkipVerify bool
}
```

---

### 13. 依赖注入 (inventory/)

使用依赖注入容器管理所有服务实例。

#### client.go - 客户端接口

```go
type Client interface {
    UserClient() UserClient
    FileClient() FileClient
    ShareClient() ShareClient
    UploadClient() UploadClient
    SettingClient() SettingClient
    NodeClient() NodeClient
    TaskClient() TaskClient
    StorageClient() StorageClient
    TokenAuth() TokenAuth
}
```

#### common.go - 上下文值

存储请求上下文中的用户、会话等信息。

---

### 14. 序列化器 (pkg/serializer/)

#### error.go - 错误响应

```go
type ErrorResp struct {
    Code    int         `json:"code"`
    Msg     string      `json:"msg"`
    Details interface{} `json:"details,omitempty"`
}
```

#### response.go - 成功响应

```go
type Response struct {
    Code int         `json:"code"`
    Data interface{} `json:"data"`
    Msg  string      `json:"msg,omitempty"`
}
```

---

## 依赖关系

```
application/
├── dependency/          # 依赖注入接口定义
└── application.go       # 依赖注入组装

routers/
└── router.go            # → service/*
                         # → middleware/*
                         # → pkg/cluster/*
                         # → pkg/filemanager/*

service/
├── explorer/             # → pkg/filemanager/*
├── user/                # → inventory/
├── admin/               # → inventory/
├── share/               # → inventory/
└── ...                  # → ent/*

pkg/
├── filemanager/
│   ├── driver/          # 存储驱动实现
│   ├── fs/              # 文件系统抽象
│   └── manager/         # 文件管理器
├── cluster/             # → ent/*
├── cache/               # Redis/Memory
├── conf/                # 配置文件
├── serializer/          # API 响应
└── ...

ent/
└── schema/              # 数据库模型定义
```

---

## 启动与运行

### 开发环境

```bash
# 克隆项目
git clone --recurse-submodules https://github.com/cloudreve/cloudreve.git

# 进入目录
cd cloudreve

# 安装前端依赖并构建
cd assets && yarn install && yarn build && cd ..

# 构建后端
go build -o cloudreve .

# 运行
./cloudreve
```

### Docker 部署

```bash
docker run -d \
  --name cloudreve \
  -p 5212:5212 \
  -v /path/to/data:/data/cloudreve \
  cloudreve/cloudreve:latest
```

### 从机模式部署

修改配置文件，设置 `Mode` 为 `slave`，并配置主节点地址和密钥。

---

## API 路由概览

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/v1/user/session` | 用户登录 |
| DELETE | `/api/v1/user/session` | 用户登出 |
| POST | `/api/v1/user/register` | 用户注册 |
| GET | `/api/v1/directory` | 列目录 |
| POST | `/api/v1/file/upload` | 上传文件 |
| POST | `/api/v1/file/mkdir` | 创建目录 |
| POST | `/api/v1/file/move` | 移动文件 |
| POST | `/api/v1/file/copy` | 复制文件 |
| DELETE | `/api/v1/object` | 删除文件 |
| GET | `/api/v1/share` | 分享列表 |
| POST | `/api/v1/share` | 创建分享 |
| GET | `/api/v1/share/:id` | 获取分享详情 |
| GET | `/dav/*path` | WebDAV |
| PUT | `/fs/upload/:sessionId` | 分片上传 |

---

## 前端子模块 (assets/)

**地址**: https://github.com/cloudreve/frontend

**技术栈**: React + TypeScript + Vite + Redux + Material-UI

**目录结构**:
```
frontend/
├── src/
│   ├── components/     # React 组件
│   ├── pages/          # 页面
│   ├── redux/          # Redux store
│   ├── locales/        # 国际化
│   └── utils/          # 工具函数
├── public/             # 静态资源
└── package.json
```

---

## 关键设计模式

### 1. 依赖注入

通过 `inventory` 包实现全应用级别的依赖注入，所有服务通过接口抽象。

### 2. 存储策略模式

使用策略模式支持多种存储后端，通过 `Handler` 接口统一抽象。

### 3. 前后端分离

后端提供 RESTful API，前端通过 AJAX 调用。

### 4. 任务队列

异步任务通过队列处理，避免阻塞主请求。

### 5. 节点集群

支持 Master-Slave 架构，Slave 节点可扩展文件处理能力。
