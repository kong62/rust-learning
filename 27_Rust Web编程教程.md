# Rust 教程 27：Web 编程

## Web 编程概述

Web 编程是现代应用开发的重要组成部分。Rust 提供了丰富的 Web 开发生态系统，从 HTTP 客户端到 Web 框架，从 WebSocket 到 gRPC，能够构建高性能、安全的 Web 应用。

### Web 编程核心概念

- **HTTP 协议** - Web 通信的基础协议
- **RESTful API** - 资源导向的 API 设计
- **WebSocket** - 实时双向通信
- **gRPC** - 高性能 RPC 框架
- **Web 框架** - 快速构建 Web 应用

### Rust Web 生态

```toml
# Cargo.toml Web 编程依赖
[dependencies]
# HTTP 客户端
reqwest = { version = "0.11", features = ["json"] }

# Web 框架
axum = "0.7"
tokio = { version = "1.0", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# WebSocket
tokio-tungstenite = "0.20"

# gRPC
tonic = "0.10"
prost = "0.12"
```

## HTTP 客户端编程

### 基础 HTTP 请求

```rust
use reqwest;
use serde::{Deserialize, Serialize};
use std::error::Error;

#[derive(Debug, Deserialize)]
struct User {
    id: u32,
    name: String,
    email: String,
}

#[derive(Debug, Serialize)]
struct CreateUser {
    name: String,
    email: String,
}

// 简单的 GET 请求
async fn get_users() -> Result<(), Box<dyn Error>> {
    println!("=== GET 请求示例 ===");
    
    let response = reqwest::get("https://jsonplaceholder.typicode.com/users")
        .await?;
    
    let users: Vec<User> = response.json().await?;
    
    println!("获取到 {} 个用户", users.len());
    for user in users.iter().take(3) {
        println!("- {}: {}", user.name, user.email);
    }
    
    Ok(())
}

// POST 请求
async fn create_user() -> Result<(), Box<dyn Error>> {
    println!("\n=== POST 请求示例 ===");
    
    let client = reqwest::Client::new();
    let new_user = CreateUser {
        name: "张三".to_string(),
        email: "zhangsan@example.com".to_string(),
    };
    
    let response = client
        .post("https://jsonplaceholder.typicode.com/users")
        .json(&new_user)
        .send()
        .await?;
    
    let created_user: User = response.json().await?;
    println!("创建用户成功: {:?}", created_user);
    
    Ok(())
}

// 带错误处理的请求
async fn safe_request() -> Result<(), Box<dyn Error>> {
    println!("\n=== 错误处理示例 ===");
    
    let client = reqwest::Client::new();
    
    match client.get("https://jsonplaceholder.typicode.com/users/999").send().await {
        Ok(response) => {
            if response.status().is_success() {
                let user: User = response.json().await?;
                println!("用户信息: {:?}", user);
            } else {
                println!("请求失败，状态码: {}", response.status());
            }
        }
        Err(e) => {
            println!("网络错误: {}", e);
        }
    }
    
    Ok(())
}
```

### HTTP 客户端封装

```rust
// 简单的 API 客户端
pub struct ApiClient {
    client: reqwest::Client,
    base_url: String,
}

impl ApiClient {
    pub fn new(base_url: String) -> Self {
        let client = reqwest::Client::builder()
            .timeout(std::time::Duration::from_secs(10))
            .build()
            .expect("创建客户端失败");
        
        ApiClient { client, base_url }
    }
    
    pub async fn get<T>(&self, path: &str) -> Result<T, Box<dyn Error>>
    where
        T: for<'de> Deserialize<'de>,
    {
        let url = format!("{}{}", self.base_url, path);
        let response = self.client.get(&url).send().await?;
        
        if response.status().is_success() {
            Ok(response.json().await?)
        } else {
            Err(format!("HTTP 错误: {}", response.status()).into())
        }
    }
    
    pub async fn post<T, R>(&self, path: &str, data: &T) -> Result<R, Box<dyn Error>>
    where
        T: Serialize,
        R: for<'de> Deserialize<'de>,
    {
        let url = format!("{}{}", self.base_url, path);
        let response = self.client.post(&url).json(data).send().await?;
        
        if response.status().is_success() {
            Ok(response.json().await?)
        } else {
            Err(format!("HTTP 错误: {}", response.status()).into())
        }
    }
}

async fn client_demo() -> Result<(), Box<dyn Error>> {
    let client = ApiClient::new("https://jsonplaceholder.typicode.com".to_string());
    
    // 获取用户列表
    let users: Vec<User> = client.get("/users").await?;
    println!("用户数量: {}", users.len());
    
    // 创建新用户
    let new_user = CreateUser {
        name: "李四".to_string(),
        email: "lisi@example.com".to_string(),
    };
    let created: User = client.post("/users", &new_user).await?;
    println!("创建的用户: {:?}", created);
    
    Ok(())
}
```

## HTTP 服务器编程

### 使用 Axum 框架

```rust
use axum::{
    extract::{Path, Query},
    http::StatusCode,
    response::Json,
    routing::{get, post},
    Router,
};
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use tokio::net::TcpListener;

#[derive(Debug, Serialize, Deserialize, Clone)]
struct User {
    id: u32,
    name: String,
    email: String,
}

#[derive(Debug, Deserialize)]
struct CreateUserRequest {
    name: String,
    email: String,
}

#[derive(Debug, Deserialize)]
struct QueryParams {
    limit: Option<usize>,
}

// 简单的内存存储
type UserStore = std::sync::Arc<tokio::sync::Mutex<HashMap<u32, User>>>;

// 路由处理函数
async fn hello() -> &'static str {
    "Hello, Rust Web!"
}

async fn get_user(Path(id): Path<u32>) -> Result<Json<User>, StatusCode> {
    // 模拟数据库查询
    if id == 1 {
        let user = User {
            id: 1,
            name: "张三".to_string(),
            email: "zhangsan@example.com".to_string(),
        };
        Ok(Json(user))
    } else {
        Err(StatusCode::NOT_FOUND)
    }
}

async fn list_users(Query(params): Query<QueryParams>) -> Json<Vec<User>> {
    let limit = params.limit.unwrap_or(10);
    
    let users = vec![
        User { id: 1, name: "张三".to_string(), email: "zhangsan@example.com".to_string() },
        User { id: 2, name: "李四".to_string(), email: "lisi@example.com".to_string() },
    ];
    
    let limited_users: Vec<User> = users.into_iter().take(limit).collect();
    Json(limited_users)
}

async fn create_user(Json(payload): Json<CreateUserRequest>) -> Result<Json<User>, StatusCode> {
    // 简单验证
    if payload.name.is_empty() || payload.email.is_empty() {
        return Err(StatusCode::BAD_REQUEST);
    }
    
    let user = User {
        id: 999, // 模拟生成的 ID
        name: payload.name,
        email: payload.email,
    };
    
    Ok(Json(user))
}

// 启动 Web 服务器
async fn start_web_server() -> Result<(), Box<dyn Error>> {
    println!("=== Axum Web 服务器 ===");
    
    let app = Router::new()
        .route("/", get(hello))
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user));
    
    let listener = TcpListener::bind("127.0.0.1:3000").await?;
    println!("服务器启动在 http://127.0.0.1:3000");
    
    axum::serve(listener, app).await?;
    
    Ok(())
}
```

### 中间件和状态管理

```rust
use axum::{
    extract::State,
    middleware::{self, Next},
    http::Request,
    response::Response,
};
use std::time::Instant;

// 应用状态
#[derive(Clone)]
struct AppState {
    users: UserStore,
    request_count: std::sync::Arc<std::sync::atomic::AtomicUsize>,
}

// 日志中间件
async fn logging_middleware<B>(
    request: Request<B>,
    next: Next<B>,
) -> Response {
    let start = Instant::now();
    let method = request.method().clone();
    let uri = request.uri().clone();
    
    let response = next.run(request).await;
    
    let duration = start.elapsed();
    println!("{} {} - {}ms", method, uri, duration.as_millis());
    
    response
}

// 计数中间件
async fn counter_middleware<B>(
    State(state): State<AppState>,
    request: Request<B>,
    next: Next<B>,
) -> Response {
    state.request_count.fetch_add(1, std::sync::atomic::Ordering::SeqCst);
    next.run(request).await
}

// 获取统计信息
async fn get_stats(State(state): State<AppState>) -> Json<serde_json::Value> {
    let count = state.request_count.load(std::sync::atomic::Ordering::SeqCst);
    let users_count = state.users.lock().await.len();
    
    Json(serde_json::json!({
        "request_count": count,
        "users_count": users_count
    }))
}

async fn advanced_web_server() -> Result<(), Box<dyn Error>> {
    println!("=== 高级 Web 服务器 ===");
    
    let state = AppState {
        users: std::sync::Arc::new(tokio::sync::Mutex::new(HashMap::new())),
        request_count: std::sync::Arc::new(std::sync::atomic::AtomicUsize::new(0)),
    };
    
    let app = Router::new()
        .route("/", get(hello))
        .route("/stats", get(get_stats))
        .layer(middleware::from_fn_with_state(state.clone(), counter_middleware))
        .layer(middleware::from_fn(logging_middleware))
        .with_state(state);
    
    let listener = TcpListener::bind("127.0.0.1:3001").await?;
    println!("高级服务器启动在 http://127.0.0.1:3001");
    
    axum::serve(listener, app).await?;
    
    Ok(())
}
```

## WebSocket 编程

### WebSocket 服务器

```rust
use axum::{
    extract::ws::{Message, WebSocket, WebSocketUpgrade},
    response::Response,
};
use futures_util::{SinkExt, StreamExt};
use std::sync::Arc;
use tokio::sync::broadcast;

// WebSocket 处理
async fn websocket_handler(ws: WebSocketUpgrade) -> Response {
    ws.on_upgrade(handle_socket)
}

async fn handle_socket(socket: WebSocket) {
    let (mut sender, mut receiver) = socket.split();
    
    // 发送欢迎消息
    if sender.send(Message::Text("欢迎连接 WebSocket!".to_string())).await.is_err() {
        return;
    }
    
    // 处理消息
    while let Some(msg) = receiver.next().await {
        match msg {
            Ok(Message::Text(text)) => {
                println!("收到消息: {}", text);
                
                // 回显消息
                let response = format!("回显: {}", text);
                if sender.send(Message::Text(response)).await.is_err() {
                    break;
                }
            }
            Ok(Message::Close(_)) => {
                println!("WebSocket 连接关闭");
                break;
            }
            Err(e) => {
                println!("WebSocket 错误: {}", e);
                break;
            }
            _ => {}
        }
    }
}

// WebSocket 聊天室
type Clients = Arc<tokio::sync::Mutex<Vec<tokio::sync::mpsc::UnboundedSender<String>>>>;

async fn chat_websocket_handler(
    ws: WebSocketUpgrade,
    State(clients): State<Clients>,
) -> Response {
    ws.on_upgrade(move |socket| handle_chat_socket(socket, clients))
}

async fn handle_chat_socket(socket: WebSocket, clients: Clients) {
    let (mut sender, mut receiver) = socket.split();
    let (tx, mut rx) = tokio::sync::mpsc::unbounded_channel();
    
    // 添加到客户端列表
    clients.lock().await.push(tx);
    
    // 发送消息任务
    let send_task = tokio::spawn(async move {
        while let Some(msg) = rx.recv().await {
            if sender.send(Message::Text(msg)).await.is_err() {
                break;
            }
        }
    });
    
    // 接收消息任务
    let clients_clone = clients.clone();
    let receive_task = tokio::spawn(async move {
        while let Some(msg) = receiver.next().await {
            if let Ok(Message::Text(text)) = msg {
                // 广播给所有客户端
                let mut clients_guard = clients_clone.lock().await;
                clients_guard.retain(|client| {
                    client.send(text.clone()).is_ok()
                });
            }
        }
    });
    
    // 等待任务完成
    tokio::select! {
        _ = send_task => {},
        _ = receive_task => {},
    }
}

async fn websocket_server() -> Result<(), Box<dyn Error>> {
    println!("=== WebSocket 服务器 ===");
    
    let clients: Clients = Arc::new(tokio::sync::Mutex::new(Vec::new()));
    
    let app = Router::new()
        .route("/ws", get(websocket_handler))
        .route("/chat", get(chat_websocket_handler))
        .with_state(clients);
    
    let listener = TcpListener::bind("127.0.0.1:3002").await?;
    println!("WebSocket 服务器启动在 ws://127.0.0.1:3002");
    
    axum::serve(listener, app).await?;
    
    Ok(())
}
```

### WebSocket 客户端

```rust
use tokio_tungstenite::{connect_async, tungstenite::Message};
use futures_util::{SinkExt, StreamExt};
use url::Url;

async fn websocket_client() -> Result<(), Box<dyn Error>> {
    println!("=== WebSocket 客户端 ===");
    
    let url = Url::parse("ws://127.0.0.1:3002/ws")?;
    let (ws_stream, _) = connect_async(url).await?;
    let (mut write, mut read) = ws_stream.split();
    
    // 发送消息
    write.send(Message::Text("Hello WebSocket!".to_string())).await?;
    
    // 接收消息
    if let Some(msg) = read.next().await {
        match msg? {
            Message::Text(text) => println!("收到: {}", text),
            _ => {}
        }
    }
    
    Ok(())
}
```

## gRPC 编程

### 定义 Protocol Buffers

```proto
// user.proto
syntax = "proto3";

package user;

service UserService {
    rpc GetUser(GetUserRequest) returns (User);
    rpc CreateUser(CreateUserRequest) returns (User);
    rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);
}

message User {
    uint32 id = 1;
    string name = 2;
    string email = 3;
}

message GetUserRequest {
    uint32 id = 1;
}

message CreateUserRequest {
    string name = 1;
    string email = 2;
}

message ListUsersRequest {
    uint32 limit = 1;
}

message ListUsersResponse {
    repeated User users = 1;
}
```

### gRPC 服务器

```rust
use tonic::{transport::Server, Request, Response, Status};

// 生成的代码（通常在 build.rs 中生成）
pub mod user {
    tonic::include_proto!("user");
}

use user::{
    user_service_server::{UserService, UserServiceServer},
    User, GetUserRequest, CreateUserRequest, ListUsersRequest, ListUsersResponse,
};

#[derive(Default)]
pub struct MyUserService;

#[tonic::async_trait]
impl UserService for MyUserService {
    async fn get_user(
        &self,
        request: Request<GetUserRequest>,
    ) -> Result<Response<User>, Status> {
        let req = request.into_inner();
        
        if req.id == 1 {
            let user = User {
                id: 1,
                name: "张三".to_string(),
                email: "zhangsan@example.com".to_string(),
            };
            Ok(Response::new(user))
        } else {
            Err(Status::not_found("用户未找到"))
        }
    }
    
    async fn create_user(
        &self,
        request: Request<CreateUserRequest>,
    ) -> Result<Response<User>, Status> {
        let req = request.into_inner();
        
        let user = User {
            id: 999,
            name: req.name,
            email: req.email,
        };
        
        Ok(Response::new(user))
    }
    
    async fn list_users(
        &self,
        request: Request<ListUsersRequest>,
    ) -> Result<Response<ListUsersResponse>, Status> {
        let req = request.into_inner();
        let limit = req.limit.min(100) as usize;
        
        let users = vec![
            User { id: 1, name: "张三".to_string(), email: "zhangsan@example.com".to_string() },
            User { id: 2, name: "李四".to_string(), email: "lisi@example.com".to_string() },
        ];
        
        let limited_users = users.into_iter().take(limit).collect();
        
        Ok(Response::new(ListUsersResponse {
            users: limited_users,
        }))
    }
}

async fn grpc_server() -> Result<(), Box<dyn Error>> {
    println!("=== gRPC 服务器 ===");
    
    let addr = "127.0.0.1:50051".parse()?;
    let user_service = MyUserService::default();
    
    println!("gRPC 服务器启动在 {}", addr);
    
    Server::builder()
        .add_service(UserServiceServer::new(user_service))
        .serve(addr)
        .await?;
    
    Ok(())
}
```

### gRPC 客户端

```rust
use user::{
    user_service_client::UserServiceClient,
    GetUserRequest, CreateUserRequest, ListUsersRequest,
};

async fn grpc_client() -> Result<(), Box<dyn Error>> {
    println!("=== gRPC 客户端 ===");
    
    let mut client = UserServiceClient::connect("http://127.0.0.1:50051").await?;
    
    // 获取用户
    let request = tonic::Request::new(GetUserRequest { id: 1 });
    let response = client.get_user(request).await?;
    println!("用户信息: {:?}", response.into_inner());
    
    // 创建用户
    let request = tonic::Request::new(CreateUserRequest {
        name: "王五".to_string(),
        email: "wangwu@example.com".to_string(),
    });
    let response = client.create_user(request).await?;
    println!("创建的用户: {:?}", response.into_inner());
    
    // 列出用户
    let request = tonic::Request::new(ListUsersRequest { limit: 10 });
    let response = client.list_users(request).await?;
    println!("用户列表: {:?}", response.into_inner());
    
    Ok(())
}
```

## Web 框架比较

### Axum vs Warp vs Actix-web

```rust
// Axum 示例（推荐）
use axum::{routing::get, Router};

async fn axum_example() {
    let app = Router::new()
        .route("/", get(|| async { "Hello Axum!" }));
    
    // 启动服务器...
}

// Warp 示例
use warp::Filter;

async fn warp_example() {
    let hello = warp::path::end()
        .map(|| "Hello Warp!");
    
    warp::serve(hello)
        .run(([127, 0, 0, 1], 3030))
        .await;
}

// Actix-web 示例
use actix_web::{web, App, HttpServer, Result};

async fn hello() -> Result<&'static str> {
    Ok("Hello Actix!")
}

async fn actix_example() -> std::io::Result<()> {
    HttpServer::new(|| {
        App::new()
            .route("/", web::get().to(hello))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

## 实际应用案例

### 简单的博客 API

```rust
use axum::{
    extract::{Path, Query, State},
    http::StatusCode,
    response::Json,
    routing::{get, post},
    Router,
};
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::Mutex;

#[derive(Debug, Serialize, Deserialize, Clone)]
struct Post {
    id: u32,
    title: String,
    content: String,
    author: String,
}

#[derive(Debug, Deserialize)]
struct CreatePost {
    title: String,
    content: String,
    author: String,
}

#[derive(Debug, Deserialize)]
struct PostQuery {
    author: Option<String>,
    limit: Option<usize>,
}

type PostStore = Arc<Mutex<HashMap<u32, Post>>>;

#[derive(Clone)]
struct BlogState {
    posts: PostStore,
    next_id: Arc<Mutex<u32>>,
}

// API 处理函数
async fn list_posts(
    Query(query): Query<PostQuery>,
    State(state): State<BlogState>,
) -> Json<Vec<Post>> {
    let posts = state.posts.lock().await;
    let mut result: Vec<Post> = posts.values().cloned().collect();
    
    // 按作者筛选
    if let Some(author) = query.author {
        result.retain(|post| post.author == author);
    }
    
    // 限制数量
    if let Some(limit) = query.limit {
        result.truncate(limit);
    }
    
    Json(result)
}

async fn get_post(
    Path(id): Path<u32>,
    State(state): State<BlogState>,
) -> Result<Json<Post>, StatusCode> {
    let posts = state.posts.lock().await;
    
    match posts.get(&id) {
        Some(post) => Ok(Json(post.clone())),
        None => Err(StatusCode::NOT_FOUND),
    }
}

async fn create_post(
    State(state): State<BlogState>,
    Json(payload): Json<CreatePost>,
) -> Result<Json<Post>, StatusCode> {
    if payload.title.is_empty() || payload.content.is_empty() {
        return Err(StatusCode::BAD_REQUEST);
    }
    
    let id = {
        let mut next_id = state.next_id.lock().await;
        let id = *next_id;
        *next_id += 1;
        id
    };
    
    let post = Post {
        id,
        title: payload.title,
        content: payload.content,
        author: payload.author,
    };
    
    state.posts.lock().await.insert(id, post.clone());
    
    Ok(Json(post))
}

async fn blog_api() -> Result<(), Box<dyn Error>> {
    println!("=== 博客 API 服务器 ===");
    
    let state = BlogState {
        posts: Arc::new(Mutex::new(HashMap::new())),
        next_id: Arc::new(Mutex::new(1)),
    };
    
    let app = Router::new()
        .route("/posts", get(list_posts).post(create_post))
        .route("/posts/:id", get(get_post))
        .with_state(state);
    
    let listener = TcpListener::bind("127.0.0.1:3003").await?;
    println!("博客 API 启动在 http://127.0.0.1:3003");
    
    axum::serve(listener, app).await?;
    
    Ok(())
}
```

## 练习题

### 基础练习

1. **HTTP 客户端**
   - 实现一个天气 API 客户端
   - 支持获取不同城市的天气信息
   - 添加错误处理和重试机制

2. **简单 Web 服务**
   - 使用 Axum 创建一个待办事项 API
   - 支持增删改查操作
   - 添加数据验证

3. **WebSocket 聊天**
   - 实现一个简单的聊天室
   - 支持多用户同时在线
   - 添加用户昵称功能

### 进阶练习

4. **RESTful API**
   - 设计一个图书管理系统 API
   - 实现用户认证和权限控制
   - 添加分页和搜索功能

5. **实时通知系统**
   - 使用 WebSocket 实现通知推送
   - 支持不同类型的通知
   - 添加离线消息存储

6. **微服务通信**
   - 使用 gRPC 实现服务间通信
   - 设计用户服务和订单服务
   - 添加服务发现机制

### 高级练习

7. **Web 应用框架**
   - 基于 Axum 构建完整的 Web 应用
   - 集成数据库和缓存
   - 实现 API 文档生成

8. **性能监控系统**
   - 实现 Web 服务性能监控
   - 收集请求指标和错误统计
   - 提供实时监控面板

## 总结

Web 编程是现代应用开发的核心技能，通过本教程你应该掌握：

### 核心技能
- HTTP 客户端和服务器编程
- RESTful API 设计和实现
- WebSocket 实时通信
- gRPC 高性能 RPC 通信

### 实践能力
- 使用现代 Web 框架构建应用
- 处理并发请求和状态管理
- 实现中间件和错误处理
- 设计可扩展的 Web 架构

### 高级应用
- 微服务架构设计
- 实时系统开发
- 性能优化和监控
- 安全性和认证机制

掌握这些技能将让你能够构建现代化的 Web 应用和微服务系统！