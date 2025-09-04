# Rust 教程 13：枚举类

## 枚举概述

枚举（Enum）是 Rust 中定义一个类型可能的变体的方式。与其他语言不同，Rust 的枚举非常强大，每个变体可以携带不同类型和数量的数据。枚举与模式匹配结合使用，能够创建安全、表达力强的代码。

```rust
// 定义一个简单的枚举
#[derive(Debug)]
enum Direction {
    North,
    South,
    East,
    West,
}

fn main() {
    let direction = Direction::North;
    println!("方向: {:?}", direction);
    
    match direction {
        Direction::North => println!("向北走"),
        Direction::South => println!("向南走"),
        Direction::East => println!("向东走"),
        Direction::West => println!("向西走"),
    }
}
```

## 基本枚举定义

### 简单枚举
```rust
#[derive(Debug, Clone, Copy, PartialEq)]
enum TrafficLight {
    Red,
    Yellow,
    Green,
}

impl TrafficLight {
    fn duration(&self) -> u32 {
        match self {
            TrafficLight::Red => 30,
            TrafficLight::Yellow => 5,
            TrafficLight::Green => 25,
        }
    }
    
    fn next(&self) -> TrafficLight {
        match self {
            TrafficLight::Red => TrafficLight::Green,
            TrafficLight::Yellow => TrafficLight::Red,
            TrafficLight::Green => TrafficLight::Yellow,
        }
    }
    
    fn can_go(&self) -> bool {
        matches!(self, TrafficLight::Green)
    }
}

fn main() {
    let light = TrafficLight::Red;
    
    println!("当前信号灯: {:?}", light);
    println!("持续时间: {}秒", light.duration());
    println!("可以通行吗？{}", light.can_go());
    
    let next_light = light.next();
    println!("下一个信号灯: {:?}", next_light);
}
```

### 带数据的枚举
```rust
#[derive(Debug)]
enum Message {
    Quit,                       // 无数据
    Move { x: i32, y: i32 },   // 命名字段
    Write(String),              // 单个数据
    ChangeColor(i32, i32, i32), // 多个数据
}

impl Message {
    fn process(&self) {
        match self {
            Message::Quit => {
                println!("退出程序");
            }
            Message::Move { x, y } => {
                println!("移动到坐标 ({}, {})", x, y);
            }
            Message::Write(text) => {
                println!("写入文本: {}", text);
            }
            Message::ChangeColor(r, g, b) => {
                println!("改变颜色为 RGB({}, {}, {})", r, g, b);
            }
        }
    }
}

fn main() {
    let messages = vec![
        Message::Quit,
        Message::Move { x: 10, y: 20 },
        Message::Write("Hello, World!".to_string()),
        Message::ChangeColor(255, 0, 0),
    ];
    
    for message in messages {
        message.process();
    }
}
```

### 复杂数据类型的枚举
```rust
#[derive(Debug)]
struct Point {
    x: f64,
    y: f64,
}

#[derive(Debug)]
enum Shape {
    Circle { center: Point, radius: f64 },
    Rectangle { top_left: Point, width: f64, height: f64 },
    Triangle { p1: Point, p2: Point, p3: Point },
    Line { start: Point, end: Point },
}

impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle { radius, .. } => {
                std::f64::consts::PI * radius * radius
            }
            Shape::Rectangle { width, height, .. } => {
                width * height
            }
            Shape::Triangle { p1, p2, p3 } => {
                // 使用海伦公式计算三角形面积
                let a = ((p2.x - p1.x).powi(2) + (p2.y - p1.y).powi(2)).sqrt();
                let b = ((p3.x - p2.x).powi(2) + (p3.y - p2.y).powi(2)).sqrt();
                let c = ((p1.x - p3.x).powi(2) + (p1.y - p3.y).powi(2)).sqrt();
                let s = (a + b + c) / 2.0;
                (s * (s - a) * (s - b) * (s - c)).sqrt()
            }
            Shape::Line { .. } => 0.0, // 线没有面积
        }
    }
    
    fn perimeter(&self) -> f64 {
        match self {
            Shape::Circle { radius, .. } => {
                2.0 * std::f64::consts::PI * radius
            }
            Shape::Rectangle { width, height, .. } => {
                2.0 * (width + height)
            }
            Shape::Triangle { p1, p2, p3 } => {
                let a = ((p2.x - p1.x).powi(2) + (p2.y - p1.y).powi(2)).sqrt();
                let b = ((p3.x - p2.x).powi(2) + (p3.y - p2.y).powi(2)).sqrt();
                let c = ((p1.x - p3.x).powi(2) + (p1.y - p3.y).powi(2)).sqrt();
                a + b + c
            }
            Shape::Line { start, end } => {
                2.0 * ((end.x - start.x).powi(2) + (end.y - start.y).powi(2)).sqrt()
            }
        }
    }
}

fn main() {
    let shapes = vec![
        Shape::Circle {
            center: Point { x: 0.0, y: 0.0 },
            radius: 5.0,
        },
        Shape::Rectangle {
            top_left: Point { x: 0.0, y: 0.0 },
            width: 10.0,
            height: 5.0,
        },
        Shape::Triangle {
            p1: Point { x: 0.0, y: 0.0 },
            p2: Point { x: 3.0, y: 0.0 },
            p3: Point { x: 0.0, y: 4.0 },
        },
        Shape::Line {
            start: Point { x: 0.0, y: 0.0 },
            end: Point { x: 3.0, y: 4.0 },
        },
    ];
    
    for (i, shape) in shapes.iter().enumerate() {
        println!("形状 {}: {:?}", i + 1, shape);
        println!("  面积: {:.2}", shape.area());
        println!("  周长: {:.2}", shape.perimeter());
        println!();
    }
}
```

## Option 枚举

### Option 基础用法
```rust
fn divide(a: f64, b: f64) -> Option<f64> {
    if b != 0.0 {
        Some(a / b)
    } else {
        None
    }
}

fn find_word(text: &str, word: &str) -> Option<usize> {
    text.find(word)
}

fn get_first_char(s: &str) -> Option<char> {
    s.chars().next()
}

fn main() {
    // 除法示例
    println!("10 / 2 = {:?}", divide(10.0, 2.0));
    println!("10 / 0 = {:?}", divide(10.0, 0.0));
    
    // 查找示例
    let text = "Hello, Rust programming!";
    match find_word(text, "Rust") {
        Some(index) => println!("找到 'Rust' 在位置: {}", index),
        None => println!("未找到 'Rust'"),
    }
    
    // 字符提取示例
    let strings = vec!["hello", "", "world"];
    for s in strings {
        match get_first_char(s) {
            Some(ch) => println!("'{}' 的第一个字符是: '{}'", s, ch),
            None => println!("'{}' 是空字符串", s),
        }
    }
}
```

### Option 的方法
```rust
fn main() {
    let some_number = Some(5);
    let no_number: Option<i32> = None;
    
    // is_some() 和 is_none()
    println!("some_number.is_some(): {}", some_number.is_some());
    println!("no_number.is_none(): {}", no_number.is_none());
    
    // unwrap() - 危险！可能 panic
    println!("some_number.unwrap(): {}", some_number.unwrap());
    // println!("no_number.unwrap(): {}", no_number.unwrap()); // 会 panic
    
    // unwrap_or() - 提供默认值
    println!("some_number.unwrap_or(0): {}", some_number.unwrap_or(0));
    println!("no_number.unwrap_or(0): {}", no_number.unwrap_or(0));
    
    // unwrap_or_else() - 使用闭包计算默认值
    println!("no_number.unwrap_or_else(|| 42): {}", 
             no_number.unwrap_or_else(|| 42));
    
    // map() - 转换 Some 中的值
    let doubled = some_number.map(|x| x * 2);
    println!("doubled: {:?}", doubled);
    
    let doubled_none = no_number.map(|x| x * 2);
    println!("doubled_none: {:?}", doubled_none);
    
    // and_then() - 链式操作
    let result = some_number
        .and_then(|x| if x > 0 { Some(x * 2) } else { None })
        .and_then(|x| if x < 20 { Some(x + 1) } else { None });
    println!("链式操作结果: {:?}", result);
    
    // filter() - 过滤
    let filtered = some_number.filter(|&x| x > 3);
    println!("过滤结果: {:?}", filtered);
}
```

### Option 实用示例
```rust
#[derive(Debug)]
struct Person {
    name: String,
    age: u32,
    email: Option<String>, // 可选字段
    phone: Option<String>, // 可选字段
}

impl Person {
    fn new(name: String, age: u32) -> Self {
        Self {
            name,
            age,
            email: None,
            phone: None,
        }
    }
    
    fn with_email(mut self, email: String) -> Self {
        self.email = Some(email);
        self
    }
    
    fn with_phone(mut self, phone: String) -> Self {
        self.phone = Some(phone);
        self
    }
    
    fn contact_info(&self) -> String {
        let mut info = vec![format!("姓名: {}", self.name)];
        
        if let Some(email) = &self.email {
            info.push(format!("邮箱: {}", email));
        }
        
        if let Some(phone) = &self.phone {
            info.push(format!("电话: {}", phone));
        }
        
        info.join(", ")
    }
    
    fn has_complete_contact(&self) -> bool {
        self.email.is_some() && self.phone.is_some()
    }
}

fn find_person_by_name(people: &[Person], name: &str) -> Option<&Person> {
    people.iter().find(|person| person.name == name)
}

fn main() {
    let people = vec![
        Person::new("Alice".to_string(), 30)
            .with_email("alice@example.com".to_string())
            .with_phone("123-456-7890".to_string()),
        Person::new("Bob".to_string(), 25)
            .with_email("bob@example.com".to_string()),
        Person::new("Charlie".to_string(), 35),
    ];
    
    for person in &people {
        println!("{}", person.contact_info());
        println!("  完整联系方式: {}", person.has_complete_contact());
    }
    
    // 查找人员
    match find_person_by_name(&people, "Bob") {
        Some(person) => println!("找到: {}", person.contact_info()),
        None => println!("未找到该人员"),
    }
    
    match find_person_by_name(&people, "David") {
        Some(person) => println!("找到: {}", person.contact_info()),
        None => println!("未找到该人员"),
    }
}
```

## Result 枚举

### Result 基础用法
```rust
use std::fs::File;
use std::io::Read;

fn divide(a: f64, b: f64) -> Result<f64, String> {
    if b != 0.0 {
        Ok(a / b)
    } else {
        Err("除数不能为零".to_string())
    }
}

fn parse_number(s: &str) -> Result<i32, std::num::ParseIntError> {
    s.parse::<i32>()
}

fn read_file_content(filename: &str) -> Result<String, std::io::Error> {
    let mut file = File::open(filename)?;
    let mut content = String::new();
    file.read_to_string(&mut content)?;
    Ok(content)
}

fn main() {
    // 除法示例
    match divide(10.0, 2.0) {
        Ok(result) => println!("10 / 2 = {}", result),
        Err(error) => println!("错误: {}", error),
    }
    
    match divide(10.0, 0.0) {
        Ok(result) => println!("10 / 0 = {}", result),
        Err(error) => println!("错误: {}", error),
    }
    
    // 解析示例
    let numbers = vec!["42", "abc", "123"];
    for s in numbers {
        match parse_number(s) {
            Ok(num) => println!("'{}' 解析为: {}", s, num),
            Err(error) => println!("'{}' 解析失败: {}", s, error),
        }
    }
    
    // 文件读取示例（注意：这个文件可能不存在）
    match read_file_content("example.txt") {
        Ok(content) => println!("文件内容: {}", content),
        Err(error) => println!("读取文件失败: {}", error),
    }
}
```

### Result 的方法
```rust
fn main() {
    let success: Result<i32, &str> = Ok(42);
    let failure: Result<i32, &str> = Err("出错了");
    
    // is_ok() 和 is_err()
    println!("success.is_ok(): {}", success.is_ok());
    println!("failure.is_err(): {}", failure.is_err());
    
    // unwrap() 和 expect() - 可能 panic
    println!("success.unwrap(): {}", success.unwrap());
    println!("success.expect(\"应该成功\"): {}", success.expect("应该成功"));
    
    // unwrap_or() - 提供默认值
    println!("failure.unwrap_or(0): {}", failure.unwrap_or(0));
    
    // unwrap_or_else() - 使用闭包处理错误
    let result = failure.unwrap_or_else(|error| {
        println!("处理错误: {}", error);
        -1
    });
    println!("错误处理结果: {}", result);
    
    // map() - 转换成功值
    let doubled = success.map(|x| x * 2);
    println!("doubled: {:?}", doubled);
    
    // map_err() - 转换错误值
    let mapped_error = failure.map_err(|e| format!("错误: {}", e));
    println!("mapped_error: {:?}", mapped_error);
    
    // and_then() - 链式操作
    let chained = success
        .and_then(|x| if x > 0 { Ok(x * 2) } else { Err("负数") })
        .and_then(|x| if x < 100 { Ok(x + 1) } else { Err("太大") });
    println!("链式操作: {:?}", chained);
}
```

### 错误处理实例
```rust
use std::fmt;

#[derive(Debug)]
enum MathError {
    DivisionByZero,
    NegativeSquareRoot,
    InvalidInput(String),
}

impl fmt::Display for MathError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            MathError::DivisionByZero => write!(f, "除数不能为零"),
            MathError::NegativeSquareRoot => write!(f, "负数不能开平方根"),
            MathError::InvalidInput(msg) => write!(f, "无效输入: {}", msg),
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
    
    fn parse_and_divide(a_str: &str, b_str: &str) -> Result<f64, MathError> {
        let a = a_str.parse::<f64>()
            .map_err(|_| MathError::InvalidInput(format!("无法解析 '{}'", a_str)))?;
        let b = b_str.parse::<f64>()
            .map_err(|_| MathError::InvalidInput(format!("无法解析 '{}'", b_str)))?;
        
        Self::divide(a, b)
    }
    
    fn complex_calculation(x: f64, y: f64) -> Result<f64, MathError> {
        let divided = Self::divide(x, y)?;
        let sqrt_result = Self::sqrt(divided)?;
        Ok(sqrt_result * 2.0)
    }
}

fn main() {
    let test_cases = vec![
        ("10", "2"),
        ("10", "0"),
        ("abc", "5"),
        ("16", "4"),
        ("-4", "2"),
    ];
    
    for (a, b) in test_cases {
        match Calculator::parse_and_divide(a, b) {
            Ok(result) => println!("{} / {} = {:.2}", a, b, result),
            Err(error) => println!("{} / {} 失败: {}", a, b, error),
        }
    }
    
    println!();
    
    // 复杂计算示例
    let complex_cases = vec![16.0, -4.0, 0.0];
    for x in complex_cases {
        match Calculator::complex_calculation(x, 2.0) {
            Ok(result) => println!("复杂计算 sqrt({}/2)*2 = {:.2}", x, result),
            Err(error) => println!("复杂计算失败: {}", error),
        }
    }
}
```

## 模式匹配高级技巧

### 匹配守卫
```rust
#[derive(Debug)]
enum Temperature {
    Celsius(f64),
    Fahrenheit(f64),
    Kelvin(f64),
}

impl Temperature {
    fn describe(&self) -> String {
        match self {
            Temperature::Celsius(c) if *c < 0.0 => {
                format!("{}°C - 冰点以下", c)
            }
            Temperature::Celsius(c) if *c > 100.0 => {
                format!("{}°C - 沸点以上", c)
            }
            Temperature::Celsius(c) => {
                format!("{}°C - 正常温度", c)
            }
            Temperature::Fahrenheit(f) if *f < 32.0 => {
                format!("{}°F - 冰点以下", f)
            }
            Temperature::Fahrenheit(f) if *f > 212.0 => {
                format!("{}°F - 沸点以上", f)
            }
            Temperature::Fahrenheit(f) => {
                format!("{}°F - 正常温度", f)
            }
            Temperature::Kelvin(k) if *k < 273.15 => {
                format!("{}K - 绝对零度以下（不可能）", k)
            }
            Temperature::Kelvin(k) => {
                format!("{}K - 开尔文温度", k)
            }
        }
    }
    
    fn to_celsius(&self) -> f64 {
        match self {
            Temperature::Celsius(c) => *c,
            Temperature::Fahrenheit(f) => (f - 32.0) * 5.0 / 9.0,
            Temperature::Kelvin(k) => k - 273.15,
        }
    }
}

fn main() {
    let temperatures = vec![
        Temperature::Celsius(-10.0),
        Temperature::Celsius(25.0),
        Temperature::Celsius(110.0),
        Temperature::Fahrenheit(20.0),
        Temperature::Fahrenheit(75.0),
        Temperature::Fahrenheit(250.0),
        Temperature::Kelvin(200.0),
        Temperature::Kelvin(300.0),
    ];
    
    for temp in temperatures {
        println!("{}", temp.describe());
        println!("  转换为摄氏度: {:.2}°C", temp.to_celsius());
    }
}
```

### 解构和绑定
```rust
#[derive(Debug)]
enum Event {
    KeyPress { key: char, modifiers: Vec<String> },
    MouseClick { x: i32, y: i32, button: String },
    WindowResize { width: u32, height: u32 },
    TextInput(String),
}

fn handle_event(event: Event) {
    match event {
        // 解构并绑定所有字段
        Event::KeyPress { key, modifiers } => {
            println!("按键: '{}', 修饰键: {:?}", key, modifiers);
        }
        
        // 解构并使用匹配守卫
        Event::MouseClick { x, y, button } if button == "left" => {
            println!("左键点击在 ({}, {})", x, y);
        }
        
        Event::MouseClick { x, y, button } => {
            println!("{}键点击在 ({}, {})", button, x, y);
        }
        
        // 解构并重命名
        Event::WindowResize { width: w, height: h } => {
            println!("窗口调整大小: {}x{}", w, h);
            if w > 1920 || h > 1080 {
                println!("  大屏幕模式");
            }
        }
        
        // 绑定整个值
        text_event @ Event::TextInput(_) => {
            println!("文本输入事件: {:?}", text_event);
            if let Event::TextInput(text) = text_event {
                println!("  输入内容: '{}'", text);
            }
        }
    }
}

fn main() {
    let events = vec![
        Event::KeyPress {
            key: 'a',
            modifiers: vec!["ctrl".to_string(), "shift".to_string()],
        },
        Event::MouseClick {
            x: 100,
            y: 200,
            button: "left".to_string(),
        },
        Event::MouseClick {
            x: 150,
            y: 250,
            button: "right".to_string(),
        },
        Event::WindowResize {
            width: 1920,
            height: 1080,
        },
        Event::WindowResize {
            width: 2560,
            height: 1440,
        },
        Event::TextInput("Hello, World!".to_string()),
    ];
    
    for event in events {
        handle_event(event);
        println!();
    }
}
```

## 实用枚举示例

### 状态机
```rust
#[derive(Debug, Clone, PartialEq)]
enum ConnectionState {
    Disconnected,
    Connecting,
    Connected { session_id: String },
    Reconnecting { attempts: u32 },
    Failed { error: String },
}

#[derive(Debug)]
struct Connection {
    state: ConnectionState,
    max_retry_attempts: u32,
}

impl Connection {
    fn new() -> Self {
        Self {
            state: ConnectionState::Disconnected,
            max_retry_attempts: 3,
        }
    }
    
    fn connect(&mut self) -> Result<(), String> {
        match &self.state {
            ConnectionState::Disconnected => {
                println!("开始连接...");
                self.state = ConnectionState::Connecting;
                
                // 模拟连接过程
                if rand::random::<f64>() > 0.3 {
                    let session_id = format!("session_{}", rand::random::<u32>());
                    self.state = ConnectionState::Connected { session_id };
                    println!("连接成功！");
                    Ok(())
                } else {
                    let error = "网络超时".to_string();
                    self.state = ConnectionState::Failed { error: error.clone() };
                    Err(error)
                }
            }
            ConnectionState::Failed { .. } => {
                self.state = ConnectionState::Reconnecting { attempts: 1 };
                self.connect()
            }
            ConnectionState::Reconnecting { attempts } => {
                if *attempts < self.max_retry_attempts {
                    println!("重连尝试 {}/{}", attempts + 1, self.max_retry_attempts);
                    self.state = ConnectionState::Reconnecting { attempts: attempts + 1 };
                    
                    if rand::random::<f64>() > 0.5 {
                        let session_id = format!("session_{}", rand::random::<u32>());
                        self.state = ConnectionState::Connected { session_id };
                        println!("重连成功！");
                        Ok(())
                    } else {
                        Err("重连失败".to_string())
                    }
                } else {
                    let error = "超过最大重试次数".to_string();
                    self.state = ConnectionState::Failed { error: error.clone() };
                    Err(error)
                }
            }
            _ => Err("当前状态不允许连接".to_string()),
        }
    }
    
    fn disconnect(&mut self) {
        match &self.state {
            ConnectionState::Connected { session_id } => {
                println!("断开连接 (会话: {})", session_id);
                self.state = ConnectionState::Disconnected;
            }
            _ => println!("当前未连接"),
        }
    }
    
    fn get_status(&self) -> String {
        match &self.state {
            ConnectionState::Disconnected => "未连接".to_string(),
            ConnectionState::Connecting => "连接中...".to_string(),
            ConnectionState::Connected { session_id } => {
                format!("已连接 (会话: {})", session_id)
            }
            ConnectionState::Reconnecting { attempts } => {
                format!("重连中... (尝试: {}/{})", attempts, self.max_retry_attempts)
            }
            ConnectionState::Failed { error } => {
                format!("连接失败: {}", error)
            }
        }
    }
}

fn main() {
    let mut connection = Connection::new();
    
    println!("初始状态: {}", connection.get_status());
    
    // 尝试连接几次
    for i in 1..=5 {
        println!("\n--- 尝试 {} ---", i);
        match connection.connect() {
            Ok(()) => {
                println!("状态: {}", connection.get_status());
                connection.disconnect();
                break;
            }
            Err(error) => {
                println!("连接失败: {}", error);
                println!("状态: {}", connection.get_status());
            }
        }
    }
}
```

### 表达式求值器
```rust
#[derive(Debug, Clone)]
enum Expr {
    Number(f64),
    Add(Box<Expr>, Box<Expr>),
    Subtract(Box<Expr>, Box<Expr>),
    Multiply(Box<Expr>, Box<Expr>),
    Divide(Box<Expr>, Box<Expr>),
    Power(Box<Expr>, Box<Expr>),
}

impl Expr {
    fn eval(&self) -> Result<f64, String> {
        match self {
            Expr::Number(n) => Ok(*n),
            Expr::Add(left, right) => {
                let l = left.eval()?;
                let r = right.eval()?;
                Ok(l + r)
            }
            Expr::Subtract(left, right) => {
                let l = left.eval()?;
                let r = right.eval()?;
                Ok(l - r)
            }
            Expr::Multiply(left, right) => {
                let l = left.eval()?;
                let r = right.eval()?;
                Ok(l * r)
            }
            Expr::Divide(left, right) => {
                let l = left.eval()?;
                let r = right.eval()?;
                if r == 0.0 {
                    Err("除数不能为零".to_string())
                } else {
                    Ok(l / r)
                }
            }
            Expr::Power(left, right) => {
                let l = left.eval()?;
                let r = right.eval()?;
                Ok(l.powf(r))
            }
        }
    }
    
    fn to_string(&self) -> String {
        match self {
            Expr::Number(n) => n.to_string(),
            Expr::Add(left, right) => {
                format!("({} + {})", left.to_string(), right.to_string())
            }
            Expr::Subtract(left, right) => {
                format!("({} - {})", left.to_string(), right.to_string())
            }
            Expr::Multiply(left, right) => {
                format!("({} * {})", left.to_string(), right.to_string())
            }
            Expr::Divide(left, right) => {
                format!("({} / {})", left.to_string(), right.to_string())
            }
            Expr::Power(left, right) => {
                format!("({} ^ {})", left.to_string(), right.to_string())
            }
        }
    }
}

fn main() {
    // 构建表达式: (2 + 3) * (4 - 1) / 2
    let expr = Expr::Divide(
        Box::new(Expr::Multiply(
            Box::new(Expr::Add(
                Box::new(Expr::Number(2.0)),
                Box::new(Expr::Number(3.0)),
            )),
            Box::new(Expr::Subtract(
                Box::new(Expr::Number(4.0)),
                Box::new(Expr::Number(1.0)),
            )),
        )),
        Box::new(Expr::Number(2.0)),
    );
    
    println!("表达式: {}", expr.to_string());
    match expr.eval() {
        Ok(result) => println!("结果: {}", result),
        Err(error) => println!("错误: {}", error),
    }
    
    // 构建有错误的表达式: 10 / 0
    let error_expr = Expr::Divide(
        Box::new(Expr::Number(10.0)),
        Box::new(Expr::Number(0.0)),
    );
    
    println!("\n表达式: {}", error_expr.to_string());
    match error_expr.eval() {
        Ok(result) => println!("结果: {}", result),
        Err(error) => println!("错误: {}", error),
    }
    
    // 构建幂运算表达式: 2^3 + 1
    let power_expr = Expr::Add(
        Box::new(Expr::Power(
            Box::new(Expr::Number(2.0)),
            Box::new(Expr::Number(3.0)),
        )),
        Box::new(Expr::Number(1.0)),
    );
    
    println!("\n表达式: {}", power_expr.to_string());
    match power_expr.eval() {
        Ok(result) => println!("结果: {}", result),
        Err(error) => println!("错误: {}", error),
    }
}
```

### JSON 值表示
```rust
use std::collections::HashMap;

#[derive(Debug, Clone, PartialEq)]
enum JsonValue {
    Null,
    Bool(bool),
    Number(f64),
    String(String),
    Array(Vec<JsonValue>),
    Object(HashMap<String, JsonValue>),
}

impl JsonValue {
    fn type_name(&self) -> &'static str {
        match self {
            JsonValue::Null => "null",
            JsonValue::Bool(_) => "boolean",
            JsonValue::Number(_) => "number",
            JsonValue::String(_) => "string",
            JsonValue::Array(_) => "array",
            JsonValue::Object(_) => "object",
        }
    }
    
    fn is_truthy(&self) -> bool {
        match self {
            JsonValue::Null => false,
            JsonValue::Bool(b) => *b,
            JsonValue::Number(n) => *n != 0.0,
            JsonValue::String(s) => !s.is_empty(),
            JsonValue::Array(arr) => !arr.is_empty(),
            JsonValue::Object(obj) => !obj.is_empty(),
        }
    }
    
    fn get(&self, key: &str) -> Option<&JsonValue> {
        match self {
            JsonValue::Object(obj) => obj.get(key),
            _ => None,
        }
    }
    
    fn get_index(&self, index: usize) -> Option<&JsonValue> {
        match self {
            JsonValue::Array(arr) => arr.get(index),
            _ => None,
        }
    }
    
    fn to_pretty_string(&self, indent: usize) -> String {
        let spaces = " ".repeat(indent);
        match self {
            JsonValue::Null => "null".to_string(),
            JsonValue::Bool(b) => b.to_string(),
            JsonValue::Number(n) => n.to_string(),
            JsonValue::String(s) => format!("\"{}\"", s),
            JsonValue::Array(arr) => {
                if arr.is_empty() {
                    "[]".to_string()
                } else {
                    let items: Vec<String> = arr
                        .iter()
                        .map(|v| format!("{}  {}", spaces, v.to_pretty_string(indent + 2)))
                        .collect();
                    format!("[\n{}\n{}]", items.join(",\n"), spaces)
                }
            }
            JsonValue::Object(obj) => {
                if obj.is_empty() {
                    "{}".to_string()
                } else {
                    let items: Vec<String> = obj
                        .iter()
                        .map(|(k, v)| {
                            format!(
                                "{}  \"{}\": {}",
                                spaces,
                                k,
                                v.to_pretty_string(indent + 2)
                            )
                        })
                        .collect();
                    format!("{{\n{}\n{}}}", items.join(",\n"), spaces)
                }
            }
        }
    }
}

fn main() {
    // 创建复杂的 JSON 结构
    let mut user = HashMap::new();
    user.insert("name".to_string(), JsonValue::String("Alice".to_string()));
    user.insert("age".to_string(), JsonValue::Number(30.0));
    user.insert("active".to_string(), JsonValue::Bool(true));
    
    let mut address = HashMap::new();
    address.insert("street".to_string(), JsonValue::String("123 Main St".to_string()));
    address.insert("city".to_string(), JsonValue::String("New York".to_string()));
    address.insert("zipcode".to_string(), JsonValue::String("10001".to_string()));
    
    user.insert("address".to_string(), JsonValue::Object(address));
    
    let hobbies = vec![
        JsonValue::String("reading".to_string()),
        JsonValue::String("swimming".to_string()),
        JsonValue::String("coding".to_string()),
    ];
    user.insert("hobbies".to_string(), JsonValue::Array(hobbies));
    
    let json = JsonValue::Object(user);
    
    println!("JSON 结构:");
    println!("{}", json.to_pretty_string(0));
    
    // 访问数据
    println!("\n数据访问:");
    if let Some(name) = json.get("name") {
        println!("姓名: {}", name.to_pretty_string(0));
    }
    
    if let Some(address) = json.get("address") {
        if let Some(city) = address.get("city") {
            println!("城市: {}", city.to_pretty_string(0));
        }
    }
    
    if let Some(hobbies) = json.get("hobbies") {
        if let Some(first_hobby) = hobbies.get_index(0) {
            println!("第一个爱好: {}", first_hobby.to_pretty_string(0));
        }
    }
    
    // 类型检查
    println!("\n类型信息:");
    println!("JSON 类型: {}", json.type_name());
    println!("是否为真值: {}", json.is_truthy());
    
    if let Some(active) = json.get("active") {
        println!("active 类型: {}", active.type_name());
        println!("active 是否为真值: {}", active.is_truthy());
    }
}
```

## 总结

### 枚举的核心概念
1. **变体定义** - 枚举可以有多个变体，每个变体可以携带不同数据
2. **模式匹配** - 使用 match 表达式安全地处理所有可能的情况
3. **类型安全** - 编译时确保所有变体都被处理
4. **内存效率** - 枚举只占用最大变体的内存空间

### 最佳实践
1. **使用 Option** - 处理可能不存在的值
2. **使用 Result** - 处理可能失败的操作
3. **详尽匹配** - 确保处理所有枚举变体
4. **合理设计** - 枚举变体应该是互斥的概念

### 常用模式
```rust
// Option 处理
match option_value {
    Some(value) => handle_value(value),
    None => handle_none(),
}

// Result 处理
match result_value {
    Ok(value) => handle_success(value),
    Err(error) => handle_error(error),
}

// 复杂枚举匹配
match complex_enum {
    Variant1 { field1, field2 } => handle_variant1(field1, field2),
    Variant2(data) if data > 0 => handle_positive(data),
    Variant2(data) => handle_non_positive(data),
    _ => handle_default(),
}
```

### 设计指南
- **单一职责** - 每个枚举应该表示一个概念的不同状态
- **有意义的命名** - 变体名称应该清晰表达其含义
- **合理的数据** - 每个变体携带的数据应该与其语义相关
- **错误处理** - 使用 Result 而不是 panic 来处理错误

## 下一节预告

下一节我们将学习 **Rust 组织管理** - 深入了解模块系统、包管理和代码组织！

---
*记住：枚举是 Rust 中表达复杂状态和处理错误的强大工具，与模式匹配结合使用能创建安全、表达力强的代码！*