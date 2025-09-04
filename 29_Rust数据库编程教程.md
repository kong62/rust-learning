# Rust 教程 29：数据库编程

## 数据库编程概述

数据库是现代应用的核心组件。Rust 提供了丰富的数据库生态系统，支持 SQL 和 NoSQL 数据库，具有出色的性能和类型安全特性。

### 数据库编程核心概念

- **SQL 数据库** - 关系型数据库操作
- **NoSQL 数据库** - 文档、键值对数据库
- **ORM 框架** - 对象关系映射
- **连接池** - 数据库连接管理
- **事务处理** - 数据一致性保证

### 依赖配置

```toml
# Cargo.toml
[dependencies]
# SQL 数据库
sqlx = { version = "0.7", features = ["runtime-tokio-rustls", "sqlite", "postgres", "mysql", "chrono", "uuid"] }
diesel = { version = "2.1", features = ["sqlite", "postgres", "chrono"] }

# NoSQL 数据库
mongodb = "2.7"
redis = { version = "0.24", features = ["tokio-comp"] }

# 序列化
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
chrono = { version = "0.4", features = ["serde"] }
uuid = { version = "1.0", features = ["v4", "serde"] }

# 异步运行时
tokio = { version = "1.0", features = ["full"] }
```

## SQLite 数据库操作

### 使用 SQLx

```rust
use sqlx::{sqlite::SqlitePool, Row};
use serde::{Deserialize, Serialize};
use chrono::{DateTime, Utc};

#[derive(Debug, Serialize, Deserialize)]
struct User {
    id: i64,
    name: String,
    email: String,
    created_at: DateTime<Utc>,
}

// 数据库连接和初始化
async fn setup_database() -> Result<SqlitePool, sqlx::Error> {
    println!("=== SQLite 数据库设置 ===");
    
    // 创建连接池
    let pool = SqlitePool::connect("sqlite:example.db").await?;
    
    // 创建表
    sqlx::query(
        r#"
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            email TEXT UNIQUE NOT NULL,
            created_at DATETIME DEFAULT CURRENT_TIMESTAMP
        )
        "#
    )
    .execute(&pool)
    .await?;
    
    println!("数据库初始化完成");
    Ok(pool)
}

// 插入数据
async fn create_user(pool: &SqlitePool, name: &str, email: &str) -> Result<i64, sqlx::Error> {
    let result = sqlx::query(
        "INSERT INTO users (name, email) VALUES (?, ?)"
    )
    .bind(name)
    .bind(email)
    .execute(pool)
    .await?;
    
    let user_id = result.last_insert_rowid();
    println!("创建用户成功，ID: {}", user_id);
    
    Ok(user_id)
}

// 查询数据
async fn get_user_by_id(pool: &SqlitePool, id: i64) -> Result<Option<User>, sqlx::Error> {
    let row = sqlx::query(
        "SELECT id, name, email, created_at FROM users WHERE id = ?"
    )
    .bind(id)
    .fetch_optional(pool)
    .await?;
    
    if let Some(row) = row {
        let user = User {
            id: row.get("id"),
            name: row.get("name"),
            email: row.get("email"),
            created_at: row.get("created_at"),
        };
        Ok(Some(user))
    } else {
        Ok(None)
    }
}

// 查询所有用户
async fn list_users(pool: &SqlitePool) -> Result<Vec<User>, sqlx::Error> {
    let rows = sqlx::query(
        "SELECT id, name, email, created_at FROM users ORDER BY created_at DESC"
    )
    .fetch_all(pool)
    .await?;
    
    let users: Vec<User> = rows.iter().map(|row| User {
        id: row.get("id"),
        name: row.get("name"),
        email: row.get("email"),
        created_at: row.get("created_at"),
    }).collect();
    
    Ok(users)
}

// 更新数据
async fn update_user(pool: &SqlitePool, id: i64, name: &str, email: &str) -> Result<bool, sqlx::Error> {
    let result = sqlx::query(
        "UPDATE users SET name = ?, email = ? WHERE id = ?"
    )
    .bind(name)
    .bind(email)
    .bind(id)
    .execute(pool)
    .await?;
    
    Ok(result.rows_affected() > 0)
}

// 删除数据
async fn delete_user(pool: &SqlitePool, id: i64) -> Result<bool, sqlx::Error> {
    let result = sqlx::query("DELETE FROM users WHERE id = ?")
        .bind(id)
        .execute(pool)
        .await?;
    
    Ok(result.rows_affected() > 0)
}

// SQLite 示例
async fn sqlite_example() -> Result<(), Box<dyn std::error::Error>> {
    println!("=== SQLite 操作示例 ===");
    
    let pool = setup_database().await?;
    
    // 创建用户
    let user_id = create_user(&pool, "张三", "zhangsan@example.com").await?;
    create_user(&pool, "李四", "lisi@example.com").await?;
    
    // 查询用户
    if let Some(user) = get_user_by_id(&pool, user_id).await? {
        println!("查询到用户: {:?}", user);
    }
    
    // 列出所有用户
    let users = list_users(&pool).await?;
    println!("所有用户 ({} 个):", users.len());
    for user in users {
        println!("  - {}: {}", user.name, user.email);
    }
    
    // 更新用户
    if update_user(&pool, user_id, "张三丰", "zhangsan@example.com").await? {
        println!("用户更新成功");
    }
    
    Ok(())
}
```

### 事务处理

```rust
use sqlx::Transaction;

// 事务示例
async fn transfer_money(
    pool: &SqlitePool,
    from_user: i64,
    to_user: i64,
    amount: f64,
) -> Result<(), sqlx::Error> {
    println!("=== 事务处理示例 ===");
    
    // 开始事务
    let mut tx: Transaction<sqlx::Sqlite> = pool.begin().await?;
    
    // 检查余额
    let from_balance: f64 = sqlx::query_scalar(
        "SELECT balance FROM accounts WHERE user_id = ?"
    )
    .bind(from_user)
    .fetch_one(&mut *tx)
    .await?;
    
    if from_balance < amount {
        // 回滚事务
        tx.rollback().await?;
        return Err(sqlx::Error::RowNotFound);
    }
    
    // 扣款
    sqlx::query("UPDATE accounts SET balance = balance - ? WHERE user_id = ?")
        .bind(amount)
        .bind(from_user)
        .execute(&mut *tx)
        .await?;
    
    // 入账
    sqlx::query("UPDATE accounts SET balance = balance + ? WHERE user_id = ?")
        .bind(amount)
        .bind(to_user)
        .execute(&mut *tx)
        .await?;
    
    // 提交事务
    tx.commit().await?;
    
    println!("转账成功: {} -> {}, 金额: {}", from_user, to_user, amount);
    Ok(())
}
```

## PostgreSQL 数据库操作

### 连接和基本操作

```rust
use sqlx::postgres::PgPool;

// PostgreSQL 连接
async fn postgres_example() -> Result<(), sqlx::Error> {
    println!("=== PostgreSQL 操作示例 ===");
    
    // 连接数据库
    let pool = PgPool::connect("postgresql://username:password@localhost/database").await?;
    
    // 创建表
    sqlx::query(
        r#"
        CREATE TABLE IF NOT EXISTS products (
            id SERIAL PRIMARY KEY,
            name VARCHAR NOT NULL,
            price DECIMAL(10,2) NOT NULL,
            category VARCHAR,
            created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
        )
        "#
    )
    .execute(&pool)
    .await?;
    
    // 插入数据
    let product_id: i32 = sqlx::query_scalar(
        "INSERT INTO products (name, price, category) VALUES ($1, $2, $3) RETURNING id"
    )
    .bind("笔记本电脑")
    .bind(5999.99)
    .bind("电子产品")
    .fetch_one(&pool)
    .await?;
    
    println!("创建产品成功，ID: {}", product_id);
    
    // 查询数据
    let products: Vec<(i32, String, f64)> = sqlx::query_as(
        "SELECT id, name, price FROM products WHERE category = $1"
    )
    .bind("电子产品")
    .fetch_all(&pool)
    .await?;
    
    println!("电子产品列表:");
    for (id, name, price) in products {
        println!("  {} - {}: ¥{}", id, name, price);
    }
    
    Ok(())
}
```

## NoSQL 数据库操作

### MongoDB 操作

```rust
use mongodb::{Client, Collection, bson::doc};
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct Article {
    #[serde(rename = "_id", skip_serializing_if = "Option::is_none")]
    id: Option<mongodb::bson::oid::ObjectId>,
    title: String,
    content: String,
    author: String,
    tags: Vec<String>,
    created_at: chrono::DateTime<chrono::Utc>,
}

// MongoDB 操作
async fn mongodb_example() -> Result<(), Box<dyn std::error::Error>> {
    println!("=== MongoDB 操作示例 ===");
    
    // 连接数据库
    let client = Client::with_uri_str("mongodb://localhost:27017").await?;
    let db = client.database("blog");
    let collection: Collection<Article> = db.collection("articles");
    
    // 插入文档
    let article = Article {
        id: None,
        title: "Rust 数据库编程".to_string(),
        content: "这是一篇关于 Rust 数据库编程的文章...".to_string(),
        author: "张三".to_string(),
        tags: vec!["rust".to_string(), "database".to_string()],
        created_at: chrono::Utc::now(),
    };
    
    let insert_result = collection.insert_one(article, None).await?;
    println!("插入文档成功，ID: {:?}", insert_result.inserted_id);
    
    // 查询文档
    let filter = doc! { "author": "张三" };
    let articles: Vec<Article> = collection.find(filter, None).await?.try_collect().await?;
    
    println!("找到 {} 篇文章:", articles.len());
    for article in articles {
        println!("  - {}: {}", article.title, article.author);
    }
    
    // 更新文档
    let filter = doc! { "title": "Rust 数据库编程" };
    let update = doc! { "$set": { "content": "更新后的内容..." } };
    let update_result = collection.update_one(filter, update, None).await?;
    println!("更新了 {} 个文档", update_result.modified_count);
    
    Ok(())
}
```

### Redis 操作

```rust
use redis::{Client, Commands, Connection};

// Redis 操作
async fn redis_example() -> Result<(), Box<dyn std::error::Error>> {
    println!("=== Redis 操作示例 ===");
    
    // 连接 Redis
    let client = Client::open("redis://127.0.0.1/")?;
    let mut con: Connection = client.get_connection()?;
    
    // 字符串操作
    let _: () = con.set("user:1:name", "张三")?;
    let name: String = con.get("user:1:name")?;
    println!("用户名: {}", name);
    
    // 哈希操作
    let _: () = con.hset_multiple("user:1", &[
        ("name", "张三"),
        ("email", "zhangsan@example.com"),
        ("age", "25")
    ])?;
    
    let user_info: std::collections::HashMap<String, String> = con.hgetall("user:1")?;
    println!("用户信息: {:?}", user_info);
    
    // 列表操作
    let _: () = con.lpush("tasks", "任务1")?;
    let _: () = con.lpush("tasks", "任务2")?;
    let _: () = con.lpush("tasks", "任务3")?;
    
    let tasks: Vec<String> = con.lrange("tasks", 0, -1)?;
    println!("任务列表: {:?}", tasks);
    
    // 设置过期时间
    let _: () = con.expire("user:1", 3600)?; // 1小时后过期
    
    Ok(())
}
```

## 连接池管理

### 数据库连接池

```rust
use sqlx::sqlite::SqlitePoolOptions;
use std::time::Duration;

// 连接池配置
async fn connection_pool_example() -> Result<(), sqlx::Error> {
    println!("=== 连接池管理示例 ===");
    
    let pool = SqlitePoolOptions::new()
        .max_connections(10)                    // 最大连接数
        .min_connections(2)                     // 最小连接数
        .acquire_timeout(Duration::from_secs(30)) // 获取连接超时
        .idle_timeout(Duration::from_secs(600))   // 空闲连接超时
        .max_lifetime(Duration::from_secs(1800))  // 连接最大生命周期
        .connect("sqlite:example.db")
        .await?;
    
    println!("连接池创建成功");
    
    // 并发使用连接池
    let mut handles = Vec::new();
    
    for i in 0..5 {
        let pool_clone = pool.clone();
        let handle = tokio::spawn(async move {
            let result = sqlx::query("SELECT COUNT(*) as count FROM users")
                .fetch_one(&pool_clone)
                .await;
            
            match result {
                Ok(row) => {
                    let count: i64 = row.get("count");
                    println!("任务 {} - 用户数量: {}", i, count);
                }
                Err(e) => println!("任务 {} 失败: {}", i, e),
            }
        });
        
        handles.push(handle);
    }
    
    // 等待所有任务完成
    for handle in handles {
        handle.await.unwrap();
    }
    
    Ok(())
}
```

## ORM 框架使用

### Diesel ORM

```rust
// 注意：这需要 diesel_cli 工具和迁移文件
use diesel::prelude::*;
use diesel::sqlite::SqliteConnection;

// 模型定义
#[derive(Queryable, Debug)]
struct User {
    id: i32,
    name: String,
    email: String,
}

#[derive(Insertable)]
#[diesel(table_name = users)]
struct NewUser<'a> {
    name: &'a str,
    email: &'a str,
}

// 表结构定义（通常在 schema.rs 中）
table! {
    users (id) {
        id -> Integer,
        name -> Text,
        email -> Text,
    }
}

// Diesel 操作示例
fn diesel_example() -> Result<(), Box<dyn std::error::Error>> {
    println!("=== Diesel ORM 示例 ===");
    
    let mut connection = SqliteConnection::establish("example.db")?;
    
    // 插入数据
    let new_user = NewUser {
        name: "王五",
        email: "wangwu@example.com",
    };
    
    diesel::insert_into(users::table)
        .values(&new_user)
        .execute(&mut connection)?;
    
    // 查询数据
    let results = users::table
        .limit(5)
        .load::<User>(&mut connection)?;
    
    println!("用户列表:");
    for user in results {
        println!("  {} - {}: {}", user.id, user.name, user.email);
    }
    
    Ok(())
}
```

## 实际应用案例

### 用户管理系统

```rust
use sqlx::SqlitePool;
use serde::{Deserialize, Serialize};
use chrono::{DateTime, Utc};

#[derive(Debug, Serialize, Deserialize)]
struct User {
    id: i64,
    username: String,
    email: String,
    password_hash: String,
    created_at: DateTime<Utc>,
    updated_at: DateTime<Utc>,
}

#[derive(Debug, Deserialize)]
struct CreateUserRequest {
    username: String,
    email: String,
    password: String,
}

struct UserService {
    pool: SqlitePool,
}

impl UserService {
    async fn new(database_url: &str) -> Result<Self, sqlx::Error> {
        let pool = SqlitePool::connect(database_url).await?;
        
        // 创建用户表
        sqlx::query(
            r#"
            CREATE TABLE IF NOT EXISTS users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                username TEXT UNIQUE NOT NULL,
                email TEXT UNIQUE NOT NULL,
                password_hash TEXT NOT NULL,
                created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
                updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
            )
            "#
        )
        .execute(&pool)
        .await?;
        
        Ok(UserService { pool })
    }
    
    async fn create_user(&self, request: CreateUserRequest) -> Result<i64, sqlx::Error> {
        // 简单的密码哈希（实际应用中应使用 bcrypt 等）
        let password_hash = format!("hash_{}", request.password);
        
        let result = sqlx::query(
            r#"
            INSERT INTO users (username, email, password_hash)
            VALUES (?, ?, ?)
            "#
        )
        .bind(&request.username)
        .bind(&request.email)
        .bind(&password_hash)
        .execute(&self.pool)
        .await?;
        
        Ok(result.last_insert_rowid())
    }
    
    async fn get_user_by_username(&self, username: &str) -> Result<Option<User>, sqlx::Error> {
        let row = sqlx::query(
            "SELECT id, username, email, password_hash, created_at, updated_at FROM users WHERE username = ?"
        )
        .bind(username)
        .fetch_optional(&self.pool)
        .await?;
        
        if let Some(row) = row {
            Ok(Some(User {
                id: row.get("id"),
                username: row.get("username"),
                email: row.get("email"),
                password_hash: row.get("password_hash"),
                created_at: row.get("created_at"),
                updated_at: row.get("updated_at"),
            }))
        } else {
            Ok(None)
        }
    }
    
    async fn list_users(&self, limit: i64) -> Result<Vec<User>, sqlx::Error> {
        let rows = sqlx::query(
            "SELECT id, username, email, password_hash, created_at, updated_at FROM users LIMIT ?"
        )
        .bind(limit)
        .fetch_all(&self.pool)
        .await?;
        
        let users = rows.iter().map(|row| User {
            id: row.get("id"),
            username: row.get("username"),
            email: row.get("email"),
            password_hash: row.get("password_hash"),
            created_at: row.get("created_at"),
            updated_at: row.get("updated_at"),
        }).collect();
        
        Ok(users)
    }
    
    async fn update_user_email(&self, user_id: i64, new_email: &str) -> Result<bool, sqlx::Error> {
        let result = sqlx::query(
            "UPDATE users SET email = ?, updated_at = CURRENT_TIMESTAMP WHERE id = ?"
        )
        .bind(new_email)
        .bind(user_id)
        .execute(&self.pool)
        .await?;
        
        Ok(result.rows_affected() > 0)
    }
    
    async fn delete_user(&self, user_id: i64) -> Result<bool, sqlx::Error> {
        let result = sqlx::query("DELETE FROM users WHERE id = ?")
            .bind(user_id)
            .execute(&self.pool)
            .await?;
        
        Ok(result.rows_affected() > 0)
    }
}

// 用户管理系统示例
async fn user_management_example() -> Result<(), Box<dyn std::error::Error>> {
    println!("=== 用户管理系统示例 ===");
    
    let user_service = UserService::new("sqlite:users.db").await?;
    
    // 创建用户
    let create_request = CreateUserRequest {
        username: "admin".to_string(),
        email: "admin@example.com".to_string(),
        password: "password123".to_string(),
    };
    
    let user_id = user_service.create_user(create_request).await?;
    println!("创建用户成功，ID: {}", user_id);
    
    // 查询用户
    if let Some(user) = user_service.get_user_by_username("admin").await? {
        println!("查询到用户: {}", user.username);
    }
    
    // 更新用户邮箱
    if user_service.update_user_email(user_id, "newemail@example.com").await? {
        println!("用户邮箱更新成功");
    }
    
    // 列出所有用户
    let users = user_service.list_users(10).await?;
    println!("用户列表 ({} 个):", users.len());
    for user in users {
        println!("  - {}: {}", user.username, user.email);
    }
    
    Ok(())
}
```

### 缓存系统

```rust
use redis::{Client, Commands, Connection};
use serde_json;

struct CacheService {
    redis_client: Client,
}

impl CacheService {
    fn new(redis_url: &str) -> Result<Self, redis::RedisError> {
        let client = Client::open(redis_url)?;
        Ok(CacheService { redis_client: client })
    }
    
    fn set<T: Serialize>(&self, key: &str, value: &T, ttl: usize) -> Result<(), Box<dyn std::error::Error>> {
        let mut con: Connection = self.redis_client.get_connection()?;
        let json_value = serde_json::to_string(value)?;
        
        let _: () = con.set_ex(key, json_value, ttl)?;
        Ok(())
    }
    
    fn get<T: for<'de> Deserialize<'de>>(&self, key: &str) -> Result<Option<T>, Box<dyn std::error::Error>> {
        let mut con: Connection = self.redis_client.get_connection()?;
        
        match con.get::<&str, String>(key) {
            Ok(json_str) => {
                let value: T = serde_json::from_str(&json_str)?;
                Ok(Some(value))
            }
            Err(redis::RedisError { kind: redis::ErrorKind::TypeError, .. }) => Ok(None),
            Err(e) => Err(Box::new(e)),
        }
    }
    
    fn delete(&self, key: &str) -> Result<bool, redis::RedisError> {
        let mut con: Connection = self.redis_client.get_connection()?;
        let result: i32 = con.del(key)?;
        Ok(result > 0)
    }
}

// 缓存系统示例
fn cache_example() -> Result<(), Box<dyn std::error::Error>> {
    println!("=== 缓存系统示例 ===");
    
    let cache = CacheService::new("redis://127.0.0.1/")?;
    
    // 缓存用户信息
    let user = User {
        id: 1,
        username: "testuser".to_string(),
        email: "test@example.com".to_string(),
        password_hash: "hash123".to_string(),
        created_at: Utc::now(),
        updated_at: Utc::now(),
    };
    
    cache.set("user:1", &user, 3600)?; // 缓存1小时
    println!("用户信息已缓存");
    
    // 从缓存获取用户信息
    if let Some(cached_user) = cache.get::<User>("user:1")? {
        println!("从缓存获取用户: {}", cached_user.username);
    }
    
    // 删除缓存
    if cache.delete("user:1")? {
        println!("缓存已删除");
    }
    
    Ok(())
}
```

## 练习题

### 基础练习

1. **学生管理系统**
   - 设计学生和课程表结构
   - 实现学生信息的增删改查
   - 添加成绩管理功能

2. **博客系统**
   - 创建文章和评论表
   - 实现文章发布和查询
   - 添加标签和分类功能

3. **任务管理器**
   - 设计任务表结构
   - 实现任务的创建和状态更新
   - 添加任务优先级和截止日期

### 进阶练习

4. **电商系统**
   - 设计商品、订单、用户表
   - 实现购物车功能
   - 添加库存管理和订单处理

5. **聊天系统**
   - 设计用户和消息表
   - 实现消息存储和查询
   - 添加群组聊天功能

6. **内容管理系统**
   - 实现用户权限管理
   - 添加内容审核功能
   - 集成全文搜索

### 高级练习

7. **分布式缓存系统**
   - 实现多级缓存策略
   - 添加缓存一致性保证
   - 实现缓存预热和失效

8. **数据分析平台**
   - 设计时序数据存储
   - 实现数据聚合和统计
   - 添加实时数据处理

## 总结

数据库编程是现代应用开发的核心技能，通过本教程你应该掌握：

### 核心技能
- SQL 和 NoSQL 数据库操作
- 数据库连接池管理
- 事务处理和数据一致性
- ORM 框架的使用

### 实践能力
- 设计合理的数据库结构
- 实现高效的数据查询和更新
- 处理并发访问和性能优化
- 集成缓存系统提升性能

### 高级应用
- 分布式数据库架构
- 数据迁移和备份策略
- 数据安全和权限控制
- 大数据处理和分析

掌握这些技能将让你能够构建可靠、高性能的数据驱动应用！