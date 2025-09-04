# Rust 教程 12：结构体

## 结构体概述

结构体是 Rust 中创建自定义数据类型的主要方式。它允许我们将相关的数据组合在一起，形成有意义的数据单元。结构体类似于其他语言中的类或对象，但更加轻量和灵活。

```rust
// 定义一个简单的结构体
struct Person {
    name: String,
    age: u32,
    email: String,
}

fn main() {
    // 创建结构体实例
    let person = Person {
        name: String::from("Alice"),
        age: 30,
        email: String::from("alice@example.com"),
    };
    
    println!("姓名: {}", person.name);
    println!("年龄: {}", person.age);
    println!("邮箱: {}", person.email);
}
```

## 结构体定义和实例化

### 基本结构体定义
```rust
// 用户信息结构体
#[derive(Debug)]
struct User {
    username: String,
    email: String,
    sign_in_count: u64,
    active: bool,
}

// 坐标点结构体
#[derive(Debug, Clone, Copy)]
struct Point {
    x: f64,
    y: f64,
}

// 颜色结构体
#[derive(Debug)]
struct Color {
    red: u8,
    green: u8,
    blue: u8,
}

fn main() {
    // 创建用户实例
    let user1 = User {
        email: String::from("user@example.com"),
        username: String::from("user123"),
        active: true,
        sign_in_count: 1,
    };
    
    // 创建点实例
    let point = Point { x: 3.0, y: 4.0 };
    
    // 创建颜色实例
    let red_color = Color {
        red: 255,
        green: 0,
        blue: 0,
    };
    
    println!("用户: {:?}", user1);
    println!("点: {:?}", point);
    println!("颜色: {:?}", red_color);
}
```

### 结构体更新语法
```rust
#[derive(Debug)]
struct User {
    username: String,
    email: String,
    sign_in_count: u64,
    active: bool,
}

fn main() {
    let user1 = User {
        email: String::from("user1@example.com"),
        username: String::from("user1"),
        active: true,
        sign_in_count: 1,
    };
    
    // 使用结构体更新语法创建新实例
    let user2 = User {
        email: String::from("user2@example.com"),
        username: String::from("user2"),
        ..user1  // 其余字段从 user1 复制
    };
    
    println!("用户1: {:?}", user1);
    println!("用户2: {:?}", user2);
    
    // 注意：如果字段包含非 Copy 类型，原实例可能被部分移动
    // println!("用户1: {:?}", user1);  // 这里可能出错，取决于哪些字段被移动
}
```

### 字段初始化简写
```rust
#[derive(Debug)]
struct User {
    username: String,
    email: String,
    sign_in_count: u64,
    active: bool,
}

fn build_user(email: String, username: String) -> User {
    User {
        email,      // 等同于 email: email
        username,   // 等同于 username: username
        active: true,
        sign_in_count: 1,
    }
}

fn main() {
    let user = build_user(
        String::from("test@example.com"),
        String::from("testuser"),
    );
    
    println!("创建的用户: {:?}", user);
}
```

## 元组结构体

### 基本元组结构体
```rust
// 元组结构体：有名称但字段没有名称
#[derive(Debug)]
struct Color(i32, i32, i32);

#[derive(Debug)]
struct Point(i32, i32, i32);

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);
    
    // 访问元组结构体的字段
    println!("黑色: RGB({}, {}, {})", black.0, black.1, black.2);
    println!("原点: ({}, {}, {})", origin.0, origin.1, origin.2);
    
    // 解构元组结构体
    let Color(r, g, b) = black;
    println!("解构后的颜色: R={}, G={}, B={}", r, g, b);
}
```

### 单元结构体
```rust
// 单元结构体：没有任何字段
#[derive(Debug)]
struct AlwaysEqual;

fn main() {
    let subject = AlwaysEqual;
    println!("单元结构体: {:?}", subject);
    
    // 单元结构体常用于实现 trait 而不需要存储数据
}
```

## 方法和关联函数

### 定义方法
```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // 方法：第一个参数是 &self
    fn area(&self) -> u32 {
        self.width * self.height
    }
    
    fn perimeter(&self) -> u32 {
        2 * (self.width + self.height)
    }
    
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
    
    // 可变方法：修改结构体
    fn scale(&mut self, factor: u32) {
        self.width *= factor;
        self.height *= factor;
    }
    
    // 消费方法：获取 self 的所有权
    fn into_square(self) -> Rectangle {
        let size = self.width.min(self.height);
        Rectangle {
            width: size,
            height: size,
        }
    }
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };
    
    let rect2 = Rectangle {
        width: 10,
        height: 40,
    };
    
    println!("矩形1: {:?}", rect1);
    println!("面积: {}", rect1.area());
    println!("周长: {}", rect1.perimeter());
    println!("能容纳矩形2吗？{}", rect1.can_hold(&rect2));
    
    // 可变方法
    let mut rect3 = Rectangle {
        width: 20,
        height: 30,
    };
    println!("缩放前: {:?}", rect3);
    rect3.scale(2);
    println!("缩放后: {:?}", rect3);
    
    // 消费方法
    let square = rect3.into_square();
    println!("转换为正方形: {:?}", square);
    // println!("{:?}", rect3);  // 错误！rect3 已被移动
}
```

### 关联函数
```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // 关联函数：不以 self 作为参数，类似于静态方法
    fn new(width: u32, height: u32) -> Rectangle {
        Rectangle { width, height }
    }
    
    fn square(size: u32) -> Rectangle {
        Rectangle {
            width: size,
            height: size,
        }
    }
    
    fn from_dimensions(dimensions: (u32, u32)) -> Rectangle {
        Rectangle {
            width: dimensions.0,
            height: dimensions.1,
        }
    }
    
    // 方法
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

fn main() {
    // 使用关联函数创建实例
    let rect1 = Rectangle::new(30, 50);
    let rect2 = Rectangle::square(25);
    let rect3 = Rectangle::from_dimensions((40, 60));
    
    println!("矩形1: {:?}, 面积: {}", rect1, rect1.area());
    println!("正方形: {:?}, 面积: {}", rect2, rect2.area());
    println!("矩形3: {:?}, 面积: {}", rect3, rect3.area());
}
```

### 多个 impl 块
```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

// 第一个 impl 块：基本功能
impl Rectangle {
    fn new(width: u32, height: u32) -> Rectangle {
        Rectangle { width, height }
    }
    
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

// 第二个 impl 块：比较功能
impl Rectangle {
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
    
    fn is_square(&self) -> bool {
        self.width == self.height
    }
}

// 第三个 impl 块：变换功能
impl Rectangle {
    fn scale(&mut self, factor: u32) {
        self.width *= factor;
        self.height *= factor;
    }
    
    fn rotate(&mut self) {
        std::mem::swap(&mut self.width, &mut self.height);
    }
}

fn main() {
    let mut rect = Rectangle::new(30, 50);
    
    println!("矩形: {:?}", rect);
    println!("面积: {}", rect.area());
    println!("是正方形吗？{}", rect.is_square());
    
    rect.scale(2);
    println!("缩放后: {:?}", rect);
    
    rect.rotate();
    println!("旋转后: {:?}", rect);
}
```

## 结构体的所有权

### 字段所有权
```rust
#[derive(Debug)]
struct User {
    username: String,    // 拥有所有权
    email: String,       // 拥有所有权
    active: bool,        // Copy 类型
    sign_in_count: u64,  // Copy 类型
}

fn main() {
    let user = User {
        username: String::from("user123"),
        email: String::from("user@example.com"),
        active: true,
        sign_in_count: 1,
    };
    
    // 移动整个结构体
    let user2 = user;
    println!("用户2: {:?}", user2);
    // println!("用户1: {:?}", user);  // 错误！user 已被移动
    
    // 部分移动
    let user3 = User {
        username: String::from("user456"),
        email: String::from("user456@example.com"),
        active: true,
        sign_in_count: 1,
    };
    
    let username = user3.username;  // 移动 username 字段
    println!("用户名: {}", username);
    // println!("用户3: {:?}", user3);  // 错误！user3 被部分移动
    
    // 但可以访问未被移动的字段
    println!("活跃状态: {}", user3.active);
    println!("登录次数: {}", user3.sign_in_count);
}
```

### 借用结构体字段
```rust
#[derive(Debug)]
struct User {
    username: String,
    email: String,
    active: bool,
    sign_in_count: u64,
}

fn main() {
    let user = User {
        username: String::from("user123"),
        email: String::from("user@example.com"),
        active: true,
        sign_in_count: 1,
    };
    
    // 借用字段
    let username_ref = &user.username;
    let email_ref = &user.email;
    
    println!("用户名引用: {}", username_ref);
    println!("邮箱引用: {}", email_ref);
    println!("完整用户: {:?}", user);  // 仍然可以使用 user
    
    // 可变借用
    let mut user2 = User {
        username: String::from("user456"),
        email: String::from("user456@example.com"),
        active: true,
        sign_in_count: 1,
    };
    
    let username_mut = &mut user2.username;
    username_mut.push_str("_updated");
    
    println!("更新后的用户: {:?}", user2);
}
```

## 结构体与生命周期

### 包含引用的结构体
```rust
// 包含引用的结构体需要生命周期参数
#[derive(Debug)]
struct ImportantExcerpt<'a> {
    part: &'a str,
}

impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 {
        3
    }
    
    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("注意！{}", announcement);
        self.part
    }
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().expect("Could not find a '.'");
    
    let excerpt = ImportantExcerpt {
        part: first_sentence,
    };
    
    println!("摘录: {:?}", excerpt);
    println!("级别: {}", excerpt.level());
    
    let returned_part = excerpt.announce_and_return_part("这是重要内容");
    println!("返回的部分: {}", returned_part);
}
```

## 实用结构体示例

### 学生管理系统
```rust
#[derive(Debug, Clone)]
struct Student {
    id: u32,
    name: String,
    age: u16,
    grades: Vec<f64>,
}

impl Student {
    fn new(id: u32, name: String, age: u16) -> Self {
        Self {
            id,
            name,
            age,
            grades: Vec::new(),
        }
    }
    
    fn add_grade(&mut self, grade: f64) {
        if grade >= 0.0 && grade <= 100.0 {
            self.grades.push(grade);
        }
    }
    
    fn average_grade(&self) -> Option<f64> {
        if self.grades.is_empty() {
            None
        } else {
            Some(self.grades.iter().sum::<f64>() / self.grades.len() as f64)
        }
    }
    
    fn is_passing(&self) -> bool {
        self.average_grade().map_or(false, |avg| avg >= 60.0)
    }
    
    fn grade_summary(&self) -> String {
        match self.average_grade() {
            Some(avg) => {
                let status = if self.is_passing() { "及格" } else { "不及格" };
                format!("平均分: {:.2}, 状态: {}", avg, status)
            }
            None => "暂无成绩".to_string(),
        }
    }
}

#[derive(Debug)]
struct Classroom {
    name: String,
    students: Vec<Student>,
}

impl Classroom {
    fn new(name: String) -> Self {
        Self {
            name,
            students: Vec::new(),
        }
    }
    
    fn add_student(&mut self, student: Student) {
        self.students.push(student);
    }
    
    fn find_student(&self, id: u32) -> Option<&Student> {
        self.students.iter().find(|student| student.id == id)
    }
    
    fn find_student_mut(&mut self, id: u32) -> Option<&mut Student> {
        self.students.iter_mut().find(|student| student.id == id)
    }
    
    fn class_average(&self) -> Option<f64> {
        let averages: Vec<f64> = self.students
            .iter()
            .filter_map(|student| student.average_grade())
            .collect();
        
        if averages.is_empty() {
            None
        } else {
            Some(averages.iter().sum::<f64>() / averages.len() as f64)
        }
    }
    
    fn passing_students(&self) -> Vec<&Student> {
        self.students
            .iter()
            .filter(|student| student.is_passing())
            .collect()
    }
}

fn main() {
    let mut classroom = Classroom::new("数学班".to_string());
    
    // 创建学生
    let mut alice = Student::new(1, "Alice".to_string(), 20);
    alice.add_grade(85.0);
    alice.add_grade(92.0);
    alice.add_grade(78.0);
    
    let mut bob = Student::new(2, "Bob".to_string(), 19);
    bob.add_grade(65.0);
    bob.add_grade(70.0);
    bob.add_grade(68.0);
    
    let mut charlie = Student::new(3, "Charlie".to_string(), 21);
    charlie.add_grade(45.0);
    charlie.add_grade(52.0);
    charlie.add_grade(48.0);
    
    // 添加到班级
    classroom.add_student(alice);
    classroom.add_student(bob);
    classroom.add_student(charlie);
    
    // 显示班级信息
    println!("班级: {}", classroom.name);
    println!("学生数量: {}", classroom.students.len());
    
    for student in &classroom.students {
        println!("{}: {}", student.name, student.grade_summary());
    }
    
    if let Some(avg) = classroom.class_average() {
        println!("班级平均分: {:.2}", avg);
    }
    
    let passing = classroom.passing_students();
    println!("及格学生数: {}", passing.len());
    
    // 给特定学生添加成绩
    if let Some(student) = classroom.find_student_mut(2) {
        student.add_grade(75.0);
        println!("Bob 添加新成绩后: {}", student.grade_summary());
    }
}
```

### 图形系统
```rust
use std::f64::consts::PI;

#[derive(Debug, Clone, Copy)]
struct Point {
    x: f64,
    y: f64,
}

impl Point {
    fn new(x: f64, y: f64) -> Self {
        Self { x, y }
    }
    
    fn origin() -> Self {
        Self { x: 0.0, y: 0.0 }
    }
    
    fn distance_to(&self, other: &Point) -> f64 {
        ((self.x - other.x).powi(2) + (self.y - other.y).powi(2)).sqrt()
    }
    
    fn translate(&mut self, dx: f64, dy: f64) {
        self.x += dx;
        self.y += dy;
    }
}

#[derive(Debug)]
struct Circle {
    center: Point,
    radius: f64,
}

impl Circle {
    fn new(center: Point, radius: f64) -> Self {
        Self { center, radius }
    }
    
    fn area(&self) -> f64 {
        PI * self.radius * self.radius
    }
    
    fn circumference(&self) -> f64 {
        2.0 * PI * self.radius
    }
    
    fn contains_point(&self, point: &Point) -> bool {
        self.center.distance_to(point) <= self.radius
    }
    
    fn intersects(&self, other: &Circle) -> bool {
        let distance = self.center.distance_to(&other.center);
        distance <= (self.radius + other.radius)
    }
}

#[derive(Debug)]
struct Rectangle {
    top_left: Point,
    width: f64,
    height: f64,
}

impl Rectangle {
    fn new(top_left: Point, width: f64, height: f64) -> Self {
        Self {
            top_left,
            width,
            height,
        }
    }
    
    fn area(&self) -> f64 {
        self.width * self.height
    }
    
    fn perimeter(&self) -> f64 {
        2.0 * (self.width + self.height)
    }
    
    fn contains_point(&self, point: &Point) -> bool {
        point.x >= self.top_left.x
            && point.x <= self.top_left.x + self.width
            && point.y >= self.top_left.y
            && point.y <= self.top_left.y + self.height
    }
    
    fn bottom_right(&self) -> Point {
        Point::new(
            self.top_left.x + self.width,
            self.top_left.y + self.height,
        )
    }
}

fn main() {
    // 创建点
    let origin = Point::origin();
    let p1 = Point::new(3.0, 4.0);
    let p2 = Point::new(6.0, 8.0);
    
    println!("点1: {:?}", p1);
    println!("点2: {:?}", p2);
    println!("距离: {:.2}", p1.distance_to(&p2));
    
    // 创建圆
    let circle1 = Circle::new(origin, 5.0);
    let circle2 = Circle::new(Point::new(8.0, 0.0), 3.0);
    
    println!("圆1: {:?}", circle1);
    println!("面积: {:.2}", circle1.area());
    println!("周长: {:.2}", circle1.circumference());
    println!("包含点(3,4)吗？{}", circle1.contains_point(&p1));
    println!("与圆2相交吗？{}", circle1.intersects(&circle2));
    
    // 创建矩形
    let rect = Rectangle::new(Point::new(1.0, 1.0), 4.0, 3.0);
    
    println!("矩形: {:?}", rect);
    println!("面积: {:.2}", rect.area());
    println!("周长: {:.2}", rect.perimeter());
    println!("右下角: {:?}", rect.bottom_right());
    println!("包含点(3,2)吗？{}", rect.contains_point(&Point::new(3.0, 2.0)));
}
```

### 配置管理系统
```rust
use std::collections::HashMap;

#[derive(Debug, Clone)]
struct DatabaseConfig {
    host: String,
    port: u16,
    username: String,
    password: String,
    database: String,
}

impl DatabaseConfig {
    fn new(host: String, port: u16, username: String, password: String, database: String) -> Self {
        Self {
            host,
            port,
            username,
            password,
            database,
        }
    }
    
    fn connection_string(&self) -> String {
        format!("{}:{}@{}:{}/{}", 
                self.username, 
                self.password, 
                self.host, 
                self.port, 
                self.database)
    }
}

#[derive(Debug, Clone)]
struct ServerConfig {
    host: String,
    port: u16,
    max_connections: u32,
    timeout_seconds: u64,
}

impl ServerConfig {
    fn new(host: String, port: u16) -> Self {
        Self {
            host,
            port,
            max_connections: 100,
            timeout_seconds: 30,
        }
    }
    
    fn with_max_connections(mut self, max_connections: u32) -> Self {
        self.max_connections = max_connections;
        self
    }
    
    fn with_timeout(mut self, timeout_seconds: u64) -> Self {
        self.timeout_seconds = timeout_seconds;
        self
    }
    
    fn bind_address(&self) -> String {
        format!("{}:{}", self.host, self.port)
    }
}

#[derive(Debug)]
struct AppConfig {
    app_name: String,
    version: String,
    debug: bool,
    database: DatabaseConfig,
    server: ServerConfig,
    features: HashMap<String, bool>,
}

impl AppConfig {
    fn new(app_name: String, version: String) -> Self {
        Self {
            app_name,
            version,
            debug: false,
            database: DatabaseConfig::new(
                "localhost".to_string(),
                5432,
                "user".to_string(),
                "password".to_string(),
                "myapp".to_string(),
            ),
            server: ServerConfig::new("0.0.0.0".to_string(), 8080),
            features: HashMap::new(),
        }
    }
    
    fn with_debug(mut self, debug: bool) -> Self {
        self.debug = debug;
        self
    }
    
    fn with_database(mut self, database: DatabaseConfig) -> Self {
        self.database = database;
        self
    }
    
    fn with_server(mut self, server: ServerConfig) -> Self {
        self.server = server;
        self
    }
    
    fn enable_feature(&mut self, feature: String) {
        self.features.insert(feature, true);
    }
    
    fn disable_feature(&mut self, feature: String) {
        self.features.insert(feature, false);
    }
    
    fn is_feature_enabled(&self, feature: &str) -> bool {
        self.features.get(feature).copied().unwrap_or(false)
    }
    
    fn summary(&self) -> String {
        format!(
            "{} v{} - Debug: {}, Server: {}, DB: {}",
            self.app_name,
            self.version,
            self.debug,
            self.server.bind_address(),
            self.database.connection_string()
        )
    }
}

fn main() {
    // 创建数据库配置
    let db_config = DatabaseConfig::new(
        "db.example.com".to_string(),
        5432,
        "myuser".to_string(),
        "mypassword".to_string(),
        "production_db".to_string(),
    );
    
    // 创建服务器配置（使用构建器模式）
    let server_config = ServerConfig::new("127.0.0.1".to_string(), 3000)
        .with_max_connections(200)
        .with_timeout(60);
    
    // 创建应用配置
    let mut app_config = AppConfig::new("MyApp".to_string(), "1.0.0".to_string())
        .with_debug(true)
        .with_database(db_config)
        .with_server(server_config);
    
    // 启用功能
    app_config.enable_feature("logging".to_string());
    app_config.enable_feature("metrics".to_string());
    app_config.disable_feature("experimental".to_string());
    
    println!("应用配置:");
    println!("{}", app_config.summary());
    println!("详细配置: {:#?}", app_config);
    
    // 检查功能状态
    println!("日志功能启用: {}", app_config.is_feature_enabled("logging"));
    println!("实验功能启用: {}", app_config.is_feature_enabled("experimental"));
    println!("未知功能启用: {}", app_config.is_feature_enabled("unknown"));
}
```

## 结构体的 trait 实现

### 常用 derive 宏
```rust
// 自动实现常用 trait
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
struct Point {
    x: i32,
    y: i32,
}

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Temperature {
    celsius: f64,
}

impl Temperature {
    fn new(celsius: f64) -> Self {
        Self { celsius }
    }
    
    fn fahrenheit(&self) -> f64 {
        self.celsius * 9.0 / 5.0 + 32.0
    }
    
    fn kelvin(&self) -> f64 {
        self.celsius + 273.15
    }
}

fn main() {
    let p1 = Point { x: 1, y: 2 };
    let p2 = Point { x: 1, y: 2 };
    let p3 = p1.clone();  // Clone trait
    
    println!("p1: {:?}", p1);  // Debug trait
    println!("p1 == p2: {}", p1 == p2);  // PartialEq trait
    println!("p1 == p3: {}", p1 == p3);
    
    let temp1 = Temperature::new(25.0);
    let temp2 = Temperature::new(30.0);
    
    println!("温度1: {:?}", temp1);
    println!("华氏度: {:.1}°F", temp1.fahrenheit());
    println!("开尔文: {:.1}K", temp1.kelvin());
    println!("temp1 < temp2: {}", temp1 < temp2);  // PartialOrd trait
}
```

### 自定义 trait 实现
```rust
use std::fmt;

#[derive(Debug, Clone)]
struct Person {
    name: String,
    age: u32,
}

impl Person {
    fn new(name: String, age: u32) -> Self {
        Self { name, age }
    }
}

// 自定义 Display trait
impl fmt::Display for Person {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{} ({}岁)", self.name, self.age)
    }
}

// 自定义 PartialEq trait
impl PartialEq for Person {
    fn eq(&self, other: &Self) -> bool {
        self.name == other.name && self.age == other.age
    }
}

// 自定义 PartialOrd trait（按年龄排序）
impl PartialOrd for Person {
    fn partial_cmp(&self, other: &Self) -> Option<std::cmp::Ordering> {
        self.age.partial_cmp(&other.age)
    }
}

fn main() {
    let person1 = Person::new("Alice".to_string(), 30);
    let person2 = Person::new("Bob".to_string(), 25);
    let person3 = Person::new("Alice".to_string(), 30);
    
    println!("person1: {}", person1);  // Display trait
    println!("person2: {}", person2);
    
    println!("person1 == person3: {}", person1 == person3);  // PartialEq
    println!("person1 == person2: {}", person1 == person2);
    
    println!("person1 > person2: {}", person1 > person2);  // PartialOrd
    
    let mut people = vec![person1.clone(), person2.clone(), person3.clone()];
    people.sort_by(|a, b| a.partial_cmp(b).unwrap());
    
    println!("按年龄排序:");
    for person in people {
        println!("  {}", person);
    }
}
```

## 总结

### 结构体的核心概念
1. **数据组织** - 将相关数据组合成有意义的单元
2. **方法系统** - 为结构体定义行为和操作
3. **所有权管理** - 结构体字段的所有权和借用规则
4. **类型安全** - 编译时检查结构体的使用

### 最佳实践
1. **使用 derive 宏** - 自动实现常用 trait
2. **构建器模式** - 复杂结构体的创建
3. **关联函数** - 提供多种创建方式
4. **方法链** - 流畅的 API 设计

### 设计原则
```rust
// 好的结构体设计
#[derive(Debug, Clone)]
struct User {
    id: u64,           // 简单类型
    name: String,      // 拥有所有权
    email: String,     // 拥有所有权
    active: bool,      // Copy 类型
}

impl User {
    // 构造函数
    fn new(id: u64, name: String, email: String) -> Self {
        Self { id, name, email, active: true }
    }
    
    // 查询方法（不可变借用）
    fn is_active(&self) -> bool {
        self.active
    }
    
    // 修改方法（可变借用）
    fn deactivate(&mut self) {
        self.active = false;
    }
    
    // 转换方法（消费 self）
    fn into_name(self) -> String {
        self.name
    }
}
```

### 常用模式
- **构建器模式** - 复杂对象的创建
- **状态模式** - 使用结构体表示不同状态
- **组合模式** - 结构体包含其他结构体
- **适配器模式** - 结构体包装其他类型

## 下一节预告

下一节我们将学习 **Rust 枚举类** - 深入了解枚举的定义、模式匹配和实际应用！

---
*记住：结构体是 Rust 中组织数据和行为的主要方式，合理设计结构体能让代码更清晰、更安全！*