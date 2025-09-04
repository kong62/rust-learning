# Rust 教程 24：异步编程

## 异步编程概述

异步编程是一种编程范式，允许程序在等待 I/O 操作完成时执行其他任务，从而提高程序的并发性和资源利用率。Rust 的异步编程基于 Future trait 和 async/await 语法，提供了零成本抽象的异步解决方案。

### 核心概念

- **Future** - 表示异步计算的结果
- **async/await** - 异步函数语法糖
- **Runtime** - 异步任务执行器
- **Stream** - 异步迭代器
- **Pin** - 固定内存位置的智能指针

### 基础示例

```rust
// 注意：本教程的示例需要在 Cargo.toml 中添加以下依赖：
// [dependencies]
// tokio = { version = "1", features = ["full"] }
// futures = "0.3"

use std::time::Duration;
use tokio::time::sleep;

// 基础异步函数
async fn hello_async() {
    println!("Hello, async world!");
}

async fn delayed_greeting(name: &str, delay_ms: u64) {
    sleep(Duration::from_millis(delay_ms)).await;
    println!("Hello, {}! (延迟 {}ms)", name, delay_ms);
}

#[tokio::main]
async fn main() {
    println!("=== 异步编程概述 ===");
    
    // 基础异步调用
    hello_async().await;
    
    // 并发执行多个异步任务
    let task1 = delayed_greeting("Alice", 100);
    let task2 = delayed_greeting("Bob", 50);
    let task3 = delayed_greeting("Charlie", 150);
    
    // 并发等待所有任务完成
    tokio::join!(task1, task2, task3);
    
    println!("所有异步任务完成！");
}
```

## Future 基础

### 什么是 Future？

Future 是 Rust 异步编程的核心抽象，表示一个可能尚未完成的异步计算。

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use std::time::{Duration, Instant};

// 简单的延迟 Future
struct DelayFuture {
    when: Instant,
}

impl DelayFuture {
    fn new(duration: Duration) -> Self {
        DelayFuture {
            when: Instant::now() + duration,
        }
    }
}

impl Future for DelayFuture {
    type Output = ();
    
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        if Instant::now() >= self.when {
            Poll::Ready(())
        } else {
            // 在实际实现中，这里应该注册一个定时器
            let waker = cx.waker().clone();
            let when = self.when;
            
            tokio::spawn(async move {
                let now = Instant::now();
                if when > now {
                    tokio::time::sleep(when - now).await;
                }
                waker.wake();
            });
            
            Poll::Pending
        }
    }
}

// 使用自定义 Future
async fn custom_future_demo() {
    println!("开始延迟任务...");
    DelayFuture::new(Duration::from_millis(200)).await;
    println!("延迟任务完成");
}
```

### Future 组合

```rust
use futures::future::{self, BoxFuture, FutureExt};

// Future 组合器
async fn future_composition_demo() {
    println!("=== Future 组合演示 ===");
    
    // 顺序执行
    let result1 = async_operation("任务1", 100).await;
    println!("第一个任务结果: {}", result1);
    
    let result2 = async_operation("任务2", 150).await;
    println!("第二个任务结果: {}", result2);
    
    // 并发执行
    let task1 = async_operation("并发任务1", 100);
    let task2 = async_operation("并发任务2", 150);
    let task3 = async_operation("并发任务3", 80);
    
    let (result1, result2, result3) = tokio::join!(task1, task2, task3);
    println!("并发结果: {}, {}, {}", result1, result2, result3);
    
    // 选择性执行（第一个完成的）
    let task1 = async_operation("快速任务", 50);
    let task2 = async_operation("慢速任务", 200);
    
    tokio::select! {
        result = task1 => {
            println!("快速任务先完成: {}", result);
        }
        result = task2 => {
            println!("慢速任务先完成: {}", result);
        }
    }
}

async fn async_operation(name: &str, delay_ms: u64) -> String {
    sleep(Duration::from_millis(delay_ms)).await;
    format!("{} 完成 ({}ms)", name, delay_ms)
}
```

## async/await 语法

### 异步函数和方法

```rust
use std::collections::HashMap;

// 异步函数的不同形式
async fn simple_async_fn() -> String {
    "简单异步函数".to_string()
}

async fn async_fn_with_params(name: &str, count: usize) -> Vec<String> {
    let mut results = Vec::new();
    
    for i in 0..count {
        sleep(Duration::from_millis(10)).await;
        results.push(format!("{}-{}", name, i));
    }
    
    results
}

// 异步方法
struct AsyncProcessor {
    name: String,
    delay_ms: u64,
}

impl AsyncProcessor {
    fn new(name: String, delay_ms: u64) -> Self {
        AsyncProcessor { name, delay_ms }
    }
    
    async fn process(&self, data: &str) -> String {
        println!("{} 开始处理: {}", self.name, data);
        sleep(Duration::from_millis(self.delay_ms)).await;
        
        let result = format!("{}处理结果: {}", self.name, data.to_uppercase());
        println!("{} 完成处理", self.name);
        result
    }
    
    async fn batch_process(&self, items: Vec<&str>) -> Vec<String> {
        let mut results = Vec::new();
        
        for item in items {
            let result = self.process(item).await;
            results.push(result);
        }
        
        results
    }
    
    async fn concurrent_process(&self, items: Vec<&str>) -> Vec<String> {
        let tasks: Vec<_> = items
            .into_iter()
            .map(|item| self.process(item))
            .collect();
        
        futures::future::join_all(tasks).await
    }
}
```

### 错误处理

```rust
use std::error::Error;
use std::fmt;

// 自定义错误类型
#[derive(Debug)]
enum AsyncError {
    NetworkError(String),
    TimeoutError,
    ValidationError(String),
}

impl fmt::Display for AsyncError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            AsyncError::NetworkError(msg) => write!(f, "网络错误: {}", msg),
            AsyncError::TimeoutError => write!(f, "超时错误"),
            AsyncError::ValidationError(msg) => write!(f, "验证错误: {}", msg),
        }
    }
}

impl Error for AsyncError {}

// 异步错误处理
async fn async_error_handling_demo() -> Result<(), AsyncError> {
    // 可能失败的异步操作
    async fn risky_operation(should_fail: bool) -> Result<String, AsyncError> {
        sleep(Duration::from_millis(100)).await;
        
        if should_fail {
            Err(AsyncError::NetworkError("连接失败".to_string()))
        } else {
            Ok("操作成功".to_string())
        }
    }
    
    // 使用 ? 操作符传播错误
    let result1 = risky_operation(false).await?;
    println!("第一个操作: {}", result1);
    
    // 错误处理
    match risky_operation(true).await {
        Ok(result) => println!("第二个操作: {}", result),
        Err(err) => println!("第二个操作失败: {}", err),
    }
    
    Ok(())
}
```

## Stream 和异步迭代

### Stream 基础

```rust
use futures::{Stream, StreamExt, stream};
use std::pin::Pin;
use std::task::{Context, Poll};

// 自定义 Stream 实现
struct CounterStream {
    current: usize,
    max: usize,
    delay: Duration,
}

impl CounterStream {
    fn new(max: usize, delay: Duration) -> Self {
        CounterStream {
            current: 0,
            max,
            delay,
        }
    }
}

impl Stream for CounterStream {
    type Item = usize;
    
    fn poll_next(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item>> {
        if self.current >= self.max {
            return Poll::Ready(None);
        }
        
        let current = self.current;
        self.current += 1;
        
        // 模拟异步延迟
        let waker = cx.waker().clone();
        let delay = self.delay;
        
        tokio::spawn(async move {
            sleep(delay).await;
            waker.wake();
        });
        
        Poll::Ready(Some(current))
    }
}

async fn stream_demo() {
    println!("=== Stream 演示 ===");
    
    // 使用自定义 Stream
    let mut counter_stream = CounterStream::new(5, Duration::from_millis(100));
    
    while let Some(value) = counter_stream.next().await {
        println!("计数: {}", value);
    }
    
    // Stream 操作
    let numbers = stream::iter(0..10);
    
    // map 操作
    let doubled: Vec<_> = numbers
        .map(|x| x * 2)
        .collect()
        .await;
    println!("翻倍结果: {:?}", doubled);
    
    // filter 操作
    let evens: Vec<_> = stream::iter(0..10)
        .filter(|&x| async move { x % 2 == 0 })
        .collect()
        .await;
    println!("偶数: {:?}", evens);
}
```

## 异步运行时

### Tokio 运行时

```rust
use tokio::runtime::{Builder, Runtime};
use tokio::task;

// 运行时配置
fn runtime_demo() {
    println!("=== 运行时演示 ===");
    
    // 单线程运行时
    let single_thread_rt = Builder::new_current_thread()
        .enable_all()
        .build()
        .unwrap();
    
    single_thread_rt.block_on(async {
        println!("单线程运行时执行");
        
        let tasks: Vec<_> = (0..3)
            .map(|i| {
                task::spawn_local(async move {
                    sleep(Duration::from_millis(100)).await;
                    println!("本地任务 {} 完成", i);
                })
            })
            .collect();
        
        for task in tasks {
            task.await.unwrap();
        }
    });
    
    // 多线程运行时
    let multi_thread_rt = Builder::new_multi_thread()
        .worker_threads(2)
        .enable_all()
        .build()
        .unwrap();
    
    multi_thread_rt.block_on(async {
        println!("多线程运行时执行");
        
        let tasks: Vec<_> = (0..5)
            .map(|i| {
                task::spawn(async move {
                    sleep(Duration::from_millis(50)).await;
                    println!("多线程任务 {} 完成", i);
                })
            })
            .collect();
        
        futures::future::join_all(tasks).await;
    });
}
```

## 实际应用示例

### 异步 HTTP 客户端

```rust
use std::collections::HashMap;
use tokio::time::timeout;

// 模拟 HTTP 客户端
struct AsyncHttpClient {
    base_url: String,
    timeout: Duration,
}

impl AsyncHttpClient {
    fn new(base_url: String, timeout: Duration) -> Self {
        AsyncHttpClient { base_url, timeout }
    }
    
    async fn get(&self, path: &str) -> Result<String, AsyncError> {
        println!("GET {}{}", self.base_url, path);
        
        // 模拟网络请求
        let request = async {
            sleep(Duration::from_millis(100)).await;
            
            // 模拟随机失败
            if rand::random::<f64>() < 0.1 {
                return Err(AsyncError::NetworkError("请求失败".to_string()));
            }
            
            Ok(format!("响应数据来自 {}", path))
        };
        
        timeout(self.timeout, request).await
            .map_err(|_| AsyncError::TimeoutError)?
    }
    
    async fn post(&self, path: &str, data: &str) -> Result<String, AsyncError> {
        println!("POST {}{} with data: {}", self.base_url, path, data);
        
        sleep(Duration::from_millis(150)).await;
        
        if data.is_empty() {
            return Err(AsyncError::ValidationError("数据不能为空".to_string()));
        }
        
        Ok(format!("POST 成功，数据: {}", data))
    }
}

async fn http_client_demo() {
    println!("=== HTTP 客户端演示 ===");
    
    let client = AsyncHttpClient::new(
        "https://api.example.com".to_string(),
        Duration::from_millis(500)
    );
    
    // 并发请求
    let requests = vec![
        client.get("/users"),
        client.get("/posts"),
        client.get("/comments"),
    ];
    
    let results = futures::future::join_all(requests).await;
    
    for (i, result) in results.into_iter().enumerate() {
        match result {
            Ok(data) => println!("请求 {} 成功: {}", i, data),
            Err(err) => println!("请求 {} 失败: {}", i, err),
        }
    }
}
```

## 性能优化和最佳实践

### 并发控制

```rust
use tokio::sync::Semaphore;
use std::sync::Arc;

// 并发控制
async fn concurrency_control_demo() {
    println!("=== 并发控制演示 ===");
    
    // 使用信号量限制并发数
    let semaphore = Arc::new(Semaphore::new(3)); // 最多3个并发任务
    
    let tasks: Vec<_> = (0..10)
        .map(|i| {
            let semaphore = Arc::clone(&semaphore);
            tokio::spawn(async move {
                let _permit = semaphore.acquire().await.unwrap();
                
                println!("任务 {} 开始执行", i);
                sleep(Duration::from_millis(200)).await;
                println!("任务 {} 完成", i);
                
                i
            })
        })
        .collect();
    
    let results: Vec<_> = futures::future::join_all(tasks)
        .await
        .into_iter()
        .map(|r| r.unwrap())
        .collect();
    
    println!("所有任务完成: {:?}", results);
}
```

### 错误处理最佳实践

```rust
// 错误处理最佳实践
async fn error_handling_best_practices() {
    println!("=== 错误处理最佳实践 ===");
    
    // 1. 使用 Result 类型
    async fn safe_operation(input: i32) -> Result<String, AsyncError> {
        if input < 0 {
            return Err(AsyncError::ValidationError("输入不能为负数".to_string()));
        }
        
        sleep(Duration::from_millis(50)).await;
        Ok(format!("处理结果: {}", input * 2))
    }
    
    // 2. 批量处理错误
    let inputs = vec![-1, 5, 10, -3, 15];
    let results: Vec<_> = futures::future::join_all(
        inputs.into_iter().map(safe_operation)
    ).await;
    
    let (successes, failures): (Vec<_>, Vec<_>) = results
        .into_iter()
        .partition(|r| r.is_ok());
    
    println!("成功: {} 个", successes.len());
    println!("失败: {} 个", failures.len());
    
    // 3. 重试机制
    async fn retry_operation<F, Fut, T, E>(
        mut operation: F,
        max_retries: usize,
    ) -> Result<T, E>
    where
        F: FnMut() -> Fut,
        Fut: std::future::Future<Output = Result<T, E>>,
    {
        let mut last_error = None;
        
        for attempt in 1..=max_retries {
            match operation().await {
                Ok(result) => return Ok(result),
                Err(err) => {
                    last_error = Some(err);
                    if attempt < max_retries {
                        sleep(Duration::from_millis(100 * attempt as u64)).await;
                    }
                }
            }
        }
        
        Err(last_error.unwrap())
    }
    
    let result = retry_operation(
        || safe_operation(-1),
        3
    ).await;
    
    match result {
        Ok(value) => println!("重试成功: {}", value),
        Err(err) => println!("重试失败: {}", err),
    }
}
```

## 练习题

### 基础练习

1. **异步计算器**
   - 实现一个异步计算器，支持加、减、乘、除操作
   - 每个操作都有模拟的延迟
   - 支持批量计算

2. **异步文件处理器**
   - 实现异步文件读写
   - 支持并发处理多个文件
   - 包含错误处理和重试机制

3. **简单的异步缓存**
   - 实现一个异步键值缓存
   - 支持 get、set、delete 操作
   - 包含过期时间功能

### 进阶练习

4. **异步任务队列**
   - 实现一个异步任务队列系统
   - 支持任务优先级
   - 包含任务状态监控

5. **异步数据管道**
   - 实现一个数据处理管道
   - 支持多阶段数据转换
   - 包含背压控制

6. **异步聊天服务器**
   - 实现一个简单的异步聊天服务器
   - 支持多客户端连接
   - 包含消息广播功能

## 总结

异步编程是 Rust 的重要特性，通过本教程你应该掌握：

### 核心概念
- Future trait 和异步执行模型
- async/await 语法的使用
- Stream 和异步迭代
- 异步运行时的配置和使用

### 实践技能
- 异步函数的编写和组合
- 错误处理和资源管理
- 并发控制和性能优化
- 实际应用场景的实现

### 最佳实践
- 选择合适的并发模型
- 合理的错误处理策略
- 性能优化技巧
- 代码组织和模块化

异步编程让 Rust 能够高效处理 I/O 密集型任务，是现代系统编程的重要工具。继续实践和探索，你将能够构建高性能的异步应用程序！

---

**恭喜你完成了 Rust 教程系列的最后一节！** 🎉

通过这24节教程，你已经系统学习了 Rust 编程语言的核心概念和实践技能。从基础的输出语句到高级的异步编程，每一步都为你打下了坚实的基础。

现在你已经具备了：
- 扎实的 Rust 语法基础
- 深入的内存管理理解
- 丰富的实践经验
- 现代编程范式的掌握

继续你的 Rust 编程之旅，探索更广阔的应用领域吧！