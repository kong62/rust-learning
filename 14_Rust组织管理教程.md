# Rust 教程 14：组织管理

## 组织管理概述

Rust 提供了强大的模块系统来组织代码，包括模块（modules）、包（packages）、单元包（crates）等概念。良好的代码组织能够提高代码的可维护性、可重用性和可测试性。

```rust
// 简单的模块示例
mod math {
    pub fn add(a: i32, b: i32) -> i32 {
        a + b
    }
    
    pub fn multiply(a: i32, b: i32) -> i32 {
        a * b
    }
}

fn main() {
    let sum = math::add(5, 3);
    let product = math::multiply(4, 6);
    
    println!("5 + 3 = {}", sum);
    println!("4 × 6 = {}", product);
}
```

## 模块系统基础

### 内联模块
```rust
// 在同一文件中定义模块
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {
            println!("添加到等待列表");
        }
        
        fn seat_at_table() {
            println!("安排座位");
        }
    }
    
    mod serving {
        fn take_order() {
            println!("接受订单");
        }
        
        fn serve_order() {
            println!("上菜");
        }
        
        pub fn take_payment() {
            println!("收款");
        }
    }
}

// 使用模块
pub fn eat_at_restaurant() {
    // 绝对路径
    crate::front_of_house::hosting::add_to_waitlist();
    
    // 相对路径
    front_of_house::hosting::add_to_waitlist();
    
    // 访问同级模块
    front_of_house::serving::take_payment();
}

fn main() {
    eat_at_restaurant();
}
```

### 文件模块
```rust
// src/main.rs
mod garden;  // 声明模块，对应 src/garden.rs 或 src/garden/mod.rs

use garden::vegetables::Asparagus;

fn main() {
    let plant = Asparagus {};
    println!("我在种植 {:?}!", plant);
}

// src/garden.rs
pub mod vegetables;  // 声明子模块

// src/garden/vegetables.rs
#[derive(Debug)]
pub struct Asparagus {}

impl Asparagus {
    pub fn new() -> Self {
        Self {}
    }
    
    pub fn grow(&self) {
        println!("芦笋正在生长...");
    }
}
```

### 模块树和路径
```rust
// 模块树结构示例
mod restaurant {
    pub mod front_of_house {
        pub mod hosting {
            pub fn add_to_waitlist() {}
            pub fn seat_at_table() {}
        }
        
        pub mod serving {
            pub fn take_order() {}
            pub fn serve_order() {}
            pub fn take_payment() {}
        }
    }
    
    mod back_of_house {
        pub struct Breakfast {
            pub toast: String,
            seasonal_fruit: String,  // 私有字段
        }
        
        impl Breakfast {
            pub fn summer(toast: &str) -> Breakfast {
                Breakfast {
                    toast: String::from(toast),
                    seasonal_fruit: String::from("桃子"),
                }
            }
        }
        
        pub enum Appetizer {
            Soup,
            Salad,
        }
        
        fn fix_incorrect_order() {
            cook_order();
            super::front_of_house::serving::serve_order();  // 使用 super
        }
        
        fn cook_order() {}
    }
}

pub fn eat_at_restaurant() {
    // 访问公共结构体
    let mut meal = restaurant::back_of_house::Breakfast::summer("黑麦面包");
    meal.toast = String::from("小麦面包");  // 可以修改公共字段
    // meal.seasonal_fruit = String::from("蓝莓");  // 错误！私有字段
    
    // 访问公共枚举
    let order1 = restaurant::back_of_house::Appetizer::Soup;
    let order2 = restaurant::back_of_house::Appetizer::Salad;
}

fn main() {
    eat_at_restaurant();
}
```

## use 关键字和路径

### 基本 use 用法
```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {
            println!("添加到等待列表");
        }
    }
}

// 引入模块
use crate::front_of_house::hosting;

// 引入函数（不推荐，除非避免命名冲突）
use crate::front_of_house::hosting::add_to_waitlist;

// 引入结构体、枚举等（推荐）
use std::collections::HashMap;
use std::fmt::Result;
use std::io::Result as IoResult;  // 使用别名避免冲突

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();  // 推荐方式
    add_to_waitlist();           // 不推荐，不清楚来源
    
    let mut map = HashMap::new();
    map.insert(1, 2);
}

fn main() {
    eat_at_restaurant();
}
```

### 嵌套路径和 glob 操作符
```rust
// 嵌套路径
use std::cmp::Ordering;
use std::io;
// 可以简化为：
use std::{cmp::Ordering, io};

// 引入 self
use std::io;
use std::io::Write;
// 可以简化为：
use std::io::{self, Write};

// glob 操作符（谨慎使用）
use std::collections::*;

fn main() {
    let mut map = HashMap::new();  // 来自 std::collections::*
    map.insert("key", "value");
    
    println!("{:?}", map);
}
```

### 重新导出
```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {
            println!("添加到等待列表");
        }
    }
}

// 重新导出，使外部代码可以直接使用
pub use crate::front_of_house::hosting;

// 现在外部代码可以使用 restaurant::hosting::add_to_waitlist()
// 而不需要知道内部的 front_of_house 模块
```

## 包和 Crate

### Cargo.toml 配置
```toml
[package]
name = "my_project"
version = "0.1.0"
edition = "2021"
authors = ["Your Name <your.email@example.com>"]
description = "A sample Rust project"
license = "MIT"
repository = "https://github.com/username/my_project"

[dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1.0", features = ["full"] }
clap = "4.0"

[dev-dependencies]
criterion = "0.4"

[build-dependencies]
cc = "1.0"

[[bin]]
name = "main"
path = "src/main.rs"

[[bin]]
name = "helper"
path = "src/bin/helper.rs"

[lib]
name = "my_project"
path = "src/lib.rs"
```

### 库 Crate 结构
```rust
// src/lib.rs - 库的根文件
pub mod config;
pub mod database;
pub mod utils;

pub use config::Config;
pub use database::Database;

// 库的公共 API
pub fn initialize() -> Result<(), Box<dyn std::error::Error>> {
    println!("初始化库...");
    Ok(())
}

#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_initialize() {
        assert!(initialize().is_ok());
    }
}

// src/config.rs
use std::collections::HashMap;

#[derive(Debug, Clone)]
pub struct Config {
    settings: HashMap<String, String>,
}

impl Config {
    pub fn new() -> Self {
        Self {
            settings: HashMap::new(),
        }
    }
    
    pub fn set(&mut self, key: String, value: String) {
        self.settings.insert(key, value);
    }
    
    pub fn get(&self, key: &str) -> Option<&String> {
        self.settings.get(key)
    }
}

impl Default for Config {
    fn default() -> Self {
        Self::new()
    }
}

// src/database.rs
use crate::config::Config;

pub struct Database {
    connection_string: String,
}

impl Database {
    pub fn new(config: &Config) -> Self {
        let connection_string = config
            .get("database_url")
            .cloned()
            .unwrap_or_else(|| "sqlite::memory:".to_string());
        
        Self { connection_string }
    }
    
    pub fn connect(&self) -> Result<(), String> {
        println!("连接到数据库: {}", self.connection_string);
        Ok(())
    }
}

// src/utils.rs
pub mod string_utils {
    pub fn capitalize(s: &str) -> String {
        let mut chars = s.chars();
        match chars.next() {
            None => String::new(),
            Some(first) => first.to_uppercase().collect::<String>() + chars.as_str(),
        }
    }
    
    pub fn reverse(s: &str) -> String {
        s.chars().rev().collect()
    }
}

pub mod math_utils {
    pub fn gcd(mut a: u64, mut b: u64) -> u64 {
        while b != 0 {
            let temp = b;
            b = a % b;
            a = temp;
        }
        a
    }
    
    pub fn lcm(a: u64, b: u64) -> u64 {
        a * b / gcd(a, b)
    }
}
```

### 二进制 Crate
```rust
// src/main.rs - 主二进制文件
use my_project::{Config, Database, initialize};
use my_project::utils::{string_utils, math_utils};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 初始化库
    initialize()?;
    
    // 使用配置
    let mut config = Config::new();
    config.set("database_url".to_string(), "postgresql://localhost/mydb".to_string());
    
    // 使用数据库
    let db = Database::new(&config);
    db.connect()?;
    
    // 使用工具函数
    let text = "hello world";
    println!("原文: {}", text);
    println!("首字母大写: {}", string_utils::capitalize(text));
    println!("反转: {}", string_utils::reverse(text));
    
    let a = 48;
    let b = 18;
    println!("gcd({}, {}) = {}", a, b, math_utils::gcd(a, b));
    println!("lcm({}, {}) = {}", a, b, math_utils::lcm(a, b));
    
    Ok(())
}

// src/bin/helper.rs - 额外的二进制文件
use my_project::utils::string_utils;

fn main() {
    let args: Vec<String> = std::env::args().collect();
    
    if args.len() != 2 {
        eprintln!("用法: {} <文本>", args[0]);
        std::process::exit(1);
    }
    
    let text = &args[1];
    println!("处理文本: {}", text);
    println!("首字母大写: {}", string_utils::capitalize(text));
    println!("反转: {}", string_utils::reverse(text));
}
```

## 工作空间

### 工作空间配置
```toml
# Cargo.toml (工作空间根目录)
[workspace]
members = [
    "core",
    "web",
    "cli",
]

[workspace.dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1.0", features = ["full"] }

# core/Cargo.toml
[package]
name = "core"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { workspace = true }

# web/Cargo.toml
[package]
name = "web"
version = "0.1.0"
edition = "2021"

[dependencies]
core = { path = "../core" }
tokio = { workspace = true }

# cli/Cargo.toml
[package]
name = "cli"
version = "0.1.0"
edition = "2021"

[dependencies]
core = { path = "../core" }
clap = "4.0"
```

### 工作空间示例
```rust
// core/src/lib.rs - 核心库
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct User {
    pub id: u64,
    pub name: String,
    pub email: String,
}

impl User {
    pub fn new(id: u64, name: String, email: String) -> Self {
        Self { id, name, email }
    }
}

pub trait UserRepository {
    fn create_user(&mut self, user: User) -> Result<(), String>;
    fn get_user(&self, id: u64) -> Option<&User>;
    fn list_users(&self) -> Vec<&User>;
}

pub struct InMemoryUserRepository {
    users: std::collections::HashMap<u64, User>,
}

impl InMemoryUserRepository {
    pub fn new() -> Self {
        Self {
            users: std::collections::HashMap::new(),
        }
    }
}

impl UserRepository for InMemoryUserRepository {
    fn create_user(&mut self, user: User) -> Result<(), String> {
        if self.users.contains_key(&user.id) {
            return Err("用户已存在".to_string());
        }
        self.users.insert(user.id, user);
        Ok(())
    }
    
    fn get_user(&self, id: u64) -> Option<&User> {
        self.users.get(&id)
    }
    
    fn list_users(&self) -> Vec<&User> {
        self.users.values().collect()
    }
}

// web/src/main.rs - Web 服务
use core::{User, UserRepository, InMemoryUserRepository};

#[tokio::main]
async fn main() {
    let mut repo = InMemoryUserRepository::new();
    
    // 添加一些用户
    let users = vec![
        User::new(1, "Alice".to_string(), "alice@example.com".to_string()),
        User::new(2, "Bob".to_string(), "bob@example.com".to_string()),
    ];
    
    for user in users {
        if let Err(e) = repo.create_user(user) {
            eprintln!("创建用户失败: {}", e);
        }
    }
    
    println!("Web 服务启动，用户数量: {}", repo.list_users().len());
    
    // 这里可以添加实际的 web 服务器代码
    println!("服务器运行在 http://localhost:8080");
}

// cli/src/main.rs - 命令行工具
use clap::{Arg, Command};
use core::{User, UserRepository, InMemoryUserRepository};

fn main() {
    let matches = Command::new("用户管理CLI")
        .version("1.0")
        .author("Your Name")
        .about("管理用户的命令行工具")
        .subcommand(
            Command::new("add")
                .about("添加用户")
                .arg(Arg::new("id").required(true).help("用户ID"))
                .arg(Arg::new("name").required(true).help("用户名"))
                .arg(Arg::new("email").required(true).help("邮箱"))
        )
        .subcommand(
            Command::new("list")
                .about("列出所有用户")
        )
        .get_matches();
    
    let mut repo = InMemoryUserRepository::new();
    
    match matches.subcommand() {
        Some(("add", sub_matches)) => {
            let id: u64 = sub_matches.get_one::<String>("id").unwrap().parse().unwrap();
            let name = sub_matches.get_one::<String>("name").unwrap().clone();
            let email = sub_matches.get_one::<String>("email").unwrap().clone();
            
            let user = User::new(id, name, email);
            match repo.create_user(user) {
                Ok(()) => println!("用户创建成功"),
                Err(e) => eprintln!("创建用户失败: {}", e),
            }
        }
        Some(("list", _)) => {
            let users = repo.list_users();
            if users.is_empty() {
                println!("没有用户");
            } else {
                for user in users {
                    println!("{}: {} ({})", user.id, user.name, user.email);
                }
            }
        }
        _ => {
            eprintln!("未知命令，使用 --help 查看帮助");
        }
    }
}
```

## 实际项目组织示例

### Web 应用项目结构
```
my_web_app/
├── Cargo.toml
├── src/
│   ├── main.rs
│   ├── lib.rs
│   ├── config/
│   │   ├── mod.rs
│   │   ├── database.rs
│   │   └── server.rs
│   ├── models/
│   │   ├── mod.rs
│   │   ├── user.rs
│   │   └── post.rs
│   ├── handlers/
│   │   ├── mod.rs
│   │   ├── auth.rs
│   │   ├── user.rs
│   │   └── post.rs
│   ├── services/
│   │   ├── mod.rs
│   │   ├── user_service.rs
│   │   └── post_service.rs
│   ├── database/
│   │   ├── mod.rs
│   │   ├── connection.rs
│   │   └── migrations.rs
│   └── utils/
│       ├── mod.rs
│       ├── validation.rs
│       └── encryption.rs
├── tests/
│   ├── integration_tests.rs
│   └── common/
│       └── mod.rs
└── examples/
    └── basic_usage.rs
```

```rust
// src/lib.rs
pub mod config;
pub mod models;
pub mod handlers;
pub mod services;
pub mod database;
pub mod utils;

pub use config::Config;
pub use database::Database;

// 重新导出常用类型
pub mod prelude {
    pub use crate::models::{User, Post};
    pub use crate::services::{UserService, PostService};
    pub use crate::config::Config;
    pub use crate::database::Database;
}

// src/config/mod.rs
pub mod database;
pub mod server;

use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Config {
    pub server: server::ServerConfig,
    pub database: database::DatabaseConfig,
}

impl Config {
    pub fn from_file(path: &str) -> Result<Self, Box<dyn std::error::Error>> {
        let content = std::fs::read_to_string(path)?;
        let config: Config = toml::from_str(&content)?;
        Ok(config)
    }
    
    pub fn from_env() -> Result<Self, Box<dyn std::error::Error>> {
        // 从环境变量加载配置
        todo!("实现从环境变量加载配置")
    }
}

// src/config/server.rs
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ServerConfig {
    pub host: String,
    pub port: u16,
    pub workers: usize,
}

impl Default for ServerConfig {
    fn default() -> Self {
        Self {
            host: "127.0.0.1".to_string(),
            port: 8080,
            workers: 4,
        }
    }
}

// src/config/database.rs
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DatabaseConfig {
    pub url: String,
    pub max_connections: u32,
    pub timeout_seconds: u64,
}

impl Default for DatabaseConfig {
    fn default() -> Self {
        Self {
            url: "sqlite::memory:".to_string(),
            max_connections: 10,
            timeout_seconds: 30,
        }
    }
}

// src/models/mod.rs
pub mod user;
pub mod post;

pub use user::User;
pub use post::Post;

// src/models/user.rs
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct User {
    pub id: u64,
    pub username: String,
    pub email: String,
    pub created_at: chrono::DateTime<chrono::Utc>,
    pub updated_at: chrono::DateTime<chrono::Utc>,
}

impl User {
    pub fn new(username: String, email: String) -> Self {
        let now = chrono::Utc::now();
        Self {
            id: 0, // 将由数据库设置
            username,
            email,
            created_at: now,
            updated_at: now,
        }
    }
    
    pub fn validate(&self) -> Result<(), String> {
        if self.username.is_empty() {
            return Err("用户名不能为空".to_string());
        }
        
        if !self.email.contains('@') {
            return Err("邮箱格式无效".to_string());
        }
        
        Ok(())
    }
}

// src/services/mod.rs
pub mod user_service;
pub mod post_service;

pub use user_service::UserService;
pub use post_service::PostService;

// src/services/user_service.rs
use crate::models::User;
use crate::database::Database;

pub struct UserService {
    db: Database,
}

impl UserService {
    pub fn new(db: Database) -> Self {
        Self { db }
    }
    
    pub async fn create_user(&self, mut user: User) -> Result<User, String> {
        user.validate()?;
        
        // 检查用户名是否已存在
        if self.get_user_by_username(&user.username).await?.is_some() {
            return Err("用户名已存在".to_string());
        }
        
        // 保存到数据库
        self.db.save_user(user).await
    }
    
    pub async fn get_user(&self, id: u64) -> Result<Option<User>, String> {
        self.db.get_user(id).await
    }
    
    pub async fn get_user_by_username(&self, username: &str) -> Result<Option<User>, String> {
        self.db.get_user_by_username(username).await
    }
    
    pub async fn update_user(&self, user: User) -> Result<User, String> {
        user.validate()?;
        self.db.update_user(user).await
    }
    
    pub async fn delete_user(&self, id: u64) -> Result<(), String> {
        self.db.delete_user(id).await
    }
}

// src/handlers/mod.rs
pub mod auth;
pub mod user;
pub mod post;

// src/handlers/user.rs
use crate::models::User;
use crate::services::UserService;

pub struct UserHandler {
    user_service: UserService,
}

impl UserHandler {
    pub fn new(user_service: UserService) -> Self {
        Self { user_service }
    }
    
    pub async fn create_user(&self, user_data: CreateUserRequest) -> Result<User, String> {
        let user = User::new(user_data.username, user_data.email);
        self.user_service.create_user(user).await
    }
    
    pub async fn get_user(&self, id: u64) -> Result<Option<User>, String> {
        self.user_service.get_user(id).await
    }
}

#[derive(serde::Deserialize)]
pub struct CreateUserRequest {
    pub username: String,
    pub email: String,
}

// src/main.rs
use my_web_app::prelude::*;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 加载配置
    let config = Config::from_file("config.toml")
        .or_else(|_| Config::from_env())?;
    
    // 初始化数据库
    let database = Database::new(&config.database).await?;
    
    // 初始化服务
    let user_service = UserService::new(database);
    
    // 启动服务器
    println!("服务器启动在 {}:{}", config.server.host, config.server.port);
    
    Ok(())
}
```

### 游戏引擎项目结构
```
game_engine/
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── core/
│   │   ├── mod.rs
│   │   ├── engine.rs
│   │   ├── time.rs
│   │   └── events.rs
│   ├── graphics/
│   │   ├── mod.rs
│   │   ├── renderer.rs
│   │   ├── shader.rs
│   │   ├── texture.rs
│   │   └── mesh.rs
│   ├── physics/
│   │   ├── mod.rs
│   │   ├── world.rs
│   │   ├── body.rs
│   │   └── collision.rs
│   ├── audio/
│   │   ├── mod.rs
│   │   ├── engine.rs
│   │   └── source.rs
│   ├── input/
│   │   ├── mod.rs
│   │   ├── keyboard.rs
│   │   └── mouse.rs
│   └── math/
│       ├── mod.rs
│       ├── vector.rs
│       ├── matrix.rs
│       └── transform.rs
├── examples/
│   ├── basic_window.rs
│   ├── sprite_rendering.rs
│   └── physics_demo.rs
└── tests/
    ├── integration/
    │   ├── mod.rs
    │   └── engine_tests.rs
    └── unit/
        ├── mod.rs
        ├── math_tests.rs
        └── physics_tests.rs
```

```rust
// src/lib.rs
pub mod core;
pub mod graphics;
pub mod physics;
pub mod audio;
pub mod input;
pub mod math;

// 重新导出核心类型
pub use core::Engine;
pub use math::{Vector2, Vector3, Matrix4, Transform};

// 预导入模块
pub mod prelude {
    pub use crate::core::{Engine, Time, EventSystem};
    pub use crate::graphics::{Renderer, Texture, Mesh};
    pub use crate::physics::{PhysicsWorld, RigidBody};
    pub use crate::math::{Vector2, Vector3, Matrix4, Transform};
    pub use crate::input::{Keyboard, Mouse};
}

// src/core/mod.rs
pub mod engine;
pub mod time;
pub mod events;

pub use engine::Engine;
pub use time::Time;
pub use events::EventSystem;

// src/math/mod.rs
pub mod vector;
pub mod matrix;
pub mod transform;

pub use vector::{Vector2, Vector3};
pub use matrix::Matrix4;
pub use transform::Transform;

// src/math/vector.rs
#[derive(Debug, Clone, Copy, PartialEq)]
pub struct Vector2 {
    pub x: f32,
    pub y: f32,
}

impl Vector2 {
    pub const ZERO: Vector2 = Vector2 { x: 0.0, y: 0.0 };
    pub const ONE: Vector2 = Vector2 { x: 1.0, y: 1.0 };
    
    pub fn new(x: f32, y: f32) -> Self {
        Self { x, y }
    }
    
    pub fn length(&self) -> f32 {
        (self.x * self.x + self.y * self.y).sqrt()
    }
    
    pub fn normalize(&self) -> Self {
        let len = self.length();
        if len > 0.0 {
            Self {
                x: self.x / len,
                y: self.y / len,
            }
        } else {
            *self
        }
    }
}

impl std::ops::Add for Vector2 {
    type Output = Vector2;
    
    fn add(self, other: Vector2) -> Vector2 {
        Vector2 {
            x: self.x + other.x,
            y: self.y + other.y,
        }
    }
}

impl std::ops::Mul<f32> for Vector2 {
    type Output = Vector2;
    
    fn mul(self, scalar: f32) -> Vector2 {
        Vector2 {
            x: self.x * scalar,
            y: self.y * scalar,
        }
    }
}
```

## 测试组织

### 单元测试
```rust
// src/math/vector.rs
#[derive(Debug, Clone, Copy, PartialEq)]
pub struct Vector2 {
    pub x: f32,
    pub y: f32,
}

impl Vector2 {
    pub fn new(x: f32, y: f32) -> Self {
        Self { x, y }
    }
    
    pub fn length(&self) -> f32 {
        (self.x * self.x + self.y * self.y).sqrt()
    }
    
    pub fn dot(&self, other: &Vector2) -> f32 {
        self.x * other.x + self.y * other.y
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_vector_creation() {
        let v = Vector2::new(3.0, 4.0);
        assert_eq!(v.x, 3.0);
        assert_eq!(v.y, 4.0);
    }
    
    #[test]
    fn test_vector_length() {
        let v = Vector2::new(3.0, 4.0);
        assert_eq!(v.length(), 5.0);
    }
    
    #[test]
    fn test_dot_product() {
        let v1 = Vector2::new(1.0, 2.0);
        let v2 = Vector2::new(3.0, 4.0);
        assert_eq!(v1.dot(&v2), 11.0);
    }
}
```

### 集成测试
```rust
// tests/integration_tests.rs
use my_project::prelude::*;

#[test]
fn test_full_workflow() {
    let mut config = Config::new();
    config.set("test_key".to_string(), "test_value".to_string());
    
    let db = Database::new(&config);
    assert!(db.connect().is_ok());
}

#[test]
fn test_user_creation_workflow() {
    // 测试完整的用户创建流程
    let config = Config::default();
    let db = Database::new(&config);
    let user_service = UserService::new(db);
    
    // 这里可以测试异步代码
    // 需要使用 tokio::test 或其他异步测试框架
}

// tests/common/mod.rs - 测试辅助函数
use my_project::Config;

pub fn setup_test_config() -> Config {
    let mut config = Config::new();
    config.set("database_url".to_string(), "sqlite::memory:".to_string());
    config
}

pub fn cleanup_test_data() {
    // 清理测试数据
}
```

## 文档和示例

### 文档注释
```rust
//! # My Project
//! 
//! 这是一个示例项目，展示了 Rust 的模块组织。
//! 
//! ## 快速开始
//! 
//! ```rust
//! use my_project::prelude::*;
//! 
//! let config = Config::new();
//! let db = Database::new(&config);
//! ```

/// 用户配置结构体
/// 
/// 用于存储应用程序的配置信息。
/// 
/// # 示例
/// 
/// ```rust
/// use my_project::Config;
/// 
/// let mut config = Config::new();
/// config.set("key".to_string(), "value".to_string());
/// assert_eq!(config.get("key"), Some(&"value".to_string()));
/// ```
pub struct Config {
    settings: std::collections::HashMap<String, String>,
}

impl Config {
    /// 创建新的配置实例
    /// 
    /// # 示例
    /// 
    /// ```rust
    /// # use my_project::Config;
    /// let config = Config::new();
    /// ```
    pub fn new() -> Self {
        Self {
            settings: std::collections::HashMap::new(),
        }
    }
    
    /// 设置配置项
    /// 
    /// # 参数
    /// 
    /// * `key` - 配置键
    /// * `value` - 配置值
    /// 
    /// # 示例
    /// 
    /// ```rust
    /// # use my_project::Config;
    /// let mut config = Config::new();
    /// config.set("database_url".to_string(), "sqlite::memory:".to_string());
    /// ```
    pub fn set(&mut self, key: String, value: String) {
        self.settings.insert(key, value);
    }
}
```

### 示例代码
```rust
// examples/basic_usage.rs
use my_project::prelude::*;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    println!("基本使用示例");
    
    // 创建配置
    let mut config = Config::new();
    config.set("app_name".to_string(), "示例应用".to_string());
    
    // 初始化数据库
    let db = Database::new(&config);
    db.connect()?;
    
    println!("应用初始化完成！");
    
    Ok(())
}

// examples/advanced_usage.rs
use my_project::{Config, Database, UserService};
use my_project::models::User;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    println!("高级使用示例");
    
    // 从文件加载配置
    let config = Config::from_file("examples/config.toml")?;
    
    // 初始化服务
    let db = Database::new(&config.database).await?;
    let user_service = UserService::new(db);
    
    // 创建用户
    let user = User::new("alice".to_string(), "alice@example.com".to_string());
    let created_user = user_service.create_user(user).await?;
    
    println!("创建用户: {:?}", created_user);
    
    Ok(())
}
```

## 总结

### 组织管理的核心概念
1. **模块系统** - 使用 mod 关键字组织代码
2. **可见性** - 使用 pub 控制访问权限
3. **路径系统** - 绝对路径和相对路径
4. **包管理** - Cargo.toml 配置和依赖管理

### 最佳实践
1. **清晰的结构** - 按功能组织模块
2. **合理的可见性** - 最小化公共接口
3. **重新导出** - 提供便利的 API
4. **文档完善** - 为公共 API 编写文档

### 项目组织原则
```rust
// 好的模块组织
src/
├── lib.rs          // 库入口，重新导出主要类型
├── config/         // 配置相关
├── models/         // 数据模型
├── services/       // 业务逻辑
├── handlers/       // 请求处理
├── database/       // 数据访问
└── utils/          // 工具函数

// 清晰的 API 设计
pub mod prelude {
    pub use crate::models::*;
    pub use crate::services::*;
    pub use crate::config::Config;
}
```

### 常用模式
- **分层架构** - 模型、服务、处理器分离
- **工作空间** - 多个相关包的组织
- **特性导出** - 使用 prelude 模块
- **条件编译** - 使用 cfg 属性

## 下一节预告

下一节我们将学习 **Rust 错误处理** - 深入了解 Result、自定义错误类型和错误处理最佳实践！

---
*记住：良好的代码组织是大型项目成功的关键，合理使用 Rust 的模块系统能让代码更清晰、更易维护！*