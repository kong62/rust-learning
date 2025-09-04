# Rust 教程 20：面向对象

## 面向对象概述

虽然 Rust 不是传统意义上的面向对象语言，但它提供了许多面向对象编程的特性：
- **封装** - 通过模块系统和可见性控制
- **继承** - 通过 trait 实现行为共享
- **多态** - 通过 trait 对象和泛型实现

Rust 的面向对象方法更加安全和高效，避免了传统 OOP 的一些问题，如继承层次过深、菱形继承等。

```rust
// Rust 中的"类"概念通过结构体和 trait 实现
struct Rectangle {
    width: f64,
    height: f64,
}

trait Shape {
    fn area(&self) -> f64;
    fn perimeter(&self) -> f64;
}

impl Shape for Rectangle {
    fn area(&self) -> f64 {
        self.width * self.height
    }
    
    fn perimeter(&self) -> f64 {
        2.0 * (self.width + self.height)
    }
}

fn main() {
    let rect = Rectangle { width: 10.0, height: 5.0 };
    println!("面积: {}", rect.area());
    println!("周长: {}", rect.perimeter());
}
```

## 封装 - 数据隐藏和访问控制

### 基础封装
```rust
// 公共接口和私有实现
pub struct BankAccount {
    account_number: String,    // 私有字段
    balance: f64,             // 私有字段
    is_active: bool,          // 私有字段
}

impl BankAccount {
    // 构造函数
    pub fn new(account_number: String, initial_balance: f64) -> Self {
        BankAccount {
            account_number,
            balance: initial_balance,
            is_active: true,
        }
    }
    
    // 公共方法 - 存款
    pub fn deposit(&mut self, amount: f64) -> Result<(), String> {
        if !self.is_active {
            return Err("账户已被冻结".to_string());
        }
        
        if amount <= 0.0 {
            return Err("存款金额必须大于0".to_string());
        }
        
        self.balance += amount;
        Ok(())
    }
    
    // 公共方法 - 取款
    pub fn withdraw(&mut self, amount: f64) -> Result<(), String> {
        if !self.is_active {
            return Err("账户已被冻结".to_string());
        }
        
        if amount <= 0.0 {
            return Err("取款金额必须大于0".to_string());
        }
        
        if amount > self.balance {
            return Err("余额不足".to_string());
        }
        
        self.balance -= amount;
        Ok(())
    }
    
    // 公共方法 - 查询余额
    pub fn get_balance(&self) -> f64 {
        self.balance
    }
    
    // 公共方法 - 获取账号
    pub fn get_account_number(&self) -> &str {
        &self.account_number
    }
    
    // 公共方法 - 冻结账户
    pub fn freeze(&mut self) {
        self.is_active = false;
    }
    
    // 公共方法 - 激活账户
    pub fn activate(&mut self) {
        self.is_active = true;
    }
    
    // 公共方法 - 检查账户状态
    pub fn is_active(&self) -> bool {
        self.is_active
    }
    
    // 私有方法 - 内部验证
    fn validate_transaction(&self, amount: f64) -> bool {
        amount > 0.0 && amount <= 10000.0  // 单次交易限额
    }
    
    // 私有方法 - 记录交易日志
    fn log_transaction(&self, transaction_type: &str, amount: f64) {
        println!("账户 {}: {} {:.2} 元", 
                 self.account_number, transaction_type, amount);
    }
}

fn encapsulation_demo() {
    println!("=== 封装演示 ===");
    
    let mut account = BankAccount::new("12345678".to_string(), 1000.0);
    
    println!("账户号: {}", account.get_account_number());
    println!("初始余额: {:.2}", account.get_balance());
    
    // 存款
    match account.deposit(500.0) {
        Ok(()) => println!("存款成功"),
        Err(e) => println!("存款失败: {}", e),
    }
    
    println!("存款后余额: {:.2}", account.get_balance());
    
    // 取款
    match account.withdraw(200.0) {
        Ok(()) => println!("取款成功"),
        Err(e) => println!("取款失败: {}", e),
    }
    
    println!("取款后余额: {:.2}", account.get_balance());
    
    // 冻结账户
    account.freeze();
    println!("账户状态: {}", if account.is_active() { "活跃" } else { "冻结" });
    
    // 尝试在冻结状态下操作
    match account.deposit(100.0) {
        Ok(()) => println!("存款成功"),
        Err(e) => println!("存款失败: {}", e),
    }
}

fn main() {
    encapsulation_demo();
}
```

### 高级封装模式
```rust
use std::collections::HashMap;

// 使用 newtype 模式进行强类型封装
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct UserId(u64);

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct Email(String);

#[derive(Debug, Clone)]
pub struct UserName(String);

impl UserId {
    pub fn new(id: u64) -> Self {
        UserId(id)
    }
    
    pub fn value(&self) -> u64 {
        self.0
    }
}

impl Email {
    pub fn new(email: String) -> Result<Self, String> {
        if email.contains('@') && email.contains('.') {
            Ok(Email(email))
        } else {
            Err("无效的邮箱格式".to_string())
        }
    }
    
    pub fn value(&self) -> &str {
        &self.0
    }
}

impl UserName {
    pub fn new(name: String) -> Result<Self, String> {
        if name.len() >= 2 && name.len() <= 50 {
            Ok(UserName(name))
        } else {
            Err("用户名长度必须在2-50字符之间".to_string())
        }
    }
    
    pub fn value(&self) -> &str {
        &self.0
    }
}

// 用户管理系统
pub struct UserManager {
    users: HashMap<UserId, User>,
    email_index: HashMap<Email, UserId>,
    next_id: u64,
}

#[derive(Debug, Clone)]
pub struct User {
    id: UserId,
    name: UserName,
    email: Email,
    is_active: bool,
}

impl UserManager {
    pub fn new() -> Self {
        UserManager {
            users: HashMap::new(),
            email_index: HashMap::new(),
            next_id: 1,
        }
    }
    
    pub fn create_user(&mut self, name: String, email: String) -> Result<UserId, String> {
        let email = Email::new(email)?;
        let name = UserName::new(name)?;
        
        // 检查邮箱是否已存在
        if self.email_index.contains_key(&email) {
            return Err("邮箱已被使用".to_string());
        }
        
        let user_id = UserId::new(self.next_id);
        self.next_id += 1;
        
        let user = User {
            id: user_id.clone(),
            name,
            email: email.clone(),
            is_active: true,
        };
        
        self.users.insert(user_id.clone(), user);
        self.email_index.insert(email, user_id.clone());
        
        Ok(user_id)
    }
    
    pub fn get_user(&self, user_id: &UserId) -> Option<&User> {
        self.users.get(user_id)
    }
    
    pub fn get_user_by_email(&self, email: &Email) -> Option<&User> {
        self.email_index.get(email)
            .and_then(|id| self.users.get(id))
    }
    
    pub fn update_user_name(&mut self, user_id: &UserId, new_name: String) -> Result<(), String> {
        let new_name = UserName::new(new_name)?;
        
        if let Some(user) = self.users.get_mut(user_id) {
            user.name = new_name;
            Ok(())
        } else {
            Err("用户不存在".to_string())
        }
    }
    
    pub fn deactivate_user(&mut self, user_id: &UserId) -> Result<(), String> {
        if let Some(user) = self.users.get_mut(user_id) {
            user.is_active = false;
            Ok(())
        } else {
            Err("用户不存在".to_string())
        }
    }
    
    pub fn list_active_users(&self) -> Vec<&User> {
        self.users.values()
            .filter(|user| user.is_active)
            .collect()
    }
}

fn advanced_encapsulation_demo() {
    println!("\n=== 高级封装演示 ===");
    
    let mut user_manager = UserManager::new();
    
    // 创建用户
    match user_manager.create_user("Alice".to_string(), "alice@example.com".to_string()) {
        Ok(user_id) => {
            println!("创建用户成功: {:?}", user_id);
            
            if let Some(user) = user_manager.get_user(&user_id) {
                println!("用户信息: {:?}", user);
            }
        }
        Err(e) => println!("创建用户失败: {}", e),
    }
    
    // 尝试创建重复邮箱的用户
    match user_manager.create_user("Bob".to_string(), "alice@example.com".to_string()) {
        Ok(user_id) => println!("创建用户成功: {:?}", user_id),
        Err(e) => println!("创建用户失败: {}", e),
    }
    
    // 创建另一个用户
    let bob_id = user_manager.create_user("Bob".to_string(), "bob@example.com".to_string()).unwrap();
    
    // 通过邮箱查找用户
    let email = Email::new("alice@example.com".to_string()).unwrap();
    if let Some(user) = user_manager.get_user_by_email(&email) {
        println!("通过邮箱找到用户: {:?}", user);
    }
    
    // 列出活跃用户
    println!("活跃用户:");
    for user in user_manager.list_active_users() {
        println!("  {}: {}", user.name.value(), user.email.value());
    }
    
    // 停用用户
    user_manager.deactivate_user(&bob_id).unwrap();
    
    println!("停用 Bob 后的活跃用户:");
    for user in user_manager.list_active_users() {
        println!("  {}: {}", user.name.value(), user.email.value());
    }
}

fn main() {
    encapsulation_demo();
    advanced_encapsulation_demo();
}
```

## 继承 - 通过 Trait 实现行为共享

### 基础 Trait 继承
```rust
// 基础 trait
trait Animal {
    fn name(&self) -> &str;
    fn make_sound(&self) -> &str;
    
    // 默认实现
    fn introduce(&self) {
        println!("我是 {}，我会 {}", self.name(), self.make_sound());
    }
}

// 扩展 trait
trait Mammal: Animal {
    fn fur_color(&self) -> &str;
    fn give_birth(&self) -> u32;
    
    fn mammal_info(&self) {
        println!("{} 是哺乳动物，毛色是 {}，一胎生 {} 只", 
                 self.name(), self.fur_color(), self.give_birth());
    }
}

trait Bird: Animal {
    fn wing_span(&self) -> f64;
    fn can_fly(&self) -> bool;
    
    fn bird_info(&self) {
        let flight_ability = if self.can_fly() { "会飞" } else { "不会飞" };
        println!("{} 是鸟类，翼展 {:.1}cm，{}", 
                 self.name(), self.wing_span(), flight_ability);
    }
}

// 具体实现
struct Dog {
    name: String,
    breed: String,
}

struct Cat {
    name: String,
    color: String,
}

struct Eagle {
    name: String,
    species: String,
}

struct Penguin {
    name: String,
    colony: String,
}

impl Animal for Dog {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn make_sound(&self) -> &str {
        "汪汪叫"
    }
}

impl Mammal for Dog {
    fn fur_color(&self) -> &str {
        &self.breed
    }
    
    fn give_birth(&self) -> u32 {
        4
    }
}

impl Animal for Cat {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn make_sound(&self) -> &str {
        "喵喵叫"
    }
}

impl Mammal for Cat {
    fn fur_color(&self) -> &str {
        &self.color
    }
    
    fn give_birth(&self) -> u32 {
        3
    }
}

impl Animal for Eagle {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn make_sound(&self) -> &str {
        "啸叫"
    }
}

impl Bird for Eagle {
    fn wing_span(&self) -> f64 {
        200.0
    }
    
    fn can_fly(&self) -> bool {
        true
    }
}

impl Animal for Penguin {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn make_sound(&self) -> &str {
        "嘎嘎叫"
    }
}

impl Bird for Penguin {
    fn wing_span(&self) -> f64 {
        60.0
    }
    
    fn can_fly(&self) -> bool {
        false
    }
}

fn trait_inheritance_demo() {
    println!("=== Trait 继承演示 ===");
    
    let dog = Dog {
        name: "旺财".to_string(),
        breed: "金毛".to_string(),
    };
    
    let cat = Cat {
        name: "咪咪".to_string(),
        color: "橘色".to_string(),
    };
    
    let eagle = Eagle {
        name: "雄鹰".to_string(),
        species: "金雕".to_string(),
    };
    
    let penguin = Penguin {
        name: "企鹅".to_string(),
        colony: "南极".to_string(),
    };
    
    // 使用基础 trait 方法
    dog.introduce();
    cat.introduce();
    eagle.introduce();
    penguin.introduce();
    
    println!();
    
    // 使用扩展 trait 方法
    dog.mammal_info();
    cat.mammal_info();
    
    eagle.bird_info();
    penguin.bird_info();
}

fn main() {
    trait_inheritance_demo();
}
```

### 组合优于继承
```rust
// 使用组合而不是继承来实现复杂行为
trait Drawable {
    fn draw(&self);
}

trait Movable {
    fn move_to(&mut self, x: f64, y: f64);
    fn get_position(&self) -> (f64, f64);
}

trait Resizable {
    fn resize(&mut self, scale: f64);
    fn get_size(&self) -> (f64, f64);
}

// 基础组件
#[derive(Debug, Clone)]
struct Position {
    x: f64,
    y: f64,
}

#[derive(Debug, Clone)]
struct Size {
    width: f64,
    height: f64,
}

#[derive(Debug, Clone)]
struct Color {
    r: u8,
    g: u8,
    b: u8,
}

// 图形对象 - 使用组合
#[derive(Debug, Clone)]
struct Rectangle {
    position: Position,
    size: Size,
    color: Color,
}

#[derive(Debug, Clone)]
struct Circle {
    position: Position,
    radius: f64,
    color: Color,
}

#[derive(Debug, Clone)]
struct Text {
    position: Position,
    content: String,
    font_size: f64,
    color: Color,
}

impl Rectangle {
    fn new(x: f64, y: f64, width: f64, height: f64, color: Color) -> Self {
        Rectangle {
            position: Position { x, y },
            size: Size { width, height },
            color,
        }
    }
}

impl Circle {
    fn new(x: f64, y: f64, radius: f64, color: Color) -> Self {
        Circle {
            position: Position { x, y },
            radius,
            color,
        }
    }
}

impl Text {
    fn new(x: f64, y: f64, content: String, font_size: f64, color: Color) -> Self {
        Text {
            position: Position { x, y },
            content,
            font_size,
            color,
        }
    }
}

// 为每个图形实现 trait
impl Drawable for Rectangle {
    fn draw(&self) {
        println!("绘制矩形: 位置({:.1}, {:.1}), 大小({:.1}x{:.1}), 颜色RGB({}, {}, {})",
                 self.position.x, self.position.y,
                 self.size.width, self.size.height,
                 self.color.r, self.color.g, self.color.b);
    }
}

impl Movable for Rectangle {
    fn move_to(&mut self, x: f64, y: f64) {
        self.position.x = x;
        self.position.y = y;
    }
    
    fn get_position(&self) -> (f64, f64) {
        (self.position.x, self.position.y)
    }
}

impl Resizable for Rectangle {
    fn resize(&mut self, scale: f64) {
        self.size.width *= scale;
        self.size.height *= scale;
    }
    
    fn get_size(&self) -> (f64, f64) {
        (self.size.width, self.size.height)
    }
}

impl Drawable for Circle {
    fn draw(&self) {
        println!("绘制圆形: 位置({:.1}, {:.1}), 半径{:.1}, 颜色RGB({}, {}, {})",
                 self.position.x, self.position.y, self.radius,
                 self.color.r, self.color.g, self.color.b);
    }
}

impl Movable for Circle {
    fn move_to(&mut self, x: f64, y: f64) {
        self.position.x = x;
        self.position.y = y;
    }
    
    fn get_position(&self) -> (f64, f64) {
        (self.position.x, self.position.y)
    }
}

impl Resizable for Circle {
    fn resize(&mut self, scale: f64) {
        self.radius *= scale;
    }
    
    fn get_size(&self) -> (f64, f64) {
        (self.radius * 2.0, self.radius * 2.0)
    }
}

impl Drawable for Text {
    fn draw(&self) {
        println!("绘制文本: '{}' 位置({:.1}, {:.1}), 字号{:.1}, 颜色RGB({}, {}, {})",
                 self.content, self.position.x, self.position.y, self.font_size,
                 self.color.r, self.color.g, self.color.b);
    }
}

impl Movable for Text {
    fn move_to(&mut self, x: f64, y: f64) {
        self.position.x = x;
        self.position.y = y;
    }
    
    fn get_position(&self) -> (f64, f64) {
        (self.position.x, self.position.y)
    }
}

// 画布 - 管理多个图形对象
struct Canvas {
    objects: Vec<Box<dyn Drawable + Movable>>,
}

impl Canvas {
    fn new() -> Self {
        Canvas {
            objects: Vec::new(),
        }
    }
    
    fn add_object(&mut self, object: Box<dyn Drawable + Movable>) {
        self.objects.push(object);
    }
    
    fn draw_all(&self) {
        println!("绘制画布上的所有对象:");
        for (i, object) in self.objects.iter().enumerate() {
            print!("  {}. ", i + 1);
            object.draw();
        }
    }
    
    fn move_all(&mut self, dx: f64, dy: f64) {
        for object in &mut self.objects {
            let (x, y) = object.get_position();
            object.move_to(x + dx, y + dy);
        }
    }
}

fn composition_demo() {
    println!("\n=== 组合模式演示 ===");
    
    let red = Color { r: 255, g: 0, b: 0 };
    let blue = Color { r: 0, g: 0, b: 255 };
    let green = Color { r: 0, g: 255, b: 0 };
    
    let mut canvas = Canvas::new();
    
    // 添加不同类型的图形对象
    canvas.add_object(Box::new(Rectangle::new(10.0, 20.0, 50.0, 30.0, red.clone())));
    canvas.add_object(Box::new(Circle::new(100.0, 50.0, 25.0, blue.clone())));
    canvas.add_object(Box::new(Text::new(200.0, 100.0, "Hello Rust!".to_string(), 16.0, green.clone())));
    
    // 绘制所有对象
    canvas.draw_all();
    
    // 移动所有对象
    println!("\n移动所有对象 (10, 15):");
    canvas.move_all(10.0, 15.0);
    canvas.draw_all();
}

fn main() {
    trait_inheritance_demo();
    composition_demo();
}
```

## 多态 - Trait 对象和泛型

### Trait 对象实现动态多态
```rust
// 定义通用行为
trait Processor {
    fn process(&self, data: &str) -> String;
    fn name(&self) -> &str;
}

// 不同的处理器实现
struct UpperCaseProcessor;
struct LowerCaseProcessor;
struct ReverseProcessor;
struct Base64Processor;

impl Processor for UpperCaseProcessor {
    fn process(&self, data: &str) -> String {
        data.to_uppercase()
    }
    
    fn name(&self) -> &str {
        "大写转换器"
    }
}

impl Processor for LowerCaseProcessor {
    fn process(&self, data: &str) -> String {
        data.to_lowercase()
    }
    
    fn name(&self) -> &str {
        "小写转换器"
    }
}

impl Processor for ReverseProcessor {
    fn process(&self, data: &str) -> String {
        data.chars().rev().collect()
    }
    
    fn name(&self) -> &str {
        "反转处理器"
    }
}

impl Processor for Base64Processor {
    fn process(&self, data: &str) -> String {
        // 简单的 Base64 编码模拟
        format!("base64({})", data)
    }
    
    fn name(&self) -> &str {
        "Base64编码器"
    }
}

// 处理管道 - 使用 trait 对象实现多态
struct ProcessingPipeline {
    processors: Vec<Box<dyn Processor>>,
}

impl ProcessingPipeline {
    fn new() -> Self {
        ProcessingPipeline {
            processors: Vec::new(),
        }
    }
    
    fn add_processor(&mut self, processor: Box<dyn Processor>) {
        self.processors.push(processor);
    }
    
    fn process(&self, input: &str) -> String {
        let mut result = input.to_string();
        
        println!("开始处理: '{}'", input);
        
        for (i, processor) in self.processors.iter().enumerate() {
            let old_result = result.clone();
            result = processor.process(&result);
            println!("  步骤 {}: {} -> '{}'", 
                     i + 1, processor.name(), result);
        }
        
        println!("最终结果: '{}'", result);
        result
    }
    
    fn list_processors(&self) {
        println!("处理管道包含 {} 个处理器:", self.processors.len());
        for (i, processor) in self.processors.iter().enumerate() {
            println!("  {}. {}", i + 1, processor.name());
        }
    }
}

fn trait_object_demo() {
    println!("=== Trait 对象多态演示 ===");
    
    let mut pipeline = ProcessingPipeline::new();
    
    // 添加不同类型的处理器
    pipeline.add_processor(Box::new(LowerCaseProcessor));
    pipeline.add_processor(Box::new(ReverseProcessor));
    pipeline.add_processor(Box::new(UpperCaseProcessor));
    pipeline.add_processor(Box::new(Base64Processor));
    
    pipeline.list_processors();
    println!();
    
    // 处理数据
    let input = "Hello Rust World";
    pipeline.process(input);
}

fn main() {
    trait_object_demo();
}
```

### 泛型实现静态多态
```rust
use std::fmt::Debug;

// 泛型 trait
trait Calculator<T> {
    fn add(&self, a: T, b: T) -> T;
    fn subtract(&self, a: T, b: T) -> T;
    fn multiply(&self, a: T, b: T) -> T;
    fn divide(&self, a: T, b: T) -> Option<T>;
}

// 整数计算器
struct IntegerCalculator;

impl Calculator<i32> for IntegerCalculator {
    fn add(&self, a: i32, b: i32) -> i32 {
        a + b
    }
    
    fn subtract(&self, a: i32, b: i32) -> i32 {
        a - b
    }
    
    fn multiply(&self, a: i32, b: i32) -> i32 {
        a * b
    }
    
    fn divide(&self, a: i32, b: i32) -> Option<i32> {
        if b != 0 {
            Some(a / b)
        } else {
            None
        }
    }
}

// 浮点数计算器
struct FloatCalculator;

impl Calculator<f64> for FloatCalculator {
    fn add(&self, a: f64, b: f64) -> f64 {
        a + b
    }
    
    fn subtract(&self, a: f64, b: f64) -> f64 {
        a - b
    }
    
    fn multiply(&self, a: f64, b: f64) -> f64 {
        a * b
    }
    
    fn divide(&self, a: f64, b: f64) -> Option<f64> {
        if b != 0.0 {
            Some(a / b)
        } else {
            None
        }
    }
}

// 泛型函数 - 静态多态
fn perform_calculations<T, C>(calculator: &C, a: T, b: T) 
where
    T: Copy + Debug,
    C: Calculator<T>,
{
    println!("使用 {:?} 和 {:?} 进行计算:", a, b);
    
    let add_result = calculator.add(a, b);
    println!("  加法: {:?} + {:?} = {:?}", a, b, add_result);
    
    let sub_result = calculator.subtract(a, b);
    println!("  减法: {:?} - {:?} = {:?}", a, b, sub_result);
    
    let mul_result = calculator.multiply(a, b);
    println!("  乘法: {:?} * {:?} = {:?}", a, b, mul_result);
    
    match calculator.divide(a, b) {
        Some(div_result) => println!("  除法: {:?} / {:?} = {:?}", a, b, div_result),
        None => println!("  除法: {:?} / {:?} = 错误 (除零)", a, b),
    }
}

// 高级泛型示例 - 容器操作
trait Container<T> {
    fn add(&mut self, item: T);
    fn remove(&mut self) -> Option<T>;
    fn size(&self) -> usize;
    fn is_empty(&self) -> bool;
}

// 栈实现
struct Stack<T> {
    items: Vec<T>,
}

impl<T> Stack<T> {
    fn new() -> Self {
        Stack {
            items: Vec::new(),
        }
    }
}

impl<T> Container<T> for Stack<T> {
    fn add(&mut self, item: T) {
        self.items.push(item);
    }
    
    fn remove(&mut self) -> Option<T> {
        self.items.pop()
    }
    
    fn size(&self) -> usize {
        self.items.len()
    }
    
    fn is_empty(&self) -> bool {
        self.items.is_empty()
    }
}

// 队列实现
use std::collections::VecDeque;

struct Queue<T> {
    items: VecDeque<T>,
}

impl<T> Queue<T> {
    fn new() -> Self {
        Queue {
            items: VecDeque::new(),
        }
    }
}

impl<T> Container<T> for Queue<T> {
    fn add(&mut self, item: T) {
        self.items.push_back(item);
    }
    
    fn remove(&mut self) -> Option<T> {
        self.items.pop_front()
    }
    
    fn size(&self) -> usize {
        self.items.len()
    }
    
    fn is_empty(&self) -> bool {
        self.items.is_empty()
    }
}

// 泛型函数操作容器
fn test_container<T, C>(container: &mut C, items: Vec<T>)
where
    T: Debug + Clone,
    C: Container<T>,
{
    println!("测试容器操作:");
    
    // 添加元素
    for item in items {
        container.add(item.clone());
        println!("  添加: {:?}, 大小: {}", item, container.size());
    }
    
    // 移除元素
    while !container.is_empty() {
        if let Some(item) = container.remove() {
            println!("  移除: {:?}, 剩余: {}", item, container.size());
        }
    }
}

fn generic_polymorphism_demo() {
    println!("\n=== 泛型多态演示 ===");
    
    // 测试不同类型的计算器
    let int_calc = IntegerCalculator;
    let float_calc = FloatCalculator;
    
    println!("整数计算:");
    perform_calculations(&int_calc, 10, 3);
    
    println!("\n浮点数计算:");
    perform_calculations(&float_calc, 10.5, 3.2);
    
    // 测试不同类型的容器
    println!("\n栈容器测试:");
    let mut stack = Stack::new();
    test_container(&mut stack, vec![1, 2, 3, 4, 5]);
    
    println!("\n队列容器测试:");
    let mut queue = Queue::new();
    test_container(&mut queue, vec!["a", "b", "c", "d"]);
}

fn main() {
    trait_object_demo();
    generic_polymorphism_demo();
}
```

## 设计模式实现

### 策略模式
```rust
// 策略模式 - 算法族的封装
trait SortStrategy<T> {
    fn sort(&self, data: &mut [T])
    where
        T: Ord + Clone;
    
    fn name(&self) -> &str;
}

struct BubbleSort;
struct QuickSort;
struct MergeSort;

impl<T> SortStrategy<T> for BubbleSort {
    fn sort(&self, data: &mut [T])
    where
        T: Ord + Clone,
    {
        let len = data.len();
        for i in 0..len {
            for j in 0..len - 1 - i {
                if data[j] > data[j + 1] {
                    data.swap(j, j + 1);
                }
            }
        }
    }
    
    fn name(&self) -> &str {
        "冒泡排序"
    }
}

impl<T> SortStrategy<T> for QuickSort {
    fn sort(&self, data: &mut [T])
    where
        T: Ord + Clone,
    {
        if data.len() <= 1 {
            return;
        }
        
        let pivot_index = partition(data);
        let (left, right) = data.split_at_mut(pivot_index);
        
        self.sort(left);
        if right.len() > 1 {
            self.sort(&mut right[1..]);
        }
    }
    
    fn name(&self) -> &str {
        "快速排序"
    }
}

fn partition<T: Ord>(data: &mut [T]) -> usize {
    let len = data.len();
    let pivot_index = len / 2;
    data.swap(pivot_index, len - 1);
    
    let mut store_index = 0;
    for i in 0..len - 1 {
        if data[i] <= data[len - 1] {
            data.swap(i, store_index);
            store_index += 1;
        }
    }
    
    data.swap(store_index, len - 1);
    store_index
}

impl<T> SortStrategy<T> for MergeSort {
    fn sort(&self, data: &mut [T])
    where
        T: Ord + Clone,
    {
        if data.len() <= 1 {
            return;
        }
        
        let mid = data.len() / 2;
        let mut left = data[..mid].to_vec();
        let mut right = data[mid..].to_vec();
        
        self.sort(&mut left);
        self.sort(&mut right);
        
        merge(data, &left, &right);
    }
    
    fn name(&self) -> &str {
        "归并排序"
    }
}

fn merge<T: Ord + Clone>(result: &mut [T], left: &[T], right: &[T]) {
    let mut i = 0;
    let mut j = 0;
    let mut k = 0;
    
    while i < left.len() && j < right.len() {
        if left[i] <= right[j] {
            result[k] = left[i].clone();
            i += 1;
        } else {
            result[k] = right[j].clone();
            j += 1;
        }
        k += 1;
    }
    
    while i < left.len() {
        result[k] = left[i].clone();
        i += 1;
        k += 1;
    }
    
    while j < right.len() {
        result[k] = right[j].clone();
        j += 1;
        k += 1;
    }
}

// 排序上下文
struct Sorter<T> {
    strategy: Box<dyn SortStrategy<T>>,
}

impl<T> Sorter<T>
where
    T: Ord + Clone,
{
    fn new(strategy: Box<dyn SortStrategy<T>>) -> Self {
        Sorter { strategy }
    }
    
    fn set_strategy(&mut self, strategy: Box<dyn SortStrategy<T>>) {
        self.strategy = strategy;
    }
    
    fn sort(&self, data: &mut [T]) {
        println!("使用 {} 进行排序", self.strategy.name());
        self.strategy.sort(data);
    }
}

fn strategy_pattern_demo() {
    println!("=== 策略模式演示 ===");
    
    let mut data1 = vec![64, 34, 25, 12, 22, 11, 90];
    let mut data2 = data1.clone();
    let mut data3 = data1.clone();
    
    println!("原始数据: {:?}", data1);
    
    // 使用不同的排序策略
    let mut sorter = Sorter::new(Box::new(BubbleSort));
    sorter.sort(&mut data1);
    println!("冒泡排序结果: {:?}", data1);
    
    sorter.set_strategy(Box::new(QuickSort));
    sorter.sort(&mut data2);
    println!("快速排序结果: {:?}", data2);
    
    sorter.set_strategy(Box::new(MergeSort));
    sorter.sort(&mut data3);
    println!("归并排序结果: {:?}", data3);
}

fn main() {
    strategy_pattern_demo();
}
```

### 观察者模式
```rust
use std::collections::HashMap;

// 观察者 trait
trait Observer {
    fn update(&mut self, event: &Event);
    fn id(&self) -> u32;
}

// 事件类型
#[derive(Debug, Clone)]
enum Event {
    UserLogin { user_id: u32, timestamp: u64 },
    UserLogout { user_id: u32, timestamp: u64 },
    OrderCreated { order_id: u32, user_id: u32, amount: f64 },
    PaymentProcessed { order_id: u32, amount: f64, success: bool },
}

// 主题 trait
trait Subject {
    fn attach(&mut self, observer: Box<dyn Observer>);
    fn detach(&mut self, observer_id: u32);
    fn notify(&mut self, event: Event);
}

// 事件管理器
struct EventManager {
    observers: HashMap<u32, Box<dyn Observer>>,
    next_id: u32,
}

impl EventManager {
    fn new() -> Self {
        EventManager {
            observers: HashMap::new(),
            next_id: 1,
        }
    }
}

impl Subject for EventManager {
    fn attach(&mut self, observer: Box<dyn Observer>) {
        let id = observer.id();
        self.observers.insert(id, observer);
        println!("观察者 {} 已注册", id);
    }
    
    fn detach(&mut self, observer_id: u32) {
        if self.observers.remove(&observer_id).is_some() {
            println!("观察者 {} 已移除", observer_id);
        }
    }
    
    fn notify(&mut self, event: Event) {
        println!("通知事件: {:?}", event);
        for observer in self.observers.values_mut() {
            observer.update(&event);
        }
    }
}

// 具体观察者实现
struct Logger {
    id: u32,
    log_file: String,
}

impl Logger {
    fn new(id: u32, log_file: String) -> Self {
        Logger { id, log_file }
    }
}

impl Observer for Logger {
    fn update(&mut self, event: &Event) {
        match event {
            Event::UserLogin { user_id, timestamp } => {
                println!("  [日志] 用户 {} 在 {} 登录", user_id, timestamp);
            }
            Event::UserLogout { user_id, timestamp } => {
                println!("  [日志] 用户 {} 在 {} 登出", user_id, timestamp);
            }
            Event::OrderCreated { order_id, user_id, amount } => {
                println!("  [日志] 用户 {} 创建订单 {}，金额 {:.2}", user_id, order_id, amount);
            }
            Event::PaymentProcessed { order_id, amount, success } => {
                let status = if *success { "成功" } else { "失败" };
                println!("  [日志] 订单 {} 支付 {:.2} 元，状态: {}", order_id, amount, status);
            }
        }
    }
    
    fn id(&self) -> u32 {
        self.id
    }
}

struct EmailNotifier {
    id: u32,
    email_service: String,
}

impl EmailNotifier {
    fn new(id: u32, email_service: String) -> Self {
        EmailNotifier { id, email_service }
    }
}

impl Observer for EmailNotifier {
    fn update(&mut self, event: &Event) {
        match event {
            Event::OrderCreated { order_id, user_id, amount } => {
                println!("  [邮件] 发送订单确认邮件给用户 {}，订单 {}，金额 {:.2}", 
                         user_id, order_id, amount);
            }
            Event::PaymentProcessed { order_id, amount, success } => {
                if *success {
                    println!("  [邮件] 发送支付成功邮件，订单 {}，金额 {:.2}", order_id, amount);
                } else {
                    println!("  [邮件] 发送支付失败邮件，订单 {}", order_id);
                }
            }
            _ => {} // 其他事件不发送邮件
        }
    }
    
    fn id(&self) -> u32 {
        self.id
    }
}

struct Analytics {
    id: u32,
    user_sessions: HashMap<u32, u64>,
    order_count: u32,
    total_revenue: f64,
}

impl Analytics {
    fn new(id: u32) -> Self {
        Analytics {
            id,
            user_sessions: HashMap::new(),
            order_count: 0,
            total_revenue: 0.0,
        }
    }
    
    fn print_stats(&self) {
        println!("  [统计] 活跃用户: {}, 订单数: {}, 总收入: {:.2}", 
                 self.user_sessions.len(), self.order_count, self.total_revenue);
    }
}

impl Observer for Analytics {
    fn update(&mut self, event: &Event) {
        match event {
            Event::UserLogin { user_id, timestamp } => {
                self.user_sessions.insert(*user_id, *timestamp);
                println!("  [统计] 用户 {} 开始会话", user_id);
            }
            Event::UserLogout { user_id, .. } => {
                self.user_sessions.remove(user_id);
                println!("  [统计] 用户 {} 结束会话", user_id);
            }
            Event::OrderCreated { amount, .. } => {
                self.order_count += 1;
                self.total_revenue += amount;
                println!("  [统计] 新订单，当前统计:");
                self.print_stats();
            }
            Event::PaymentProcessed { amount, success, .. } => {
                if !success {
                    self.total_revenue -= amount; // 支付失败，减去收入
                    println!("  [统计] 支付失败，调整收入:");
                    self.print_stats();
                }
            }
        }
    }
    
    fn id(&self) -> u32 {
        self.id
    }
}

fn observer_pattern_demo() {
    println!("=== 观察者模式演示 ===");
    
    let mut event_manager = EventManager::new();
    
    // 注册观察者
    event_manager.attach(Box::new(Logger::new(1, "app.log".to_string())));
    event_manager.attach(Box::new(EmailNotifier::new(2, "smtp.example.com".to_string())));
    event_manager.attach(Box::new(Analytics::new(3)));
    
    // 模拟事件
    println!("\n模拟用户活动:");
    
    event_manager.notify(Event::UserLogin { 
        user_id: 101, 
        timestamp: 1640995200 
    });
    
    event_manager.notify(Event::OrderCreated { 
        order_id: 1001, 
        user_id: 101, 
        amount: 99.99 
    });
    
    event_manager.notify(Event::PaymentProcessed { 
        order_id: 1001, 
        amount: 99.99, 
        success: true 
    });
    
    event_manager.notify(Event::UserLogin { 
        user_id: 102, 
        timestamp: 1640995300 
    });
    
    event_manager.notify(Event::OrderCreated { 
        order_id: 1002, 
        user_id: 102, 
        amount: 149.99 
    });
    
    event_manager.notify(Event::PaymentProcessed { 
        order_id: 1002, 
        amount: 149.99, 
        success: false 
    });
    
    event_manager.notify(Event::UserLogout { 
        user_id: 101, 
        timestamp: 1640995400 
    });
    
    // 移除观察者
    println!("\n移除邮件通知观察者:");
    event_manager.detach(2);
    
    event_manager.notify(Event::OrderCreated { 
        order_id: 1003, 
        user_id: 102, 
        amount: 79.99 
    });
}

fn main() {
    observer_pattern_demo();
}
```

## 实际应用示例

### 插件系统
```rust
use std::collections::HashMap;
use std::any::Any;

// 插件接口
trait Plugin: Any {
    fn name(&self) -> &str;
    fn version(&self) -> &str;
    fn execute(&mut self, input: &str) -> Result<String, String>;
    fn configure(&mut self, config: HashMap<String, String>) -> Result<(), String>;
    
    // 用于类型转换
    fn as_any(&self) -> &dyn Any;
    fn as_any_mut(&mut self) -> &mut dyn Any;
}

// 插件管理器
struct PluginManager {
    plugins: HashMap<String, Box<dyn Plugin>>,
}

impl PluginManager {
    fn new() -> Self {
        PluginManager {
            plugins: HashMap::new(),
        }
    }
    
    fn register_plugin(&mut self, plugin: Box<dyn Plugin>) -> Result<(), String> {
        let name = plugin.name().to_string();
        
        if self.plugins.contains_key(&name) {
            return Err(format!("插件 '{}' 已存在", name));
        }
        
        println!("注册插件: {} v{}", plugin.name(), plugin.version());
        self.plugins.insert(name, plugin);
        Ok(())
    }
    
    fn unregister_plugin(&mut self, name: &str) -> Result<(), String> {
        if self.plugins.remove(name).is_some() {
            println!("卸载插件: {}", name);
            Ok(())
        } else {
            Err(format!("插件 '{}' 不存在", name))
        }
    }
    
    fn execute_plugin(&mut self, name: &str, input: &str) -> Result<String, String> {
        if let Some(plugin) = self.plugins.get_mut(name) {
            plugin.execute(input)
        } else {
            Err(format!("插件 '{}' 不存在", name))
        }
    }
    
    fn configure_plugin(&mut self, name: &str, config: HashMap<String, String>) -> Result<(), String> {
        if let Some(plugin) = self.plugins.get_mut(name) {
            plugin.configure(config)
        } else {
            Err(format!("插件 '{}' 不存在", name))
        }
    }
    
    fn list_plugins(&self) {
        println!("已注册的插件:");
        for plugin in self.plugins.values() {
            println!("  {} v{}", plugin.name(), plugin.version());
        }
    }
    
    fn get_plugin<T: 'static>(&self, name: &str) -> Option<&T> {
        self.plugins.get(name)?
            .as_any()
            .downcast_ref::<T>()
    }
    
    fn get_plugin_mut<T: 'static>(&mut self, name: &str) -> Option<&mut T> {
        self.plugins.get_mut(name)?
            .as_any_mut()
            .downcast_mut::<T>()
    }
}

// 具体插件实现
struct TextTransformPlugin {
    name: String,
    version: String,
    transform_type: String,
}

impl TextTransformPlugin {
    fn new() -> Self {
        TextTransformPlugin {
            name: "text_transform".to_string(),
            version: "1.0.0".to_string(),
            transform_type: "uppercase".to_string(),
        }
    }
    
    fn set_transform_type(&mut self, transform_type: String) {
        self.transform_type = transform_type;
    }
}

impl Plugin for TextTransformPlugin {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn version(&self) -> &str {
        &self.version
    }
    
    fn execute(&mut self, input: &str) -> Result<String, String> {
        match self.transform_type.as_str() {
            "uppercase" => Ok(input.to_uppercase()),
            "lowercase" => Ok(input.to_lowercase()),
            "reverse" => Ok(input.chars().rev().collect()),
            "capitalize" => {
                let mut chars: Vec<char> = input.chars().collect();
                if let Some(first) = chars.get_mut(0) {
                    *first = first.to_uppercase().next().unwrap_or(*first);
                }
                Ok(chars.into_iter().collect())
            }
            _ => Err(format!("不支持的转换类型: {}", self.transform_type)),
        }
    }
    
    fn configure(&mut self, config: HashMap<String, String>) -> Result<(), String> {
        if let Some(transform_type) = config.get("transform_type") {
            self.transform_type = transform_type.clone();
            println!("配置文本转换插件: 转换类型 = {}", self.transform_type);
            Ok(())
        } else {
            Err("缺少 'transform_type' 配置".to_string())
        }
    }
    
    fn as_any(&self) -> &dyn Any {
        self
    }
    
    fn as_any_mut(&mut self) -> &mut dyn Any {
        self
    }
}

struct CalculatorPlugin {
    name: String,
    version: String,
    precision: usize,
}

impl CalculatorPlugin {
    fn new() -> Self {
        CalculatorPlugin {
            name: "calculator".to_string(),
            version: "2.1.0".to_string(),
            precision: 2,
        }
    }
    
    fn set_precision(&mut self, precision: usize) {
        self.precision = precision;
    }
}

impl Plugin for CalculatorPlugin {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn version(&self) -> &str {
        &self.version
    }
    
    fn execute(&mut self, input: &str) -> Result<String, String> {
        // 简单的表达式计算 (仅支持 a + b, a - b, a * b, a / b)
        let parts: Vec<&str> = input.split_whitespace().collect();
        
        if parts.len() != 3 {
            return Err("表达式格式错误，应为: 数字 操作符 数字".to_string());
        }
        
        let a: f64 = parts[0].parse()
            .map_err(|_| "第一个数字格式错误".to_string())?;
        let operator = parts[1];
        let b: f64 = parts[2].parse()
            .map_err(|_| "第二个数字格式错误".to_string())?;
        
        let result = match operator {
            "+" => a + b,
            "-" => a - b,
            "*" => a * b,
            "/" => {
                if b == 0.0 {
                    return Err("除零错误".to_string());
                }
                a / b
            }
            _ => return Err(format!("不支持的操作符: {}", operator)),
        };
        
        Ok(format!("{:.precision$}", result, precision = self.precision))
    }
    
    fn configure(&mut self, config: HashMap<String, String>) -> Result<(), String> {
        if let Some(precision_str) = config.get("precision") {
            let precision: usize = precision_str.parse()
                .map_err(|_| "精度值必须是正整数".to_string())?;
            
            self.precision = precision;
            println!("配置计算器插件: 精度 = {}", self.precision);
            Ok(())
        } else {
            Err("缺少 'precision' 配置".to_string())
        }
    }
    
    fn as_any(&self) -> &dyn Any {
        self
    }
    
    fn as_any_mut(&mut self) -> &mut dyn Any {
        self
    }
}

struct HashPlugin {
    name: String,
    version: String,
    algorithm: String,
}

impl HashPlugin {
    fn new() -> Self {
        HashPlugin {
            name: "hash".to_string(),
            version: "1.5.0".to_string(),
            algorithm: "simple".to_string(),
        }
    }
}

impl Plugin for HashPlugin {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn version(&self) -> &str {
        &self.version
    }
    
    fn execute(&mut self, input: &str) -> Result<String, String> {
        match self.algorithm.as_str() {
            "simple" => {
                let hash: u32 = input.chars()
                    .map(|c| c as u32)
                    .fold(0, |acc, x| acc.wrapping_mul(31).wrapping_add(x));
                Ok(format!("{:08x}", hash))
            }
            "length" => Ok(input.len().to_string()),
            "checksum" => {
                let checksum: u32 = input.bytes().map(|b| b as u32).sum();
                Ok(format!("{}", checksum))
            }
            _ => Err(format!("不支持的哈希算法: {}", self.algorithm)),
        }
    }
    
    fn configure(&mut self, config: HashMap<String, String>) -> Result<(), String> {
        if let Some(algorithm) = config.get("algorithm") {
            self.algorithm = algorithm.clone();
            println!("配置哈希插件: 算法 = {}", self.algorithm);
            Ok(())
        } else {
            Err("缺少 'algorithm' 配置".to_string())
        }
    }
    
    fn as_any(&self) -> &dyn Any {
        self
    }
    
    fn as_any_mut(&mut self) -> &mut dyn Any {
        self
    }
}

fn plugin_system_demo() {
    println!("=== 插件系统演示 ===");
    
    let mut plugin_manager = PluginManager::new();
    
    // 注册插件
    plugin_manager.register_plugin(Box::new(TextTransformPlugin::new())).unwrap();
    plugin_manager.register_plugin(Box::new(CalculatorPlugin::new())).unwrap();
    plugin_manager.register_plugin(Box::new(HashPlugin::new())).unwrap();
    
    plugin_manager.list_plugins();
    
    // 配置插件
    println!("\n配置插件:");
    let mut text_config = HashMap::new();
    text_config.insert("transform_type".to_string(), "reverse".to_string());
    plugin_manager.configure_plugin("text_transform", text_config).unwrap();
    
    let mut calc_config = HashMap::new();
    calc_config.insert("precision".to_string(), "4".to_string());
    plugin_manager.configure_plugin("calculator", calc_config).unwrap();
    
    let mut hash_config = HashMap::new();
    hash_config.insert("algorithm".to_string(), "checksum".to_string());
    plugin_manager.configure_plugin("hash", hash_config).unwrap();
    
    // 执行插件
    println!("\n执行插件:");
    
    let test_text = "Hello Rust Plugin System";
    match plugin_manager.execute_plugin("text_transform", test_text) {
        Ok(result) => println!("文本转换: '{}' -> '{}'", test_text, result),
        Err(e) => println!("文本转换失败: {}", e),
    }
    
    let calc_expression = "15.5 * 3.2";
    match plugin_manager.execute_plugin("calculator", calc_expression) {
        Ok(result) => println!("计算: {} = {}", calc_expression, result),
        Err(e) => println!("计算失败: {}", e),
    }
    
    let hash_input = "Rust is awesome!";
    match plugin_manager.execute_plugin("hash", hash_input) {
        Ok(result) => println!("哈希: '{}' -> {}", hash_input, result),
        Err(e) => println!("哈希失败: {}", e),
    }
    
    // 直接访问特定插件类型
    println!("\n直接访问插件:");
    if let Some(text_plugin) = plugin_manager.get_plugin_mut::<TextTransformPlugin>("text_transform") {
        text_plugin.set_transform_type("capitalize".to_string());
        println!("修改文本转换类型为 capitalize");
        
        match plugin_manager.execute_plugin("text_transform", "hello world") {
            Ok(result) => println!("新的转换结果: '{}'", result),
            Err(e) => println!("转换失败: {}", e),
        }
    }
    
    // 卸载插件
    println!("\n卸载插件:");
    plugin_manager.unregister_plugin("hash").unwrap();
    plugin_manager.list_plugins();
}

fn main() {
    plugin_system_demo();
}
```

## 总结

### Rust 面向对象的特点
```rust
// Rust OOP 总结示例
fn rust_oop_summary() {
    println!("=== Rust 面向对象总结 ===");
    
    // 1. 封装 - 通过结构体和模块
    struct PrivateData {
        value: i32,  // 私有字段
    }
    
    impl PrivateData {
        pub fn new(value: i32) -> Self {
            PrivateData { value }
        }
        
        pub fn get_value(&self) -> i32 {  // 公共接口
            self.value
        }
        
        fn internal_method(&self) {  // 私有方法
            println!("内部方法");
        }
    }
    
    // 2. 继承 - 通过 trait
    trait Drawable {
        fn draw(&self);
    }
    
    trait Colorable: Drawable {  // trait 继承
        fn set_color(&mut self, color: &str);
    }
    
    // 3. 多态 - 通过 trait 对象和泛型
    fn draw_shapes(shapes: &[Box<dyn Drawable>]) {
        for shape in shapes {
            shape.draw();  // 动态分发
        }
    }
    
    fn process_items<T: Drawable>(items: &[T]) {
        for item in items {
            item.draw();  // 静态分发
        }
    }
    
    println!("Rust 提供了安全、高效的面向对象编程方式");
}
```

### 设计原则
1. **组合优于继承** - 使用 trait 和结构体组合
2. **接口隔离** - 定义小而专注的 trait
3. **依赖倒置** - 依赖抽象而不是具体实现
4. **单一职责** - 每个 trait 和结构体有明确的职责

### 最佳实践
- **使用 trait 定义行为** - 而不是数据
- **优先选择静态分发** - 性能更好
- **合理使用 trait 对象** - 需要运行时多态时
- **避免过度设计** - 保持简单和实用

### 性能考虑
- **静态分发** - 零成本抽象，编译时优化
- **动态分发** - 运行时开销，但提供灵活性
- **内存布局** - 结构体字段紧密排列
- **所有权系统** - 避免运行时垃圾回收开销

## 下一节预告

下一节我们将学习 **Rust 并发编程** - 深入了解线程、消息传递、共享状态和异步编程！

---
*记住：Rust 的面向对象方法更加安全和高效，通过 trait 系统实现了灵活的抽象和多态！*