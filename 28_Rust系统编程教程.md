# Rust 教程 28：系统编程

## 系统编程概述

系统编程是直接与操作系统交互的编程方式。Rust 凭借其内存安全和零成本抽象的特性，成为系统编程的理想选择。

### 系统编程核心概念

- **文件系统操作** - 文件和目录的创建、读写、删除
- **进程管理** - 进程创建、通信、控制
- **系统调用** - 直接调用操作系统功能
- **跨平台兼容** - 处理不同操作系统的差异
- **性能优化** - 底层优化和资源管理

### 依赖配置

```toml
# Cargo.toml
[dependencies]
tokio = { version = "1.0", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
chrono = { version = "0.4", features = ["serde"] }

# 跨平台系统调用
[target.'cfg(unix)'.dependencies]
nix = "0.27"

[target.'cfg(windows)'.dependencies]
winapi = { version = "0.3", features = ["full"] }
```

## 文件系统操作

### 基础文件操作

```rust
use std::fs;
use std::io::{self, Read, Write};
use std::path::Path;

// 读取文件
fn read_file_example() -> io::Result<()> {
    println!("=== 文件读取示例 ===");
    
    // 方法1：一次性读取整个文件
    let content = fs::read_to_string("example.txt")?;
    println!("文件内容: {}", content);
    
    // 方法2：读取为字节
    let bytes = fs::read("example.txt")?;
    println!("文件大小: {} 字节", bytes.len());
    
    Ok(())
}

// 写入文件
fn write_file_example() -> io::Result<()> {
    println!("=== 文件写入示例 ===");
    
    let content = "Hello, Rust 系统编程!\n这是第二行内容。";
    
    // 写入文本文件
    fs::write("output.txt", content)?;
    println!("文件写入成功");
    
    // 追加内容
    let mut file = fs::OpenOptions::new()
        .create(true)
        .append(true)
        .open("output.txt")?;
    
    writeln!(file, "追加的内容")?;
    println!("内容追加成功");
    
    Ok(())
}

// 文件信息
fn file_info_example() -> io::Result<()> {
    println!("=== 文件信息示例 ===");
    
    let path = Path::new("output.txt");
    
    if path.exists() {
        let metadata = fs::metadata(path)?;
        
        println!("文件大小: {} 字节", metadata.len());
        println!("是否为文件: {}", metadata.is_file());
        println!("是否为目录: {}", metadata.is_dir());
        println!("只读: {}", metadata.permissions().readonly());
        
        if let Ok(modified) = metadata.modified() {
            println!("修改时间: {:?}", modified);
        }
    } else {
        println!("文件不存在");
    }
    
    Ok(())
}
```

### 目录操作

```rust
use std::fs;
use std::path::PathBuf;

// 目录操作
fn directory_operations() -> io::Result<()> {
    println!("=== 目录操作示例 ===");
    
    // 创建目录
    fs::create_dir_all("test_dir/sub_dir")?;
    println!("目录创建成功");
    
    // 列出目录内容
    let entries = fs::read_dir(".")?;
    println!("当前目录内容:");
    
    for entry in entries {
        let entry = entry?;
        let path = entry.path();
        let name = entry.file_name();
        
        if path.is_dir() {
            println!("  📁 {}", name.to_string_lossy());
        } else {
            println!("  📄 {}", name.to_string_lossy());
        }
    }
    
    Ok(())
}

// 递归遍历目录
fn walk_directory(dir: &Path, depth: usize) -> io::Result<()> {
    if depth > 3 { // 限制递归深度
        return Ok(());
    }
    
    let entries = fs::read_dir(dir)?;
    
    for entry in entries {
        let entry = entry?;
        let path = entry.path();
        let indent = "  ".repeat(depth);
        
        if path.is_dir() {
            println!("{}📁 {}", indent, entry.file_name().to_string_lossy());
            walk_directory(&path, depth + 1)?;
        } else {
            println!("{}📄 {}", indent, entry.file_name().to_string_lossy());
        }
    }
    
    Ok(())
}

fn directory_walk_example() -> io::Result<()> {
    println!("=== 目录遍历示例 ===");
    walk_directory(Path::new("."), 0)?;
    Ok(())
}
```

### 文件监控

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

// 简单的文件监控
fn file_watcher_example() -> io::Result<()> {
    println!("=== 文件监控示例 ===");
    
    let file_path = Path::new("watched_file.txt");
    
    // 创建监控文件
    fs::write(file_path, "初始内容")?;
    
    let mut last_modified = fs::metadata(file_path)?.modified()?;
    
    println!("开始监控文件: {:?}", file_path);
    println!("按 Ctrl+C 停止监控");
    
    loop {
        thread::sleep(Duration::from_secs(1));
        
        if let Ok(metadata) = fs::metadata(file_path) {
            if let Ok(modified) = metadata.modified() {
                if modified != last_modified {
                    println!("文件已修改: {:?}", modified);
                    last_modified = modified;
                    
                    // 读取新内容
                    if let Ok(content) = fs::read_to_string(file_path) {
                        println!("新内容: {}", content.trim());
                    }
                }
            }
        }
    }
}
```

## 进程管理

### 执行外部命令

```rust
use std::process::{Command, Stdio};
use std::io::{BufRead, BufReader};

// 执行简单命令
fn execute_command() -> io::Result<()> {
    println!("=== 执行命令示例 ===");
    
    // 执行并等待完成
    let output = Command::new("echo")
        .arg("Hello from command!")
        .output()?;
    
    println!("命令输出: {}", String::from_utf8_lossy(&output.stdout));
    println!("错误输出: {}", String::from_utf8_lossy(&output.stderr));
    println!("退出状态: {}", output.status);
    
    Ok(())
}

// 实时读取命令输出
fn stream_command_output() -> io::Result<()> {
    println!("=== 流式命令输出 ===");
    
    let mut child = Command::new("ping")
        .arg("-c")
        .arg("3")
        .arg("127.0.0.1")
        .stdout(Stdio::piped())
        .spawn()?;
    
    if let Some(stdout) = child.stdout.take() {
        let reader = BufReader::new(stdout);
        
        for line in reader.lines() {
            println!("输出: {}", line?);
        }
    }
    
    let status = child.wait()?;
    println!("命令完成，状态: {}", status);
    
    Ok(())
}

// 管道操作
fn pipe_commands() -> io::Result<()> {
    println!("=== 管道命令示例 ===");
    
    // 模拟 ls | grep txt
    let ls_child = Command::new("ls")
        .stdout(Stdio::piped())
        .spawn()?;
    
    let ls_output = ls_child.stdout.unwrap();
    
    let grep_output = Command::new("grep")
        .arg("txt")
        .stdin(Stdio::from(ls_output))
        .output()?;
    
    println!("匹配的文件:");
    println!("{}", String::from_utf8_lossy(&grep_output.stdout));
    
    Ok(())
}
```

### 进程通信

```rust
use std::process::{Command, Stdio};
use std::io::{Write, BufRead, BufReader};

// 与子进程交互
fn interactive_process() -> io::Result<()> {
    println!("=== 交互式进程示例 ===");
    
    let mut child = Command::new("cat")
        .stdin(Stdio::piped())
        .stdout(Stdio::piped())
        .spawn()?;
    
    // 获取标准输入和输出
    let mut stdin = child.stdin.take().unwrap();
    let stdout = child.stdout.take().unwrap();
    
    // 发送数据到子进程
    writeln!(stdin, "Hello, child process!")?;
    writeln!(stdin, "This is line 2")?;
    drop(stdin); // 关闭输入，让 cat 结束
    
    // 读取子进程输出
    let reader = BufReader::new(stdout);
    for line in reader.lines() {
        println!("子进程输出: {}", line?);
    }
    
    child.wait()?;
    Ok(())
}
```

## 系统信息获取

### 系统状态

```rust
use std::env;
use std::collections::HashMap;

// 环境变量
fn environment_variables() {
    println!("=== 环境变量示例 ===");
    
    // 获取特定环境变量
    match env::var("HOME") {
        Ok(home) => println!("用户主目录: {}", home),
        Err(_) => println!("HOME 环境变量未设置"),
    }
    
    // 获取当前工作目录
    if let Ok(current_dir) = env::current_dir() {
        println!("当前目录: {:?}", current_dir);
    }
    
    // 列出所有环境变量
    println!("部分环境变量:");
    let vars: HashMap<String, String> = env::vars().collect();
    
    for (key, value) in vars.iter().take(5) {
        println!("  {} = {}", key, value);
    }
}

// 命令行参数
fn command_line_args() {
    println!("=== 命令行参数示例 ===");
    
    let args: Vec<String> = env::args().collect();
    
    println!("程序名: {}", args[0]);
    println!("参数数量: {}", args.len() - 1);
    
    for (i, arg) in args.iter().enumerate().skip(1) {
        println!("参数 {}: {}", i, arg);
    }
}
```

### 系统资源监控

```rust
use std::fs;
use std::collections::HashMap;

// 简单的系统信息获取
fn system_info() -> io::Result<()> {
    println!("=== 系统信息示例 ===");
    
    // CPU 信息（Linux）
    #[cfg(target_os = "linux")]
    {
        if let Ok(cpuinfo) = fs::read_to_string("/proc/cpuinfo") {
            let cpu_count = cpuinfo.matches("processor").count();
            println!("CPU 核心数: {}", cpu_count);
        }
        
        // 内存信息
        if let Ok(meminfo) = fs::read_to_string("/proc/meminfo") {
            for line in meminfo.lines().take(3) {
                println!("内存: {}", line);
            }
        }
    }
    
    // 跨平台信息
    println!("操作系统: {}", env::consts::OS);
    println!("架构: {}", env::consts::ARCH);
    
    Ok(())
}

// 进程信息
fn process_info() {
    println!("=== 进程信息示例 ===");
    
    println!("进程 ID: {}", std::process::id());
    
    // 获取父进程 ID（Unix 系统）
    #[cfg(unix)]
    {
        unsafe {
            let ppid = libc::getppid();
            println!("父进程 ID: {}", ppid);
        }
    }
}
```

## 信号处理

### Unix 信号处理

```rust
#[cfg(unix)]
use std::sync::atomic::{AtomicBool, Ordering};
#[cfg(unix)]
use std::sync::Arc;

#[cfg(unix)]
static RUNNING: AtomicBool = AtomicBool::new(true);

#[cfg(unix)]
extern "C" fn signal_handler(_: i32) {
    println!("\n收到中断信号，正在优雅退出...");
    RUNNING.store(false, Ordering::SeqCst);
}

#[cfg(unix)]
fn signal_handling_example() {
    println!("=== 信号处理示例 ===");
    
    unsafe {
        libc::signal(libc::SIGINT, signal_handler as usize);
    }
    
    println!("程序运行中，按 Ctrl+C 退出");
    
    let mut counter = 0;
    while RUNNING.load(Ordering::SeqCst) {
        println!("运行中... {}", counter);
        counter += 1;
        
        std::thread::sleep(std::time::Duration::from_secs(1));
    }
    
    println!("程序已优雅退出");
}

// Windows 版本的信号处理
#[cfg(windows)]
fn signal_handling_example() {
    println!("=== Windows 信号处理示例 ===");
    println!("Windows 信号处理需要使用 winapi crate");
    println!("这里提供简化版本");
    
    // 简单的循环，可以用 Ctrl+C 中断
    for i in 0..10 {
        println!("运行中... {}", i);
        std::thread::sleep(std::time::Duration::from_secs(1));
    }
}
```

## 跨平台编程

### 条件编译

```rust
// 跨平台路径处理
fn cross_platform_paths() {
    println!("=== 跨平台路径示例 ===");
    
    let mut path = std::path::PathBuf::new();
    
    #[cfg(windows)]
    {
        path.push("C:");
        path.push("Users");
        path.push("username");
    }
    
    #[cfg(unix)]
    {
        path.push("/home");
        path.push("username");
    }
    
    println!("用户目录路径: {:?}", path);
    
    // 使用标准库的跨平台方法
    if let Some(home_dir) = dirs::home_dir() {
        println!("实际用户目录: {:?}", home_dir);
    }
}

// 平台特定功能
fn platform_specific_features() {
    println!("=== 平台特定功能 ===");
    
    #[cfg(target_os = "linux")]
    println!("运行在 Linux 系统上");
    
    #[cfg(target_os = "windows")]
    println!("运行在 Windows 系统上");
    
    #[cfg(target_os = "macos")]
    println!("运行在 macOS 系统上");
    
    #[cfg(target_arch = "x86_64")]
    println!("64位 x86 架构");
    
    #[cfg(target_arch = "aarch64")]
    println!("ARM64 架构");
}
```

## 实际应用案例

### 系统监控工具

```rust
use std::time::{Duration, Instant};
use std::thread;

struct SystemMonitor {
    start_time: Instant,
    check_interval: Duration,
}

impl SystemMonitor {
    fn new(interval_secs: u64) -> Self {
        SystemMonitor {
            start_time: Instant::now(),
            check_interval: Duration::from_secs(interval_secs),
        }
    }
    
    fn run(&self) -> io::Result<()> {
        println!("=== 系统监控工具 ===");
        println!("监控间隔: {:?}", self.check_interval);
        
        loop {
            self.collect_metrics()?;
            thread::sleep(self.check_interval);
        }
    }
    
    fn collect_metrics(&self) -> io::Result<()> {
        let uptime = self.start_time.elapsed();
        println!("\n--- 系统状态 ({:.1}s) ---", uptime.as_secs_f64());
        
        // 磁盘使用情况
        self.check_disk_usage()?;
        
        // 进程数量
        self.count_processes()?;
        
        Ok(())
    }
    
    fn check_disk_usage(&self) -> io::Result<()> {
        let current_dir = env::current_dir()?;
        
        // 简化的磁盘检查
        let entries = fs::read_dir(&current_dir)?;
        let mut file_count = 0;
        let mut total_size = 0u64;
        
        for entry in entries {
            let entry = entry?;
            if entry.path().is_file() {
                file_count += 1;
                if let Ok(metadata) = entry.metadata() {
                    total_size += metadata.len();
                }
            }
        }
        
        println!("当前目录文件: {} 个，总大小: {} 字节", file_count, total_size);
        Ok(())
    }
    
    fn count_processes(&self) -> io::Result<()> {
        // 简化的进程计数（通过 /proc 目录）
        #[cfg(target_os = "linux")]
        {
            if let Ok(entries) = fs::read_dir("/proc") {
                let process_count = entries
                    .filter_map(|entry| entry.ok())
                    .filter(|entry| {
                        entry.file_name()
                            .to_string_lossy()
                            .chars()
                            .all(|c| c.is_ascii_digit())
                    })
                    .count();
                
                println!("系统进程数: {}", process_count);
            }
        }
        
        #[cfg(not(target_os = "linux"))]
        {
            println!("进程计数功能仅在 Linux 上可用");
        }
        
        Ok(())
    }
}

fn system_monitor_demo() -> io::Result<()> {
    let monitor = SystemMonitor::new(5); // 5秒间隔
    monitor.run()
}
```

### 文件备份工具

```rust
use std::path::{Path, PathBuf};
use chrono::{DateTime, Local};

struct BackupTool {
    source_dir: PathBuf,
    backup_dir: PathBuf,
}

impl BackupTool {
    fn new(source: &str, backup: &str) -> io::Result<Self> {
        let source_dir = PathBuf::from(source);
        let backup_dir = PathBuf::from(backup);
        
        if !source_dir.exists() {
            return Err(io::Error::new(
                io::ErrorKind::NotFound,
                "源目录不存在"
            ));
        }
        
        fs::create_dir_all(&backup_dir)?;
        
        Ok(BackupTool {
            source_dir,
            backup_dir,
        })
    }
    
    fn backup(&self) -> io::Result<()> {
        println!("=== 文件备份工具 ===");
        
        let timestamp = Local::now().format("%Y%m%d_%H%M%S");
        let backup_subdir = self.backup_dir.join(format!("backup_{}", timestamp));
        
        fs::create_dir_all(&backup_subdir)?;
        
        println!("开始备份: {:?} -> {:?}", self.source_dir, backup_subdir);
        
        self.copy_directory(&self.source_dir, &backup_subdir)?;
        
        println!("备份完成！");
        Ok(())
    }
    
    fn copy_directory(&self, src: &Path, dst: &Path) -> io::Result<()> {
        let entries = fs::read_dir(src)?;
        
        for entry in entries {
            let entry = entry?;
            let src_path = entry.path();
            let dst_path = dst.join(entry.file_name());
            
            if src_path.is_dir() {
                fs::create_dir_all(&dst_path)?;
                self.copy_directory(&src_path, &dst_path)?;
            } else {
                fs::copy(&src_path, &dst_path)?;
                println!("已复制: {:?}", entry.file_name());
            }
        }
        
        Ok(())
    }
    
    fn list_backups(&self) -> io::Result<()> {
        println!("=== 备份历史 ===");
        
        let entries = fs::read_dir(&self.backup_dir)?;
        let mut backups = Vec::new();
        
        for entry in entries {
            let entry = entry?;
            if entry.path().is_dir() {
                if let Some(name) = entry.file_name().to_str() {
                    if name.starts_with("backup_") {
                        backups.push(name.to_string());
                    }
                }
            }
        }
        
        backups.sort();
        
        if backups.is_empty() {
            println!("没有找到备份");
        } else {
            for backup in backups {
                println!("- {}", backup);
            }
        }
        
        Ok(())
    }
}

fn backup_tool_demo() -> io::Result<()> {
    let backup_tool = BackupTool::new("./src", "./backups")?;
    
    // 列出现有备份
    backup_tool.list_backups()?;
    
    // 创建新备份
    backup_tool.backup()?;
    
    Ok(())
}
```

## 练习题

### 基础练习

1. **文件管理器**
   - 实现基本的文件操作（复制、移动、删除）
   - 支持目录遍历和文件搜索
   - 添加文件大小统计功能

2. **日志分析工具**
   - 读取和解析日志文件
   - 统计错误数量和类型
   - 生成简单的分析报告

3. **进程监控**
   - 监控特定进程的运行状态
   - 记录进程的资源使用情况
   - 实现进程重启功能

### 进阶练习

4. **系统清理工具**
   - 查找和清理临时文件
   - 分析磁盘空间使用
   - 提供安全删除选项

5. **配置管理工具**
   - 管理应用程序配置文件
   - 支持配置备份和恢复
   - 实现配置版本控制

6. **网络工具集**
   - 实现 ping、traceroute 功能
   - 端口扫描和服务检测
   - 网络连接监控

### 高级练习

7. **容器管理工具**
   - 管理 Docker 容器生命周期
   - 监控容器资源使用
   - 实现容器日志收集

8. **系统性能分析器**
   - 收集系统性能指标
   - 生成性能报告和图表
   - 实现性能告警机制

## 总结

系统编程是 Rust 的强项之一，通过本教程你应该掌握：

### 核心技能
- 文件系统操作和目录管理
- 进程创建、控制和通信
- 系统信息获取和监控
- 跨平台编程技巧

### 实践能力
- 构建系统工具和实用程序
- 处理系统资源和性能监控
- 实现进程间通信和协调
- 编写跨平台系统应用

### 高级应用
- 系统服务和守护进程开发
- 容器和虚拟化工具
- 性能分析和优化工具
- 系统安全和监控解决方案

掌握这些技能将让你能够开发强大的系统级应用和工具！