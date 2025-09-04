# Rust 教程 23：智能指针

## 智能指针概述

智能指针是一种数据结构，不仅包含指向数据的指针，还包含额外的元数据和功能。Rust 中的智能指针通过实现 `Deref` 和 `Drop` trait 来提供自动解引用和自动清理功能。

常见的智能指针类型：
- **Box<T>** - 堆分配的单一所有权指针
- **Rc<T>** - 引用计数的共享所有权指针
- **Arc<T>** - 原子引用计数的线程安全共享指针
- **RefCell<T>** - 内部可变性的单线程指针
- **Weak<T>** - 弱引用，避免循环引用

```rust
use std::rc::Rc;
use std::cell::RefCell;

fn smart_pointer_overview() {
    println!("=== 智能指针概述 ===");
    
    // Box - 堆分配
    let boxed_value = Box::new(42);
    println!("Box 值: {}", boxed_value);
    
    // Rc - 共享所有权
    let rc_value = Rc::new(vec![1, 2, 3]);
    let rc_clone = Rc::clone(&rc_value);
    println!("Rc 引用计数: {}", Rc::strong_count(&rc_value));
    
    // RefCell - 内部可变性
    let refcell_value = RefCell::new(5);
    *refcell_value.borrow_mut() += 1;
    println!("RefCell 值: {}", refcell_value.borrow());
    
    // 组合使用
    let shared_mutable = Rc::new(RefCell::new(vec![1, 2, 3]));
    let clone1 = Rc::clone(&shared_mutable);
    let clone2 = Rc::clone(&shared_mutable);
    
    clone1.borrow_mut().push(4);
    clone2.borrow_mut().push(5);
    
    println!("共享可变数据: {:?}", shared_mutable.borrow());
}

fn main() {
    smart_pointer_overview();
}
```

## Box<T> - 堆分配指针

### 基础用法
```rust
// Box 基础使用
fn box_basics() {
    println!("=== Box 基础用法 ===");
    
    // 1. 基本堆分配
    let b = Box::new(5);
    println!("Box 中的值: {}", b);
    
    // 2. 大型数据结构
    let large_array = Box::new([0; 1000000]);
    println!("大数组的第一个元素: {}", large_array[0]);
    
    // 3. 递归数据结构
    #[derive(Debug)]
    enum List {
        Cons(i32, Box<List>),
        Nil,
    }
    
    use List::{Cons, Nil};
    
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
    println!("递归列表: {:?}", list);
    
    // 4. trait 对象
    trait Draw {
        fn draw(&self);
    }
    
    struct Circle {
        radius: f64,
    }
    
    struct Rectangle {
        width: f64,
        height: f64,
    }
    
    impl Draw for Circle {
        fn draw(&self) {
            println!("绘制圆形，半径: {}", self.radius);
        }
    }
    
    impl Draw for Rectangle {
        fn draw(&self) {
            println!("绘制矩形，{}x{}", self.width, self.height);
        }
    }
    
    let shapes: Vec<Box<dyn Draw>> = vec![
        Box::new(Circle { radius: 5.0 }),
        Box::new(Rectangle { width: 10.0, height: 20.0 }),
    ];
    
    for shape in shapes {
        shape.draw();
    }
}

// 自定义 Box 实现
struct MyBox<T>(T);

impl<T> MyBox<T> {
    fn new(x: T) -> MyBox<T> {
        MyBox(x)
    }
}

use std::ops::Deref;

impl<T> Deref for MyBox<T> {
    type Target = T;
    
    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

impl<T> Drop for MyBox<T> {
    fn drop(&mut self) {
        println!("MyBox 被丢弃");
    }
}

fn custom_box_demo() {
    println!("\n=== 自定义 Box 演示 ===");
    
    let x = 5;
    let y = MyBox::new(x);
    
    assert_eq!(5, x);
    assert_eq!(5, *y); // 自动解引用
    
    // 解引用强制转换
    fn hello(name: &str) {
        println!("Hello, {}!", name);
    }
    
    let m = MyBox::new(String::from("Rust"));
    hello(&m); // MyBox<String> -> &String -> &str
}

fn main() {
    box_basics();
    custom_box_demo();
}
```

### Box 高级应用
```rust
use std::fmt::Display;

// 动态分发和类型擦除
trait Component {
    fn render(&self) -> String;
    fn get_name(&self) -> &str;
}

struct Button {
    text: String,
    enabled: bool,
}

struct TextInput {
    placeholder: String,
    value: String,
}

struct Label {
    text: String,
    color: String,
}

impl Component for Button {
    fn render(&self) -> String {
        format!("Button[{}] ({})", 
                self.text, 
                if self.enabled { "enabled" } else { "disabled" })
    }
    
    fn get_name(&self) -> &str {
        "Button"
    }
}

impl Component for TextInput {
    fn render(&self) -> String {
        format!("TextInput[placeholder: {}, value: {}]", 
                self.placeholder, self.value)
    }
    
    fn get_name(&self) -> &str {
        "TextInput"
    }
}

impl Component for Label {
    fn render(&self) -> String {
        format!("Label[{}, color: {}]", self.text, self.color)
    }
    
    fn get_name(&self) -> &str {
        "Label"
    }
}

struct UI {
    components: Vec<Box<dyn Component>>,
}

impl UI {
    fn new() -> Self {
        UI {
            components: Vec::new(),
        }
    }
    
    fn add_component(&mut self, component: Box<dyn Component>) {
        self.components.push(component);
    }
    
    fn render_all(&self) {
        println!("渲染 UI 组件:");
        for (i, component) in self.components.iter().enumerate() {
            println!("  {}: {}", i + 1, component.render());
        }
    }
    
    fn count_by_type(&self, type_name: &str) -> usize {
        self.components
            .iter()
            .filter(|c| c.get_name() == type_name)
            .count()
    }
}

fn ui_system_demo() {
    println!("=== UI 系统演示 ===");
    
    let mut ui = UI::new();
    
    ui.add_component(Box::new(Button {
        text: "点击我".to_string(),
        enabled: true,
    }));
    
    ui.add_component(Box::new(TextInput {
        placeholder: "输入文本".to_string(),
        value: "".to_string(),
    }));
    
    ui.add_component(Box::new(Label {
        text: "欢迎使用".to_string(),
        color: "blue".to_string(),
    }));
    
    ui.add_component(Box::new(Button {
        text: "取消".to_string(),
        enabled: false,
    }));
    
    ui.render_all();
    
    println!("\n组件统计:");
    println!("按钮数量: {}", ui.count_by_type("Button"));
    println!("输入框数量: {}", ui.count_by_type("TextInput"));
    println!("标签数量: {}", ui.count_by_type("Label"));
}

// 函数指针和闭包的 Box 包装
type Operation = Box<dyn Fn(i32, i32) -> i32>;

struct Calculator {
    operations: std::collections::HashMap<String, Operation>,
}

impl Calculator {
    fn new() -> Self {
        let mut calc = Calculator {
            operations: std::collections::HashMap::new(),
        };
        
        // 添加基本运算
        calc.add_operation("add", Box::new(|a, b| a + b));
        calc.add_operation("sub", Box::new(|a, b| a - b));
        calc.add_operation("mul", Box::new(|a, b| a * b));
        calc.add_operation("div", Box::new(|a, b| if b != 0 { a / b } else { 0 }));
        
        calc
    }
    
    fn add_operation(&mut self, name: &str, op: Operation) {
        self.operations.insert(name.to_string(), op);
    }
    
    fn calculate(&self, op_name: &str, a: i32, b: i32) -> Option<i32> {
        self.operations.get(op_name).map(|op| op(a, b))
    }
    
    fn list_operations(&self) -> Vec<&String> {
        self.operations.keys().collect()
    }
}

fn calculator_demo() {
    println!("\n=== 计算器演示 ===");
    
    let mut calc = Calculator::new();
    
    // 添加自定义运算
    calc.add_operation("pow", Box::new(|a, b| a.pow(b as u32)));
    calc.add_operation("mod", Box::new(|a, b| if b != 0 { a % b } else { 0 }));
    
    println!("可用运算: {:?}", calc.list_operations());
    
    let test_cases = vec![
        ("add", 10, 5),
        ("sub", 10, 5),
        ("mul", 10, 5),
        ("div", 10, 5),
        ("pow", 2, 3),
        ("mod", 10, 3),
    ];
    
    for (op, a, b) in test_cases {
        match calc.calculate(op, a, b) {
            Some(result) => println!("{} {} {} = {}", a, op, b, result),
            None => println!("未知运算: {}", op),
        }
    }
}

fn main() {
    ui_system_demo();
    calculator_demo();
}
```

## Rc<T> - 引用计数指针

### 基础用法和共享所有权
```rust
use std::rc::Rc;

// Rc 基础演示
fn rc_basics() {
    println!("=== Rc 基础用法 ===");
    
    // 创建 Rc
    let data = Rc::new(vec![1, 2, 3, 4, 5]);
    println!("初始引用计数: {}", Rc::strong_count(&data));
    
    // 克隆引用
    let data1 = Rc::clone(&data);
    let data2 = Rc::clone(&data);
    
    println!("克隆后引用计数: {}", Rc::strong_count(&data));
    
    // 使用数据
    println!("data: {:?}", data);
    println!("data1: {:?}", data1);
    println!("data2: {:?}", data2);
    
    // 作用域结束时自动减少引用计数
    {
        let data3 = Rc::clone(&data);
        println!("临时克隆后引用计数: {}", Rc::strong_count(&data));
    }
    
    println!("临时克隆销毁后引用计数: {}", Rc::strong_count(&data));
}

// 共享数据结构
#[derive(Debug)]
struct Node {
    value: i32,
    children: Vec<Rc<Node>>,
}

impl Node {
    fn new(value: i32) -> Rc<Self> {
        Rc::new(Node {
            value,
            children: Vec::new(),
        })
    }
    
    fn add_child(parent: &Rc<Node>, child: Rc<Node>) {
        // 注意：这里需要内部可变性才能修改
        // 这个例子展示了 Rc 的限制
        println!("想要添加子节点 {} 到父节点 {}", child.value, parent.value);
    }
    
    fn print_tree(&self, depth: usize) {
        let indent = "  ".repeat(depth);
        println!("{}Node({})", indent, self.value);
        for child in &self.children {
            child.print_tree(depth + 1);
        }
    }
}

fn shared_tree_demo() {
    println!("\n=== 共享树结构演示 ===");
    
    let root = Node::new(1);
    let child1 = Node::new(2);
    let child2 = Node::new(3);
    let grandchild = Node::new(4);
    
    // 由于 Rc 不提供内部可变性，我们需要在创建时构建结构
    let grandchild_rc = Rc::new(Node {
        value: 4,
        children: Vec::new(),
    });
    
    let child1_rc = Rc::new(Node {
        value: 2,
        children: vec![Rc::clone(&grandchild_rc)],
    });
    
    let child2_rc = Rc::new(Node {
        value: 3,
        children: vec![Rc::clone(&grandchild_rc)], // 共享同一个孙子节点
    });
    
    let root_rc = Rc::new(Node {
        value: 1,
        children: vec![child1_rc, child2_rc],
    });
    
    println!("树结构:");
    root_rc.print_tree(0);
    
    println!("孙子节点的引用计数: {}", Rc::strong_count(&grandchild_rc));
}

// 多个所有者的数据共享
struct Database {
    data: Vec<String>,
}

impl Database {
    fn new() -> Self {
        Database {
            data: vec![
                "用户1".to_string(),
                "用户2".to_string(),
                "用户3".to_string(),
            ],
        }
    }
    
    fn get_user(&self, id: usize) -> Option<&String> {
        self.data.get(id)
    }
    
    fn user_count(&self) -> usize {
        self.data.len()
    }
}

struct UserService {
    db: Rc<Database>,
}

struct ReportService {
    db: Rc<Database>,
}

struct AuthService {
    db: Rc<Database>,
}

impl UserService {
    fn new(db: Rc<Database>) -> Self {
        UserService { db }
    }
    
    fn get_user_info(&self, id: usize) -> String {
        match self.db.get_user(id) {
            Some(user) => format!("用户信息: {}", user),
            None => "用户不存在".to_string(),
        }
    }
}

impl ReportService {
    fn new(db: Rc<Database>) -> Self {
        ReportService { db }
    }
    
    fn generate_report(&self) -> String {
        format!("用户报告: 总共 {} 个用户", self.db.user_count())
    }
}

impl AuthService {
    fn new(db: Rc<Database>) -> Self {
        AuthService { db }
    }
    
    fn authenticate(&self, id: usize) -> bool {
        self.db.get_user(id).is_some()
    }
}

fn service_sharing_demo() {
    println!("\n=== 服务共享演示 ===");
    
    let database = Rc::new(Database::new());
    println!("数据库引用计数: {}", Rc::strong_count(&database));
    
    let user_service = UserService::new(Rc::clone(&database));
    let report_service = ReportService::new(Rc::clone(&database));
    let auth_service = AuthService::new(Rc::clone(&database));
    
    println!("创建服务后引用计数: {}", Rc::strong_count(&database));
    
    // 使用服务
    println!("{}", user_service.get_user_info(0));
    println!("{}", report_service.generate_report());
    println!("用户0认证: {}", auth_service.authenticate(0));
    println!("用户5认证: {}", auth_service.authenticate(5));
}

fn main() {
    rc_basics();
    shared_tree_demo();
    service_sharing_demo();
}
```

### Rc 与 RefCell 组合
```rust
use std::rc::Rc;
use std::cell::RefCell;

// 可变共享数据
#[derive(Debug)]
struct MutableNode {
    value: i32,
    children: RefCell<Vec<Rc<MutableNode>>>,
    parent: RefCell<Option<Rc<MutableNode>>>,
}

impl MutableNode {
    fn new(value: i32) -> Rc<Self> {
        Rc::new(MutableNode {
            value,
            children: RefCell::new(Vec::new()),
            parent: RefCell::new(None),
        })
    }
    
    fn add_child(parent: &Rc<MutableNode>, child: &Rc<MutableNode>) {
        parent.children.borrow_mut().push(Rc::clone(child));
        *child.parent.borrow_mut() = Some(Rc::clone(parent));
    }
    
    fn remove_child(parent: &Rc<MutableNode>, child_value: i32) -> bool {
        let mut children = parent.children.borrow_mut();
        if let Some(pos) = children.iter().position(|c| c.value == child_value) {
            let child = children.remove(pos);
            *child.parent.borrow_mut() = None;
            true
        } else {
            false
        }
    }
    
    fn print_tree(&self, depth: usize) {
        let indent = "  ".repeat(depth);
        println!("{}MutableNode({})", indent, self.value);
        
        for child in self.children.borrow().iter() {
            child.print_tree(depth + 1);
        }
    }
    
    fn get_path_to_root(&self) -> Vec<i32> {
        let mut path = vec![self.value];
        let mut current = self.parent.borrow().clone();
        
        while let Some(parent) = current {
            path.push(parent.value);
            current = parent.parent.borrow().clone();
        }
        
        path.reverse();
        path
    }
    
    fn count_descendants(&self) -> usize {
        let children = self.children.borrow();
        let mut count = children.len();
        
        for child in children.iter() {
            count += child.count_descendants();
        }
        
        count
    }
}

fn mutable_tree_demo() {
    println!("=== 可变树结构演示 ===");
    
    let root = MutableNode::new(1);
    let child1 = MutableNode::new(2);
    let child2 = MutableNode::new(3);
    let grandchild1 = MutableNode::new(4);
    let grandchild2 = MutableNode::new(5);
    
    // 构建树结构
    MutableNode::add_child(&root, &child1);
    MutableNode::add_child(&root, &child2);
    MutableNode::add_child(&child1, &grandchild1);
    MutableNode::add_child(&child1, &grandchild2);
    
    println!("初始树结构:");
    root.print_tree(0);
    
    println!("\n路径信息:");
    println!("grandchild1 到根的路径: {:?}", grandchild1.get_path_to_root());
    println!("grandchild2 到根的路径: {:?}", grandchild2.get_path_to_root());
    
    println!("\n统计信息:");
    println!("root 的后代数量: {}", root.count_descendants());
    println!("child1 的后代数量: {}", child1.count_descendants());
    
    // 移除子节点
    println!("\n移除 child2:");
    MutableNode::remove_child(&root, 3);
    root.print_tree(0);
    
    println!("移除后 root 的后代数量: {}", root.count_descendants());
}

// 共享可变状态的观察者模式
trait Observer {
    fn update(&self, message: &str);
}

struct Subject {
    observers: RefCell<Vec<Rc<dyn Observer>>>,
    state: RefCell<String>,
}

impl Subject {
    fn new() -> Rc<Self> {
        Rc::new(Subject {
            observers: RefCell::new(Vec::new()),
            state: RefCell::new("初始状态".to_string()),
        })
    }
    
    fn attach(&self, observer: Rc<dyn Observer>) {
        self.observers.borrow_mut().push(observer);
    }
    
    fn detach(&self, observer_id: usize) -> bool {
        let mut observers = self.observers.borrow_mut();
        if observer_id < observers.len() {
            observers.remove(observer_id);
            true
        } else {
            false
        }
    }
    
    fn notify(&self) {
        let state = self.state.borrow();
        let observers = self.observers.borrow();
        
        for observer in observers.iter() {
            observer.update(&state);
        }
    }
    
    fn set_state(&self, new_state: String) {
        *self.state.borrow_mut() = new_state;
        self.notify();
    }
    
    fn get_state(&self) -> String {
        self.state.borrow().clone()
    }
    
    fn observer_count(&self) -> usize {
        self.observers.borrow().len()
    }
}

struct ConcreteObserver {
    id: usize,
    name: String,
}

impl ConcreteObserver {
    fn new(id: usize, name: String) -> Rc<Self> {
        Rc::new(ConcreteObserver { id, name })
    }
}

impl Observer for ConcreteObserver {
    fn update(&self, message: &str) {
        println!("观察者 {} ({}) 收到更新: {}", self.id, self.name, message);
    }
}

fn observer_pattern_demo() {
    println!("\n=== 观察者模式演示 ===");
    
    let subject = Subject::new();
    
    let observer1 = ConcreteObserver::new(1, "日志记录器".to_string());
    let observer2 = ConcreteObserver::new(2, "邮件通知".to_string());
    let observer3 = ConcreteObserver::new(3, "数据库更新".to_string());
    
    subject.attach(observer1);
    subject.attach(observer2);
    subject.attach(observer3);
    
    println!("当前观察者数量: {}", subject.observer_count());
    
    // 状态变化
    subject.set_state("用户登录".to_string());
    subject.set_state("数据更新".to_string());
    
    // 移除观察者
    println!("\n移除观察者 1:");
    subject.detach(0);
    println!("剩余观察者数量: {}", subject.observer_count());
    
    subject.set_state("系统关闭".to_string());
}

fn main() {
    mutable_tree_demo();
    observer_pattern_demo();
}
```

## Arc<T> - 原子引用计数

### 线程安全的共享所有权
```rust
use std::sync::Arc;
use std::thread;
use std::time::Duration;

// Arc 基础演示
fn arc_basics() {
    println!("=== Arc 基础用法 ===");
    
    let data = Arc::new(vec![1, 2, 3, 4, 5]);
    println!("初始引用计数: {}", Arc::strong_count(&data));
    
    let mut handles = vec![];
    
    for i in 0..3 {
        let data = Arc::clone(&data);
        let handle = thread::spawn(move || {
            println!("线程 {} 看到数据: {:?}", i, data);
            println!("线程 {} 中的引用计数: {}", i, Arc::strong_count(&data));
            thread::sleep(Duration::from_millis(100));
        });
        handles.push(handle);
    }
    
    println!("创建线程后引用计数: {}", Arc::strong_count(&data));
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    println!("线程结束后引用计数: {}", Arc::strong_count(&data));
}

// 线程间共享配置
#[derive(Debug, Clone)]
struct Config {
    server_url: String,
    timeout: Duration,
    max_connections: usize,
    debug_mode: bool,
}

impl Config {
    fn new() -> Self {
        Config {
            server_url: "https://api.example.com".to_string(),
            timeout: Duration::from_secs(30),
            max_connections: 100,
            debug_mode: false,
        }
    }
}

struct Worker {
    id: usize,
    config: Arc<Config>,
}

impl Worker {
    fn new(id: usize, config: Arc<Config>) -> Self {
        Worker { id, config }
    }
    
    fn work(&self) {
        println!("Worker {} 开始工作", self.id);
        println!("  使用服务器: {}", self.config.server_url);
        println!("  超时设置: {:?}", self.config.timeout);
        println!("  最大连接数: {}", self.config.max_connections);
        
        if self.config.debug_mode {
            println!("  调试模式已启用");
        }
        
        // 模拟工作
        thread::sleep(Duration::from_millis(200));
        println!("Worker {} 完成工作", self.id);
    }
}

fn shared_config_demo() {
    println!("\n=== 共享配置演示 ===");
    
    let config = Arc::new(Config::new());
    let mut handles = vec![];
    
    for i in 0..4 {
        let worker = Worker::new(i, Arc::clone(&config));
        let handle = thread::spawn(move || {
            worker.work();
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
}

// 线程安全的缓存系统
use std::collections::HashMap;
use std::sync::Mutex;

struct Cache<K, V> {
    data: Arc<Mutex<HashMap<K, V>>>,
    hits: Arc<Mutex<usize>>,
    misses: Arc<Mutex<usize>>,
}

impl<K, V> Clone for Cache<K, V> {
    fn clone(&self) -> Self {
        Cache {
            data: Arc::clone(&self.data),
            hits: Arc::clone(&self.hits),
            misses: Arc::clone(&self.misses),
        }
    }
}

impl<K, V> Cache<K, V>
where
    K: Eq + std::hash::Hash + Clone,
    V: Clone,
{
    fn new() -> Self {
        Cache {
            data: Arc::new(Mutex::new(HashMap::new())),
            hits: Arc::new(Mutex::new(0)),
            misses: Arc::new(Mutex::new(0)),
        }
    }
    
    fn get(&self, key: &K) -> Option<V> {
        let data = self.data.lock().unwrap();
        match data.get(key) {
            Some(value) => {
                *self.hits.lock().unwrap() += 1;
                Some(value.clone())
            }
            None => {
                *self.misses.lock().unwrap() += 1;
                None
            }
        }
    }
    
    fn insert(&self, key: K, value: V) {
        let mut data = self.data.lock().unwrap();
        data.insert(key, value);
    }
    
    fn remove(&self, key: &K) -> Option<V> {
        let mut data = self.data.lock().unwrap();
        data.remove(key)
    }
    
    fn len(&self) -> usize {
        let data = self.data.lock().unwrap();
        data.len()
    }
    
    fn stats(&self) -> (usize, usize) {
        let hits = *self.hits.lock().unwrap();
        let misses = *self.misses.lock().unwrap();
        (hits, misses)
    }
    
    fn hit_rate(&self) -> f64 {
        let (hits, misses) = self.stats();
        let total = hits + misses;
        if total == 0 {
            0.0
        } else {
            hits as f64 / total as f64
        }
    }
}

fn cache_demo() {
    println!("\n=== 线程安全缓存演示 ===");
    
    let cache: Cache<String, i32> = Cache::new();
    
    // 预填充一些数据
    cache.insert("key1".to_string(), 100);
    cache.insert("key2".to_string(), 200);
    cache.insert("key3".to_string(), 300);
    
    let mut handles = vec![];
    
    // 读取线程
    for i in 0..3 {
        let cache = cache.clone();
        let handle = thread::spawn(move || {
            for j in 0..10 {
                let key = format!("key{}", (j % 5) + 1);
                match cache.get(&key) {
                    Some(value) => println!("线程 {} 读取 {} = {}", i, key, value),
                    None => println!("线程 {} 未找到 {}", i, key),
                }
                thread::sleep(Duration::from_millis(10));
            }
        });
        handles.push(handle);
    }
    
    // 写入线程
    for i in 0..2 {
        let cache = cache.clone();
        let handle = thread::spawn(move || {
            for j in 0..5 {
                let key = format!("new_key_{}_{}", i, j);
                let value = i * 1000 + j;
                cache.insert(key.clone(), value);
                println!("线程 {} 写入 {} = {}", i, key, value);
                thread::sleep(Duration::from_millis(50));
            }
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    let (hits, misses) = cache.stats();
    println!("\n缓存统计:");
    println!("缓存大小: {}", cache.len());
    println!("命中次数: {}", hits);
    println!("未命中次数: {}", misses);
    println!("命中率: {:.2}%", cache.hit_rate() * 100.0);
}

fn main() {
    arc_basics();
    shared_config_demo();
    cache_demo();
}
```

### Arc 与 Mutex/RwLock 组合
```rust
use std::sync::{Arc, Mutex, RwLock};
use std::thread;
use std::time::{Duration, Instant};
use std::collections::HashMap;

// 读写锁示例
struct ReadWriteCounter {
    value: Arc<RwLock<i32>>,
    read_count: Arc<Mutex<usize>>,
    write_count: Arc<Mutex<usize>>,
}

impl Clone for ReadWriteCounter {
    fn clone(&self) -> Self {
        ReadWriteCounter {
            value: Arc::clone(&self.value),
            read_count: Arc::clone(&self.read_count),
            write_count: Arc::clone(&self.write_count),
        }
    }
}

impl ReadWriteCounter {
    fn new(initial_value: i32) -> Self {
        ReadWriteCounter {
            value: Arc::new(RwLock::new(initial_value)),
            read_count: Arc::new(Mutex::new(0)),
            write_count: Arc::new(Mutex::new(0)),
        }
    }
    
    fn read(&self) -> i32 {
        let value = *self.value.read().unwrap();
        *self.read_count.lock().unwrap() += 1;
        value
    }
    
    fn write(&self, new_value: i32) {
        *self.value.write().unwrap() = new_value;
        *self.write_count.lock().unwrap() += 1;
    }
    
    fn increment(&self) {
        let mut value = self.value.write().unwrap();
        *value += 1;
        *self.write_count.lock().unwrap() += 1;
    }
    
    fn stats(&self) -> (i32, usize, usize) {
        let value = *self.value.read().unwrap();
        let reads = *self.read_count.lock().unwrap();
        let writes = *self.write_count.lock().unwrap();
        (value, reads, writes)
    }
}

fn rwlock_demo() {
    println!("=== 读写锁演示 ===");
    
    let counter = ReadWriteCounter::new(0);
    let mut handles = vec![];
    
    // 读取线程（多个）
    for i in 0..5 {
        let counter = counter.clone();
        let handle = thread::spawn(move || {
            for _ in 0..20 {
                let value = counter.read();
                if value % 10 == 0 {
                    println!("读取线程 {} 看到值: {}", i, value);
                }
                thread::sleep(Duration::from_millis(5));
            }
        });
        handles.push(handle);
    }
    
    // 写入线程（少数）
    for i in 0..2 {
        let counter = counter.clone();
        let handle = thread::spawn(move || {
            for j in 0..10 {
                counter.increment();
                println!("写入线程 {} 第 {} 次增加", i, j + 1);
                thread::sleep(Duration::from_millis(20));
            }
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    let (final_value, reads, writes) = counter.stats();
    println!("最终结果:");
    println!("  值: {}", final_value);
    println!("  读取次数: {}", reads);
    println!("  写入次数: {}", writes);
}

// 线程安全的任务队列
#[derive(Debug, Clone)]
struct Task {
    id: usize,
    description: String,
    priority: u8,
}

struct TaskQueue {
    tasks: Arc<Mutex<Vec<Task>>>,
    completed: Arc<Mutex<Vec<Task>>>,
}

impl Clone for TaskQueue {
    fn clone(&self) -> Self {
        TaskQueue {
            tasks: Arc::clone(&self.tasks),
            completed: Arc::clone(&self.completed),
        }
    }
}

impl TaskQueue {
    fn new() -> Self {
        TaskQueue {
            tasks: Arc::new(Mutex::new(Vec::new())),
            completed: Arc::new(Mutex::new(Vec::new())),
        }
    }
    
    fn add_task(&self, task: Task) {
        let mut tasks = self.tasks.lock().unwrap();
        
        // 按优先级插入（优先级高的在前）
        let insert_pos = tasks
            .iter()
            .position(|t| t.priority < task.priority)
            .unwrap_or(tasks.len());
        
        tasks.insert(insert_pos, task);
    }
    
    fn take_task(&self) -> Option<Task> {
        let mut tasks = self.tasks.lock().unwrap();
        tasks.pop() // 取最后一个（优先级最低的）
    }
    
    fn complete_task(&self, task: Task) {
        let mut completed = self.completed.lock().unwrap();
        completed.push(task);
    }
    
    fn pending_count(&self) -> usize {
        let tasks = self.tasks.lock().unwrap();
        tasks.len()
    }
    
    fn completed_count(&self) -> usize {
        let completed = self.completed.lock().unwrap();
        completed.len()
    }
    
    fn stats(&self) -> (usize, usize) {
        (self.pending_count(), self.completed_count())
    }
}

struct TaskWorker {
    id: usize,
    queue: TaskQueue,
}

impl TaskWorker {
    fn new(id: usize, queue: TaskQueue) -> Self {
        TaskWorker { id, queue }
    }
    
    fn run(&self, max_tasks: usize) {
        let mut processed = 0;
        
        while processed < max_tasks {
            if let Some(task) = self.queue.take_task() {
                println!("Worker {} 开始处理任务 {}: {}", 
                         self.id, task.id, task.description);
                
                // 模拟任务处理时间（优先级越高处理越快）
                let processing_time = Duration::from_millis(100 + (10 - task.priority as u64) * 20);
                thread::sleep(processing_time);
                
                println!("Worker {} 完成任务 {}", self.id, task.id);
                self.queue.complete_task(task);
                processed += 1;
            } else {
                // 没有任务，短暂等待
                thread::sleep(Duration::from_millis(10));
            }
        }
        
        println!("Worker {} 完成工作，处理了 {} 个任务", self.id, processed);
    }
}

fn task_queue_demo() {
    println!("\n=== 任务队列演示 ===");
    
    let queue = TaskQueue::new();
    
    // 添加任务
    let tasks = vec![
        Task { id: 1, description: "低优先级任务".to_string(), priority: 1 },
        Task { id: 2, description: "高优先级任务".to_string(), priority: 9 },
        Task { id: 3, description: "中优先级任务".to_string(), priority: 5 },
        Task { id: 4, description: "紧急任务".to_string(), priority: 10 },
        Task { id: 5, description: "普通任务".to_string(), priority: 3 },
        Task { id: 6, description: "重要任务".to_string(), priority: 7 },
    ];
    
    for task in tasks {
        queue.add_task(task);
    }
    
    println!("初始任务数量: {}", queue.pending_count());
    
    // 创建工作线程
    let mut handles = vec![];
    
    for i in 0..3 {
        let worker = TaskWorker::new(i, queue.clone());
        let handle = thread::spawn(move || {
            worker.run(3); // 每个worker最多处理3个任务
        });
        handles.push(handle);
    }
    
    // 动态添加更多任务
    let queue_clone = queue.clone();
    let producer_handle = thread::spawn(move || {
        thread::sleep(Duration::from_millis(100));
        
        for i in 7..=10 {
            let task = Task {
                id: i,
                description: format!("动态任务 {}", i),
                priority: (i % 5) as u8 + 1,
            };
            queue_clone.add_task(task);
            println!("添加动态任务 {}", i);
            thread::sleep(Duration::from_millis(50));
        }
    });
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    producer_handle.join().unwrap();
    
    let (pending, completed) = queue.stats();
    println!("\n最终统计:");
    println!("待处理任务: {}", pending);
    println!("已完成任务: {}", completed);
}

fn main() {
    rwlock_demo();
    task_queue_demo();
}
```

## RefCell<T> - 内部可变性

### 运行时借用检查
```rust
use std::cell::RefCell;

// RefCell 基础用法
fn refcell_basics() {
    println!("=== RefCell 基础用法 ===");
    
    let data = RefCell::new(5);
    
    // 不可变借用
    {
        let borrowed = data.borrow();
        println!("不可变借用的值: {}", *borrowed);
        
        // 可以有多个不可变借用
        let borrowed2 = data.borrow();
        println!("另一个不可变借用: {}", *borrowed2);
    } // 借用在这里结束
    
    // 可变借用
    {
        let mut borrowed_mut = data.borrow_mut();
        *borrowed_mut += 10;
        println!("修改后的值: {}", *borrowed_mut);
    } // 可变借用在这里结束
    
    println!("最终值: {}", data.borrow());
}

// 模拟运行时借用检查错误
fn borrow_check_demo() {
    println!("\n=== 借用检查演示 ===");
    
    let data = RefCell::new(vec![1, 2, 3]);
    
    // 正确的使用方式
    {
        let borrowed = data.borrow();
        println!("当前数据: {:?}", *borrowed);
    }
    
    {
        let mut borrowed_mut = data.borrow_mut();
        borrowed_mut.push(4);
        println!("添加元素后: {:?}", *borrowed_mut);
    }
    
    // 演示运行时错误（注释掉以避免panic）
    /*
    let _borrowed = data.borrow();
    let _borrowed_mut = data.borrow_mut(); // 这会导致 panic!
    */
    
    // 安全的检查方式
    match data.try_borrow() {
        Ok(borrowed) => println!("成功借用: {:?}", *borrowed),
        Err(e) => println!("借用失败: {:?}", e),
    }
    
    match data.try_borrow_mut() {
        Ok(mut borrowed_mut) => {
            borrowed_mut.push(5);
            println!("成功可变借用并修改: {:?}", *borrowed_mut);
        }
        Err(e) => println!("可变借用失败: {:?}", e),
    }
}

// 内部可变性的实际应用
#[derive(Debug)]
struct Logger {
    logs: RefCell<Vec<String>>,
    max_logs: usize,
}

impl Logger {
    fn new(max_logs: usize) -> Self {
        Logger {
            logs: RefCell::new(Vec::new()),
            max_logs,
        }
    }
    
    fn log(&self, message: &str) {
        let mut logs = self.logs.borrow_mut();
        
        if logs.len() >= self.max_logs {
            logs.remove(0); // 移除最旧的日志
        }
        
        logs.push(format!("[{}] {}", 
                         std::time::SystemTime::now()
                             .duration_since(std::time::UNIX_EPOCH)
                             .unwrap()
                             .as_secs(),
                         message));
    }
    
    fn get_logs(&self) -> Vec<String> {
        self.logs.borrow().clone()
    }
    
    fn clear(&self) {
        self.logs.borrow_mut().clear();
    }
    
    fn count(&self) -> usize {
        self.logs.borrow().len()
    }
}

fn logger_demo() {
    println!("\n=== 日志记录器演示 ===");
    
    let logger = Logger::new(3);
    
    logger.log("应用程序启动");
    logger.log("用户登录");
    logger.log("数据加载完成");
    
    println!("当前日志数量: {}", logger.count());
    for log in logger.get_logs() {
        println!("  {}", log);
    }
    
    // 添加更多日志，触发旧日志删除
    logger.log("新操作1");
    logger.log("新操作2");
    
    println!("\n添加新日志后:");
    println!("当前日志数量: {}", logger.count());
    for log in logger.get_logs() {
        println!("  {}", log);
    }
}

// 缓存系统
use std::collections::HashMap;

struct Cache<K, V> {
    data: RefCell<HashMap<K, V>>,
    access_count: RefCell<HashMap<K, usize>>,
    max_size: usize,
}

impl<K, V> Cache<K, V>
where
    K: Eq + std::hash::Hash + Clone,
    V: Clone,
{
    fn new(max_size: usize) -> Self {
        Cache {
            data: RefCell::new(HashMap::new()),
            access_count: RefCell::new(HashMap::new()),
            max_size,
        }
    }
    
    fn get(&self, key: &K) -> Option<V> {
        // 更新访问计数
        {
            let mut access_count = self.access_count.borrow_mut();
            *access_count.entry(key.clone()).or_insert(0) += 1;
        }
        
        // 获取值
        let data = self.data.borrow();
        data.get(key).cloned()
    }
    
    fn insert(&self, key: K, value: V) {
        let mut data = self.data.borrow_mut();
        
        // 如果缓存已满，移除访问次数最少的项
        if data.len() >= self.max_size && !data.contains_key(&key) {
            self.evict_least_accessed();
        }
        
        data.insert(key.clone(), value);
        
        // 初始化访问计数
        let mut access_count = self.access_count.borrow_mut();
        access_count.entry(key).or_insert(0);
    }
    
    fn evict_least_accessed(&self) {
        let access_count = self.access_count.borrow();
        
        if let Some((least_key, _)) = access_count
            .iter()
            .min_by_key(|(_, &count)| count)
        {
            let key_to_remove = least_key.clone();
            drop(access_count); // 释放借用
            
            let mut data = self.data.borrow_mut();
            data.remove(&key_to_remove);
            
            let mut access_count = self.access_count.borrow_mut();
            access_count.remove(&key_to_remove);
        }
    }
    
    fn len(&self) -> usize {
        self.data.borrow().len()
    }
    
    fn stats(&self) -> Vec<(K, usize)> {
        let access_count = self.access_count.borrow();
        access_count.iter().map(|(k, &v)| (k.clone(), v)).collect()
    }
}

fn cache_demo() {
    println!("\n=== 缓存系统演示 ===");
    
    let cache: Cache<String, i32> = Cache::new(3);
    
    // 插入数据
    cache.insert("a".to_string(), 1);
    cache.insert("b".to_string(), 2);
    cache.insert("c".to_string(), 3);
    
    println!("缓存大小: {}", cache.len());
    
    // 访问数据
    println!("访问 'a': {:?}", cache.get(&"a".to_string()));
    println!("访问 'b': {:?}", cache.get(&"b".to_string()));
    println!("访问 'a': {:?}", cache.get(&"a".to_string())); // 再次访问
    
    // 插入新数据，触发淘汰
    cache.insert("d".to_string(), 4);
    
    println!("插入 'd' 后缓存大小: {}", cache.len());
    
    // 检查哪个被淘汰了
    println!("访问 'a': {:?}", cache.get(&"a".to_string()));
    println!("访问 'b': {:?}", cache.get(&"b".to_string()));
    println!("访问 'c': {:?}", cache.get(&"c".to_string()));
    println!("访问 'd': {:?}", cache.get(&"d".to_string()));
    
    println!("\n访问统计:");
    for (key, count) in cache.stats() {
        println!("  {}: {} 次", key, count);
    }
}

fn main() {
    refcell_basics();
    borrow_check_demo();
    logger_demo();
    cache_demo();
}
```

### RefCell 与 Rc 的组合应用
```rust
use std::rc::Rc;
use std::cell::RefCell;

// 双向链表实现
#[derive(Debug)]
struct Node<T> {
    data: T,
    next: Option<Rc<RefCell<Node<T>>>>,
    prev: Option<Rc<RefCell<Node<T>>>>,
}

impl<T> Node<T> {
    fn new(data: T) -> Rc<RefCell<Self>> {
        Rc::new(RefCell::new(Node {
            data,
            next: None,
            prev: None,
        }))
    }
}

struct DoublyLinkedList<T> {
    head: Option<Rc<RefCell<Node<T>>>>,
    tail: Option<Rc<RefCell<Node<T>>>>,
    length: usize,
}

impl<T> DoublyLinkedList<T>
where
    T: Clone + std::fmt::Debug,
{
    fn new() -> Self {
        DoublyLinkedList {
            head: None,
            tail: None,
            length: 0,
        }
    }
    
    fn push_front(&mut self, data: T) {
        let new_node = Node::new(data);
        
        match self.head.take() {
            Some(old_head) => {
                old_head.borrow_mut().prev = Some(Rc::clone(&new_node));
                new_node.borrow_mut().next = Some(old_head);
                self.head = Some(new_node);
            }
            None => {
                self.head = Some(Rc::clone(&new_node));
                self.tail = Some(new_node);
            }
        }
        
        self.length += 1;
    }
    
    fn push_back(&mut self, data: T) {
        let new_node = Node::new(data);
        
        match self.tail.take() {
            Some(old_tail) => {
                old_tail.borrow_mut().next = Some(Rc::clone(&new_node));
                new_node.borrow_mut().prev = Some(old_tail);
                self.tail = Some(new_node);
            }
            None => {
                self.head = Some(Rc::clone(&new_node));
                self.tail = Some(new_node);
            }
        }
        
        self.length += 1;
    }
    
    fn pop_front(&mut self) -> Option<T> {
        self.head.take().map(|old_head| {
            match old_head.borrow_mut().next.take() {
                Some(new_head) => {
                    new_head.borrow_mut().prev = None;
                    self.head = Some(new_head);
                }
                None => {
                    self.tail = None;
                }
            }
            
            self.length -= 1;
            
            // 这里我们需要从 Rc<RefCell<Node<T>>> 中提取 T
            // 由于可能还有其他引用，我们克隆数据
            old_head.borrow().data.clone()
        })
    }
    
    fn pop_back(&mut self) -> Option<T> {
        self.tail.take().map(|old_tail| {
            match old_tail.borrow_mut().prev.take() {
                Some(new_tail) => {
                    new_tail.borrow_mut().next = None;
                    self.tail = Some(new_tail);
                }
                None => {
                    self.head = None;
                }
            }
            
            self.length -= 1;
            old_tail.borrow().data.clone()
        })
    }
    
    fn len(&self) -> usize {
        self.length
    }
    
    fn is_empty(&self) -> bool {
        self.length == 0
    }
    
    fn print_forward(&self) {
        print!("Forward: ");
        let mut current = self.head.clone();
        
        while let Some(node) = current {
            print!("{:?} ", node.borrow().data);
            current = node.borrow().next.clone();
        }
        println!();
    }
    
    fn print_backward(&self) {
        print!("Backward: ");
        let mut current = self.tail.clone();
        
        while let Some(node) = current {
            print!("{:?} ", node.borrow().data);
            current = node.borrow().prev.clone();
        }
        println!();
    }
}

fn doubly_linked_list_demo() {
    println!("=== 双向链表演示 ===");
    
    let mut list = DoublyLinkedList::new();
    
    // 添加元素
    list.push_back(1);
    list.push_back(2);
    list.push_back(3);
    list.push_front(0);
    
    println!("列表长度: {}", list.len());
    list.print_forward();
    list.print_backward();
    
    // 移除元素
    println!("\n移除操作:");
    if let Some(value) = list.pop_front() {
        println!("从前面移除: {}", value);
    }
    
    if let Some(value) = list.pop_back() {
        println!("从后面移除: {}", value);
    }
    
    println!("移除后列表长度: {}", list.len());
    list.print_forward();
    list.print_backward();
}

// 图结构实现
#[derive(Debug, Clone)]
struct GraphNode<T> {
    data: T,
    neighbors: RefCell<Vec<Rc<GraphNode<T>>>>,
}

impl<T> GraphNode<T> {
    fn new(data: T) -> Rc<Self> {
        Rc::new(GraphNode {
            data,
            neighbors: RefCell::new(Vec::new()),
        })
    }
    
    fn add_neighbor(&self, neighbor: Rc<GraphNode<T>>) {
        self.neighbors.borrow_mut().push(neighbor);
    }
    
    fn get_neighbors(&self) -> Vec<Rc<GraphNode<T>>> {
        self.neighbors.borrow().clone()
    }
    
    fn neighbor_count(&self) -> usize {
        self.neighbors.borrow().len()
    }
}

struct Graph<T> {
    nodes: Vec<Rc<GraphNode<T>>>,
}

impl<T> Graph<T>
where
    T: Clone + std::fmt::Debug + PartialEq,
{
    fn new() -> Self {
        Graph {
            nodes: Vec::new(),
        }
    }
    
    fn add_node(&mut self, data: T) -> Rc<GraphNode<T>> {
        let node = GraphNode::new(data);
        self.nodes.push(Rc::clone(&node));
        node
    }
    
    fn add_edge(&self, from: &Rc<GraphNode<T>>, to: &Rc<GraphNode<T>>) {
        from.add_neighbor(Rc::clone(to));
    }
    
    fn add_bidirectional_edge(&self, node1: &Rc<GraphNode<T>>, node2: &Rc<GraphNode<T>>) {
        node1.add_neighbor(Rc::clone(node2));
        node2.add_neighbor(Rc::clone(node1));
    }
    
    fn print_graph(&self) {
        println!("图结构:");
        for node in &self.nodes {
            print!("节点 {:?} -> ", node.data);
            for neighbor in node.get_neighbors() {
                print!("{:?} ", neighbor.data);
            }
            println!();
        }
    }
    
    fn dfs(&self, start: &Rc<GraphNode<T>>) -> Vec<T> {
        let mut visited = std::collections::HashSet::new();
        let mut result = Vec::new();
        
        self.dfs_helper(start, &mut visited, &mut result);
        result
    }
    
    fn dfs_helper(
        &self,
        node: &Rc<GraphNode<T>>,
        visited: &mut std::collections::HashSet<*const GraphNode<T>>,
        result: &mut Vec<T>,
    ) {
        let node_ptr = node.as_ref() as *const GraphNode<T>;
        
        if visited.contains(&node_ptr) {
            return;
        }
        
        visited.insert(node_ptr);
        result.push(node.data.clone());
        
        for neighbor in node.get_neighbors() {
            self.dfs_helper(&neighbor, visited, result);
        }
    }
}

fn graph_demo() {
    println!("\n=== 图结构演示 ===");
    
    let mut graph = Graph::new();
    
    // 创建节点
    let node_a = graph.add_node("A");
    let node_b = graph.add_node("B");
    let node_c = graph.add_node("C");
    let node_d = graph.add_node("D");
    
    // 添加边
    graph.add_edge(&node_a, &node_b);
    graph.add_edge(&node_a, &node_c);
    graph.add_edge(&node_b, &node_d);
    graph.add_edge(&node_c, &node_d);
    graph.add_bidirectional_edge(&node_b, &node_c);
    
    graph.print_graph();
    
    println!("\n节点统计:");
    for node in &graph.nodes {
        println!("节点 {:?} 有 {} 个邻居", node.data, node.neighbor_count());
    }
    
    println!("\n从节点 A 开始的 DFS 遍历:");
    let dfs_result = graph.dfs(&node_a);
    println!("遍历顺序: {:?}", dfs_result);
}

fn main() {
    doubly_linked_list_demo();
    graph_demo();
}
```

## Weak<T> - 弱引用

### 避免循环引用
```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

// 父子关系的树结构
#[derive(Debug)]
struct TreeNode {
    value: i32,
    children: RefCell<Vec<Rc<TreeNode>>>,
    parent: RefCell<Weak<TreeNode>>,
}

impl TreeNode {
    fn new(value: i32) -> Rc<Self> {
        Rc::new(TreeNode {
            value,
            children: RefCell::new(Vec::new()),
            parent: RefCell::new(Weak::new()),
        })
    }
    
    fn add_child(parent: &Rc<TreeNode>, child: &Rc<TreeNode>) {
        parent.children.borrow_mut().push(Rc::clone(child));
        *child.parent.borrow_mut() = Rc::downgrade(parent);
    }
    
    fn get_parent(&self) -> Option<Rc<TreeNode>> {
        self.parent.borrow().upgrade()
    }
    
    fn print_tree(&self, depth: usize) {
        let indent = "  ".repeat(depth);
        println!("{}TreeNode({})", indent, self.value);
        
        for child in self.children.borrow().iter() {
            child.print_tree(depth + 1);
        }
    }
    
    fn print_path_to_root(&self) -> Vec<i32> {
        let mut path = vec![self.value];
        let mut current = self.get_parent();
        
        while let Some(parent) = current {
            path.push(parent.value);
            current = parent.get_parent();
        }
        
        path.reverse();
        path
    }
    
    fn count_ancestors(&self) -> usize {
        let mut count = 0;
        let mut current = self.get_parent();
        
        while let Some(parent) = current {
            count += 1;
            current = parent.get_parent();
        }
        
        count
    }
    
    fn find_root(&self) -> Rc<TreeNode> {
        let mut current = Rc::new(TreeNode {
            value: self.value,
            children: RefCell::new(self.children.borrow().clone()),
            parent: RefCell::new(self.parent.borrow().clone()),
        });
        
        // 这里需要一个更好的方法来获取当前节点的 Rc
        // 在实际应用中，通常会在结构中保存对自身的弱引用
        while let Some(parent) = current.get_parent() {
            current = parent;
        }
        
        current
    }
}

fn tree_demo() {
    println!("=== 树结构演示 ===");
    
    let root = TreeNode::new(1);
    let child1 = TreeNode::new(2);
    let child2 = TreeNode::new(3);
    let grandchild1 = TreeNode::new(4);
    let grandchild2 = TreeNode::new(5);
    
    // 构建树结构
    TreeNode::add_child(&root, &child1);
    TreeNode::add_child(&root, &child2);
    TreeNode::add_child(&child1, &grandchild1);
    TreeNode::add_child(&child1, &grandchild2);
    
    println!("树结构:");
    root.print_tree(0);
    
    // 测试父子关系
    println!("\n父子关系测试:");
    if let Some(parent) = grandchild1.get_parent() {
        println!("节点 {} 的父节点是 {}", grandchild1.value, parent.value);
    }
    
    println!("节点 {} 到根的路径: {:?}", grandchild1.value, grandchild1.print_path_to_root());
    println!("节点 {} 的祖先数量: {}", grandchild1.value, grandchild1.count_ancestors());
    
    // 引用计数信息
    println!("\n引用计数信息:");
    println!("root 强引用计数: {}", Rc::strong_count(&root));
    println!("child1 强引用计数: {}", Rc::strong_count(&child1));
    println!("grandchild1 强引用计数: {}", Rc::strong_count(&grandchild1));
    
    // 弱引用计数
    println!("root 弱引用计数: {}", Rc::weak_count(&root));
    println!("child1 弱引用计数: {}", Rc::weak_count(&child1));
}

// 观察者模式使用弱引用
trait Observer {
    fn notify(&self, message: &str);
    fn id(&self) -> usize;
}

struct Subject {
    observers: RefCell<Vec<Weak<dyn Observer>>>,
    state: RefCell<String>,
}

impl Subject {
    fn new() -> Rc<Self> {
        Rc::new(Subject {
            observers: RefCell::new(Vec::new()),
            state: RefCell::new("初始状态".to_string()),
        })
    }
    
    fn attach(&self, observer: &Rc<dyn Observer>) {
        self.observers.borrow_mut().push(Rc::downgrade(observer));
    }
    
    fn detach(&self, observer_id: usize) {
        let mut observers = self.observers.borrow_mut();
        observers.retain(|weak_obs| {
            if let Some(obs) = weak_obs.upgrade() {
                obs.id() != observer_id
            } else {
                false // 移除已经被丢弃的观察者
            }
        });
    }
    
    fn notify(&self) {
        let state = self.state.borrow();
        let mut observers = self.observers.borrow_mut();
        
        // 清理已经被丢弃的观察者，并通知存活的观察者
        observers.retain(|weak_obs| {
            if let Some(obs) = weak_obs.upgrade() {
                obs.notify(&state);
                true
            } else {
                false
            }
        });
    }
    
    fn set_state(&self, new_state: String) {
        *self.state.borrow_mut() = new_state;
        self.notify();
    }
    
    fn observer_count(&self) -> usize {
        let observers = self.observers.borrow();
        observers.iter().filter(|weak_obs| weak_obs.upgrade().is_some()).count()
    }
    
    fn cleanup_dead_observers(&self) {
        let mut observers = self.observers.borrow_mut();
        observers.retain(|weak_obs| weak_obs.upgrade().is_some());
    }
}

struct ConcreteObserver {
    id: usize,
    name: String,
}

impl ConcreteObserver {
    fn new(id: usize, name: String) -> Rc<Self> {
        Rc::new(ConcreteObserver { id, name })
    }
}

impl Observer for ConcreteObserver {
    fn notify(&self, message: &str) {
        println!("观察者 {} ({}) 收到通知: {}", self.id, self.name, message);
    }
    
    fn id(&self) -> usize {
        self.id
    }
}

fn observer_weak_demo() {
    println!("\n=== 弱引用观察者模式演示 ===");
    
    let subject = Subject::new();
    
    let observer1 = ConcreteObserver::new(1, "日志记录器".to_string());
    let observer2 = ConcreteObserver::new(2, "邮件通知".to_string());
    
    subject.attach(&observer1);
    subject.attach(&observer2);
    
    println!("当前观察者数量: {}", subject.observer_count());
    
    // 状态变化
    subject.set_state("用户登录".to_string());
    
    // 丢弃一个观察者
    println!("\n丢弃观察者1:");
    drop(observer1);
    
    // 再次通知（会自动清理死亡的观察者）
    subject.set_state("数据更新".to_string());
    
    println!("清理后观察者数量: {}", subject.observer_count());
    
    // 手动清理
    subject.cleanup_dead_observers();
    println!("手动清理后观察者数量: {}", subject.observer_count());
    
    // 最后一次通知
    subject.set_state("系统关闭".to_string());
}

// 缓存系统使用弱引用
struct CacheEntry<T> {
    value: T,
    access_count: RefCell<usize>,
}

struct WeakCache<K, T> {
    entries: RefCell<std::collections::HashMap<K, Weak<CacheEntry<T>>>>,
}

impl<K, T> WeakCache<K, T>
where
    K: Eq + std::hash::Hash + Clone,
    T: Clone,
{
    fn new() -> Self {
        WeakCache {
            entries: RefCell::new(std::collections::HashMap::new()),
        }
    }
    
    fn get_or_create<F>(&self, key: K, factory: F) -> Rc<CacheEntry<T>>
    where
        F: FnOnce() -> T,
    {
        let mut entries = self.entries.borrow_mut();
        
        // 尝试从缓存获取
        if let Some(weak_entry) = entries.get(&key) {
            if let Some(entry) = weak_entry.upgrade() {
                *entry.access_count.borrow_mut() += 1;
                return entry;
            }
        }
        
        // 创建新条目
        let entry = Rc::new(CacheEntry {
            value: factory(),
            access_count: RefCell::new(1),
        });
        
        entries.insert(key, Rc::downgrade(&entry));
        entry
    }
    
    fn cleanup(&self) {
        let mut entries = self.entries.borrow_mut();
        entries.retain(|_, weak_entry| weak_entry.upgrade().is_some());
    }
    
    fn len(&self) -> usize {
        self.cleanup();
        self.entries.borrow().len()
    }
    
    fn stats(&self) -> Vec<(K, usize)> {
        let entries = self.entries.borrow();
        entries
            .iter()
            .filter_map(|(k, weak_entry)| {
                weak_entry.upgrade().map(|entry| {
                    (k.clone(), *entry.access_count.borrow())
                })
            })
            .collect()
    }
}

fn weak_cache_demo() {
    println!("\n=== 弱引用缓存演示 ===");
    
    let cache: WeakCache<String, String> = WeakCache::new();
    
    // 创建一些缓存条目
    let entry1 = cache.get_or_create("key1".to_string(), || "value1".to_string());
    let entry2 = cache.get_or_create("key2".to_string(), || "value2".to_string());
    
    println!("缓存大小: {}", cache.len());
    
    // 多次访问
    let _entry1_again = cache.get_or_create("key1".to_string(), || "should not create".to_string());
    let _entry1_third = cache.get_or_create("key1".to_string(), || "should not create".to_string());
    
    println!("访问统计:");
    for (key, count) in cache.stats() {
        println!("  {}: {} 次访问", key, count);
    }
    
    // 丢弃强引用
    println!("\n丢弃 entry2 的强引用:");
    drop(entry2);
    
    println!("丢弃后缓存大小: {}", cache.len());
    
    // 尝试再次获取已丢弃的条目
    let entry2_new = cache.get_or_create("key2".to_string(), || "new value2".to_string());
    println!("重新创建 key2，值: {}", entry2_new.value);
    
    println!("最终访问统计:");
    for (key, count) in cache.stats() {
        println!("  {}: {} 次访问", key, count);
    }
}

fn main() {
    tree_demo();
    observer_weak_demo();
    weak_cache_demo();
}
```

## 自定义智能指针

### 实现自己的智能指针
```rust
use std::ops::{Deref, DerefMut};
use std::fmt;

// 自定义 Box 实现
struct MyBox<T> {
    data: *mut T,
}

impl<T> MyBox<T> {
    fn new(value: T) -> Self {
        let boxed = Box::new(value);
        let ptr = Box::into_raw(boxed);
        MyBox { data: ptr }
    }
    
    fn into_inner(self) -> T {
        let value = unsafe { *self.data };
        std::mem::forget(self); // 防止 Drop 被调用
        value
    }
}

impl<T> Deref for MyBox<T> {
    type Target = T;
    
    fn deref(&self) -> &Self::Target {
        unsafe { &*self.data }
    }
}

impl<T> DerefMut for MyBox<T> {
    fn deref_mut(&mut self) -> &mut Self::Target {
        unsafe { &mut *self.data }
    }
}

impl<T> Drop for MyBox<T> {
    fn drop(&mut self) {
        unsafe {
            let _ = Box::from_raw(self.data);
        }
    }
}

impl<T: fmt::Debug> fmt::Debug for MyBox<T> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "MyBox({:?})", **self)
    }
}

// 引用计数智能指针
use std::sync::atomic::{AtomicUsize, Ordering};

struct MyRc<T> {
    data: *const RcInner<T>,
}

struct RcInner<T> {
    value: T,
    ref_count: AtomicUsize,
}

impl<T> MyRc<T> {
    fn new(value: T) -> Self {
        let inner = Box::new(RcInner {
            value,
            ref_count: AtomicUsize::new(1),
        });
        
        MyRc {
            data: Box::into_raw(inner),
        }
    }
    
    fn strong_count(&self) -> usize {
        unsafe { (*self.data).ref_count.load(Ordering::SeqCst) }
    }
}

impl<T> Clone for MyRc<T> {
    fn clone(&self) -> Self {
        unsafe {
            (*self.data).ref_count.fetch_add(1, Ordering::SeqCst);
        }
        
        MyRc { data: self.data }
    }
}

impl<T> Deref for MyRc<T> {
    type Target = T;
    
    fn deref(&self) -> &Self::Target {
        unsafe { &(*self.data).value }
    }
}

impl<T> Drop for MyRc<T> {
    fn drop(&mut self) {
        unsafe {
            let old_count = (*self.data).ref_count.fetch_sub(1, Ordering::SeqCst);
            
            if old_count == 1 {
                // 最后一个引用，释放内存
                let _ = Box::from_raw(self.data as *mut RcInner<T>);
            }
        }
    }
}

impl<T: fmt::Debug> fmt::Debug for MyRc<T> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "MyRc({:?})", **self)
    }
}

// 带有生命周期管理的智能指针
struct LifetimeBox<'a, T> {
    data: Box<T>,
    _marker: std::marker::PhantomData<&'a T>,
}

impl<'a, T> LifetimeBox<'a, T> {
    fn new(value: T) -> Self {
        LifetimeBox {
            data: Box::new(value),
            _marker: std::marker::PhantomData,
        }
    }
    
    fn get_ref(&self) -> &T {
        &self.data
    }
    
    fn get_mut(&mut self) -> &mut T {
        &mut self.data
    }
}

impl<'a, T> Deref for LifetimeBox<'a, T> {
    type Target = T;
    
    fn deref(&self) -> &Self::Target {
        &self.data
    }
}

impl<'a, T> DerefMut for LifetimeBox<'a, T> {
    fn deref_mut(&mut self) -> &mut Self::Target {
        &mut self.data
    }
}

fn custom_smart_pointers_demo() {
    println!("=== 自定义智能指针演示 ===");
    
    // MyBox 测试
    println!("MyBox 测试:");
    let mut my_box = MyBox::new(42);
    println!("MyBox 值: {:?}", my_box);
    
    *my_box = 100;
    println!("修改后: {:?}", my_box);
    
    let value = my_box.into_inner();
    println!("提取的值: {}", value);
    
    // MyRc 测试
    println!("\nMyRc 测试:");
    let rc1 = MyRc::new(vec![1, 2, 3]);
    println!("rc1: {:?}, 引用计数: {}", rc1, rc1.strong_count());
    
    let rc2 = rc1.clone();
    println!("克隆后 rc1 引用计数: {}", rc1.strong_count());
    println!("rc2: {:?}, 引用计数: {}", rc2, rc2.strong_count());
    
    drop(rc1);
    println!("丢弃 rc1 后 rc2 引用计数: {}", rc2.strong_count());
    
    // LifetimeBox 测试
    println!("\nLifetimeBox 测试:");
    let mut lifetime_box = LifetimeBox::new(String::from("Hello"));
    println!("LifetimeBox 值: {}", *lifetime_box);
    
    lifetime_box.push_str(", World!");
    println!("修改后: {}", *lifetime_box);
}

// 智能指针组合使用
use std::rc::Rc;
use std::cell::RefCell;

struct SmartContainer<T> {
    data: Rc<RefCell<Vec<T>>>,
    observers: Vec<Box<dyn Fn(&[T])>>,
}

impl<T> SmartContainer<T>
where
    T: Clone + fmt::Debug,
{
    fn new() -> Self {
        SmartContainer {
            data: Rc::new(RefCell::new(Vec::new())),
            observers: Vec::new(),
        }
    }
    
    fn add_observer<F>(&mut self, observer: F)
    where
        F: Fn(&[T]) + 'static,
    {
        self.observers.push(Box::new(observer));
    }
    
    fn push(&mut self, item: T) {
        self.data.borrow_mut().push(item);
        self.notify_observers();
    }
    
    fn pop(&mut self) -> Option<T> {
        let result = self.data.borrow_mut().pop();
        if result.is_some() {
            self.notify_observers();
        }
        result
    }
    
    fn get_shared_data(&self) -> Rc<RefCell<Vec<T>>> {
        Rc::clone(&self.data)
    }
    
    fn len(&self) -> usize {
        self.data.borrow().len()
    }
    
    fn notify_observers(&self) {
        let data = self.data.borrow();
        for observer in &self.observers {
            observer(&data);
        }
    }
}

fn smart_container_demo() {
    println!("\n=== 智能容器演示 ===");
    
    let mut container = SmartContainer::new();
    
    // 添加观察者
    container.add_observer(|data| {
        println!("观察者1: 容器大小变为 {}", data.len());
    });
    
    container.add_observer(|data| {
        if !data.is_empty() {
            println!("观察者2: 最后一个元素是 {:?}", data.last().unwrap());
        }
    });
    
    // 操作容器
    container.push(1);
    container.push(2);
    container.push(3);
    
    println!("当前容器大小: {}", container.len());
    
    // 获取共享数据
    let shared_data = container.get_shared_data();
    {
        let data = shared_data.borrow();
        println!("共享数据: {:?}", *data);
    }
    
    // 弹出元素
    if let Some(value) = container.pop() {
        println!("弹出的值: {}", value);
    }
    
    // 通过共享引用修改数据
    shared_data.borrow_mut().push(4);
    container.notify_observers(); // 手动通知
}

fn main() {
    custom_smart_pointers_demo();
    smart_container_demo();
}
```

## 总结和最佳实践

### 智能指针选择指南
```rust
fn smart_pointer_guide() {
    println!("=== 智能指针选择指南 ===");
    
    // 1. Box<T> - 堆分配单一所有权
    println!("1. Box<T> 适用场景:");
    println!("   - 大型数据结构");
    println!("   - 递归数据结构");
    println!("   - trait 对象");
    println!("   - 确定大小的堆分配");
    
    // 2. Rc<T> - 单线程共享所有权
    println!("\n2. Rc<T> 适用场景:");
    println!("   - 单线程环境");
    println!("   - 多个所有者共享数据");
    println!("   - 图结构、树结构");
    println!("   - 只读共享数据");
    
    // 3. Arc<T> - 多线程共享所有权
    println!("\n3. Arc<T> 适用场景:");
    println!("   - 多线程环境");
    println!("   - 线程间共享数据");
    println!("   - 配置、缓存系统");
    println!("   - 只读共享数据");
    
    // 4. RefCell<T> - 内部可变性
    println!("\n4. RefCell<T> 适用场景:");
    println!("   - 单线程环境");
    println!("   - 需要内部可变性");
    println!("   - 运行时借用检查");
    println!("   - 与 Rc 组合使用");
    
    // 5. Weak<T> - 弱引用
    println!("\n5. Weak<T> 适用场景:");
    println!("   - 避免循环引用");
    println!("   - 父子关系");
    println!("   - 观察者模式");
    println!("   - 缓存系统");
}

// 性能比较
use std::time::Instant;

fn performance_comparison() {
    println!("\n=== 性能比较 ===");
    
    let iterations = 1_000_000;
    
    // Box 性能测试
    let start = Instant::now();
    for i in 0..iterations {
        let _boxed = Box::new(i);
    }
    let box_time = start.elapsed();
    
    // Rc 性能测试
    let start = Instant::now();
    for i in 0..iterations {
        let rc = Rc::new(i);
        let _clone = Rc::clone(&rc);
    }
    let rc_time = start.elapsed();
    
    // RefCell 性能测试
    let start = Instant::now();
    let refcell = RefCell::new(0);
    for i in 0..iterations {
        *refcell.borrow_mut() = i;
    }
    let refcell_time = start.elapsed();
    
    println!("性能测试结果 ({} 次迭代):", iterations);
    println!("  Box:     {:?}", box_time);
    println!("  Rc:      {:?}", rc_time);
    println!("  RefCell: {:?}", refcell_time);
}

// 内存使用分析
fn memory_analysis() {
    println!("\n=== 内存使用分析 ===");
    
    println!("智能指针内存开销:");
    println!("  Box<T>:     {} bytes (指针大小)", std::mem::size_of::<Box<i32>>());
    println!("  Rc<T>:      {} bytes (指针 + 引用计数)", std::mem::size_of::<Rc<i32>>());
    println!("  RefCell<T>: {} bytes (数据 + 借用标志)", std::mem::size_of::<RefCell<i32>>());
    
    // 组合使用的内存开销
    type SharedMutable = Rc<RefCell<i32>>;
    println!("  Rc<RefCell<T>>: {} bytes", std::mem::size_of::<SharedMutable>());
}

// 常见陷阱和解决方案
fn common_pitfalls() {
    println!("\n=== 常见陷阱和解决方案 ===");
    
    println!("1. 循环引用:");
    println!("   问题: Rc<RefCell<T>> 可能导致内存泄漏");
    println!("   解决: 使用 Weak<T> 打破循环");
    
    println!("\n2. RefCell 运行时 panic:");
    println!("   问题: 违反借用规则导致 panic");
    println!("   解决: 使用 try_borrow() 和 try_borrow_mut()");
    
    println!("\n3. 过度使用智能指针:");
    println!("   问题: 不必要的性能开销");
    println!("   解决: 优先使用引用和生命周期");
    
    println!("\n4. 线程安全问题:");
    println!("   问题: Rc<RefCell<T>> 不是线程安全的");
    println!("   解决: 使用 Arc<Mutex<T>> 或 Arc<RwLock<T>>");
}

fn main() {
    smart_pointer_guide();
    performance_comparison();
    memory_analysis();
    common_pitfalls();
}
```

### 最佳实践总结

1. **选择合适的智能指针**
   - 单一所有权：使用 `Box<T>`
   - 单线程共享：使用 `Rc<T>`
   - 多线程共享：使用 `Arc<T>`
   - 内部可变性：使用 `RefCell<T>`
   - 避免循环引用：使用 `Weak<T>`

2. **性能考虑**
   - `Box<T>` 开销最小
   - `Rc<T>` 有引用计数开销
   - `RefCell<T>` 有运行时检查开销
   - 组合使用会增加内存和性能开销

3. **安全使用**
   - 避免 `RefCell` 的运行时 panic
   - 使用 `Weak<T>` 防止循环引用
   - 在多线程环境中使用线程安全的智能指针

4. **设计原则**
   - 优先使用借用和生命周期
   - 只在必要时使用智能指针
   - 保持所有权结构简单清晰

## 下一节预告

下一节我们将学习 **Rust 异步编程** - 深入了解 async/await、Future、Stream 和异步运行时！

---
*记住：智能指针是 Rust 内存管理的重要工具，选择合适的智能指针类型对程序的性能和安全性至关重要！*