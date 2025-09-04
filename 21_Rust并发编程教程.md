# Rust 教程 21：并发编程

## 并发编程概述

Rust 的并发编程以安全性为核心，通过所有权系统在编译时防止数据竞争。Rust 提供了多种并发模型：

- **线程** - 操作系统级别的并行执行
- **消息传递** - 通过通道进行线程间通信
- **共享状态** - 使用锁和原子操作
- **异步编程** - 基于 Future 的非阻塞编程

```rust
use std::thread;
use std::time::Duration;

fn basic_concurrency_demo() {
    println!("=== 基础并发演示 ===");
    
    // 创建线程
    let handle = thread::spawn(|| {
        for i in 1..=5 {
            println!("子线程: {}", i);
            thread::sleep(Duration::from_millis(100));
        }
    });
    
    // 主线程工作
    for i in 1..=3 {
        println!("主线程: {}", i);
        thread::sleep(Duration::from_millis(150));
    }
    
    // 等待子线程完成
    handle.join().unwrap();
    println!("所有线程完成");
}

fn main() {
    basic_concurrency_demo();
}
```

## 线程基础

### 创建和管理线程
```rust
use std::thread;
use std::time::Duration;

fn thread_basics() {
    println!("=== 线程基础 ===");
    
    // 1. 基本线程创建
    let handle1 = thread::spawn(|| {
        println!("这是一个简单的线程");
    });
    
    // 2. 带参数的线程
    let data = vec![1, 2, 3, 4, 5];
    let handle2 = thread::spawn(move || {
        println!("处理数据: {:?}", data);
        data.iter().sum::<i32>()
    });
    
    // 3. 命名线程
    let handle3 = thread::Builder::new()
        .name("worker-thread".to_string())
        .spawn(|| {
            println!("工作线程: {}", thread::current().name().unwrap_or("unnamed"));
            42
        })
        .unwrap();
    
    // 4. 设置栈大小
    let handle4 = thread::Builder::new()
        .stack_size(32 * 1024) // 32KB 栈
        .spawn(|| {
            println!("自定义栈大小的线程");
        })
        .unwrap();
    
    // 等待所有线程完成
    handle1.join().unwrap();
    
    let result = handle2.join().unwrap();
    println!("线程2返回结果: {}", result);
    
    let result = handle3.join().unwrap();
    println!("线程3返回结果: {}", result);
    
    handle4.join().unwrap();
}

// 线程池示例
use std::sync::{Arc, Mutex};
use std::sync::mpsc;

struct ThreadPool {
    workers: Vec<Worker>,
    sender: mpsc::Sender<Job>,
}

type Job = Box<dyn FnOnce() + Send + 'static>;

impl ThreadPool {
    fn new(size: usize) -> ThreadPool {
        assert!(size > 0);
        
        let (sender, receiver) = mpsc::channel();
        let receiver = Arc::new(Mutex::new(receiver));
        
        let mut workers = Vec::with_capacity(size);
        
        for id in 0..size {
            workers.push(Worker::new(id, Arc::clone(&receiver)));
        }
        
        ThreadPool { workers, sender }
    }
    
    fn execute<F>(&self, f: F)
    where
        F: FnOnce() + Send + 'static,
    {
        let job = Box::new(f);
        self.sender.send(job).unwrap();
    }
}

struct Worker {
    id: usize,
    thread: thread::JoinHandle<()>,
}

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        let thread = thread::spawn(move || loop {
            let job = receiver.lock().unwrap().recv().unwrap();
            println!("Worker {} 开始执行任务", id);
            job();
            println!("Worker {} 完成任务", id);
        });
        
        Worker { id, thread }
    }
}

fn thread_pool_demo() {
    println!("\n=== 线程池演示 ===");
    
    let pool = ThreadPool::new(4);
    
    for i in 0..8 {
        pool.execute(move || {
            println!("任务 {} 正在执行", i);
            thread::sleep(Duration::from_millis(500));
            println!("任务 {} 完成", i);
        });
    }
    
    thread::sleep(Duration::from_secs(3));
    println!("所有任务提交完成");
}

fn main() {
    thread_basics();
    thread_pool_demo();
}
```

### 线程间数据共享
```rust
use std::thread;
use std::sync::{Arc, Mutex};
use std::time::Duration;

// 共享计数器示例
fn shared_counter_demo() {
    println!("=== 共享计数器演示 ===");
    
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];
    
    for i in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            for j in 0..100 {
                let mut num = counter.lock().unwrap();
                *num += 1;
                if j % 20 == 0 {
                    println!("线程 {} 增加计数器到 {}", i, *num);
                }
            }
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    println!("最终计数器值: {}", *counter.lock().unwrap());
}

// 生产者-消费者模式
use std::collections::VecDeque;

struct Buffer<T> {
    data: Arc<Mutex<VecDeque<T>>>,
    capacity: usize,
}

impl<T> Buffer<T> {
    fn new(capacity: usize) -> Self {
        Buffer {
            data: Arc::new(Mutex::new(VecDeque::new())),
            capacity,
        }
    }
    
    fn push(&self, item: T) -> Result<(), &'static str> {
        let mut queue = self.data.lock().unwrap();
        if queue.len() >= self.capacity {
            Err("缓冲区已满")
        } else {
            queue.push_back(item);
            Ok(())
        }
    }
    
    fn pop(&self) -> Option<T> {
        let mut queue = self.data.lock().unwrap();
        queue.pop_front()
    }
    
    fn len(&self) -> usize {
        let queue = self.data.lock().unwrap();
        queue.len()
    }
    
    fn is_empty(&self) -> bool {
        let queue = self.data.lock().unwrap();
        queue.is_empty()
    }
}

impl<T> Clone for Buffer<T> {
    fn clone(&self) -> Self {
        Buffer {
            data: Arc::clone(&self.data),
            capacity: self.capacity,
        }
    }
}

fn producer_consumer_demo() {
    println!("\n=== 生产者-消费者演示 ===");
    
    let buffer = Buffer::new(5);
    let mut handles = vec![];
    
    // 生产者线程
    for i in 0..3 {
        let buffer = buffer.clone();
        let handle = thread::spawn(move || {
            for j in 0..10 {
                let item = format!("P{}-Item{}", i, j);
                loop {
                    match buffer.push(item.clone()) {
                        Ok(()) => {
                            println!("生产者 {} 生产: {}", i, item);
                            break;
                        }
                        Err(_) => {
                            thread::sleep(Duration::from_millis(10));
                        }
                    }
                }
                thread::sleep(Duration::from_millis(50));
            }
        });
        handles.push(handle);
    }
    
    // 消费者线程
    for i in 0..2 {
        let buffer = buffer.clone();
        let handle = thread::spawn(move || {
            for _ in 0..15 {
                loop {
                    if let Some(item) = buffer.pop() {
                        println!("消费者 {} 消费: {}", i, item);
                        break;
                    } else {
                        thread::sleep(Duration::from_millis(10));
                    }
                }
                thread::sleep(Duration::from_millis(100));
            }
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    println!("剩余缓冲区大小: {}", buffer.len());
}

fn main() {
    shared_counter_demo();
    producer_consumer_demo();
}
```

## 消息传递

### 通道 (Channel) 基础
```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn basic_channel_demo() {
    println!("=== 基础通道演示 ===");
    
    // 1. 单生产者单消费者
    let (tx, rx) = mpsc::channel();
    
    thread::spawn(move || {
        let messages = vec![
            "Hello".to_string(),
            "from".to_string(),
            "the".to_string(),
            "thread".to_string(),
        ];
        
        for msg in messages {
            tx.send(msg).unwrap();
            thread::sleep(Duration::from_millis(100));
        }
    });
    
    for received in rx {
        println!("收到消息: {}", received);
    }
}

// 多生产者单消费者
fn multiple_producer_demo() {
    println!("\n=== 多生产者演示 ===");
    
    let (tx, rx) = mpsc::channel();
    
    for i in 0..3 {
        let tx = tx.clone();
        thread::spawn(move || {
            for j in 0..5 {
                let msg = format!("生产者 {} 消息 {}", i, j);
                tx.send(msg).unwrap();
                thread::sleep(Duration::from_millis(100));
            }
        });
    }
    
    // 丢弃原始发送者
    drop(tx);
    
    for received in rx {
        println!("收到: {}", received);
    }
}

// 同步通道
fn sync_channel_demo() {
    println!("\n=== 同步通道演示 ===");
    
    let (tx, rx) = mpsc::sync_channel(2); // 缓冲区大小为2
    
    let sender_handle = thread::spawn(move || {
        for i in 0..5 {
            println!("发送消息 {}", i);
            tx.send(i).unwrap();
            println!("消息 {} 已发送", i);
        }
    });
    
    thread::sleep(Duration::from_millis(500));
    
    for received in rx {
        println!("接收到: {}", received);
        thread::sleep(Duration::from_millis(200));
    }
    
    sender_handle.join().unwrap();
}

fn main() {
    basic_channel_demo();
    multiple_producer_demo();
    sync_channel_demo();
}
```

### 高级通道模式
```rust
use std::sync::mpsc;
use std::thread;
use std::time::{Duration, Instant};

// 工作分发系统
#[derive(Debug, Clone)]
enum WorkItem {
    Task { id: u32, data: String },
    Shutdown,
}

#[derive(Debug)]
enum WorkResult {
    Success { id: u32, result: String },
    Error { id: u32, error: String },
}

struct WorkerSystem {
    task_sender: mpsc::Sender<WorkItem>,
    result_receiver: mpsc::Receiver<WorkResult>,
    workers: Vec<thread::JoinHandle<()>>,
}

impl WorkerSystem {
    fn new(num_workers: usize) -> Self {
        let (task_tx, task_rx) = mpsc::channel();
        let (result_tx, result_rx) = mpsc::channel();
        
        let task_rx = std::sync::Arc::new(std::sync::Mutex::new(task_rx));
        let mut workers = Vec::new();
        
        for worker_id in 0..num_workers {
            let task_rx = std::sync::Arc::clone(&task_rx);
            let result_tx = result_tx.clone();
            
            let worker = thread::spawn(move || {
                loop {
                    let work_item = {
                        let rx = task_rx.lock().unwrap();
                        rx.recv()
                    };
                    
                    match work_item {
                        Ok(WorkItem::Task { id, data }) => {
                            println!("Worker {} 处理任务 {}", worker_id, id);
                            
                            // 模拟工作
                            thread::sleep(Duration::from_millis(100 + (id % 3) * 50));
                            
                            let result = if data.contains("error") {
                                WorkResult::Error {
                                    id,
                                    error: "处理失败".to_string(),
                                }
                            } else {
                                WorkResult::Success {
                                    id,
                                    result: format!("处理完成: {}", data.to_uppercase()),
                                }
                            };
                            
                            result_tx.send(result).unwrap();
                        }
                        Ok(WorkItem::Shutdown) => {
                            println!("Worker {} 收到关闭信号", worker_id);
                            // 将关闭信号传递给其他worker
                            let _ = task_tx.lock().unwrap().send(WorkItem::Shutdown);
                            break;
                        }
                        Err(_) => {
                            println!("Worker {} 通道关闭", worker_id);
                            break;
                        }
                    }
                }
            });
            
            workers.push(worker);
        }
        
        // 关闭多余的result_tx
        drop(result_tx);
        
        WorkerSystem {
            task_sender: task_tx,
            result_receiver: result_rx,
            workers,
        }
    }
    
    fn submit_task(&self, id: u32, data: String) -> Result<(), &'static str> {
        self.task_sender
            .send(WorkItem::Task { id, data })
            .map_err(|_| "无法发送任务")
    }
    
    fn shutdown(&self) {
        let _ = self.task_sender.send(WorkItem::Shutdown);
    }
    
    fn collect_results(&self, timeout: Duration) -> Vec<WorkResult> {
        let mut results = Vec::new();
        let start = Instant::now();
        
        while start.elapsed() < timeout {
            match self.result_receiver.recv_timeout(Duration::from_millis(100)) {
                Ok(result) => results.push(result),
                Err(mpsc::RecvTimeoutError::Timeout) => continue,
                Err(mpsc::RecvTimeoutError::Disconnected) => break,
            }
        }
        
        results
    }
}

fn worker_system_demo() {
    println!("=== 工作分发系统演示 ===");
    
    let system = WorkerSystem::new(3);
    
    // 提交任务
    let tasks = vec![
        (1, "process data".to_string()),
        (2, "calculate sum".to_string()),
        (3, "error task".to_string()),
        (4, "transform text".to_string()),
        (5, "validate input".to_string()),
        (6, "generate report".to_string()),
    ];
    
    for (id, data) in tasks {
        system.submit_task(id, data).unwrap();
    }
    
    // 收集结果
    let results = system.collect_results(Duration::from_secs(2));
    
    println!("收到 {} 个结果:", results.len());
    for result in results {
        match result {
            WorkResult::Success { id, result } => {
                println!("  任务 {} 成功: {}", id, result);
            }
            WorkResult::Error { id, error } => {
                println!("  任务 {} 失败: {}", id, error);
            }
        }
    }
    
    // 关闭系统
    system.shutdown();
    
    // 等待所有worker完成
    for worker in system.workers {
        worker.join().unwrap();
    }
}

fn main() {
    worker_system_demo();
}
```

### 选择器模式 (Select-like)
```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

// 模拟 select 功能
fn select_demo() {
    println!("=== 选择器模式演示 ===");
    
    let (tx1, rx1) = mpsc::channel();
    let (tx2, rx2) = mpsc::channel();
    let (tx3, rx3) = mpsc::channel();
    
    // 发送者线程
    thread::spawn(move || {
        thread::sleep(Duration::from_millis(100));
        tx1.send("来自通道1的消息").unwrap();
    });
    
    thread::spawn(move || {
        thread::sleep(Duration::from_millis(200));
        tx2.send("来自通道2的消息").unwrap();
    });
    
    thread::spawn(move || {
        thread::sleep(Duration::from_millis(150));
        tx3.send("来自通道3的消息").unwrap();
    });
    
    // 简单的轮询选择
    let mut received_count = 0;
    let max_messages = 3;
    
    while received_count < max_messages {
        let mut found = false;
        
        // 尝试从每个通道接收
        if let Ok(msg) = rx1.try_recv() {
            println!("通道1: {}", msg);
            received_count += 1;
            found = true;
        }
        
        if let Ok(msg) = rx2.try_recv() {
            println!("通道2: {}", msg);
            received_count += 1;
            found = true;
        }
        
        if let Ok(msg) = rx3.try_recv() {
            println!("通道3: {}", msg);
            received_count += 1;
            found = true;
        }
        
        if !found {
            thread::sleep(Duration::from_millis(10));
        }
    }
}

// 使用 crossbeam 实现真正的 select
// 注意：这需要添加 crossbeam 依赖
/*
use crossbeam_channel as channel;

fn crossbeam_select_demo() {
    println!("\n=== Crossbeam Select 演示 ===");
    
    let (tx1, rx1) = channel::unbounded();
    let (tx2, rx2) = channel::unbounded();
    
    thread::spawn(move || {
        thread::sleep(Duration::from_millis(100));
        tx1.send("快速消息").unwrap();
    });
    
    thread::spawn(move || {
        thread::sleep(Duration::from_millis(200));
        tx2.send("慢速消息").unwrap();
    });
    
    channel::select! {
        recv(rx1) -> msg => println!("收到快速消息: {:?}", msg),
        recv(rx2) -> msg => println!("收到慢速消息: {:?}", msg),
        default(Duration::from_millis(50)) => println!("超时，没有收到消息"),
    }
}
*/

fn main() {
    select_demo();
    // crossbeam_select_demo(); // 需要 crossbeam 依赖
}
```

## 共享状态并发

### 互斥锁和读写锁
```rust
use std::sync::{Arc, Mutex, RwLock};
use std::thread;
use std::time::Duration;
use std::collections::HashMap;

// 互斥锁示例
fn mutex_demo() {
    println!("=== 互斥锁演示 ===");
    
    let data = Arc::new(Mutex::new(vec![1, 2, 3]));
    let mut handles = vec![];
    
    for i in 0..3 {
        let data = Arc::clone(&data);
        let handle = thread::spawn(move || {
            let mut v = data.lock().unwrap();
            v.push(i);
            println!("线程 {} 添加了 {}, 当前向量: {:?}", i, i, *v);
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    println!("最终向量: {:?}", *data.lock().unwrap());
}

// 读写锁示例
fn rwlock_demo() {
    println!("\n=== 读写锁演示 ===");
    
    let data = Arc::new(RwLock::new(HashMap::new()));
    let mut handles = vec![];
    
    // 写入线程
    for i in 0..3 {
        let data = Arc::clone(&data);
        let handle = thread::spawn(move || {
            let mut map = data.write().unwrap();
            map.insert(format!("key{}", i), i * 10);
            println!("写入线程 {} 插入 key{} = {}", i, i, i * 10);
            thread::sleep(Duration::from_millis(100));
        });
        handles.push(handle);
    }
    
    // 读取线程
    for i in 0..5 {
        let data = Arc::clone(&data);
        let handle = thread::spawn(move || {
            thread::sleep(Duration::from_millis(50));
            let map = data.read().unwrap();
            println!("读取线程 {} 看到 {} 个键", i, map.len());
            for (key, value) in map.iter() {
                println!("  {} = {}", key, value);
            }
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
}

// 条件变量示例
use std::sync::Condvar;

struct Queue<T> {
    items: Mutex<Vec<T>>,
    not_empty: Condvar,
}

impl<T> Queue<T> {
    fn new() -> Self {
        Queue {
            items: Mutex::new(Vec::new()),
            not_empty: Condvar::new(),
        }
    }
    
    fn push(&self, item: T) {
        let mut items = self.items.lock().unwrap();
        items.push(item);
        self.not_empty.notify_one();
    }
    
    fn pop(&self) -> T {
        let mut items = self.items.lock().unwrap();
        while items.is_empty() {
            items = self.not_empty.wait(items).unwrap();
        }
        items.remove(0)
    }
}

fn condvar_demo() {
    println!("\n=== 条件变量演示 ===");
    
    let queue = Arc::new(Queue::new());
    let mut handles = vec![];
    
    // 消费者线程
    for i in 0..2 {
        let queue = Arc::clone(&queue);
        let handle = thread::spawn(move || {
            for _ in 0..3 {
                let item = queue.pop();
                println!("消费者 {} 获取到: {}", i, item);
            }
        });
        handles.push(handle);
    }
    
    // 生产者线程
    let queue_producer = Arc::clone(&queue);
    let handle = thread::spawn(move || {
        for i in 0..6 {
            thread::sleep(Duration::from_millis(200));
            queue_producer.push(format!("item-{}", i));
            println!("生产者推送: item-{}", i);
        }
    });
    handles.push(handle);
    
    for handle in handles {
        handle.join().unwrap();
    }
}

fn main() {
    mutex_demo();
    rwlock_demo();
    condvar_demo();
}
```

### 原子操作
```rust
use std::sync::atomic::{AtomicUsize, AtomicBool, Ordering};
use std::sync::Arc;
use std::thread;
use std::time::Duration;

// 原子计数器
fn atomic_counter_demo() {
    println!("=== 原子计数器演示 ===");
    
    let counter = Arc::new(AtomicUsize::new(0));
    let mut handles = vec![];
    
    for i in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            for _ in 0..1000 {
                counter.fetch_add(1, Ordering::SeqCst);
            }
            println!("线程 {} 完成计数", i);
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    println!("最终计数: {}", counter.load(Ordering::SeqCst));
}

// 原子标志
struct AtomicFlag {
    flag: AtomicBool,
}

impl AtomicFlag {
    fn new() -> Self {
        AtomicFlag {
            flag: AtomicBool::new(false),
        }
    }
    
    fn set(&self) {
        self.flag.store(true, Ordering::SeqCst);
    }
    
    fn is_set(&self) -> bool {
        self.flag.load(Ordering::SeqCst)
    }
    
    fn test_and_set(&self) -> bool {
        self.flag.swap(true, Ordering::SeqCst)
    }
    
    fn clear(&self) {
        self.flag.store(false, Ordering::SeqCst);
    }
}

fn atomic_flag_demo() {
    println!("\n=== 原子标志演示 ===");
    
    let flag = Arc::new(AtomicFlag::new());
    let mut handles = vec![];
    
    // 竞争设置标志的线程
    for i in 0..5 {
        let flag = Arc::clone(&flag);
        let handle = thread::spawn(move || {
            thread::sleep(Duration::from_millis(i * 10));
            
            if !flag.test_and_set() {
                println!("线程 {} 首先设置了标志", i);
                thread::sleep(Duration::from_millis(100));
                flag.clear();
                println!("线程 {} 清除了标志", i);
            } else {
                println!("线程 {} 发现标志已被设置", i);
            }
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
}

// 无锁栈
struct LockFreeStack<T> {
    head: AtomicUsize,
}

struct Node<T> {
    data: T,
    next: usize,
}

impl<T> LockFreeStack<T> {
    fn new() -> Self {
        LockFreeStack {
            head: AtomicUsize::new(0),
        }
    }
    
    // 简化版本，实际实现需要内存管理
    fn push(&self, _data: T) {
        // 这里只是演示原子操作的概念
        // 实际的无锁栈实现非常复杂
        println!("推送数据到无锁栈");
    }
    
    fn pop(&self) -> Option<T> {
        // 简化版本
        println!("从无锁栈弹出数据");
        None
    }
}

// 自旋锁实现
struct SpinLock {
    locked: AtomicBool,
}

impl SpinLock {
    fn new() -> Self {
        SpinLock {
            locked: AtomicBool::new(false),
        }
    }
    
    fn lock(&self) {
        while self.locked.compare_exchange_weak(
            false,
            true,
            Ordering::Acquire,
            Ordering::Relaxed,
        ).is_err() {
            // 自旋等待
            std::hint::spin_loop();
        }
    }
    
    fn unlock(&self) {
        self.locked.store(false, Ordering::Release);
    }
}

fn spinlock_demo() {
    println!("\n=== 自旋锁演示 ===");
    
    let spinlock = Arc::new(SpinLock::new());
    let counter = Arc::new(AtomicUsize::new(0));
    let mut handles = vec![];
    
    for i in 0..5 {
        let spinlock = Arc::clone(&spinlock);
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            for j in 0..100 {
                spinlock.lock();
                let old_value = counter.load(Ordering::SeqCst);
                thread::sleep(Duration::from_nanos(1)); // 模拟临界区工作
                counter.store(old_value + 1, Ordering::SeqCst);
                spinlock.unlock();
                
                if j % 20 == 0 {
                    println!("线程 {} 完成 {} 次操作", i, j + 1);
                }
            }
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    println!("自旋锁保护的计数器最终值: {}", counter.load(Ordering::SeqCst));
}

fn main() {
    atomic_counter_demo();
    atomic_flag_demo();
    spinlock_demo();
}
```

## 异步编程基础

### Future 和 async/await
```rust
// 注意：这个示例需要 tokio 运行时
// 在 Cargo.toml 中添加: tokio = { version = "1", features = ["full"] }

use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use std::time::Duration;

// 手动实现 Future
struct DelayFuture {
    duration: Duration,
    start_time: Option<std::time::Instant>,
}

impl DelayFuture {
    fn new(duration: Duration) -> Self {
        DelayFuture {
            duration,
            start_time: None,
        }
    }
}

impl Future for DelayFuture {
    type Output = ();
    
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let start_time = self.start_time.get_or_insert_with(std::time::Instant::now);
        
        if start_time.elapsed() >= self.duration {
            Poll::Ready(())
        } else {
            // 在实际实现中，这里应该注册一个定时器
            cx.waker().wake_by_ref();
            Poll::Pending
        }
    }
}

// 基础异步函数
async fn simple_async_function() {
    println!("异步函数开始");
    DelayFuture::new(Duration::from_millis(100)).await;
    println!("异步函数完成");
}

// 异步计算
async fn async_computation(n: u32) -> u32 {
    println!("开始计算 {}", n);
    
    // 模拟异步工作
    DelayFuture::new(Duration::from_millis(n as u64 * 10)).await;
    
    let result = n * n;
    println!("计算 {} 完成，结果: {}", n, result);
    result
}

// 并发执行多个异步任务
async fn concurrent_tasks() {
    println!("=== 并发异步任务演示 ===");
    
    let task1 = async_computation(5);
    let task2 = async_computation(3);
    let task3 = async_computation(7);
    
    // 并发执行
    let (result1, result2, result3) = tokio::join!(task1, task2, task3);
    
    println!("所有任务完成: {} + {} + {} = {}", 
             result1, result2, result3, result1 + result2 + result3);
}

// 异步流处理
use tokio::time::{sleep, interval};
use tokio_stream::{wrappers::IntervalStream, StreamExt};

async fn stream_processing() {
    println!("\n=== 异步流处理演示 ===");
    
    let mut stream = IntervalStream::new(interval(Duration::from_millis(200)))
        .take(5)
        .enumerate();
    
    while let Some((i, _)) = stream.next().await {
        println!("流事件 {}", i);
    }
}

// 异步 HTTP 客户端示例（需要 reqwest 依赖）
/*
async fn http_requests() {
    println!("\n=== 异步 HTTP 请求演示 ===");
    
    let urls = vec![
        "https://httpbin.org/delay/1",
        "https://httpbin.org/delay/2",
        "https://httpbin.org/delay/1",
    ];
    
    let client = reqwest::Client::new();
    let mut tasks = vec![];
    
    for (i, url) in urls.iter().enumerate() {
        let client = client.clone();
        let url = url.to_string();
        let task = tokio::spawn(async move {
            match client.get(&url).send().await {
                Ok(response) => {
                    println!("请求 {} 完成，状态: {}", i, response.status());
                    response.status().as_u16()
                }
                Err(e) => {
                    println!("请求 {} 失败: {}", i, e);
                    0
                }
            }
        });
        tasks.push(task);
    }
    
    for task in tasks {
        let _ = task.await;
    }
}
*/

#[tokio::main]
async fn main() {
    simple_async_function().await;
    concurrent_tasks().await;
    stream_processing().await;
    // http_requests().await; // 需要 reqwest 依赖
}
```

### 异步通道和同步原语
```rust
use tokio::sync::{mpsc, oneshot, broadcast, Mutex, RwLock, Semaphore};
use tokio::time::{sleep, Duration};
use std::sync::Arc;

// 异步 MPSC 通道
async fn async_mpsc_demo() {
    println!("=== 异步 MPSC 通道演示 ===");
    
    let (tx, mut rx) = mpsc::channel(32);
    
    // 生产者任务
    let producer = tokio::spawn(async move {
        for i in 0..10 {
            if tx.send(format!("消息 {}", i)).await.is_err() {
                println!("接收者已关闭");
                break;
            }
            sleep(Duration::from_millis(100)).await;
        }
    });
    
    // 消费者任务
    let consumer = tokio::spawn(async move {
        while let Some(msg) = rx.recv().await {
            println!("收到: {}", msg);
        }
    });
    
    let _ = tokio::join!(producer, consumer);
}

// 一次性通道
async fn oneshot_demo() {
    println!("\n=== 一次性通道演示 ===");
    
    let (tx, rx) = oneshot::channel();
    
    let sender_task = tokio::spawn(async move {
        sleep(Duration::from_millis(500)).await;
        let result = "计算结果";
        if tx.send(result).is_err() {
            println!("接收者已丢弃");
        }
    });
    
    let receiver_task = tokio::spawn(async move {
        match rx.await {
            Ok(result) => println!("收到结果: {}", result),
            Err(_) => println!("发送者已丢弃"),
        }
    });
    
    let _ = tokio::join!(sender_task, receiver_task);
}

// 广播通道
async fn broadcast_demo() {
    println!("\n=== 广播通道演示 ===");
    
    let (tx, _) = broadcast::channel(16);
    
    // 创建多个接收者
    let mut rx1 = tx.subscribe();
    let mut rx2 = tx.subscribe();
    let mut rx3 = tx.subscribe();
    
    // 接收者任务
    let receiver1 = tokio::spawn(async move {
        while let Ok(msg) = rx1.recv().await {
            println!("接收者1: {}", msg);
        }
    });
    
    let receiver2 = tokio::spawn(async move {
        while let Ok(msg) = rx2.recv().await {
            println!("接收者2: {}", msg);
        }
    });
    
    let receiver3 = tokio::spawn(async move {
        while let Ok(msg) = rx3.recv().await {
            println!("接收者3: {}", msg);
        }
    });
    
    // 发送者任务
    let sender = tokio::spawn(async move {
        for i in 0..5 {
            if tx.send(format!("广播消息 {}", i)).is_err() {
                println!("没有活跃的接收者");
                break;
            }
            sleep(Duration::from_millis(200)).await;
        }
    });
    
    let _ = tokio::join!(sender, receiver1, receiver2, receiver3);
}

// 异步互斥锁
async fn async_mutex_demo() {
    println!("\n=== 异步互斥锁演示 ===");
    
    let data = Arc::new(Mutex::new(0));
    let mut tasks = vec![];
    
    for i in 0..5 {
        let data = Arc::clone(&data);
        let task = tokio::spawn(async move {
            for j in 0..10 {
                let mut guard = data.lock().await;
                *guard += 1;
                println!("任务 {} 第 {} 次，当前值: {}", i, j + 1, *guard);
                
                // 模拟异步工作
                sleep(Duration::from_millis(10)).await;
            }
        });
        tasks.push(task);
    }
    
    for task in tasks {
        task.await.unwrap();
    }
    
    println!("最终值: {}", *data.lock().await);
}

// 信号量
async fn semaphore_demo() {
    println!("\n=== 信号量演示 ===");
    
    let semaphore = Arc::new(Semaphore::new(3)); // 最多3个并发任务
    let mut tasks = vec![];
    
    for i in 0..10 {
        let semaphore = Arc::clone(&semaphore);
        let task = tokio::spawn(async move {
            let _permit = semaphore.acquire().await.unwrap();
            println!("任务 {} 开始执行", i);
            
            // 模拟工作
            sleep(Duration::from_millis(500)).await;
            
            println!("任务 {} 完成", i);
        });
        tasks.push(task);
    }
    
    for task in tasks {
        task.await.unwrap();
    }
}

#[tokio::main]
async fn main() {
    async_mpsc_demo().await;
    oneshot_demo().await;
    broadcast_demo().await;
    async_mutex_demo().await;
    semaphore_demo().await;
}
```

## 实际应用示例

### 并发 Web 爬虫
```rust
use std::collections::HashSet;
use std::sync::Arc;
use tokio::sync::{mpsc, Mutex, Semaphore};
use tokio::time::{sleep, Duration};

#[derive(Debug, Clone)]
struct CrawlResult {
    url: String,
    status: u16,
    links: Vec<String>,
    content_length: usize,
}

struct WebCrawler {
    max_concurrent: usize,
    visited: Arc<Mutex<HashSet<String>>>,
    semaphore: Arc<Semaphore>,
}

impl WebCrawler {
    fn new(max_concurrent: usize) -> Self {
        WebCrawler {
            max_concurrent,
            visited: Arc::new(Mutex::new(HashSet::new())),
            semaphore: Arc::new(Semaphore::new(max_concurrent)),
        }
    }
    
    async fn crawl(&self, start_urls: Vec<String>) -> Vec<CrawlResult> {
        let (tx, mut rx) = mpsc::channel(100);
        let mut results = Vec::new();
        let mut pending_tasks = 0;
        
        // 添加初始URL到队列
        for url in start_urls {
            if self.should_crawl(&url).await {
                self.spawn_crawl_task(url, tx.clone()).await;
                pending_tasks += 1;
            }
        }
        
        drop(tx); // 关闭发送端
        
        // 收集结果
        while let Some(result) = rx.recv().await {
            println!("爬取完成: {} (状态: {}, 大小: {} bytes)", 
                     result.url, result.status, result.content_length);
            results.push(result);
            pending_tasks -= 1;
        }
        
        results
    }
    
    async fn should_crawl(&self, url: &str) -> bool {
        let mut visited = self.visited.lock().await;
        if visited.contains(url) {
            false
        } else {
            visited.insert(url.to_string());
            true
        }
    }
    
    async fn spawn_crawl_task(&self, url: String, tx: mpsc::Sender<CrawlResult>) {
        let semaphore = Arc::clone(&self.semaphore);
        
        tokio::spawn(async move {
            let _permit = semaphore.acquire().await.unwrap();
            
            match Self::fetch_url(&url).await {
                Ok(result) => {
                    if tx.send(result).await.is_err() {
                        println!("接收者已关闭");
                    }
                }
                Err(e) => {
                    println!("爬取失败 {}: {}", url, e);
                }
            }
        });
    }
    
    async fn fetch_url(url: &str) -> Result<CrawlResult, String> {
        // 模拟HTTP请求
        println!("正在爬取: {}", url);
        
        // 模拟网络延迟
        sleep(Duration::from_millis(100 + (url.len() % 500) as u64)).await;
        
        // 模拟不同的响应
        let status = if url.contains("error") { 404 } else { 200 };
        let content_length = url.len() * 100;
        
        // 模拟提取链接
        let links = vec![
            format!("{}/page1", url),
            format!("{}/page2", url),
        ];
        
        Ok(CrawlResult {
            url: url.to_string(),
            status,
            links,
            content_length,
        })
    }
}

async fn web_crawler_demo() {
    println!("=== 并发网络爬虫演示 ===");
    
    let crawler = WebCrawler::new(5);
    
    let start_urls = vec![
        "https://example.com".to_string(),
        "https://test.com".to_string(),
        "https://demo.com".to_string(),
        "https://error.com".to_string(),
        "https://sample.com".to_string(),
    ];
    
    let results = crawler.crawl(start_urls).await;
    
    println!("\n爬取统计:");
    println!("总共爬取: {} 个页面", results.len());
    
    let successful = results.iter().filter(|r| r.status == 200).count();
    println!("成功: {} 个", successful);
    
    let failed = results.len() - successful;
    println!("失败: {} 个", failed);
    
    let total_size: usize = results.iter().map(|r| r.content_length).sum();
    println!("总数据量: {} bytes", total_size);
}

#[tokio::main]
async fn main() {
    web_crawler_demo().await;
}
```

### 生产者-消费者系统
```rust
use tokio::sync::{mpsc, Notify};
use tokio::time::{sleep, Duration, Instant};
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};

#[derive(Debug, Clone)]
struct Task {
    id: usize,
    data: String,
    priority: u8,
    created_at: Instant,
}

struct TaskQueue {
    sender: mpsc::Sender<Task>,
    stats: Arc<TaskStats>,
}

struct TaskStats {
    produced: AtomicUsize,
    consumed: AtomicUsize,
    failed: AtomicUsize,
}

impl TaskStats {
    fn new() -> Self {
        TaskStats {
            produced: AtomicUsize::new(0),
            consumed: AtomicUsize::new(0),
            failed: AtomicUsize::new(0),
        }
    }
    
    fn increment_produced(&self) {
        self.produced.fetch_add(1, Ordering::SeqCst);
    }
    
    fn increment_consumed(&self) {
        self.consumed.fetch_add(1, Ordering::SeqCst);
    }
    
    fn increment_failed(&self) {
        self.failed.fetch_add(1, Ordering::SeqCst);
    }
    
    fn print_stats(&self) {
        println!("统计 - 生产: {}, 消费: {}, 失败: {}", 
                 self.produced.load(Ordering::SeqCst),
                 self.consumed.load(Ordering::SeqCst),
                 self.failed.load(Ordering::SeqCst));
    }
}

impl TaskQueue {
    fn new(buffer_size: usize) -> (Self, mpsc::Receiver<Task>) {
        let (sender, receiver) = mpsc::channel(buffer_size);
        let stats = Arc::new(TaskStats::new());
        
        (TaskQueue { sender, stats }, receiver)
    }
    
    async fn produce_task(&self, task: Task) -> Result<(), &'static str> {
        match self.sender.send(task).await {
            Ok(()) => {
                self.stats.increment_produced();
                Ok(())
            }
            Err(_) => Err("队列已关闭"),
        }
    }
    
    fn get_stats(&self) -> Arc<TaskStats> {
        Arc::clone(&self.stats)
    }
}

struct Worker {
    id: usize,
    stats: Arc<TaskStats>,
}

impl Worker {
    fn new(id: usize, stats: Arc<TaskStats>) -> Self {
        Worker { id, stats }
    }
    
    async fn process_task(&self, task: Task) -> Result<(), String> {
        let processing_time = Duration::from_millis(50 + (task.priority as u64 * 10));
        
        println!("Worker {} 开始处理任务 {} (优先级: {})", 
                 self.id, task.id, task.priority);
        
        // 模拟任务处理
        sleep(processing_time).await;
        
        // 模拟失败情况
        if task.data.contains("fail") {
            self.stats.increment_failed();
            return Err(format!("任务 {} 处理失败", task.id));
        }
        
        let elapsed = task.created_at.elapsed();
        println!("Worker {} 完成任务 {} (耗时: {:?})", 
                 self.id, task.id, elapsed);
        
        self.stats.increment_consumed();
        Ok(())
    }
    
    async fn run(&self, mut receiver: mpsc::Receiver<Task>, shutdown: Arc<Notify>) {
        loop {
            tokio::select! {
                task = receiver.recv() => {
                    match task {
                        Some(task) => {
                            if let Err(e) = self.process_task(task).await {
                                println!("Worker {}: {}", self.id, e);
                            }
                        }
                        None => {
                            println!("Worker {} 收到关闭信号", self.id);
                            break;
                        }
                    }
                }
                _ = shutdown.notified() => {
                    println!("Worker {} 被通知关闭", self.id);
                    break;
                }
            }
        }
    }
}

struct ProducerConsumerSystem {
    task_queue: TaskQueue,
    workers: Vec<tokio::task::JoinHandle<()>>,
    shutdown: Arc<Notify>,
    stats: Arc<TaskStats>,
}

impl ProducerConsumerSystem {
    fn new(num_workers: usize, buffer_size: usize) -> Self {
        let (task_queue, receiver) = TaskQueue::new(buffer_size);
        let stats = task_queue.get_stats();
        let shutdown = Arc::new(Notify::new());
        
        // 创建共享接收器
        let receiver = Arc::new(tokio::sync::Mutex::new(receiver));
        let mut workers = Vec::new();
        
        for i in 0..num_workers {
            let worker = Worker::new(i, Arc::clone(&stats));
            let receiver = Arc::clone(&receiver);
            let shutdown = Arc::clone(&shutdown);
            
            let handle = tokio::spawn(async move {
                // 每个worker轮流从共享接收器获取任务
                loop {
                    let task = {
                        let mut rx = receiver.lock().await;
                        rx.recv().await
                    };
                    
                    match task {
                        Some(task) => {
                            if let Err(e) = worker.process_task(task).await {
                                println!("Worker {}: {}", worker.id, e);
                            }
                        }
                        None => {
                            println!("Worker {} 接收器关闭", worker.id);
                            break;
                        }
                    }
                    
                    // 检查关闭信号
                    if shutdown.notified().await.is_ready() {
                        println!("Worker {} 收到关闭信号", worker.id);
                        break;
                    }
                }
            });
            
            workers.push(handle);
        }
        
        ProducerConsumerSystem {
            task_queue,
            workers,
            shutdown,
            stats,
        }
    }
    
    async fn produce_tasks(&self, tasks: Vec<Task>) {
        for task in tasks {
            if let Err(e) = self.task_queue.produce_task(task).await {
                println!("生产任务失败: {}", e);
            }
        }
    }
    
    async fn shutdown(&self) {
        // 关闭任务队列
        drop(&self.task_queue.sender);
        
        // 通知所有worker关闭
        self.shutdown.notify_waiters();
        
        // 等待所有worker完成
        for handle in &self.workers {
            if let Err(e) = handle.await {
                println!("Worker关闭错误: {:?}", e);
            }
        }
    }
    
    fn print_stats(&self) {
        self.stats.print_stats();
    }
}

async fn producer_consumer_demo() {
    println!("=== 生产者-消费者系统演示 ===");
    
    let system = ProducerConsumerSystem::new(4, 10);
    
    // 生成任务
    let mut tasks = Vec::new();
    for i in 0..20 {
        let data = if i % 7 == 0 {
            format!("fail-task-{}", i)
        } else {
            format!("task-{}", i)
        };
        
        tasks.push(Task {
            id: i,
            data,
            priority: (i % 5) as u8,
            created_at: Instant::now(),
        });
    }
    
    // 启动生产者
    let producer = tokio::spawn({
        let system = &system;
        async move {
            for chunk in tasks.chunks(5) {
                system.produce_tasks(chunk.to_vec()).await;
                sleep(Duration::from_millis(200)).await;
            }
        }
    });
    
    // 定期打印统计
    let stats_printer = tokio::spawn({
        let stats = Arc::clone(&system.stats);
        async move {
            for _ in 0..10 {
                sleep(Duration::from_millis(500)).await;
                stats.print_stats();
            }
        }
    });
    
    // 等待生产者完成
    producer.await.unwrap();
    
    // 等待一段时间让消费者处理完任务
    sleep(Duration::from_secs(2)).await;
    
    // 关闭系统
    system.shutdown().await;
    
    // 最终统计
    println!("\n最终统计:");
    system.print_stats();
    
    stats_printer.abort();
}

#[tokio::main]
async fn main() {
    producer_consumer_demo().await;
}
```

## 性能优化和最佳实践

### 并发性能测试
```rust
use std::sync::{Arc, Mutex};
use std::sync::atomic::{AtomicUsize, Ordering};
use std::thread;
use std::time::{Duration, Instant};
use tokio::sync::Mutex as AsyncMutex;

// 性能测试框架
struct PerformanceTest {
    name: String,
    iterations: usize,
    threads: usize,
}

impl PerformanceTest {
    fn new(name: &str, iterations: usize, threads: usize) -> Self {
        PerformanceTest {
            name: name.to_string(),
            iterations,
            threads,
        }
    }
    
    fn run_sync<F>(&self, test_fn: F) 
    where
        F: Fn(usize, usize) + Send + Sync + 'static,
    {
        println!("运行同步测试: {}", self.name);
        
        let test_fn = Arc::new(test_fn);
        let start = Instant::now();
        let mut handles = vec![];
        
        for thread_id in 0..self.threads {
            let test_fn = Arc::clone(&test_fn);
            let iterations = self.iterations;
            
            let handle = thread::spawn(move || {
                test_fn(thread_id, iterations);
            });
            handles.push(handle);
        }
        
        for handle in handles {
            handle.join().unwrap();
        }
        
        let elapsed = start.elapsed();
        let total_ops = self.iterations * self.threads;
        let ops_per_sec = total_ops as f64 / elapsed.as_secs_f64();
        
        println!("  耗时: {:?}", elapsed);
        println!("  总操作数: {}", total_ops);
        println!("  操作/秒: {:.0}", ops_per_sec);
        println!();
    }
    
    async fn run_async<F, Fut>(&self, test_fn: F)
    where
        F: Fn(usize, usize) -> Fut + Send + Sync + 'static,
        Fut: std::future::Future<Output = ()> + Send,
    {
        println!("运行异步测试: {}", self.name);
        
        let test_fn = Arc::new(test_fn);
        let start = Instant::now();
        let mut tasks = vec![];
        
        for thread_id in 0..self.threads {
            let test_fn = Arc::clone(&test_fn);
            let iterations = self.iterations;
            
            let task = tokio::spawn(async move {
                test_fn(thread_id, iterations).await;
            });
            tasks.push(task);
        }
        
        for task in tasks {
            task.await.unwrap();
        }
        
        let elapsed = start.elapsed();
        let total_ops = self.iterations * self.threads;
        let ops_per_sec = total_ops as f64 / elapsed.as_secs_f64();
        
        println!("  耗时: {:?}", elapsed);
        println!("  总操作数: {}", total_ops);
        println!("  操作/秒: {:.0}", ops_per_sec);
        println!();
    }
}

// 测试不同的同步原语性能
fn performance_comparison() {
    println!("=== 并发性能比较 ===");
    
    // 原子操作测试
    let atomic_counter = Arc::new(AtomicUsize::new(0));
    let test = PerformanceTest::new("原子操作", 1_000_000, 4);
    test.run_sync({
        let counter = Arc::clone(&atomic_counter);
        move |_thread_id, iterations| {
            for _ in 0..iterations {
                counter.fetch_add(1, Ordering::SeqCst);
            }
        }
    });
    
    // 互斥锁测试
    let mutex_counter = Arc::new(Mutex::new(0));
    let test = PerformanceTest::new("互斥锁", 100_000, 4);
    test.run_sync({
        let counter = Arc::clone(&mutex_counter);
        move |_thread_id, iterations| {
            for _ in 0..iterations {
                let mut guard = counter.lock().unwrap();
                *guard += 1;
            }
        }
    });
    
    println!("原子计数器最终值: {}", atomic_counter.load(Ordering::SeqCst));
    println!("互斥锁计数器最终值: {}", *mutex_counter.lock().unwrap());
}

// 异步性能测试
async fn async_performance_comparison() {
    println!("=== 异步性能比较 ===");
    
    // 异步互斥锁测试
    let async_mutex_counter = Arc::new(AsyncMutex::new(0));
    let test = PerformanceTest::new("异步互斥锁", 10_000, 4);
    test.run_async({
        let counter = Arc::clone(&async_mutex_counter);
        move |_thread_id, iterations| {
            let counter = Arc::clone(&counter);
            async move {
                for _ in 0..iterations {
                    let mut guard = counter.lock().await;
                    *guard += 1;
                }
            }
        }
    }).await;
    
    println!("异步互斥锁计数器最终值: {}", *async_mutex_counter.lock().await);
}

// 内存使用优化示例
struct OptimizedBuffer<T> {
    data: Vec<T>,
    read_pos: usize,
    write_pos: usize,
    capacity: usize,
}

impl<T: Default + Clone> OptimizedBuffer<T> {
    fn new(capacity: usize) -> Self {
        OptimizedBuffer {
            data: vec![T::default(); capacity],
            read_pos: 0,
            write_pos: 0,
            capacity,
        }
    }
    
    fn push(&mut self, item: T) -> Result<(), T> {
        let next_write = (self.write_pos + 1) % self.capacity;
        if next_write == self.read_pos {
            Err(item) // 缓冲区满
        } else {
            self.data[self.write_pos] = item;
            self.write_pos = next_write;
            Ok(())
        }
    }
    
    fn pop(&mut self) -> Option<T> {
        if self.read_pos == self.write_pos {
            None // 缓冲区空
        } else {
            let item = self.data[self.read_pos].clone();
            self.read_pos = (self.read_pos + 1) % self.capacity;
            Some(item)
        }
    }
    
    fn len(&self) -> usize {
        if self.write_pos >= self.read_pos {
            self.write_pos - self.read_pos
        } else {
            self.capacity - self.read_pos + self.write_pos
        }
    }
}

fn buffer_performance_test() {
    println!("\n=== 缓冲区性能测试 ===");
    
    let mut buffer = OptimizedBuffer::new(1000);
    let start = Instant::now();
    
    // 测试推入和弹出操作
    for i in 0..100_000 {
        if buffer.push(i).is_err() {
            // 缓冲区满，弹出一些元素
            for _ in 0..100 {
                buffer.pop();
            }
            buffer.push(i).unwrap();
        }
        
        if i % 10 == 0 {
            buffer.pop();
        }
    }
    
    let elapsed = start.elapsed();
    println!("缓冲区操作耗时: {:?}", elapsed);
    println!("最终缓冲区大小: {}", buffer.len());
}

#[tokio::main]
async fn main() {
    performance_comparison();
    async_performance_comparison().await;
    buffer_performance_test();
}
```

## 总结

### 并发编程最佳实践
```rust
// Rust 并发编程总结
fn concurrency_best_practices() {
    println!("=== Rust 并发编程最佳实践 ===");
    
    // 1. 优先使用消息传递而不是共享状态
    println!("1. 消息传递 > 共享状态");
    
    // 2. 使用类型系统防止数据竞争
    println!("2. 编译时安全检查");
    
    // 3. 选择合适的同步原语
    println!("3. 原子操作 > 锁 > 通道");
    
    // 4. 避免死锁
    println!("4. 一致的锁顺序，使用超时");
    
    // 5. 异步优于线程（I/O密集型）
    println!("5. async/await 处理 I/O");
    
    // 6. 线程优于异步（CPU密集型）
    println!("6. 线程处理 CPU 密集任务");
}
```

### 性能考虑
1. **原子操作** - 最快，适合简单计数
2. **无锁数据结构** - 高性能，但复杂
3. **互斥锁** - 通用，但有开销
4. **读写锁** - 读多写少场景
5. **通道** - 安全，但有内存开销

### 选择指南
- **CPU密集型** - 使用线程池
- **I/O密集型** - 使用异步编程
- **简单共享** - 使用原子类型
- **复杂共享** - 使用通道传递消息
- **读多写少** - 使用读写锁

### 调试技巧
- 使用 `thread::current().name()` 标识线程
- 添加日志记录关键同步点
- 使用 `std::sync::mpsc::TryRecvError` 处理非阻塞接收
- 设置合理的超时时间

## 下一节预告

下一节我们将学习 **Rust 宏** - 深入了解声明式宏、过程宏和元编程技术！

---
*记住：Rust 的并发编程以安全为核心，通过所有权系统在编译时防止数据竞争，选择合适的并发模型是关键！*