# Rust 教程 15：错误处理

## 错误处理概述

Rust 采用显式的错误处理方式，主要通过 `Result<T, E>` 类型来表示可能失败的操作。这种方式强制开发者处理错误情况，避免了运行时的意外崩溃，同时提供了丰富的错误处理工具和模式。

```rust
use std::fs::File;
use std::io::Read;

fn read_file_content(filename: &str) -> Result<String, std::io::Error> {
    let mut file = File::open(filename)?;
    let mut content = String::new();
    file.read_to_string(&mut content)?;
    Ok(content)
}

fn main() {
    match read_file_content("example.txt") {
        Ok(content) => println!("文件内容: {}", content),
        Err(error) => eprintln!("读取文件失败: {}", error),
    }
}
```

## Result 类型深入

### Result 基础操作
```rust
fn divide(a: f64, b: f64) -> Result<f64, String> {
    if b == 0.0 {
        Err("除数不能为零".to_string())
    } else {
        Ok(a / b)
    }
}

fn parse_and_divide(a_str: &str, b_str: &str) -> Result<f64, String> {
    let a = a_str.parse::<f64>()
        .map_err(|_| format!("无法解析 '{}'", a_str))?;
    let b = b_str.parse::<f64>()
        .map_err(|_| format!("无法解析 '{}'", b_str))?;
    
    divide(a, b)
}

fn main() {
    let test_cases = vec![
        ("10", "2"),
        ("10", "0"),
        ("abc", "5"),
        ("10", "def"),
    ];
    
    for (a, b) in test_cases {
        match parse_and_divide(a, b) {
            Ok(result) => println!("{} / {} = {:.2}", a, b, result),
            Err(error) => println!("{} / {} 失败: {}", a, b, error),
        }
    }
}
```

### Result 方法详解
```rust
fn main() {
    let success: Result<i32, &str> = Ok(42);
    let failure: Result<i32, &str> = Err("出错了");
    
    // 检查状态
    println!("success.is_ok(): {}", success.is_ok());
    println!("failure.is_err(): {}", failure.is_err());
    
    // 获取值（可能 panic）
    println!("success.unwrap(): {}", success.unwrap());
    println!("success.expect(\"应该成功\"): {}", success.expect("应该成功"));
    
    // 安全获取值
    println!("failure.unwrap_or(0): {}", failure.unwrap_or(0));
    println!("failure.unwrap_or_else(|e| {{ println!(\"错误: {}\", e); -1 }}): {}", 
             failure.unwrap_or_else(|e| { println!("错误: {}", e); -1 }));
    
    // 转换操作
    let doubled = success.map(|x| x * 2);
    println!("doubled: {:?}", doubled);
    
    let mapped_error = failure.map_err(|e| format!("错误: {}", e));
    println!("mapped_error: {:?}", mapped_error);
    
    // 链式操作
    let chained = success
        .and_then(|x| if x > 0 { Ok(x * 2) } else { Err("负数") })
        .and_then(|x| if x < 100 { Ok(x + 1) } else { Err("太大") });
    println!("chained: {:?}", chained);
    
    // 组合操作
    let other_success: Result<i32, &str> = Ok(10);
    let combined = success.and(other_success);
    println!("combined: {:?}", combined);
    
    let or_result = failure.or(Ok(99));
    println!("or_result: {:?}", or_result);
}
```

## 自定义错误类型

### 简单自定义错误
```rust
use std::fmt;

#[derive(Debug)]
enum MathError {
    DivisionByZero,
    NegativeSquareRoot,
    InvalidInput(String),
    Overflow,
}

impl fmt::Display for MathError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            MathError::DivisionByZero => write!(f, "除数不能为零"),
            MathError::NegativeSquareRoot => write!(f, "负数不能开平方根"),
            MathError::InvalidInput(msg) => write!(f, "无效输入: {}", msg),
            MathError::Overflow => write!(f, "数值溢出"),
        }
    }
}

impl std::error::Error for MathError {}

struct Calculator;

impl Calculator {
    fn divide(a: f64, b: f64) -> Result<f64, MathError> {
        if b == 0.0 {
            Err(MathError::DivisionByZero)
        } else {
            Ok(a / b)
        }
    }
    
    fn sqrt(x: f64) -> Result<f64, MathError> {
        if x < 0.0 {
            Err(MathError::NegativeSquareRoot)
        } else {
            Ok(x.sqrt())
        }
    }
    
    fn safe_multiply(a: f64, b: f64) -> Result<f64, MathError> {
        let result = a * b;
        if result.is_infinite() {
            Err(MathError::Overflow)
        } else {
            Ok(result)
        }
    }
    
    fn parse_number(s: &str) -> Result<f64, MathError> {
        s.parse::<f64>()
            .map_err(|_| MathError::InvalidInput(format!("无法解析 '{}'", s)))
    }
}

fn main() {
    let operations = vec![
        ("divide", "10", "2"),
        ("divide", "10", "0"),
        ("sqrt", "16", ""),
        ("sqrt", "-4", ""),
        ("multiply", "1e308", "10"),
        ("parse", "abc", ""),
    ];
    
    for (op, a, b) in operations {
        let result = match op {
            "divide" => {
                let a = Calculator::parse_number(a)?;
                let b = Calculator::parse_number(b)?;
                Calculator::divide(a, b)
            }
            "sqrt" => {
                let a = Calculator::parse_number(a)?;
                Calculator::sqrt(a)
            }
            "multiply" => {
                let a = Calculator::parse_number(a)?;
                let b = Calculator::parse_number(b)?;
                Calculator::safe_multiply(a, b)
            }
            "parse" => Calculator::parse_number(a),
            _ => continue,
        };
        
        match result {
            Ok(value) => println!("{} 操作成功: {:.2}", op, value),
            Err(error) => println!("{} 操作失败: {}", op, error),
        }
    }
}
```

### 复杂错误类型设计
```rust
use std::fmt;
use std::error::Error;

// 错误类型层次结构
#[derive(Debug)]
pub enum AppError {
    Io(std::io::Error),
    Parse(std::num::ParseIntError),
    Validation(ValidationError),
    Database(DatabaseError),
    Network(NetworkError),
    Custom(String),
}

#[derive(Debug)]
pub enum ValidationError {
    EmptyField(String),
    InvalidFormat(String),
    OutOfRange { field: String, min: i32, max: i32, actual: i32 },
}

#[derive(Debug)]
pub enum DatabaseError {
    ConnectionFailed(String),
    QueryFailed(String),
    TransactionFailed,
    RecordNotFound(String),
}

#[derive(Debug)]
pub enum NetworkError {
    Timeout,
    ConnectionRefused,
    InvalidUrl(String),
    HttpError(u16),
}

// 实现 Display trait
impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AppError::Io(err) => write!(f, "IO错误: {}", err),
            AppError::Parse(err) => write!(f, "解析错误: {}", err),
            AppError::Validation(err) => write!(f, "验证错误: {}", err),
            AppError::Database(err) => write!(f, "数据库错误: {}", err),
            AppError::Network(err) => write!(f, "网络错误: {}", err),
            AppError::Custom(msg) => write!(f, "自定义错误: {}", msg),
        }
    }
}

impl fmt::Display for ValidationError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            ValidationError::EmptyField(field) => {
                write!(f, "字段 '{}' 不能为空", field)
            }
            ValidationError::InvalidFormat(field) => {
                write!(f, "字段 '{}' 格式无效", field)
            }
            ValidationError::OutOfRange { field, min, max, actual } => {
                write!(f, "字段 '{}' 值 {} 超出范围 [{}, {}]", field, actual, min, max)
            }
        }
    }
}

impl fmt::Display for DatabaseError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            DatabaseError::ConnectionFailed(msg) => write!(f, "数据库连接失败: {}", msg),
            DatabaseError::QueryFailed(query) => write!(f, "查询失败: {}", query),
            DatabaseError::TransactionFailed => write!(f, "事务失败"),
            DatabaseError::RecordNotFound(id) => write!(f, "记录未找到: {}", id),
        }
    }
}

impl fmt::Display for NetworkError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            NetworkError::Timeout => write!(f, "网络超时"),
            NetworkError::ConnectionRefused => write!(f, "连接被拒绝"),
            NetworkError::InvalidUrl(url) => write!(f, "无效URL: {}", url),
            NetworkError::HttpError(code) => write!(f, "HTTP错误: {}", code),
        }
    }
}

// 实现 Error trait
impl Error for AppError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            AppError::Io(err) => Some(err),
            AppError::Parse(err) => Some(err),
            _ => None,
        }
    }
}

impl Error for ValidationError {}
impl Error for DatabaseError {}
impl Error for NetworkError {}

// 实现 From trait 进行错误转换
impl From<std::io::Error> for AppError {
    fn from(err: std::io::Error) -> Self {
        AppError::Io(err)
    }
}

impl From<std::num::ParseIntError> for AppError {
    fn from(err: std::num::ParseIntError) -> Self {
        AppError::Parse(err)
    }
}

impl From<ValidationError> for AppError {
    fn from(err: ValidationError) -> Self {
        AppError::Validation(err)
    }
}

impl From<DatabaseError> for AppError {
    fn from(err: DatabaseError) -> Self {
        AppError::Database(err)
    }
}

impl From<NetworkError> for AppError {
    fn from(err: NetworkError) -> Self {
        AppError::Network(err)
    }
}

// 使用示例
#[derive(Debug)]
struct User {
    id: u32,
    name: String,
    age: u32,
    email: String,
}

impl User {
    fn validate(&self) -> Result<(), ValidationError> {
        if self.name.is_empty() {
            return Err(ValidationError::EmptyField("name".to_string()));
        }
        
        if self.age < 18 || self.age > 120 {
            return Err(ValidationError::OutOfRange {
                field: "age".to_string(),
                min: 18,
                max: 120,
                actual: self.age as i32,
            });
        }
        
        if !self.email.contains('@') {
            return Err(ValidationError::InvalidFormat("email".to_string()));
        }
        
        Ok(())
    }
}

struct UserService;

impl UserService {
    fn create_user(&self, name: &str, age_str: &str, email: &str) -> Result<User, AppError> {
        // 解析年龄
        let age: u32 = age_str.parse()?;  // 自动转换 ParseIntError
        
        // 创建用户
        let user = User {
            id: 1,
            name: name.to_string(),
            age,
            email: email.to_string(),
        };
        
        // 验证用户
        user.validate()?;  // 自动转换 ValidationError
        
        // 模拟数据库保存
        self.save_to_database(&user)?;
        
        Ok(user)
    }
    
    fn save_to_database(&self, user: &User) -> Result<(), DatabaseError> {
        // 模拟数据库操作
        if user.name == "error" {
            return Err(DatabaseError::QueryFailed("INSERT INTO users".to_string()));
        }
        
        println!("用户已保存到数据库: {:?}", user);
        Ok(())
    }
}

fn main() {
    let service = UserService;
    
    let test_cases = vec![
        ("Alice", "25", "alice@example.com"),
        ("", "30", "bob@example.com"),      // 空名字
        ("Charlie", "15", "charlie@example.com"), // 年龄太小
        ("David", "abc", "david@example.com"),    // 无效年龄
        ("Eve", "30", "invalid-email"),           // 无效邮箱
        ("error", "25", "error@example.com"),     // 数据库错误
    ];
    
    for (name, age, email) in test_cases {
        match service.create_user(name, age, email) {
            Ok(user) => println!("✓ 用户创建成功: {}", user.name),
            Err(error) => {
                println!("✗ 用户创建失败: {}", error);
                
                // 错误链追踪
                let mut source = error.source();
                while let Some(err) = source {
                    println!("  原因: {}", err);
                    source = err.source();
                }
            }
        }
    }
}
```

## 错误传播和 ? 操作符

### ? 操作符详解
```rust
use std::fs::File;
use std::io::{self, Read};

// 不使用 ? 操作符的版本
fn read_file_verbose(filename: &str) -> Result<String, io::Error> {
    let file_result = File::open(filename);
    let mut file = match file_result {
        Ok(file) => file,
        Err(error) => return Err(error),
    };
    
    let mut content = String::new();
    let read_result = file.read_to_string(&mut content);
    match read_result {
        Ok(_) => Ok(content),
        Err(error) => Err(error),
    }
}

// 使用 ? 操作符的版本
fn read_file_concise(filename: &str) -> Result<String, io::Error> {
    let mut file = File::open(filename)?;
    let mut content = String::new();
    file.read_to_string(&mut content)?;
    Ok(content)
}

// 链式使用 ? 操作符
fn process_file(filename: &str) -> Result<usize, io::Error> {
    let content = read_file_concise(filename)?;
    let word_count = content.split_whitespace().count();
    Ok(word_count)
}

// 在 main 函数中使用 ?
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let filename = "example.txt";
    
    // 创建测试文件
    std::fs::write(filename, "Hello world from Rust programming language")?;
    
    let word_count = process_file(filename)?;
    println!("文件 '{}' 包含 {} 个单词", filename, word_count);
    
    // 清理测试文件
    std::fs::remove_file(filename)?;
    
    Ok(())
}
```

### 错误类型转换
```rust
use std::num::ParseIntError;
use std::fmt;

#[derive(Debug)]
enum ConversionError {
    Parse(ParseIntError),
    OutOfRange(i32),
    InvalidFormat(String),
}

impl fmt::Display for ConversionError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            ConversionError::Parse(err) => write!(f, "解析错误: {}", err),
            ConversionError::OutOfRange(val) => write!(f, "值 {} 超出范围", val),
            ConversionError::InvalidFormat(msg) => write!(f, "格式错误: {}", msg),
        }
    }
}

impl std::error::Error for ConversionError {}

impl From<ParseIntError> for ConversionError {
    fn from(err: ParseIntError) -> Self {
        ConversionError::Parse(err)
    }
}

fn parse_positive_number(s: &str) -> Result<u32, ConversionError> {
    let num: i32 = s.parse()?;  // ParseIntError 自动转换为 ConversionError
    
    if num < 0 {
        return Err(ConversionError::OutOfRange(num));
    }
    
    if num > 1000 {
        return Err(ConversionError::OutOfRange(num));
    }
    
    Ok(num as u32)
}

fn process_numbers(inputs: &[&str]) -> Result<Vec<u32>, ConversionError> {
    let mut results = Vec::new();
    
    for input in inputs {
        let num = parse_positive_number(input)?;
        results.push(num);
    }
    
    Ok(results)
}

fn main() {
    let test_inputs = vec!["10", "25", "-5", "abc", "1500", "100"];
    
    match process_numbers(&test_inputs) {
        Ok(numbers) => println!("解析成功: {:?}", numbers),
        Err(error) => println!("解析失败: {}", error),
    }
    
    // 单独测试每个输入
    for input in test_inputs {
        match parse_positive_number(input) {
            Ok(num) => println!("'{}' -> {}", input, num),
            Err(error) => println!("'{}' -> 错误: {}", input, error),
        }
    }
}
```

## 错误处理模式

### 早期返回模式
```rust
#[derive(Debug)]
struct Config {
    host: String,
    port: u16,
    timeout: u64,
}

#[derive(Debug)]
enum ConfigError {
    MissingField(String),
    InvalidValue(String),
    FileNotFound,
}

impl std::fmt::Display for ConfigError {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        match self {
            ConfigError::MissingField(field) => write!(f, "缺少字段: {}", field),
            ConfigError::InvalidValue(msg) => write!(f, "无效值: {}", msg),
            ConfigError::FileNotFound => write!(f, "配置文件未找到"),
        }
    }
}

impl std::error::Error for ConfigError {}

fn load_config(filename: &str) -> Result<Config, ConfigError> {
    // 模拟从文件读取配置
    let config_data = std::fs::read_to_string(filename)
        .map_err(|_| ConfigError::FileNotFound)?;
    
    // 解析主机
    let host = extract_field(&config_data, "host")?;
    
    // 解析端口
    let port_str = extract_field(&config_data, "port")?;
    let port = port_str.parse::<u16>()
        .map_err(|_| ConfigError::InvalidValue(format!("端口 '{}'", port_str)))?;
    
    // 验证端口范围
    if port < 1024 {
        return Err(ConfigError::InvalidValue(
            format!("端口 {} 小于 1024", port)
        ));
    }
    
    // 解析超时
    let timeout_str = extract_field(&config_data, "timeout")?;
    let timeout = timeout_str.parse::<u64>()
        .map_err(|_| ConfigError::InvalidValue(format!("超时 '{}'", timeout_str)))?;
    
    Ok(Config { host, port, timeout })
}

fn extract_field(data: &str, field: &str) -> Result<String, ConfigError> {
    for line in data.lines() {
        if let Some(pos) = line.find('=') {
            let key = line[..pos].trim();
            if key == field {
                return Ok(line[pos + 1..].trim().to_string());
            }
        }
    }
    Err(ConfigError::MissingField(field.to_string()))
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 创建测试配置文件
    let config_content = r#"
host = localhost
port = 8080
timeout = 30
"#;
    std::fs::write("test_config.txt", config_content)?;
    
    match load_config("test_config.txt") {
        Ok(config) => println!("配置加载成功: {:?}", config),
        Err(error) => println!("配置加载失败: {}", error),
    }
    
    // 测试错误情况
    let invalid_config = r#"
host = localhost
port = abc
timeout = 30
"#;
    std::fs::write("invalid_config.txt", invalid_config)?;
    
    match load_config("invalid_config.txt") {
        Ok(config) => println!("配置加载成功: {:?}", config),
        Err(error) => println!("配置加载失败: {}", error),
    }
    
    // 清理
    std::fs::remove_file("test_config.txt")?;
    std::fs::remove_file("invalid_config.txt")?;
    
    Ok(())
}
```

### 错误累积模式
```rust
#[derive(Debug)]
struct ValidationResult {
    errors: Vec<String>,
}

impl ValidationResult {
    fn new() -> Self {
        Self { errors: Vec::new() }
    }
    
    fn add_error(&mut self, error: String) {
        self.errors.push(error);
    }
    
    fn is_valid(&self) -> bool {
        self.errors.is_empty()
    }
    
    fn into_result(self) -> Result<(), ValidationResult> {
        if self.is_valid() {
            Ok(())
        } else {
            Err(self)
        }
    }
}

impl std::fmt::Display for ValidationResult {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(f, "验证失败:\n")?;
        for (i, error) in self.errors.iter().enumerate() {
            write!(f, "  {}. {}\n", i + 1, error)?;
        }
        Ok(())
    }
}

impl std::error::Error for ValidationResult {}

#[derive(Debug)]
struct UserRegistration {
    username: String,
    email: String,
    password: String,
    age: u32,
}

impl UserRegistration {
    fn validate(&self) -> Result<(), ValidationResult> {
        let mut result = ValidationResult::new();
        
        // 验证用户名
        if self.username.is_empty() {
            result.add_error("用户名不能为空".to_string());
        } else if self.username.len() < 3 {
            result.add_error("用户名至少需要3个字符".to_string());
        } else if !self.username.chars().all(|c| c.is_alphanumeric() || c == '_') {
            result.add_error("用户名只能包含字母、数字和下划线".to_string());
        }
        
        // 验证邮箱
        if self.email.is_empty() {
            result.add_error("邮箱不能为空".to_string());
        } else if !self.email.contains('@') || !self.email.contains('.') {
            result.add_error("邮箱格式无效".to_string());
        }
        
        // 验证密码
        if self.password.is_empty() {
            result.add_error("密码不能为空".to_string());
        } else {
            if self.password.len() < 8 {
                result.add_error("密码至少需要8个字符".to_string());
            }
            if !self.password.chars().any(|c| c.is_uppercase()) {
                result.add_error("密码必须包含至少一个大写字母".to_string());
            }
            if !self.password.chars().any(|c| c.is_lowercase()) {
                result.add_error("密码必须包含至少一个小写字母".to_string());
            }
            if !self.password.chars().any(|c| c.is_numeric()) {
                result.add_error("密码必须包含至少一个数字".to_string());
            }
        }
        
        // 验证年龄
        if self.age < 13 {
            result.add_error("年龄必须至少13岁".to_string());
        } else if self.age > 120 {
            result.add_error("年龄不能超过120岁".to_string());
        }
        
        result.into_result()
    }
}

fn main() {
    let test_users = vec![
        UserRegistration {
            username: "alice123".to_string(),
            email: "alice@example.com".to_string(),
            password: "SecurePass123".to_string(),
            age: 25,
        },
        UserRegistration {
            username: "".to_string(),
            email: "invalid-email".to_string(),
            password: "weak".to_string(),
            age: 10,
        },
        UserRegistration {
            username: "bo".to_string(),
            email: "bob@example.com".to_string(),
            password: "onlylowercase".to_string(),
            age: 30,
        },
    ];
    
    for (i, user) in test_users.iter().enumerate() {
        println!("验证用户 {}:", i + 1);
        match user.validate() {
            Ok(()) => println!("  ✓ 验证通过"),
            Err(errors) => println!("  ✗ {}", errors),
        }
        println!();
    }
}
```

### 重试模式
```rust
use std::time::{Duration, Instant};
use std::thread;

#[derive(Debug)]
enum NetworkError {
    Timeout,
    ConnectionRefused,
    ServerError(u16),
    UnknownError(String),
}

impl std::fmt::Display for NetworkError {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        match self {
            NetworkError::Timeout => write!(f, "网络超时"),
            NetworkError::ConnectionRefused => write!(f, "连接被拒绝"),
            NetworkError::ServerError(code) => write!(f, "服务器错误: {}", code),
            NetworkError::UnknownError(msg) => write!(f, "未知错误: {}", msg),
        }
    }
}

impl std::error::Error for NetworkError {}

struct RetryConfig {
    max_attempts: u32,
    initial_delay: Duration,
    max_delay: Duration,
    backoff_multiplier: f64,
}

impl Default for RetryConfig {
    fn default() -> Self {
        Self {
            max_attempts: 3,
            initial_delay: Duration::from_millis(100),
            max_delay: Duration::from_secs(10),
            backoff_multiplier: 2.0,
        }
    }
}

fn retry_with_backoff<T, E, F>(
    mut operation: F,
    config: RetryConfig,
) -> Result<T, E>
where
    F: FnMut() -> Result<T, E>,
    E: std::fmt::Display,
{
    let mut delay = config.initial_delay;
    
    for attempt in 1..=config.max_attempts {
        match operation() {
            Ok(result) => return Ok(result),
            Err(error) => {
                if attempt == config.max_attempts {
                    return Err(error);
                }
                
                println!("尝试 {}/{} 失败: {}，{}ms 后重试", 
                         attempt, config.max_attempts, error, delay.as_millis());
                
                thread::sleep(delay);
                
                // 指数退避
                delay = Duration::from_millis(
                    ((delay.as_millis() as f64) * config.backoff_multiplier) as u64
                ).min(config.max_delay);
            }
        }
    }
    
    unreachable!()
}

// 模拟不稳定的网络请求
fn unstable_network_request() -> Result<String, NetworkError> {
    use rand::Rng;
    let mut rng = rand::thread_rng();
    
    match rng.gen_range(0..10) {
        0..=2 => Err(NetworkError::Timeout),
        3..=4 => Err(NetworkError::ConnectionRefused),
        5 => Err(NetworkError::ServerError(500)),
        6 => Err(NetworkError::UnknownError("DNS解析失败".to_string())),
        _ => Ok("请求成功！".to_string()),
    }
}

fn main() {
    println!("开始网络请求重试示例...\n");
    
    let config = RetryConfig {
        max_attempts: 5,
        initial_delay: Duration::from_millis(200),
        max_delay: Duration::from_secs(5),
        backoff_multiplier: 1.5,
    };
    
    let start_time = Instant::now();
    
    match retry_with_backoff(unstable_network_request, config) {
        Ok(response) => {
            println!("✓ 请求成功: {}", response);
            println!("总耗时: {:?}", start_time.elapsed());
        }
        Err(error) => {
            println!("✗ 请求最终失败: {}", error);
            println!("总耗时: {:?}", start_time.elapsed());
        }
    }
    
    // 演示不同的重试策略
    println!("\n演示快速重试策略:");
    let quick_config = RetryConfig {
        max_attempts: 3,
        initial_delay: Duration::from_millis(50),
        max_delay: Duration::from_millis(500),
        backoff_multiplier: 2.0,
    };
    
    match retry_with_backoff(unstable_network_request, quick_config) {
        Ok(response) => println!("✓ 快速重试成功: {}", response),
        Err(error) => println!("✗ 快速重试失败: {}", error),
    }
}
```

## 实用错误处理示例

### 文件处理系统
```rust
use std::fs::{File, OpenOptions};
use std::io::{self, Read, Write, BufRead, BufReader};
use std::path::Path;

#[derive(Debug)]
enum FileError {
    Io(io::Error),
    InvalidFormat(String),
    PermissionDenied(String),
    FileNotFound(String),
    FileTooLarge(u64),
}

impl std::fmt::Display for FileError {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        match self {
            FileError::Io(err) => write!(f, "IO错误: {}", err),
            FileError::InvalidFormat(msg) => write!(f, "格式错误: {}", msg),
            FileError::PermissionDenied(path) => write!(f, "权限被拒绝: {}", path),
            FileError::FileNotFound(path) => write!(f, "文件未找到: {}", path),
            FileError::FileTooLarge(size) => write!(f, "文件太大: {} 字节", size),
        }
    }
}

impl std::error::Error for FileError {}

impl From<io::Error> for FileError {
    fn from(err: io::Error) -> Self {
        match err.kind() {
            io::ErrorKind::NotFound => FileError::FileNotFound("未知文件".to_string()),
            io::ErrorKind::PermissionDenied => FileError::PermissionDenied("未知路径".to_string()),
            _ => FileError::Io(err),
        }
    }
}

struct FileProcessor {
    max_file_size: u64,
}

impl FileProcessor {
    fn new(max_file_size: u64) -> Self {
        Self { max_file_size }
    }
    
    fn read_file(&self, path: &str) -> Result<String, FileError> {
        // 检查文件是否存在
        if !Path::new(path).exists() {
            return Err(FileError::FileNotFound(path.to_string()));
        }
        
        // 检查文件大小
        let metadata = std::fs::metadata(path)?;
        if metadata.len() > self.max_file_size {
            return Err(FileError::FileTooLarge(metadata.len()));
        }
        
        // 读取文件内容
        let mut file = File::open(path)
            .map_err(|e| match e.kind() {
                io::ErrorKind::PermissionDenied => FileError::PermissionDenied(path.to_string()),
                _ => FileError::from(e),
            })?;
        
        let mut content = String::new();
        file.read_to_string(&mut content)?;
        
        Ok(content)
    }
    
    fn write_file(&self, path: &str, content: &str) -> Result<(), FileError> {
        let mut file = OpenOptions::new()
            .write(true)
            .create(true)
            .truncate(true)
            .open(path)
            .map_err(|e| match e.kind() {
                io::ErrorKind::PermissionDenied => FileError::PermissionDenied(path.to_string()),
                _ => FileError::from(e),
            })?;
        
        file.write_all(content.as_bytes())?;
        Ok(())
    }
    
    fn process_csv(&self, path: &str) -> Result<Vec<Vec<String>>, FileError> {
        let content = self.read_file(path)?;
        let mut records = Vec::new();
        
        for (line_num, line) in content.lines().enumerate() {
            if line.trim().is_empty() {
                continue;
            }
            
            let fields: Vec<String> = line.split(',')
                .map(|field| field.trim().to_string())
                .collect();
            
            if records.is_empty() {
                // 第一行，记录字段数量
                records.push(fields);
            } else {
                // 检查字段数量是否一致
                if fields.len() != records[0].len() {
                    return Err(FileError::InvalidFormat(
                        format!("第{}行字段数量不匹配，期望{}个，实际{}个", 
                                line_num + 1, records[0].len(), fields.len())
                    ));
                }
                records.push(fields);
            }
        }
        
        if records.is_empty() {
            return Err(FileError::InvalidFormat("CSV文件为空".to_string()));
        }
        
        Ok(records)
    }
    
    fn backup_file(&self, source: &str, backup_dir: &str) -> Result<String, FileError> {
        let source_path = Path::new(source);
        let filename = source_path.file_name()
            .ok_or_else(|| FileError::InvalidFormat("无效的文件路径".to_string()))?;
        
        // 创建备份目录
        std::fs::create_dir_all(backup_dir)?;
        
        // 生成备份文件名
        let timestamp = std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)
            .unwrap()
            .as_secs();
        
        let backup_filename = format!("{}_{}.bak", 
                                      filename.to_string_lossy(), timestamp);
        let backup_path = Path::new(backup_dir).join(backup_filename);
        
        // 复制文件
        std::fs::copy(source, &backup_path)?;
        
        Ok(backup_path.to_string_lossy().to_string())
    }
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let processor = FileProcessor::new(1024 * 1024); // 1MB 限制
    
    // 创建测试文件
    let test_content = "name,age,city\nAlice,25,New York\nBob,30,London\nCharlie,35,Tokyo";
    processor.write_file("test.csv", test_content)?;
    
    // 处理 CSV 文件
    match processor.process_csv("test.csv") {
        Ok(records) => {
            println!("CSV 处理成功，共 {} 行:", records.len());
            for (i, record) in records.iter().enumerate() {
                println!("  行 {}: {:?}", i + 1, record);
            }
        }
        Err(error) => println!("CSV 处理失败: {}", error),
    }
    
    // 备份文件
    match processor.backup_file("test.csv", "backups") {
        Ok(backup_path) => println!("文件备份成功: {}", backup_path),
        Err(error) => println!("文件备份失败: {}", error),
    }
    
    // 测试错误情况
    println!("\n测试错误情况:");
    
    // 文件不存在
    match processor.read_file("nonexistent.txt") {
        Ok(_) => println!("意外成功"),
        Err(error) => println!("预期错误: {}", error),
    }
    
    // 无效 CSV
    let invalid_csv = "name,age\nAlice,25,Extra";
    processor.write_file("invalid.csv", invalid_csv)?;
    
    match processor.process_csv("invalid.csv") {
        Ok(_) => println!("意外成功"),
        Err(error) => println!("预期错误: {}", error),
    }
    
    // 清理测试文件
    std::fs::remove_file("test.csv").ok();
    std::fs::remove_file("invalid.csv").ok();
    std::fs::remove_dir_all("backups").ok();
    
    Ok(())
}
```

### HTTP 客户端错误处理
```rust
use std::collections::HashMap;
use std::time::Duration;

#[derive(Debug)]
enum HttpError {
    InvalidUrl(String),
    NetworkError(String),
    Timeout,
    HttpStatus(u16, String),
    ParseError(String),
    TooManyRedirects,
}

impl std::fmt::Display for HttpError {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        match self {
            HttpError::InvalidUrl(url) => write!(f, "无效URL: {}", url),
            HttpError::NetworkError(msg) => write!(f, "网络错误: {}", msg),
            HttpError::Timeout => write!(f, "请求超时"),
            HttpError::HttpStatus(code, msg) => write!(f, "HTTP错误 {}: {}", code, msg),
            HttpError::ParseError(msg) => write!(f, "解析错误: {}", msg),
            HttpError::TooManyRedirects => write!(f, "重定向次数过多"),
        }
    }
}

impl std::error::Error for HttpError {}

#[derive(Debug)]
struct HttpResponse {
    status_code: u16,
    headers: HashMap<String, String>,
    body: String,
}

struct HttpClient {
    timeout: Duration,
    max_redirects: u32,
    user_agent: String,
}

impl HttpClient {
    fn new() -> Self {
        Self {
            timeout: Duration::from_secs(30),
            max_redirects: 5,
            user_agent: "RustHttpClient/1.0".to_string(),
        }
    }
    
    fn with_timeout(mut self, timeout: Duration) -> Self {
        self.timeout = timeout;
        self
    }
    
    fn with_max_redirects(mut self, max_redirects: u32) -> Self {
        self.max_redirects = max_redirects;
        self
    }
    
    fn get(&self, url: &str) -> Result<HttpResponse, HttpError> {
        self.request("GET", url, None)
    }
    
    fn post(&self, url: &str, body: Option<&str>) -> Result<HttpResponse, HttpError> {
        self.request("POST", url, body)
    }
    
    fn request(&self, method: &str, url: &str, body: Option<&str>) -> Result<HttpResponse, HttpError> {
        // 验证 URL
        if !url.starts_with("http://") && !url.starts_with("https://") {
            return Err(HttpError::InvalidUrl(url.to_string()));
        }
        
        // 模拟 HTTP 请求
        println!("发送 {} 请求到: {}", method, url);
        
        // 模拟网络延迟
        std::thread::sleep(Duration::from_millis(100));
        
        // 模拟不同的响应情况
        let response = match url {
            url if url.contains("timeout") => {
                return Err(HttpError::Timeout);
            }
            url if url.contains("404") => {
                HttpResponse {
                    status_code: 404,
                    headers: self.default_headers(),
                    body: "Not Found".to_string(),
                }
            }
            url if url.contains("500") => {
                HttpResponse {
                    status_code: 500,
                    headers: self.default_headers(),
                    body: "Internal Server Error".to_string(),
                }
            }
            url if url.contains("redirect") => {
                return Err(HttpError::TooManyRedirects);
            }
            url if url.contains("invalid-json") => {
                HttpResponse {
                    status_code: 200,
                    headers: {
                        let mut headers = self.default_headers();
                        headers.insert("content-type".to_string(), "application/json".to_string());
                        headers
                    },
                    body: "{ invalid json }".to_string(),
                }
            }
            _ => {
                HttpResponse {
                    status_code: 200,
                    headers: self.default_headers(),
                    body: format!("成功响应来自 {}", url),
                }
            }
        };
        
        // 检查 HTTP 状态码
        if response.status_code >= 400 {
            return Err(HttpError::HttpStatus(response.status_code, response.body.clone()));
        }
        
        Ok(response)
    }
    
    fn default_headers(&self) -> HashMap<String, String> {
        let mut headers = HashMap::new();
        headers.insert("user-agent".to_string(), self.user_agent.clone());
        headers.insert("content-type".to_string(), "text/plain".to_string());
        headers
    }
    
    fn get_json<T>(&self, url: &str) -> Result<T, HttpError> 
    where 
        T: serde::de::DeserializeOwned,
    {
        let response = self.get(url)?;
        
        // 检查 Content-Type
        if let Some(content_type) = response.headers.get("content-type") {
            if !content_type.contains("application/json") {
                return Err(HttpError::ParseError(
                    format!("期望 JSON，但收到 {}", content_type)
                ));
            }
        }
        
        // 解析 JSON
        serde_json::from_str(&response.body)
            .map_err(|e| HttpError::ParseError(format!("JSON 解析失败: {}", e)))
    }
}

// 示例数据结构
#[derive(serde::Deserialize, Debug)]
struct User {
    id: u32,
    name: String,
    email: String,
}

fn main() {
    let client = HttpClient::new()
        .with_timeout(Duration::from_secs(10))
        .with_max_redirects(3);
    
    let test_urls = vec![
        "https://api.example.com/users",
        "https://api.example.com/404",
        "https://api.example.com/500",
        "https://api.example.com/timeout",
        "https://api.example.com/redirect",
        "https://api.example.com/invalid-json",
        "invalid-url",
    ];
    
    for url in test_urls {
        println!("\n测试 URL: {}", url);
        
        match client.get(url) {
            Ok(response) => {
                println!("✓ 请求成功:");
                println!("  状态码: {}", response.status_code);
                println!("  响应体: {}", response.body);
            }
            Err(error) => {
                println!("✗ 请求失败: {}", error);
                
                // 根据错误类型进行不同处理
                match error {
                    HttpError::Timeout => {
                        println!("  建议: 增加超时时间或检查网络连接");
                    }
                    HttpError::HttpStatus(code, _) if code >= 500 => {
                        println!("  建议: 服务器错误，稍后重试");
                    }
                    HttpError::HttpStatus(code, _) if code >= 400 => {
                        println!("  建议: 检查请求参数或权限");
                    }
                    HttpError::NetworkError(_) => {
                        println!("  建议: 检查网络连接");
                    }
                    _ => {}
                }
            }
        }
    }
    
    // 测试 JSON 解析
    println!("\n测试 JSON 解析:");
    
    // 这里我们需要模拟一个返回有效 JSON 的 URL
    // 在实际应用中，这会是真实的 API 端点
    println!("注意: JSON 解析测试需要真实的 API 端点");
}
```

## 总结

### 错误处理的核心概念
1. **显式错误** - 使用 Result 类型明确表示可能的失败
2. **错误传播** - 使用 ? 操作符简化错误传播
3. **错误转换** - 使用 From trait 进行错误类型转换
4. **错误分类** - 设计合理的错误类型层次结构

### 最佳实践
1. **使用 Result** - 对于可能失败的操作
2. **自定义错误类型** - 提供有意义的错误信息
3. **实现标准 trait** - Display 和 Error trait
4. **错误传播** - 使用 ? 操作符简化代码

### 错误处理模式
```rust
// 基本模式
fn operation() -> Result<T, E> {
    let result = fallible_operation()?;
    Ok(process(result))
}

// 错误转换
impl From<SourceError> for TargetError {
    fn from(err: SourceError) -> Self {
        TargetError::Source(err)
    }
}

// 错误累积
let mut errors = Vec::new();
for item in items {
    if let Err(e) = validate(item) {
        errors.push(e);
    }
}

// 重试模式
for attempt in 1..=max_attempts {
    match operation() {
        Ok(result) => return Ok(result),
        Err(e) if should_retry(&e) => continue,
        Err(e) => return Err(e),
    }
}
```

### 设计原则
- **明确性** - 错误类型应该清楚地表达失败原因
- **可操作性** - 错误信息应该帮助用户或开发者采取行动
- **层次性** - 使用错误类型层次结构组织相关错误
- **一致性** - 在整个应用中保持一致的错误处理风格

## 下一节预告

下一节我们将学习 **Rust 泛型与特性** - 深入了解泛型编程、trait 系统和高级类型系统特性！

---
*记住：良好的错误处理是健壮软件的基础，Rust 的类型系统帮助我们构建安全、可靠的错误处理机制！*