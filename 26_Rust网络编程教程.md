# Rust 教程 26：网络编程

## 网络编程概述

网络编程是现代应用开发的核心技能之一。Rust 提供了强大的网络编程能力，结合其内存安全和并发特性，能够构建高性能、可靠的网络应用。

### 网络编程核心概念

- **TCP/UDP 协议** - 传输层协议的选择和使用
- **异步 I/O** - 高效处理大量并发连接
- **Socket 编程** - 底层网络通信接口
- **网络安全** - TLS/SSL 加密通信
- **网络工具** - 实用的网络诊断和监控工具

### Rust 网络编程生态

```toml
# Cargo.toml 网络编程依赖
[dependencies]
tokio = { version = "1.0", features = ["full"] }
tokio-util = { version = "0.7", features = ["codec"] }
futures = "0.3"
bytes = "1.0"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
rustls = "0.21"
tokio-rustls = "0.24"
webpki-roots = "0.25"
```

## TCP 编程基础

### TCP 服务器实现

```rust
use tokio::net::{TcpListener, TcpStream};
use tokio::io::{AsyncReadExt, AsyncWriteExt, BufReader, AsyncBufReadExt};
use std::error::Error;
use std::sync::Arc;
use tokio::sync::Mutex;
use std::collections::HashMap;

// 简单的 TCP Echo 服务器
async fn simple_tcp_server() -> Result<(), Box<dyn Error>> {
    println!("=== 简单 TCP 服务器演示 ===");
    
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("TCP 服务器启动在 127.0.0.1:8080");
    
    loop {
        let (socket, addr) = listener.accept().await?;
        println!("新连接来自: {}", addr);
        
        // 为每个连接创建一个任务
        tokio::spawn(async move {
            if let Err(e) = handle_tcp_connection(socket).await {
                println!("处理连接错误: {}", e);
            }
        });
    }
}

async fn handle_tcp_connection(mut socket: TcpStream) -> Result<(), Box<dyn Error>> {
    let mut buffer = [0; 1024];
    
    loop {
        // 读取数据
        let n = socket.read(&mut buffer).await?;
        
        if n == 0 {
            println!("连接关闭");
            break;
        }
        
        let received = String::from_utf8_lossy(&buffer[..n]);
        println!("收到数据: {}", received.trim());
        
        // 回显数据
        socket.write_all(&buffer[..n]).await?;
    }
    
    Ok(())
}

// 带协议的 TCP 服务器
#[derive(Debug, Clone)]
struct Message {
    id: u32,
    content: String,
}

impl Message {
    fn serialize(&self) -> Vec<u8> {
        let json = serde_json::to_string(self).unwrap();
        let len = json.len() as u32;
        let mut bytes = Vec::new();
        bytes.extend_from_slice(&len.to_be_bytes());
        bytes.extend_from_slice(json.as_bytes());
        bytes
    }
    
    async fn deserialize(stream: &mut TcpStream) -> Result<Self, Box<dyn Error>> {
        // 读取长度
        let mut len_bytes = [0u8; 4];
        stream.read_exact(&mut len_bytes).await?;
        let len = u32::from_be_bytes(len_bytes) as usize;
        
        // 读取数据
        let mut data = vec![0u8; len];
        stream.read_exact(&mut data).await?;
        
        let json = String::from_utf8(data)?;
        let message: Message = serde_json::from_str(&json)?;
        Ok(message)
    }
}

// 聊天服务器
type ClientId = u32;
type Clients = Arc<Mutex<HashMap<ClientId, TcpStream>>>;

struct ChatServer {
    clients: Clients,
    next_id: Arc<Mutex<ClientId>>,
}

impl ChatServer {
    fn new() -> Self {
        ChatServer {
            clients: Arc::new(Mutex::new(HashMap::new())),
            next_id: Arc::new(Mutex::new(1)),
        }
    }
    
    async fn start(&self) -> Result<(), Box<dyn Error>> {
        let listener = TcpListener::bind("127.0.0.1:8081").await?;
        println!("聊天服务器启动在 127.0.0.1:8081");
        
        loop {
            let (socket, addr) = listener.accept().await?;
            println!("新客户端连接: {}", addr);
            
            let client_id = {
                let mut next_id = self.next_id.lock().await;
                let id = *next_id;
                *next_id += 1;
                id
            };
            
            // 添加客户端
            {
                let mut clients = self.clients.lock().await;
                clients.insert(client_id, socket);
            }
            
            let clients = Arc::clone(&self.clients);
            tokio::spawn(async move {
                if let Err(e) = Self::handle_client(client_id, clients).await {
                    println!("客户端 {} 错误: {}", client_id, e);
                }
            });
        }
    }
    
    async fn handle_client(
        client_id: ClientId,
        clients: Clients,
    ) -> Result<(), Box<dyn Error>> {
        loop {
            let message = {
                let mut clients_guard = clients.lock().await;
                if let Some(stream) = clients_guard.get_mut(&client_id) {
                    Message::deserialize(stream).await?
                } else {
                    break;
                }
            };
            
            println!("客户端 {} 发送消息: {:?}", client_id, message);
            
            // 广播消息给所有其他客户端
            Self::broadcast_message(client_id, &message, &clients).await?;
        }
        
        // 移除客户端
        {
            let mut clients_guard = clients.lock().await;
            clients_guard.remove(&client_id);
        }
        
        println!("客户端 {} 断开连接", client_id);
        Ok(())
    }
    
    async fn broadcast_message(
        sender_id: ClientId,
        message: &Message,
        clients: &Clients,
    ) -> Result<(), Box<dyn Error>> {
        let broadcast_msg = Message {
            id: sender_id,
            content: format!("客户端 {}: {}", sender_id, message.content),
        };
        
        let data = broadcast_msg.serialize();
        
        let mut clients_guard = clients.lock().await;
        let mut to_remove = Vec::new();
        
        for (&id, stream) in clients_guard.iter_mut() {
            if id != sender_id {
                if let Err(_) = stream.write_all(&data).await {
                    to_remove.push(id);
                }
            }
        }
        
        // 移除断开的客户端
        for id in to_remove {
            clients_guard.remove(&id);
        }
        
        Ok(())
    }
}

// TCP 客户端
async fn tcp_client_demo() -> Result<(), Box<dyn Error>> {
    println!("\n=== TCP 客户端演示 ===");
    
    let mut stream = TcpStream::connect("127.0.0.1:8080").await?;
    println!("连接到服务器");
    
    // 发送消息
    let message = "Hello from Rust client!";
    stream.write_all(message.as_bytes()).await?;
    
    // 接收回显
    let mut buffer = [0; 1024];
    let n = stream.read(&mut buffer).await?;
    let response = String::from_utf8_lossy(&buffer[..n]);
    println!("服务器回复: {}", response);
    
    Ok(())
}
```

### TCP 连接池

```rust
use tokio::sync::Semaphore;
use std::sync::atomic::{AtomicUsize, Ordering};

// TCP 连接池
pub struct TcpConnectionPool {
    address: String,
    max_connections: usize,
    semaphore: Semaphore,
    active_connections: AtomicUsize,
}

impl TcpConnectionPool {
    pub fn new(address: String, max_connections: usize) -> Self {
        TcpConnectionPool {
            address,
            max_connections,
            semaphore: Semaphore::new(max_connections),
            active_connections: AtomicUsize::new(0),
        }
    }
    
    pub async fn get_connection(&self) -> Result<PooledConnection, Box<dyn Error>> {
        let _permit = self.semaphore.acquire().await?;
        let stream = TcpStream::connect(&self.address).await?;
        
        let active = self.active_connections.fetch_add(1, Ordering::SeqCst);
        println!("获取连接，当前活跃连接数: {}", active + 1);
        
        Ok(PooledConnection {
            stream,
            pool: self,
            _permit,
        })
    }
    
    pub fn active_connections(&self) -> usize {
        self.active_connections.load(Ordering::SeqCst)
    }
    
    pub fn max_connections(&self) -> usize {
        self.max_connections
    }
}

pub struct PooledConnection<'a> {
    stream: TcpStream,
    pool: &'a TcpConnectionPool,
    _permit: tokio::sync::SemaphorePermit<'a>,
}

impl<'a> PooledConnection<'a> {
    pub async fn write_all(&mut self, buf: &[u8]) -> Result<(), std::io::Error> {
        self.stream.write_all(buf).await
    }
    
    pub async fn read(&mut self, buf: &mut [u8]) -> Result<usize, std::io::Error> {
        self.stream.read(buf).await
    }
}

impl<'a> Drop for PooledConnection<'a> {
    fn drop(&mut self) {
        let active = self.pool.active_connections.fetch_sub(1, Ordering::SeqCst);
        println!("释放连接，当前活跃连接数: {}", active - 1);
    }
}

async fn connection_pool_demo() -> Result<(), Box<dyn Error>> {
    println!("\n=== 连接池演示 ===");
    
    let pool = TcpConnectionPool::new("127.0.0.1:8080".to_string(), 5);
    
    // 并发使用连接池
    let mut handles = Vec::new();
    
    for i in 0..10 {
        let pool_ref = &pool;
        let handle = tokio::spawn(async move {
            match pool_ref.get_connection().await {
                Ok(mut conn) => {
                    let message = format!("Message from task {}", i);
                    if let Err(e) = conn.write_all(message.as_bytes()).await {
                        println!("任务 {} 写入错误: {}", i, e);
                        return;
                    }
                    
                    let mut buffer = [0; 1024];
                    match conn.read(&mut buffer).await {
                        Ok(n) => {
                            let response = String::from_utf8_lossy(&buffer[..n]);
                            println!("任务 {} 收到回复: {}", i, response);
                        }
                        Err(e) => println!("任务 {} 读取错误: {}", i, e),
                    }
                    
                    // 模拟处理时间
                    tokio::time::sleep(tokio::time::Duration::from_millis(100)).await;
                }
                Err(e) => println!("任务 {} 获取连接失败: {}", i, e),
            }
        });
        
        handles.push(handle);
    }
    
    // 等待所有任务完成
    for handle in handles {
        handle.await?;
    }
    
    println!("连接池演示完成");
    Ok(())
}
```

## UDP 编程

### UDP 服务器和客户端

```rust
use tokio::net::UdpSocket;
use std::collections::HashMap;
use std::net::SocketAddr;

// UDP Echo 服务器
async fn udp_echo_server() -> Result<(), Box<dyn Error>> {
    println!("=== UDP Echo 服务器演示 ===");
    
    let socket = UdpSocket::bind("127.0.0.1:8082").await?;
    println!("UDP 服务器启动在 127.0.0.1:8082");
    
    let mut buffer = [0; 1024];
    
    loop {
        let (len, addr) = socket.recv_from(&mut buffer).await?;
        let message = String::from_utf8_lossy(&buffer[..len]);
        println!("收到来自 {} 的消息: {}", addr, message);
        
        // 回显消息
        socket.send_to(&buffer[..len], addr).await?;
    }
}

// UDP 聊天服务器
struct UdpChatServer {
    socket: UdpSocket,
    clients: HashMap<SocketAddr, String>, // 地址 -> 昵称
}

impl UdpChatServer {
    async fn new(addr: &str) -> Result<Self, Box<dyn Error>> {
        let socket = UdpSocket::bind(addr).await?;
        Ok(UdpChatServer {
            socket,
            clients: HashMap::new(),
        })
    }
    
    async fn run(&mut self) -> Result<(), Box<dyn Error>> {
        println!("UDP 聊天服务器启动在 {}", self.socket.local_addr()?);
        
        let mut buffer = [0; 1024];
        
        loop {
            let (len, addr) = self.socket.recv_from(&mut buffer).await?;
            let message = String::from_utf8_lossy(&buffer[..len]);
            
            if message.starts_with("/join ") {
                // 用户加入
                let nickname = message[6..].trim().to_string();
                self.clients.insert(addr, nickname.clone());
                println!("用户 {} ({}) 加入聊天", nickname, addr);
                
                let welcome = format!("欢迎 {} 加入聊天！", nickname);
                self.broadcast_message(&welcome, Some(addr)).await?;
            } else if message.starts_with("/quit") {
                // 用户退出
                if let Some(nickname) = self.clients.remove(&addr) {
                    println!("用户 {} ({}) 退出聊天", nickname, addr);
                    
                    let goodbye = format!("{} 离开了聊天", nickname);
                    self.broadcast_message(&goodbye, Some(addr)).await?;
                }
            } else {
                // 普通消息
                if let Some(nickname) = self.clients.get(&addr) {
                    let chat_message = format!("{}: {}", nickname, message);
                    println!("聊天消息: {}", chat_message);
                    self.broadcast_message(&chat_message, Some(addr)).await?;
                } else {
                    // 未注册用户
                    let error_msg = "请先使用 /join <昵称> 加入聊天";
                    self.socket.send_to(error_msg.as_bytes(), addr).await?;
                }
            }
        }
    }
    
    async fn broadcast_message(
        &self,
        message: &str,
        exclude: Option<SocketAddr>,
    ) -> Result<(), Box<dyn Error>> {
        for &client_addr in self.clients.keys() {
            if Some(client_addr) != exclude {
                self.socket.send_to(message.as_bytes(), client_addr).await?;
            }
        }
        Ok(())
    }
}

// UDP 客户端
async fn udp_client_demo() -> Result<(), Box<dyn Error>> {
    println!("\n=== UDP 客户端演示 ===");
    
    let socket = UdpSocket::bind("0.0.0.0:0").await?;
    let server_addr = "127.0.0.1:8082";
    
    // 发送消息
    let message = "Hello from UDP client!";
    socket.send_to(message.as_bytes(), server_addr).await?;
    println!("发送消息: {}", message);
    
    // 接收回复
    let mut buffer = [0; 1024];
    let (len, addr) = socket.recv_from(&mut buffer).await?;
    let response = String::from_utf8_lossy(&buffer[..len]);
    println!("收到来自 {} 的回复: {}", addr, response);
    
    Ok(())
}

// UDP 可靠传输实现
#[derive(Debug, Clone)]
struct ReliableUdpPacket {
    sequence: u32,
    ack: bool,
    data: Vec<u8>,
}

impl ReliableUdpPacket {
    fn serialize(&self) -> Vec<u8> {
        let mut bytes = Vec::new();
        bytes.extend_from_slice(&self.sequence.to_be_bytes());
        bytes.push(if self.ack { 1 } else { 0 });
        bytes.extend_from_slice(&(self.data.len() as u32).to_be_bytes());
        bytes.extend_from_slice(&self.data);
        bytes
    }
    
    fn deserialize(bytes: &[u8]) -> Result<Self, Box<dyn Error>> {
        if bytes.len() < 9 {
            return Err("数据包太短".into());
        }
        
        let sequence = u32::from_be_bytes([bytes[0], bytes[1], bytes[2], bytes[3]]);
        let ack = bytes[4] == 1;
        let data_len = u32::from_be_bytes([bytes[5], bytes[6], bytes[7], bytes[8]]) as usize;
        
        if bytes.len() < 9 + data_len {
            return Err("数据包长度不匹配".into());
        }
        
        let data = bytes[9..9 + data_len].to_vec();
        
        Ok(ReliableUdpPacket {
            sequence,
            ack,
            data,
        })
    }
}

struct ReliableUdpSocket {
    socket: UdpSocket,
    next_sequence: u32,
    pending_acks: HashMap<u32, Vec<u8>>,
}

impl ReliableUdpSocket {
    async fn new(addr: &str) -> Result<Self, Box<dyn Error>> {
        let socket = UdpSocket::bind(addr).await?;
        Ok(ReliableUdpSocket {
            socket,
            next_sequence: 1,
            pending_acks: HashMap::new(),
        })
    }
    
    async fn send_reliable(
        &mut self,
        data: &[u8],
        addr: SocketAddr,
    ) -> Result<(), Box<dyn Error>> {
        let sequence = self.next_sequence;
        self.next_sequence += 1;
        
        let packet = ReliableUdpPacket {
            sequence,
            ack: false,
            data: data.to_vec(),
        };
        
        let serialized = packet.serialize();
        self.pending_acks.insert(sequence, serialized.clone());
        
        // 发送数据包
        self.socket.send_to(&serialized, addr).await?;
        
        // 等待 ACK（简化实现，实际应该有超时重传）
        let mut buffer = [0; 1024];
        let (len, _) = self.socket.recv_from(&mut buffer).await?;
        let ack_packet = ReliableUdpPacket::deserialize(&buffer[..len])?;
        
        if ack_packet.ack && ack_packet.sequence == sequence {
            self.pending_acks.remove(&sequence);
            println!("收到序号 {} 的 ACK", sequence);
        }
        
        Ok(())
    }
    
    async fn recv_reliable(&self) -> Result<(Vec<u8>, SocketAddr), Box<dyn Error>> {
        let mut buffer = [0; 1024];
        let (len, addr) = self.socket.recv_from(&mut buffer).await?;
        let packet = ReliableUdpPacket::deserialize(&buffer[..len])?;
        
        if !packet.ack {
            // 发送 ACK
            let ack_packet = ReliableUdpPacket {
                sequence: packet.sequence,
                ack: true,
                data: Vec::new(),
            };
            
            let ack_data = ack_packet.serialize();
            self.socket.send_to(&ack_data, addr).await?;
            
            println!("发送序号 {} 的 ACK", packet.sequence);
        }
        
        Ok((packet.data, addr))
    }
}
```

## 网络安全和 TLS

### TLS 客户端

```rust
use tokio_rustls::{TlsConnector, rustls::{ClientConfig, RootCertStore}};
use tokio::net::TcpStream;
use tokio::io::{AsyncWriteExt, AsyncReadExt};
use std::sync::Arc;

async fn tls_client_demo() -> Result<(), Box<dyn Error>> {
    println!("=== TLS 客户端演示 ===");
    
    // 创建 TLS 配置
    let mut root_store = RootCertStore::empty();
    root_store.add_server_trust_anchors(
        webpki_roots::TLS_SERVER_ROOTS.0.iter().map(|ta| {
            rustls::OwnedTrustAnchor::from_subject_spki_name_constraints(
                ta.subject,
                ta.spki,
                ta.name_constraints,
            )
        })
    );
    
    let config = ClientConfig::builder()
        .with_safe_defaults()
        .with_root_certificates(root_store)
        .with_no_client_auth();
    
    let connector = TlsConnector::from(Arc::new(config));
    
    // 连接到 HTTPS 服务器
    let stream = TcpStream::connect("httpbin.org:443").await?;
    let domain = rustls::ServerName::try_from("httpbin.org")?;
    let mut tls_stream = connector.connect(domain, stream).await?;
    
    println!("TLS 连接建立成功");
    
    // 发送 HTTP 请求
    let request = "GET /get HTTP/1.1\r\nHost: httpbin.org\r\nConnection: close\r\n\r\n";
    tls_stream.write_all(request.as_bytes()).await?;
    
    // 读取响应
    let mut response = Vec::new();
    tls_stream.read_to_end(&mut response).await?;
    
    let response_str = String::from_utf8_lossy(&response);
    println!("收到响应 ({} 字节):", response.len());
    println!("{}", &response_str[..response_str.len().min(500)]);
    
    Ok(())
}
```

### 网络代理

```rust
use tokio::net::{TcpListener, TcpStream};
use tokio::io::{AsyncReadExt, AsyncWriteExt, copy_bidirectional};

// 简单的 TCP 代理服务器
struct TcpProxy {
    listen_addr: String,
    target_addr: String,
}

impl TcpProxy {
    fn new(listen_addr: String, target_addr: String) -> Self {
        TcpProxy {
            listen_addr,
            target_addr,
        }
    }
    
    async fn start(&self) -> Result<(), Box<dyn Error>> {
        let listener = TcpListener::bind(&self.listen_addr).await?;
        println!("代理服务器启动在 {} -> {}", self.listen_addr, self.target_addr);
        
        loop {
            let (client_stream, client_addr) = listener.accept().await?;
            println!("新连接来自: {}", client_addr);
            
            let target_addr = self.target_addr.clone();
            tokio::spawn(async move {
                if let Err(e) = Self::handle_proxy(client_stream, target_addr).await {
                    println!("代理连接错误: {}", e);
                }
            });
        }
    }
    
    async fn handle_proxy(
        mut client_stream: TcpStream,
        target_addr: String,
    ) -> Result<(), Box<dyn Error>> {
        // 连接到目标服务器
        let mut target_stream = TcpStream::connect(&target_addr).await?;
        println!("连接到目标服务器: {}", target_addr);
        
        // 双向数据转发
        let (client_read, client_write) = client_stream.split();
        let (target_read, target_write) = target_stream.split();
        
        let client_to_target = copy_bidirectional(&mut client_read, &mut target_write);
        let target_to_client = copy_bidirectional(&mut target_read, &mut client_write);
        
        tokio::select! {
            result = client_to_target => {
                if let Err(e) = result {
                    println!("客户端到目标服务器传输错误: {}", e);
                }
            }
            result = target_to_client => {
                if let Err(e) = result {
                    println!("目标服务器到客户端传输错误: {}", e);
                }
            }
        }
        
        println!("代理连接关闭");
        Ok(())
    }
}

async fn tcp_proxy_demo() -> Result<(), Box<dyn Error>> {
    println!("=== TCP 代理演示 ===");
    
    let proxy = TcpProxy::new(
        "127.0.0.1:8090".to_string(),
        "httpbin.org:80".to_string(),
    );
    
    proxy.start().await?;
    
    Ok(())
}
```

## 网络工具和实用程序

### 端口扫描器

```rust
use tokio::net::TcpStream;
use tokio::time::{timeout, Duration};
use futures::future::join_all;

struct PortScanner {
    target: String,
    timeout_duration: Duration,
}

impl PortScanner {
    fn new(target: String, timeout_ms: u64) -> Self {
        PortScanner {
            target,
            timeout_duration: Duration::from_millis(timeout_ms),
        }
    }
    
    async fn scan_port(&self, port: u16) -> bool {
        let addr = format!("{}:{}", self.target, port);
        
        match timeout(self.timeout_duration, TcpStream::connect(&addr)).await {
            Ok(Ok(_)) => true,
            _ => false,
        }
    }
    
    async fn scan_range(&self, start_port: u16, end_port: u16) -> Vec<u16> {
        println!("扫描 {} 的端口 {}-{}", self.target, start_port, end_port);
        
        let mut tasks = Vec::new();
        
        for port in start_port..=end_port {
            let scanner = self;
            let task = async move {
                if scanner.scan_port(port).await {
                    Some(port)
                } else {
                    None
                }
            };
            tasks.push(task);
        }
        
        let results = join_all(tasks).await;
        let open_ports: Vec<u16> = results.into_iter().filter_map(|x| x).collect();
        
        println!("发现 {} 个开放端口", open_ports.len());
        open_ports
    }
    
    async fn scan_common_ports(&self) -> Vec<u16> {
        let common_ports = vec![
            21, 22, 23, 25, 53, 80, 110, 111, 135, 139, 143, 443, 993, 995, 1723, 3306, 3389, 5432, 5900, 8080
        ];
        
        println!("扫描 {} 的常用端口", self.target);
        
        let mut tasks = Vec::new();
        
        for port in common_ports {
            let scanner = self;
            let task = async move {
                if scanner.scan_port(port).await {
                    Some(port)
                } else {
                    None
                }
            };
            tasks.push(task);
        }
        
        let results = join_all(tasks).await;
        let open_ports: Vec<u16> = results.into_iter().filter_map(|x| x).collect();
        
        println!("发现 {} 个开放的常用端口", open_ports.len());
        open_ports
    }
}

async fn port_scanner_demo() -> Result<(), Box<dyn Error>> {
    println!("=== 端口扫描器演示 ===");
    
    let scanner = PortScanner::new("127.0.0.1".to_string(), 1000);
    
    // 扫描常用端口
    let open_ports = scanner.scan_common_ports().await;
    for port in &open_ports {
        println!("  端口 {} 开放", port);
    }
    
    // 扫描指定范围
    let range_ports = scanner.scan_range(8000, 8010).await;
    for port in &range_ports {
        println!("  范围内端口 {} 开放", port);
    }
    
    Ok(())
}
```

### 网络监控工具

```rust
use std::process::Command;
use std::collections::HashMap;
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct NetworkStats {
    bytes_sent: u64,
    bytes_received: u64,
    packets_sent: u64,
    packets_received: u64,
    timestamp: u64,
}

#[derive(Debug, Serialize, Deserialize)]
struct ConnectionInfo {
    local_addr: String,
    remote_addr: String,
    state: String,
    protocol: String,
}

struct NetworkMonitor {
    stats_history: Vec<NetworkStats>,
}

impl NetworkMonitor {
    fn new() -> Self {
        NetworkMonitor {
            stats_history: Vec::new(),
        }
    }
    
    async fn get_network_stats(&self) -> Result<NetworkStats, Box<dyn Error>> {
        // 简化实现，实际应该读取系统网络统计信息
        // 在 Linux 上可以读取 /proc/net/dev
        // 在 Windows 上可以使用 WMI
        
        let timestamp = std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)?
            .as_secs();
        
        // 模拟网络统计数据
        let stats = NetworkStats {
            bytes_sent: 1024 * 1024 * 10, // 10MB
            bytes_received: 1024 * 1024 * 50, // 50MB
            packets_sent: 10000,
            packets_received: 50000,
            timestamp,
        };
        
        Ok(stats)
    }
    
    async fn get_active_connections(&self) -> Result<Vec<ConnectionInfo>, Box<dyn Error>> {
        // 简化实现，实际应该解析 netstat 或使用系统 API
        let connections = vec![
            ConnectionInfo {
                local_addr: "127.0.0.1:8080".to_string(),
                remote_addr: "127.0.0.1:54321".to_string(),
                state: "ESTABLISHED".to_string(),
                protocol: "TCP".to_string(),
            },
            ConnectionInfo {
                local_addr: "0.0.0.0:22".to_string(),
                remote_addr: "0.0.0.0:0".to_string(),
                state: "LISTENING".to_string(),
                protocol: "TCP".to_string(),
            },
        ];
        
        Ok(connections)
    }
    
    async fn monitor_network(&mut self, duration_seconds: u64) -> Result<(), Box<dyn Error>> {
        println!("开始网络监控，持续 {} 秒", duration_seconds);
        
        let start_time = std::time::Instant::now();
        let mut interval = tokio::time::interval(Duration::from_secs(5));
        
        while start_time.elapsed().as_secs() < duration_seconds {
            interval.tick().await;
            
            let stats = self.get_network_stats().await?;
            println!("网络统计: {:?}", stats);
            
            let connections = self.get_active_connections().await?;
            println!("活跃连接数: {}", connections.len());
            
            self.stats_history.push(stats);
        }
        
        println!("网络监控完成");
        Ok(())
    }
    
    fn generate_report(&self) -> String {
        if self.stats_history.is_empty() {
            return "没有统计数据".to_string();
        }
        
        let first = &self.stats_history[0];
        let last = &self.stats_history[self.stats_history.len() - 1];
        
        let duration = last.timestamp - first.timestamp;
        let bytes_sent_diff = last.bytes_sent - first.bytes_sent;
        let bytes_received_diff = last.bytes_received - first.bytes_received;
        
        format!(
            "网络监控报告:\n\
             监控时长: {} 秒\n\
             发送数据: {} 字节\n\
             接收数据: {} 字节\n\
             平均发送速率: {} 字节/秒\n\
             平均接收速率: {} 字节/秒",
            duration,
            bytes_sent_diff,
            bytes_received_diff,
            if duration > 0 { bytes_sent_diff / duration } else { 0 },
            if duration > 0 { bytes_received_diff / duration } else { 0 }
        )
    }
}

async fn network_monitor_demo() -> Result<(), Box<dyn Error>> {
    println!("=== 网络监控演示 ===");
    
    let mut monitor = NetworkMonitor::new();
    
    // 监控网络 30 秒
    monitor.monitor_network(30).await?;
    
    // 生成报告
    let report = monitor.generate_report();
    println!("\n{}", report);
    
    Ok(())
}
```

## 实际应用案例

### 文件传输服务器

```rust
use tokio::fs::File;
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use std::path::Path;

#[derive(Debug)]
enum FileTransferCommand {
    Upload { filename: String, size: u64 },
    Download { filename: String },
    List,
}

impl FileTransferCommand {
    fn serialize(&self) -> Vec<u8> {
        let json = serde_json::to_string(self).unwrap();
        let len = json.len() as u32;
        let mut bytes = Vec::new();
        bytes.extend_from_slice(&len.to_be_bytes());
        bytes.extend_from_slice(json.as_bytes());
        bytes
    }
    
    async fn deserialize(stream: &mut TcpStream) -> Result<Self, Box<dyn Error>> {
        let mut len_bytes = [0u8; 4];
        stream.read_exact(&mut len_bytes).await?;
        let len = u32::from_be_bytes(len_bytes) as usize;
        
        let mut data = vec![0u8; len];
        stream.read_exact(&mut data).await?;
        
        let json = String::from_utf8(data)?;
        let command: FileTransferCommand = serde_json::from_str(&json)?;
        Ok(command)
    }
}

struct FileTransferServer {
    storage_dir: String,
}

impl FileTransferServer {
    fn new(storage_dir: String) -> Self {
        FileTransferServer { storage_dir }
    }
    
    async fn start(&self, addr: &str) -> Result<(), Box<dyn Error>> {
        let listener = TcpListener::bind(addr).await?;
        println!("文件传输服务器启动在 {}", addr);
        
        // 确保存储目录存在
        tokio::fs::create_dir_all(&self.storage_dir).await?;
        
        loop {
            let (socket, addr) = listener.accept().await?;
            println!("新客户端连接: {}", addr);
            
            let storage_dir = self.storage_dir.clone();
            tokio::spawn(async move {
                if let Err(e) = Self::handle_client(socket, storage_dir).await {
                    println!("客户端处理错误: {}", e);
                }
            });
        }
    }
    
    async fn handle_client(
        mut stream: TcpStream,
        storage_dir: String,
    ) -> Result<(), Box<dyn Error>> {
        loop {
            let command = FileTransferCommand::deserialize(&mut stream).await?;
            println!("收到命令: {:?}", command);
            
            match command {
                FileTransferCommand::Upload { filename, size } => {
                    Self::handle_upload(&mut stream, &storage_dir, &filename, size).await?;
                }
                FileTransferCommand::Download { filename } => {
                    Self::handle_download(&mut stream, &storage_dir, &filename).await?;
                }
                FileTransferCommand::List => {
                    Self::handle_list(&mut stream, &storage_dir).await?;
                }
            }
        }
    }
    
    async fn handle_upload(
        stream: &mut TcpStream,
        storage_dir: &str,
        filename: &str,
        size: u64,
    ) -> Result<(), Box<dyn Error>> {
        let file_path = Path::new(storage_dir).join(filename);
        let mut file = File::create(&file_path).await?;
        
        // 发送确认
        stream.write_all(b"OK").await?;
        
        // 接收文件数据
        let mut remaining = size;
        let mut buffer = [0; 8192];
        
        while remaining > 0 {
            let to_read = std::cmp::min(remaining, buffer.len() as u64) as usize;
            let n = stream.read(&mut buffer[..to_read]).await?;
            
            if n == 0 {
                return Err("连接意外关闭".into());
            }
            
            file.write_all(&buffer[..n]).await?;
            remaining -= n as u64;
        }
        
        println!("文件 {} 上传完成 ({} 字节)", filename, size);
        stream.write_all(b"UPLOAD_COMPLETE").await?;
        
        Ok(())
    }
    
    async fn handle_download(
        stream: &mut TcpStream,
        storage_dir: &str,
        filename: &str,
    ) -> Result<(), Box<dyn Error>> {
        let file_path = Path::new(storage_dir).join(filename);
        
        if !file_path.exists() {
            stream.write_all(b"FILE_NOT_FOUND").await?;
            return Ok(());
        }
        
        let mut file = File::open(&file_path).await?;
        let metadata = file.metadata().await?;
        let file_size = metadata.len();
        
        // 发送文件大小
        stream.write_all(&file_size.to_be_bytes()).await?;
        
        // 发送文件数据
        let mut buffer = [0; 8192];
        loop {
            let n = file.read(&mut buffer).await?;
            if n == 0 {
                break;
            }
            stream.write_all(&buffer[..n]).await?;
        }
        
        println!("文件 {} 下载完成 ({} 字节)", filename, file_size);
        
        Ok(())
    }
    
    async fn handle_list(
        stream: &mut TcpStream,
        storage_dir: &str,
    ) -> Result<(), Box<dyn Error>> {
        let mut entries = tokio::fs::read_dir(storage_dir).await?;
        let mut file_list = Vec::new();
        
        while let Some(entry) = entries.next_entry().await? {
            if let Some(filename) = entry.file_name().to_str() {
                let metadata = entry.metadata().await?;
                if metadata.is_file() {
                    file_list.push(format!("{} ({} 字节)", filename, metadata.len()));
                }
            }
        }
        
        let list_data = file_list.join("\n");
        let list_bytes = list_data.as_bytes();
        
        stream.write_all(&(list_bytes.len() as u32).to_be_bytes()).await?;
        stream.write_all(list_bytes).await?;
        
        println!("发送文件列表 ({} 个文件)", file_list.len());
        
        Ok(())
    }
}

async fn file_transfer_demo() -> Result<(), Box<dyn Error>> {
    println!("=== 文件传输服务器演示 ===");
    
    let server = FileTransferServer::new("./file_storage".to_string());
    server.start("127.0.0.1:8083").await?;
    
    Ok(())
}
```

### 负载均衡器

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;

#[derive(Clone)]
struct Backend {
    address: String,
    weight: usize,
    active_connections: Arc<AtomicUsize>,
}

impl Backend {
    fn new(address: String, weight: usize) -> Self {
        Backend {
            address,
            weight,
            active_connections: Arc::new(AtomicUsize::new(0)),
        }
    }
    
    fn get_load(&self) -> f64 {
        let connections = self.active_connections.load(Ordering::SeqCst);
        connections as f64 / self.weight as f64
    }
}

struct LoadBalancer {
    backends: Vec<Backend>,
    current: AtomicUsize,
}

impl LoadBalancer {
    fn new(backends: Vec<Backend>) -> Self {
        LoadBalancer {
            backends,
            current: AtomicUsize::new(0),
        }
    }
    
    // 轮询算法
    fn round_robin(&self) -> Option<Backend> {
        if self.backends.is_empty() {
            return None;
        }
        
        let index = self.current.fetch_add(1, Ordering::SeqCst) % self.backends.len();
        Some(self.backends[index].clone())
    }
    
    // 最少连接算法
    fn least_connections(&self) -> Option<Backend> {
        if self.backends.is_empty() {
            return None;
        }
        
        let mut best_backend = &self.backends[0];
        let mut min_load = best_backend.get_load();
        
        for backend in &self.backends[1..] {
            let load = backend.get_load();
            if load < min_load {
                min_load = load;
                best_backend = backend;
            }
        }
        
        Some(best_backend.clone())
    }
    
    async fn start(&self, listen_addr: &str) -> Result<(), Box<dyn Error>> {
        let listener = TcpListener::bind(listen_addr).await?;
        println!("负载均衡器启动在 {}", listen_addr);
        
        loop {
            let (client_stream, client_addr) = listener.accept().await?;
            println!("新连接来自: {}", client_addr);
            
            // 选择后端服务器
            if let Some(backend) = self.least_connections() {
                let backend_clone = backend.clone();
                tokio::spawn(async move {
                    if let Err(e) = Self::handle_connection(client_stream, backend_clone).await {
                        println!("连接处理错误: {}", e);
                    }
                });
            } else {
                println!("没有可用的后端服务器");
            }
        }
    }
    
    async fn handle_connection(
        client_stream: TcpStream,
        backend: Backend,
    ) -> Result<(), Box<dyn Error>> {
        // 增加活跃连接数
        backend.active_connections.fetch_add(1, Ordering::SeqCst);
        
        // 连接到后端服务器
        let backend_stream = TcpStream::connect(&backend.address).await?;
        println!("转发到后端服务器: {}", backend.address);
        
        // 双向数据转发
        let (client_read, client_write) = client_stream.into_split();
        let (backend_read, backend_write) = backend_stream.into_split();
        
        let client_to_backend = copy_bidirectional(&mut client_read, &mut backend_write);
        let backend_to_client = copy_bidirectional(&mut backend_read, &mut client_write);
        
        tokio::select! {
            result = client_to_backend => {
                if let Err(e) = result {
                    println!("客户端到后端传输错误: {}", e);
                }
            }
            result = backend_to_client => {
                if let Err(e) = result {
                    println!("后端到客户端传输错误: {}", e);
                }
            }
        }
        
        // 减少活跃连接数
        backend.active_connections.fetch_sub(1, Ordering::SeqCst);
        println!("连接关闭");
        
        Ok(())
    }
}

async fn load_balancer_demo() -> Result<(), Box<dyn Error>> {
    println!("=== 负载均衡器演示 ===");
    
    let backends = vec![
        Backend::new("127.0.0.1:8001".to_string(), 1),
        Backend::new("127.0.0.1:8002".to_string(), 2),
        Backend::new("127.0.0.1:8003".to_string(), 1),
    ];
    
    let load_balancer = LoadBalancer::new(backends);
    load_balancer.start("127.0.0.1:8000").await?;
    
    Ok(())
}
```

## 练习题

### 基础练习

1. **TCP Echo 服务器**
   - 实现一个多客户端 TCP Echo 服务器
   - 支持同时处理多个客户端连接
   - 添加连接统计和日志记录

2. **UDP 文件传输**
   - 实现基于 UDP 的文件传输协议
   - 包含错误检测和重传机制
   - 支持大文件分块传输

3. **简单聊天系统**
   - 使用 TCP 实现多用户聊天系统
   - 支持用户注册和消息广播
   - 添加私聊功能

### 进阶练习

4. **网络代理服务器**
   - 实现一个通用的 TCP 代理服务器
   - 支持请求过滤和日志记录
   - 包含负载均衡功能

5. **分布式系统通信**
   - 实现节点间的网络通信协议
   - 支持服务发现和健康检查
   - 包含故障转移机制

6. **网络监控系统**
   - 实现网络流量监控工具
   - 支持实时统计和报告生成
   - 包含告警功能

### 高级练习

7. **网络性能测试工具**
   - 实现类似 iperf 的网络性能测试工具
   - 支持 TCP 和 UDP 性能测试
   - 包含详细的统计报告

8. **网络安全扫描器**
   - 实现网络安全扫描工具
   - 支持端口扫描、服务识别
   - 包含漏洞检测功能

## 总结

网络编程是现代应用开发的核心技能，通过本教程你应该掌握：

### 核心技能
- TCP/UDP 协议的使用和区别
- 异步网络编程的模式和最佳实践
- Socket 编程和底层网络通信
- 网络安全和加密通信

### 实践能力
- 构建高性能的网络服务
- 处理并发连接和资源管理
- 实现网络协议和通信机制
- 网络工具和实用程序开发

### 高级应用
- 分布式系统的网络架构
- 网络监控和性能优化
- 负载均衡和代理服务
- 跨平台网络编程

掌握这些技能将为你后续学习 Web 开发、微服务架构等高级主题打下坚实的基础！