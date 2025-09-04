# Rust 教程 25：包管理与项目结构

## 包管理概述

Cargo 是 Rust 的官方包管理器和构建工具，提供了项目创建、依赖管理、构建、测试、发布等完整的项目生命周期管理功能。

### Cargo 的核心功能

- **项目管理** - 创建和组织 Rust 项目
- **依赖管理** - 管理外部库和版本
- **构建系统** - 编译和链接代码
- **测试框架** - 运行单元测试和集成测试
- **发布工具** - 发布到 crates.io
- **工作空间** - 管理多包项目

### 基础项目结构

```
my_project/
├── Cargo.toml          # 项目配置文件
├── Cargo.lock          # 依赖锁定文件
├── src/                # 源代码目录
│   ├── main.rs         # 二进制程序入口
│   ├── lib.rs          # 库入口
│   └── bin/            # 额外的二进制程序
├── tests/              # 集成测试
├── examples/           # 示例代码
├── benches/            # 基准测试
└── target/             # 构建输出目录
```

## Cargo.toml 详解

### 基础配置

```toml
# Cargo.toml 基础配置
[package]
name = "my_awesome_project"
version = "0.1.0"
edition = "2021"
authors = ["Your Name <your.email@example.com>"]
license = "MIT OR Apache-2.0"
description = "一个很棒的 Rust 项目"
homepage = "https://github.com/username/my_awesome_project"
repository = "https://github.com/username/my_awesome_project"
documentation = "https://docs.rs/my_awesome_project"
readme = "README.md"
keywords = ["rust", "example", "tutorial"]
categories = ["development-tools"]
exclude = [
    "tests/fixtures/*",
    "*.tmp",
    "docs/internal/*"
]
include = [
    "src/**/*",
    "Cargo.toml",
    "README.md",
    "LICENSE*"
]

# 最低支持的 Rust 版本
rust-version = "1.70"

[lib]
name = "my_awesome_lib"
crate-type = ["lib"]
path = "src/lib.rs"

[[bin]]
name = "my_awesome_cli"
path = "src/bin/cli.rs"

[[bin]]
name = "my_awesome_server"
path = "src/bin/server.rs"

[dependencies]
# 基础依赖
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1.0", features = ["full"] }
clap = { version = "4.0", features = ["derive"] }

# 可选依赖
redis = { version = "0.23", optional = true }
postgres = { version = "0.19", optional = true }

[dev-dependencies]
# 开发和测试依赖
criterion = "0.5"
tempfile = "3.0"
mockall = "0.11"

[build-dependencies]
# 构建脚本依赖
cc = "1.0"

# 功能特性
[features]
default = ["json"]
json = ["serde/json"]
database = ["redis", "postgres"]
full = ["json", "database"]

# 性能优化配置
[profile.release]
opt-level = 3
lto = true
codegen-units = 1
panic = "abort"

[profile.dev]
opt-level = 0
debug = true
split-debuginfo = "unpacked"

# 自定义 profile
[profile.bench]
inherits = "release"
debug = true

# 目标平台配置
[target.'cfg(unix)'.dependencies]
libc = "0.2"

[target.'cfg(windows)'.dependencies]
winapi = { version = "0.3", features = ["winuser"] }

# 补丁和替换
[patch.crates-io]
# 使用本地版本替换 crates.io 上的包
serde = { path = "../serde" }

[replace]
# 完全替换依赖
"foo:0.1.0" = { git = "https://github.com/example/foo" }
```

### 高级配置选项

```toml
# 工作空间配置
[workspace]
members = [
    "core",
    "cli",
    "web",
    "plugins/*"
]
exclude = [
    "old_projects/*"
]
resolver = "2"

# 工作空间依赖
[workspace.dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1.0", features = ["full"] }

# 工作空间元数据
[workspace.metadata]
docs = "https://docs.example.com"

# 自定义元数据
[package.metadata.docs.rs]
all-features = true
rustdoc-args = ["--cfg", "docsrs"]

[package.metadata.playground]
features = ["full"]

# 构建脚本配置
[package.build]
script = "build.rs"

# 示例配置
[[example]]
name = "basic_usage"
path = "examples/basic.rs"
required-features = ["json"]

[[example]]
name = "advanced_usage"
path = "examples/advanced.rs"
required-features = ["full"]

# 基准测试配置
[[bench]]
name = "performance"
harness = false
required-features = ["database"]

# 测试配置
[[test]]
name = "integration"
path = "tests/integration_test.rs"
required-features = ["database"]
```

## 依赖管理

### 版本规范

```toml
[dependencies]
# 精确版本
exact_version = "=1.2.3"

# 兼容版本（默认）
compatible = "1.2.3"      # 等同于 "^1.2.3"
compatible_explicit = "^1.2.3"  # >= 1.2.3, < 2.0.0

# 波浪号版本
tilde = "~1.2.3"          # >= 1.2.3, < 1.3.0
tilde_minor = "~1.2"      # >= 1.2.0, < 1.3.0

# 通配符版本
wildcard = "1.*"          # >= 1.0.0, < 2.0.0
wildcard_minor = "1.2.*"  # >= 1.2.0, < 1.3.0

# 范围版本
range = ">= 1.2.0, < 1.5.0"
range_multiple = ">= 0.1.0, < 0.2.0"

# Git 依赖
git_latest = { git = "https://github.com/user/repo" }
git_branch = { git = "https://github.com/user/repo", branch = "main" }
git_tag = { git = "https://github.com/user/repo", tag = "v1.0.0" }
git_rev = { git = "https://github.com/user/repo", rev = "abc123" }

# 本地路径依赖
local_path = { path = "../my_local_crate" }
local_with_version = { path = "../my_local_crate", version = "0.1.0" }

# 条件依赖
[target.'cfg(windows)'.dependencies]
winapi = "0.3"

[target.'cfg(unix)'.dependencies]
libc = "0.2"

# 可选依赖和特性
[dependencies]
serde = { version = "1.0", optional = true }
tokio = { version = "1.0", optional = true, features = ["rt-multi-thread"] }

[features]
default = []
async = ["tokio"]
serialization = ["serde"]
full = ["async", "serialization"]
```

### 依赖管理最佳实践

```rust
// src/lib.rs - 条件编译示例
#[cfg(feature = "serde")]
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct Config {
    pub name: String,
    pub version: String,
    pub debug: bool,
}

impl Config {
    pub fn new(name: String, version: String) -> Self {
        Config {
            name,
            version,
            debug: cfg!(debug_assertions),
        }
    }
    
    #[cfg(feature = "serde")]
    pub fn from_json(json: &str) -> Result<Self, serde_json::Error> {
        serde_json::from_str(json)
    }
    
    #[cfg(feature = "serde")]
    pub fn to_json(&self) -> Result<String, serde_json::Error> {
        serde_json::to_string_pretty(self)
    }
}

// 版本兼容性检查
pub fn check_version_compatibility() {
    println!("Rust 版本: {}", env!("CARGO_PKG_RUST_VERSION"));
    println!("包版本: {}", env!("CARGO_PKG_VERSION"));
    
    #[cfg(feature = "serde")]
    println!("Serde 功能已启用");
    
    #[cfg(not(feature = "serde"))]
    println!("Serde 功能未启用");
}

#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_config_creation() {
        let config = Config::new("test".to_string(), "1.0.0".to_string());
        assert_eq!(config.name, "test");
        assert_eq!(config.version, "1.0.0");
    }
    
    #[cfg(feature = "serde")]
    #[test]
    fn test_json_serialization() {
        let config = Config::new("test".to_string(), "1.0.0".to_string());
        let json = config.to_json().unwrap();
        let deserialized: Config = Config::from_json(&json).unwrap();
        
        assert_eq!(config.name, deserialized.name);
        assert_eq!(config.version, deserialized.version);
    }
}
```

## 工作空间 (Workspaces)

### 工作空间结构

```
my_workspace/
├── Cargo.toml          # 工作空间根配置
├── Cargo.lock          # 统一的依赖锁定
├── core/               # 核心库
│   ├── Cargo.toml
│   └── src/
│       └── lib.rs
├── cli/                # 命令行工具
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
├── web/                # Web 服务
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
├── plugins/            # 插件目录
│   ├── plugin_a/
│   │   ├── Cargo.toml
│   │   └── src/
│   └── plugin_b/
│       ├── Cargo.toml
│       └── src/
└── shared/             # 共享代码
    ├── Cargo.toml
    └── src/
        └── lib.rs
```

### 工作空间配置

```toml
# 根目录 Cargo.toml
[workspace]
members = [
    "core",
    "cli",
    "web",
    "shared",
    "plugins/*"
]

exclude = [
    "old_code",
    "experiments/*"
]

# 使用新的依赖解析器
resolver = "2"

# 工作空间级别的依赖
[workspace.dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1.0", features = ["full"] }
clap = { version = "4.0", features = ["derive"] }
anyhow = "1.0"
thiserror = "1.0"

# 工作空间元数据
[workspace.metadata]
authors = ["Your Name <your.email@example.com>"]
license = "MIT OR Apache-2.0"
homepage = "https://github.com/username/my_workspace"
repository = "https://github.com/username/my_workspace"

# 统一的 profile 配置
[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1

[profile.dev]
opt-level = 0
debug = true
```

### 核心库配置

```toml
# core/Cargo.toml
[package]
name = "my_workspace_core"
version = "0.1.0"
edition = "2021"
authors.workspace = true
license.workspace = true
homepage.workspace = true
repository.workspace = true

[dependencies]
serde.workspace = true
anyhow.workspace = true
thiserror.workspace = true

[features]
default = ["std"]
std = []
async = ["tokio"]
```

### CLI 工具配置

```toml
# cli/Cargo.toml
[package]
name = "my_workspace_cli"
version = "0.1.0"
edition = "2021"
authors.workspace = true
license.workspace = true

[[bin]]
name = "my-cli"
path = "src/main.rs"

[dependencies]
# 工作空间内部依赖
my_workspace_core = { path = "../core" }
my_workspace_shared = { path = "../shared" }

# 外部依赖
clap.workspace = true
tokio.workspace = true
anyhow.workspace = true

[features]
default = []
full = ["my_workspace_core/async"]
```

### 工作空间代码示例

```rust
// core/src/lib.rs
use anyhow::Result;
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct User {
    pub id: u64,
    pub name: String,
    pub email: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Project {
    pub id: u64,
    pub name: String,
    pub description: String,
    pub owner_id: u64,
}

pub trait UserRepository {
    fn create_user(&mut self, user: User) -> Result<u64>;
    fn get_user(&self, id: u64) -> Result<Option<User>>;
    fn update_user(&mut self, user: User) -> Result<()>;
    fn delete_user(&mut self, id: u64) -> Result<()>;
}

pub trait ProjectRepository {
    fn create_project(&mut self, project: Project) -> Result<u64>;
    fn get_project(&self, id: u64) -> Result<Option<Project>>;
    fn get_projects_by_owner(&self, owner_id: u64) -> Result<Vec<Project>>;
}

// shared/src/lib.rs
use std::collections::HashMap;
use anyhow::{Result, anyhow};
use my_workspace_core::{User, Project, UserRepository, ProjectRepository};

pub struct InMemoryUserRepository {
    users: HashMap<u64, User>,
    next_id: u64,
}

impl InMemoryUserRepository {
    pub fn new() -> Self {
        Self {
            users: HashMap::new(),
            next_id: 1,
        }
    }
}

impl UserRepository for InMemoryUserRepository {
    fn create_user(&mut self, mut user: User) -> Result<u64> {
        user.id = self.next_id;
        self.users.insert(user.id, user);
        self.next_id += 1;
        Ok(self.next_id - 1)
    }
    
    fn get_user(&self, id: u64) -> Result<Option<User>> {
        Ok(self.users.get(&id).cloned())
    }
    
    fn update_user(&mut self, user: User) -> Result<()> {
        if self.users.contains_key(&user.id) {
            self.users.insert(user.id, user);
            Ok(())
        } else {
            Err(anyhow!("用户不存在: {}", user.id))
        }
    }
    
    fn delete_user(&mut self, id: u64) -> Result<()> {
        if self.users.remove(&id).is_some() {
            Ok(())
        } else {
            Err(anyhow!("用户不存在: {}", id))
        }
    }
}

pub struct InMemoryProjectRepository {
    projects: HashMap<u64, Project>,
    next_id: u64,
}

impl InMemoryProjectRepository {
    pub fn new() -> Self {
        Self {
            projects: HashMap::new(),
            next_id: 1,
        }
    }
}

impl ProjectRepository for InMemoryProjectRepository {
    fn create_project(&mut self, mut project: Project) -> Result<u64> {
        project.id = self.next_id;
        self.projects.insert(project.id, project);
        self.next_id += 1;
        Ok(self.next_id - 1)
    }
    
    fn get_project(&self, id: u64) -> Result<Option<Project>> {
        Ok(self.projects.get(&id).cloned())
    }
    
    fn get_projects_by_owner(&self, owner_id: u64) -> Result<Vec<Project>> {
        let projects: Vec<Project> = self.projects
            .values()
            .filter(|p| p.owner_id == owner_id)
            .cloned()
            .collect();
        Ok(projects)
    }
}

// cli/src/main.rs
use clap::{Parser, Subcommand};
use anyhow::Result;
use my_workspace_core::{User, Project, UserRepository, ProjectRepository};
use my_workspace_shared::{InMemoryUserRepository, InMemoryProjectRepository};

#[derive(Parser)]
#[command(name = "my-cli")]
#[command(about = "工作空间示例 CLI 工具")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// 用户管理
    User {
        #[command(subcommand)]
        action: UserAction,
    },
    /// 项目管理
    Project {
        #[command(subcommand)]
        action: ProjectAction,
    },
}

#[derive(Subcommand)]
enum UserAction {
    /// 创建用户
    Create {
        name: String,
        email: String,
    },
    /// 获取用户信息
    Get {
        id: u64,
    },
    /// 列出所有用户
    List,
}

#[derive(Subcommand)]
enum ProjectAction {
    /// 创建项目
    Create {
        name: String,
        description: String,
        owner_id: u64,
    },
    /// 获取项目信息
    Get {
        id: u64,
    },
    /// 列出用户的项目
    ListByOwner {
        owner_id: u64,
    },
}

fn main() -> Result<()> {
    let cli = Cli::parse();
    
    let mut user_repo = InMemoryUserRepository::new();
    let mut project_repo = InMemoryProjectRepository::new();
    
    match cli.command {
        Commands::User { action } => {
            handle_user_action(action, &mut user_repo)?;
        }
        Commands::Project { action } => {
            handle_project_action(action, &mut project_repo)?;
        }
    }
    
    Ok(())
}

fn handle_user_action(action: UserAction, repo: &mut InMemoryUserRepository) -> Result<()> {
    match action {
        UserAction::Create { name, email } => {
            let user = User {
                id: 0, // 将被 repository 设置
                name,
                email,
            };
            let id = repo.create_user(user)?;
            println!("创建用户成功，ID: {}", id);
        }
        UserAction::Get { id } => {
            if let Some(user) = repo.get_user(id)? {
                println!("用户信息: {:?}", user);
            } else {
                println!("用户不存在: {}", id);
            }
        }
        UserAction::List => {
            println!("用户列表功能待实现");
        }
    }
    Ok(())
}

fn handle_project_action(action: ProjectAction, repo: &mut InMemoryProjectRepository) -> Result<()> {
    match action {
        ProjectAction::Create { name, description, owner_id } => {
            let project = Project {
                id: 0, // 将被 repository 设置
                name,
                description,
                owner_id,
            };
            let id = repo.create_project(project)?;
            println!("创建项目成功，ID: {}", id);
        }
        ProjectAction::Get { id } => {
            if let Some(project) = repo.get_project(id)? {
                println!("项目信息: {:?}", project);
            } else {
                println!("项目不存在: {}", id);
            }
        }
        ProjectAction::ListByOwner { owner_id } => {
            let projects = repo.get_projects_by_owner(owner_id)?;
            println!("用户 {} 的项目:", owner_id);
            for project in projects {
                println!("  {:?}", project);
            }
        }
    }
    Ok(())
}
```

## 构建脚本 (build.rs)

### 基础构建脚本

```rust
// build.rs
use std::env;
use std::fs;
use std::path::Path;

fn main() {
    // 获取环境变量
    let out_dir = env::var("OUT_DIR").unwrap();
    let target = env::var("TARGET").unwrap();
    
    println!("cargo:rerun-if-changed=build.rs");
    println!("cargo:rerun-if-changed=src/config.rs.in");
    println!("cargo:rerun-if-env-changed=DATABASE_URL");
    
    // 生成配置文件
    generate_config(&out_dir);
    
    // 条件编译
    if target.contains("windows") {
        println!("cargo:rustc-cfg=windows");
        println!("cargo:rustc-link-lib=user32");
    } else if target.contains("linux") {
        println!("cargo:rustc-cfg=linux");
        println!("cargo:rustc-link-lib=pthread");
    }
    
    // 设置链接搜索路径
    println!("cargo:rustc-link-search=native=/usr/local/lib");
    
    // 编译 C 代码
    compile_c_code();
    
    // 生成版本信息
    generate_version_info(&out_dir);
}

fn generate_config(out_dir: &str) {
    let config_template = r#"
pub const VERSION: &str = "{version}";
pub const BUILD_TIME: &str = "{build_time}";
pub const TARGET: &str = "{target}";
pub const DEBUG: bool = {debug};
"#;
    
    let version = env::var("CARGO_PKG_VERSION").unwrap();
    let build_time = chrono::Utc::now().to_rfc3339();
    let target = env::var("TARGET").unwrap();
    let debug = env::var("PROFILE").unwrap() == "debug";
    
    let config_content = config_template
        .replace("{version}", &version)
        .replace("{build_time}", &build_time)
        .replace("{target}", &target)
        .replace("{debug}", &debug.to_string());
    
    let dest_path = Path::new(out_dir).join("config.rs");
    fs::write(&dest_path, config_content).unwrap();
    
    println!("生成配置文件: {:?}", dest_path);
}

fn compile_c_code() {
    // 使用 cc crate 编译 C 代码
    cc::Build::new()
        .file("src/native/helper.c")
        .include("src/native")
        .compile("helper");
    
    println!("cargo:rerun-if-changed=src/native/helper.c");
    println!("cargo:rerun-if-changed=src/native/helper.h");
}

fn generate_version_info(out_dir: &str) {
    let git_hash = std::process::Command::new("git")
        .args(&["rev-parse", "HEAD"])
        .output()
        .ok()
        .and_then(|output| {
            if output.status.success() {
                Some(String::from_utf8_lossy(&output.stdout).trim().to_string())
            } else {
                None
            }
        })
        .unwrap_or_else(|| "unknown".to_string());
    
    let version_info = format!(
        r#"
pub const GIT_HASH: &str = "{}";
pub const CARGO_PKG_VERSION: &str = "{}";
pub const CARGO_PKG_NAME: &str = "{}";
"#,
        git_hash,
        env::var("CARGO_PKG_VERSION").unwrap(),
        env::var("CARGO_PKG_NAME").unwrap()
    );
    
    let dest_path = Path::new(out_dir).join("version.rs");
    fs::write(&dest_path, version_info).unwrap();
}
```

### 在代码中使用构建脚本生成的内容

```rust
// src/lib.rs
// 包含构建脚本生成的文件
include!(concat!(env!("OUT_DIR"), "/config.rs"));
include!(concat!(env!("OUT_DIR"), "/version.rs"));

pub fn print_build_info() {
    println!("应用信息:");
    println!("  名称: {}", CARGO_PKG_NAME);
    println!("  版本: {}", VERSION);
    println!("  构建时间: {}", BUILD_TIME);
    println!("  目标平台: {}", TARGET);
    println!("  调试模式: {}", DEBUG);
    println!("  Git 哈希: {}", GIT_HASH);
}

#[cfg(windows)]
pub fn platform_specific_function() {
    println!("Windows 特定功能");
}

#[cfg(linux)]
pub fn platform_specific_function() {
    println!("Linux 特定功能");
}

// 使用 FFI 调用 C 函数
extern "C" {
    fn native_helper_function(input: i32) -> i32;
}

pub fn call_native_function(input: i32) -> i32 {
    unsafe {
        native_helper_function(input)
    }
}
```

## 测试和基准测试

### 测试组织结构

```
tests/
├── common/             # 共享测试代码
│   └── mod.rs
├── integration_test.rs # 集成测试
└── api_test.rs        # API 测试

benches/
├── performance.rs     # 性能基准测试
└── memory.rs         # 内存使用测试
```

### 集成测试

```rust
// tests/common/mod.rs
use my_workspace_core::{User, Project};
use my_workspace_shared::{InMemoryUserRepository, InMemoryProjectRepository};

pub fn setup_test_data() -> (InMemoryUserRepository, InMemoryProjectRepository) {
    let mut user_repo = InMemoryUserRepository::new();
    let mut project_repo = InMemoryProjectRepository::new();
    
    // 创建测试用户
    let user = User {
        id: 0,
        name: "Test User".to_string(),
        email: "test@example.com".to_string(),
    };
    user_repo.create_user(user).unwrap();
    
    (user_repo, project_repo)
}

// tests/integration_test.rs
use anyhow::Result;
use my_workspace_core::{User, Project, UserRepository, ProjectRepository};

mod common;

#[test]
fn test_user_crud_operations() -> Result<()> {
    let (mut user_repo, _) = common::setup_test_data();
    
    // 测试创建用户
    let user = User {
        id: 0,
        name: "New User".to_string(),
        email: "new@example.com".to_string(),
    };
    let user_id = user_repo.create_user(user.clone())?;
    assert!(user_id > 0);
    
    // 测试获取用户
    let retrieved_user = user_repo.get_user(user_id)?;
    assert!(retrieved_user.is_some());
    let retrieved_user = retrieved_user.unwrap();
    assert_eq!(retrieved_user.name, user.name);
    assert_eq!(retrieved_user.email, user.email);
    
    // 测试更新用户
    let mut updated_user = retrieved_user;
    updated_user.name = "Updated User".to_string();
    user_repo.update_user(updated_user.clone())?;
    
    let retrieved_updated = user_repo.get_user(user_id)?.unwrap();
    assert_eq!(retrieved_updated.name, "Updated User");
    
    // 测试删除用户
    user_repo.delete_user(user_id)?;
    let deleted_user = user_repo.get_user(user_id)?;
    assert!(deleted_user.is_none());
    
    Ok(())
}

#[test]
fn test_project_operations() -> Result<()> {
    let (mut user_repo, mut project_repo) = common::setup_test_data();
    
    // 创建用户
    let user = User {
        id: 0,
        name: "Project Owner".to_string(),
        email: "owner@example.com".to_string(),
    };
    let owner_id = user_repo.create_user(user)?;
    
    // 创建项目
    let project = Project {
        id: 0,
        name: "Test Project".to_string(),
        description: "A test project".to_string(),
        owner_id,
    };
    let project_id = project_repo.create_project(project)?;
    
    // 获取项目
    let retrieved_project = project_repo.get_project(project_id)?.unwrap();
    assert_eq!(retrieved_project.name, "Test Project");
    assert_eq!(retrieved_project.owner_id, owner_id);
    
    // 按所有者获取项目
    let owner_projects = project_repo.get_projects_by_owner(owner_id)?;
    assert_eq!(owner_projects.len(), 1);
    assert_eq!(owner_projects[0].id, project_id);
    
    Ok(())
}

#[cfg(feature = "database")]
#[test]
fn test_database_integration() {
    // 数据库集成测试
    println!("数据库集成测试");
}
```

### 基准测试

```rust
// benches/performance.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion, BenchmarkId};
use my_workspace_core::{User, UserRepository};
use my_workspace_shared::InMemoryUserRepository;

fn bench_user_operations(c: &mut Criterion) {
    let mut group = c.benchmark_group("user_operations");
    
    // 基准测试用户创建
    group.bench_function("create_user", |b| {
        b.iter(|| {
            let mut repo = InMemoryUserRepository::new();
            let user = User {
                id: 0,
                name: black_box("Test User".to_string()),
                email: black_box("test@example.com".to_string()),
            };
            repo.create_user(user).unwrap()
        })
    });
    
    // 基准测试用户查询
    group.bench_function("get_user", |b| {
        let mut repo = InMemoryUserRepository::new();
        let user = User {
            id: 0,
            name: "Test User".to_string(),
            email: "test@example.com".to_string(),
        };
        let user_id = repo.create_user(user).unwrap();
        
        b.iter(|| {
            repo.get_user(black_box(user_id)).unwrap()
        })
    });
    
    // 不同数据量的性能测试
    for size in [10, 100, 1000, 10000].iter() {
        group.bench_with_input(
            BenchmarkId::new("bulk_create", size),
            size,
            |b, &size| {
                b.iter(|| {
                    let mut repo = InMemoryUserRepository::new();
                    for i in 0..size {
                        let user = User {
                            id: 0,
                            name: format!("User {}", i),
                            email: format!("user{}@example.com", i),
                        };
                        repo.create_user(user).unwrap();
                    }
                })
            },
        );
    }
    
    group.finish();
}

fn bench_memory_usage(c: &mut Criterion) {
    c.bench_function("memory_allocation", |b| {
        b.iter(|| {
            let mut repo = InMemoryUserRepository::new();
            for i in 0..1000 {
                let user = User {
                    id: 0,
                    name: black_box(format!("User {}", i)),
                    email: black_box(format!("user{}@example.com", i)),
                };
                repo.create_user(user).unwrap();
            }
        })
    });
}

criterion_group!(benches, bench_user_operations, bench_memory_usage);
criterion_main!(benches);
```

## 发布到 crates.io

### 发布准备

```bash
# 1. 确保代码质量
cargo fmt
cargo clippy
cargo test
cargo doc

# 2. 检查包内容
cargo package --list

# 3. 本地测试包
cargo package
cargo install --path .

# 4. 检查文档
cargo doc --open

# 5. 登录 crates.io
cargo login <your-api-token>

# 6. 发布（试运行）
cargo publish --dry-run

# 7. 正式发布
cargo publish
```

### 发布配置

```toml
# Cargo.toml 发布配置
[package]
name = "my_awesome_crate"
version = "0.1.0"
edition = "2021"
authors = ["Your Name <your.email@example.com>"]
license = "MIT OR Apache-2.0"
description = "一个很棒的 Rust crate"
homepage = "https://github.com/username/my_awesome_crate"
repository = "https://github.com/username/my_awesome_crate"
documentation = "https://docs.rs/my_awesome_crate"
readme = "README.md"
keywords = ["rust", "library", "utility"]
categories = ["development-tools"]

# 排除不必要的文件
exclude = [
    "/.github",
    "/docs",
    "*.tmp",
    "/examples/large_files/*"
]

# 包含必要的文件
include = [
    "src/**/*",
    "Cargo.toml",
    "README.md",
    "LICENSE*",
    "CHANGELOG.md"
]

# 文档配置
[package.metadata.docs.rs]
all-features = true
rustdoc-args = ["--cfg", "docsrs"]

# 示例配置
[[example]]
name = "basic_usage"
required-features = ["default"]

[[example]]
name = "advanced_usage"
required-features = ["full"]
```

### 版本管理

```bash
# 语义化版本控制
# MAJOR.MINOR.PATCH

# 补丁版本（bug 修复）
cargo set-version --bump patch

# 次要版本（新功能，向后兼容）
cargo set-version --bump minor

# 主要版本（破坏性变更）
cargo set-version --bump major

# 预发布版本
cargo set-version 1.0.0-alpha.1
cargo set-version 1.0.0-beta.1
cargo set-version 1.0.0-rc.1
```

## Cargo 命令详解

### 常用命令

```bash
# 项目管理
cargo new my_project          # 创建新项目
cargo new --lib my_lib        # 创建库项目
cargo init                    # 在现有目录初始化项目

# 构建和运行
cargo build                   # 构建项目
cargo build --release         # 发布模式构建
cargo run                     # 运行项目
cargo run --bin my_binary     # 运行指定二进制
cargo run --example my_example # 运行示例

# 测试
cargo test                    # 运行测试
cargo test --lib              # 只运行库测试
cargo test --bins             # 只运行二进制测试
cargo test --doc              # 运行文档测试
cargo test -- --nocapture    # 显示测试输出

# 基准测试
cargo bench                   # 运行基准测试

# 文档
cargo doc                     # 生成文档
cargo doc --open              # 生成并打开文档
cargo doc --no-deps           # 不包含依赖文档

# 依赖管理
cargo add serde               # 添加依赖
cargo add serde --features derive # 添加带特性的依赖
cargo remove serde            # 移除依赖
cargo update                  # 更新依赖
cargo tree                    # 显示依赖树

# 清理
cargo clean                   # 清理构建产物
cargo clean --release         # 清理发布构建

# 检查和格式化
cargo check                   # 快速检查编译错误
cargo clippy                  # 运行 linter
cargo fmt                     # 格式化代码

# 发布
cargo package                 # 打包
cargo publish                 # 发布到 crates.io
cargo yank --vers 1.0.0       # 撤回版本
```

### 高级命令

```bash
# 工作空间
cargo build --workspace       # 构建整个工作空间
cargo test --workspace        # 测试整个工作空间
cargo run -p my_package       # 运行指定包

# 特性管理
cargo build --features "feature1,feature2"  # 启用特性
cargo build --all-features    # 启用所有特性
cargo build --no-default-features # 禁用默认特性

# 目标平台
cargo build --target x86_64-pc-windows-gnu  # 交叉编译
cargo build --target wasm32-unknown-unknown # 编译到 WebAssembly

# 配置文件
cargo build --profile dev      # 使用开发配置
cargo build --profile release  # 使用发布配置
cargo build --profile bench    # 使用基准测试配置

# 离线模式
cargo build --offline         # 离线构建

# 详细输出
cargo build -v                # 详细输出
cargo build -vv               # 非常详细的输出

# 并行控制
cargo build -j 4              # 使用 4 个并行任务
```

## 配置和环境

### Cargo 配置文件

```toml
# ~/.cargo/config.toml 或项目根目录 .cargo/config.toml

[build]
# 默认目标平台
target = "x86_64-unknown-linux-gnu"

# 并行任务数
jobs = 4

# 增量编译
incremental = true

# 目标目录
target-dir = "target"

[target.x86_64-unknown-linux-gnu]
# 链接器配置
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=lld"]

[target.x86_64-pc-windows-gnu]
linker = "x86_64-w64-mingw32-gcc"

# 注册表配置
[registries]
my-registry = { index = "https://my-intranet:8080/index" }

[registry]
default = "my-registry"

# 源替换（国内镜像）
[source.crates-io]
replace-with = "ustc"

[source.ustc]
registry = "git://mirrors.ustc.edu.cn/crates.io-index"

# 网络配置
[http]
proxy = "http://proxy.example.com:8080"
timeout = 30
cainfo = "/path/to/certificate.pem"

# 构建缓存
[build]
pipelining = true
dep-info-basedir = "/path/to/base"

# 别名
[alias]
b = "build"
t = "test"
r = "run"
br = "build --release"
```

### 环境变量

```bash
# Cargo 环境变量
export CARGO_HOME="$HOME/.cargo"
export CARGO_TARGET_DIR="./target"
export CARGO_INCREMENTAL=1
export CARGO_CACHE_RUSTC_INFO=1

# 构建环境变量
export RUSTFLAGS="-C target-cpu=native"
export RUSTDOCFLAGS="--cfg docsrs"

# 交叉编译
export CC_x86_64_unknown_linux_gnu=clang
export AR_x86_64_unknown_linux_gnu=llvm-ar

# 代理设置
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080

# 调试
export CARGO_LOG=debug
export RUST_LOG=debug
export RUST_BACKTRACE=1
```

## 最佳实践

### 项目结构最佳实践

```
my_project/
├── .cargo/
│   └── config.toml         # 项目特定配置
├── .github/
│   └── workflows/          # CI/CD 配置
├── docs/                   # 项目文档
├── examples/               # 使用示例
├── src/
│   ├── bin/               # 二进制程序
│   ├── lib.rs             # 库入口
│   └── main.rs            # 主程序入口
├── tests/                 # 集成测试
├── benches/               # 基准测试
├── build.rs               # 构建脚本
├── Cargo.toml             # 项目配置
├── Cargo.lock             # 依赖锁定（应提交到版本控制）
├── README.md              # 项目说明
├── LICENSE                # 许可证
├── CHANGELOG.md           # 变更日志
└── .gitignore             # Git 忽略文件
```

### 依赖管理最佳实践

1. **版本固定策略**
   - 库项目：使用宽松的版本约束
   - 应用项目：可以使用更严格的版本约束
   - 提交 Cargo.lock 文件

2. **特性使用**
   - 合理设计特性，避免特性爆炸
   - 使用 `default` 特性提供合理的默认功能
   - 文档化特性的用途和依赖关系

3. **依赖分类**
   - 区分运行时依赖和开发依赖
   - 使用可选依赖减少编译时间
   - 避免不必要的传递依赖

### 工作空间最佳实践

1. **包组织**
   - 按功能模块组织包
   - 保持包的单一职责
   - 合理设计包之间的依赖关系

2. **共享配置**
   - 在工作空间级别统一依赖版本
   - 共享构建配置和元数据
   - 统一代码风格和质量标准

3. **版本管理**
   - 协调包之间的版本发布
   - 使用语义化版本控制
   - 维护变更日志

## 练习题

### 基础练习

1. **项目创建练习**
   - 创建一个库项目和一个二进制项目
   - 配置不同的特性和依赖
   - 编写基础的构建脚本

2. **依赖管理练习**
   - 添加和管理外部依赖
   - 配置可选依赖和特性
   - 处理版本冲突

### 进阶练习

3. **工作空间练习**
   - 创建多包工作空间
   - 配置包之间的依赖关系
   - 实现共享代码和配置

4. **构建优化练习**
   - 编写复杂的构建脚本
   - 配置交叉编译
   - 优化构建性能

### 高级练习

5. **发布流程练习**
   - 准备包发布到 crates.io
   - 配置 CI/CD 流程
   - 实现自动化版本管理

## 总结

包管理与项目结构是 Rust 开发的基础，通过本教程你应该掌握：

### 核心技能
- Cargo 的全面使用和配置
- 工作空间的设计和管理
- 依赖管理的最佳实践
- 构建脚本的编写和优化

### 实践能力
- 项目结构的合理组织
- 多包项目的协调开发
- 包的发布和版本管理
- 构建流程的自动化

### 高级应用
- 复杂项目的架构设计
- 跨平台构建和部署
- 性能优化和调试
- 生态系统的集成

掌握这些技能将让你能够高效地管理 Rust 项目，无论是个人项目还是大型团队协作项目！