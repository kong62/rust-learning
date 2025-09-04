# Rust 教程 09：闭包

## 闭包概述

闭包是可以捕获其环境的匿名函数。它们类似于函数，但语法更简洁，并且可以访问定义时所在作用域的变量。闭包在函数式编程和迭代器中广泛使用。

```rust
fn main() {
    let x = 10;
    
    // 闭包可以捕获环境中的变量
    let add_x = |y| x + y;
    
    println!("5 + {} = {}", x, add_x(5));  // 输出: 5 + 10 = 15
    
    // 闭包也可以用于迭代器
    let numbers = vec![1, 2, 3, 4, 5];
    let doubled: Vec<i32> = numbers.iter().map(|n| n * 2).collect();
    println!("翻倍后: {:?}", doubled);
}
```

## 闭包语法

### 基本语法形式
```rust
fn main() {
    // 完整形式：指定参数和返回类型
    let add_full = |x: i32, y: i32| -> i32 { x + y };
    
    // 简化形式：类型推断
    let add_simple = |x, y| x + y;
    
    // 单个参数可以省略括号
    let square = |x| x * x;
    
    // 无参数闭包
    let get_42 = || 42;
    
    // 多行闭包
    let complex = |x: i32| {
        let doubled = x * 2;
        let squared = doubled * doubled;
        squared + 1
    };
    
    println!("add_full(3, 4) = {}", add_full(3, 4));
    println!("add_simple(5, 6) = {}", add_simple(5, 6));
    println!("square(7) = {}", square(7));
    println!("get_42() = {}", get_42());
    println!("complex(3) = {}", complex(3));
}
```

### 类型推断
```rust
fn main() {
    // 编译器会根据使用情况推断类型
    let closure = |x| x + 1;
    
    // 第一次使用确定了类型
    let result1 = closure(5);  // x 被推断为 i32
    println!("结果1: {}", result1);
    
    // 后续使用必须保持相同类型
    let result2 = closure(10);
    println!("结果2: {}", result2);
    
    // 这会编译错误，因为类型已经确定为 i32
    // let result3 = closure(3.14);  // 错误！
}
```

## 捕获环境

### 三种捕获方式
```rust
fn main() {
    let x = 10;
    let mut y = 20;
    let z = String::from("hello");
    
    // 1. 不可变借用 (Fn)
    let borrow_closure = || println!("x = {}", x);
    borrow_closure();
    println!("x 仍然可用: {}", x);  // x 仍然可用
    
    // 2. 可变借用 (FnMut)
    let mut mutate_closure = || {
        y += 1;
        println!("y = {}", y);
    };
    mutate_closure();
    // println!("y = {}", y);  // 在闭包存在期间不能使用 y
    
    // 3. 获取所有权 (FnOnce)
    let move_closure = || {
        println!("z = {}", z);
        z  // 返回 z，转移所有权
    };
    let moved_z = move_closure();
    println!("moved z = {}", moved_z);
    // println!("z = {}", z);  // 错误！z 已被移动
}
```

### move 关键字
```rust
fn main() {
    let x = 10;
    let s = String::from("hello");
    
    // 不使用 move：借用
    let borrow_closure = || println!("借用: x = {}, s = {}", x, s);
    borrow_closure();
    println!("原始值仍可用: x = {}, s = {}", x, s);
    
    // 使用 move：强制获取所有权
    let move_closure = move || {
        println!("移动: x = {}, s = {}", x, s);
        // x 和 s 都被移动到闭包中
    };
    move_closure();
    
    println!("x 仍可用: {}", x);  // i32 实现了 Copy，所以仍可用
    // println!("s = {}", s);  // 错误！String 被移动了
}
```

### 闭包作为返回值
```rust
// 返回闭包需要使用 Box
fn make_adder(x: i32) -> Box<dyn Fn(i32) -> i32> {
    Box::new(move |y| x + y)
}

fn make_counter() -> Box<dyn FnMut() -> i32> {
    let mut count = 0;
    Box::new(move || {
        count += 1;
        count
    })
}

fn main() {
    let add_5 = make_adder(5);
    println!("add_5(10) = {}", add_5(10));
    
    let mut counter = make_counter();
    println!("计数: {}", counter());  // 1
    println!("计数: {}", counter());  // 2
    println!("计数: {}", counter());  // 3
}
```

## 闭包 trait

### Fn、FnMut、FnOnce
```rust
// 接受 Fn 闭包的函数
fn call_fn<F>(f: F) 
where 
    F: Fn() -> i32,
{
    println!("调用 Fn: {}", f());
    println!("再次调用 Fn: {}", f());  // 可以多次调用
}

// 接受 FnMut 闭包的函数
fn call_fn_mut<F>(mut f: F) 
where 
    F: FnMut() -> i32,
{
    println!("调用 FnMut: {}", f());
    println!("再次调用 FnMut: {}", f());  // 可以多次调用
}

// 接受 FnOnce 闭包的函数
fn call_fn_once<F>(f: F) 
where 
    F: FnOnce() -> i32,
{
    println!("调用 FnOnce: {}", f());
    // println!("再次调用: {}", f());  // 错误！只能调用一次
}

fn main() {
    let x = 10;
    
    // Fn 闭包：只读捕获
    let fn_closure = || x;
    call_fn(fn_closure);
    
    // FnMut 闭包：可变捕获
    let mut count = 0;
    let fn_mut_closure = || {
        count += 1;
        count
    };
    call_fn_mut(fn_mut_closure);
    
    // FnOnce 闭包：获取所有权
    let s = String::from("hello");
    let fn_once_closure = || {
        println!("消费字符串: {}", s);
        s.len()  // 返回长度，消费 s
    };
    call_fn_once(fn_once_closure);
}
```

### 闭包作为参数
```rust
fn apply_operation<F>(numbers: &[i32], op: F) -> Vec<i32>
where
    F: Fn(i32) -> i32,
{
    numbers.iter().map(|&x| op(x)).collect()
}

fn filter_and_transform<F, P>(numbers: &[i32], predicate: P, transform: F) -> Vec<i32>
where
    F: Fn(i32) -> i32,
    P: Fn(i32) -> bool,
{
    numbers
        .iter()
        .filter(|&&x| predicate(x))
        .map(|&x| transform(x))
        .collect()
}

fn main() {
    let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    
    // 使用闭包进行操作
    let squared = apply_operation(&numbers, |x| x * x);
    println!("平方: {:?}", squared);
    
    let doubled = apply_operation(&numbers, |x| x * 2);
    println!("翻倍: {:?}", doubled);
    
    // 组合过滤和转换
    let even_cubed = filter_and_transform(
        &numbers,
        |x| x % 2 == 0,  // 过滤偶数
        |x| x * x * x,   // 立方
    );
    println!("偶数的立方: {:?}", even_cubed);
}
```

## 闭包与迭代器

### 常用迭代器方法中的闭包
```rust
fn main() {
    let words = vec!["apple", "banana", "cherry", "date", "elderberry"];
    
    // map：转换每个元素
    let lengths: Vec<usize> = words
        .iter()
        .map(|word| word.len())
        .collect();
    println!("单词长度: {:?}", lengths);
    
    // filter：过滤元素
    let long_words: Vec<&str> = words
        .iter()
        .filter(|word| word.len() > 5)
        .cloned()
        .collect();
    println!("长单词: {:?}", long_words);
    
    // find：查找元素
    let found = words
        .iter()
        .find(|word| word.starts_with('c'));
    println!("以 'c' 开头的单词: {:?}", found);
    
    // any 和 all：条件检查
    let has_long = words.iter().any(|word| word.len() > 8);
    let all_lowercase = words.iter().all(|word| {
        word.chars().all(|c| c.is_lowercase())
    });
    
    println!("有长单词: {}", has_long);
    println!("全部小写: {}", all_lowercase);
}
```

### 复杂的迭代器链
```rust
#[derive(Debug)]
struct Product {
    name: String,
    price: f64,
    category: String,
    in_stock: bool,
}

impl Product {
    fn new(name: &str, price: f64, category: &str, in_stock: bool) -> Self {
        Self {
            name: name.to_string(),
            price,
            category: category.to_string(),
            in_stock,
        }
    }
}

fn main() {
    let products = vec![
        Product::new("笔记本电脑", 5000.0, "电子产品", true),
        Product::new("鼠标", 50.0, "电子产品", true),
        Product::new("键盘", 200.0, "电子产品", false),
        Product::new("咖啡杯", 25.0, "生活用品", true),
        Product::new("书籍", 30.0, "图书", true),
        Product::new("台灯", 150.0, "生活用品", false),
    ];
    
    // 复杂的过滤和转换链
    let affordable_electronics: Vec<String> = products
        .iter()
        .filter(|product| product.category == "电子产品")  // 电子产品
        .filter(|product| product.in_stock)               // 有库存
        .filter(|product| product.price < 1000.0)         // 价格小于1000
        .map(|product| format!("{} - ¥{:.2}", product.name, product.price))
        .collect();
    
    println!("实惠的电子产品:");
    for item in affordable_electronics {
        println!("  {}", item);
    }
    
    // 按类别分组并计算平均价格
    use std::collections::HashMap;
    let category_avg_price: HashMap<String, f64> = products
        .iter()
        .fold(HashMap::new(), |mut acc, product| {
            let entry = acc.entry(product.category.clone()).or_insert_with(Vec::new);
            entry.push(product.price);
            acc
        })
        .into_iter()
        .map(|(category, prices)| {
            let avg = prices.iter().sum::<f64>() / prices.len() as f64;
            (category, avg)
        })
        .collect();
    
    println!("\n各类别平均价格:");
    for (category, avg_price) in category_avg_price {
        println!("  {}: ¥{:.2}", category, avg_price);
    }
}
```

## 高阶函数

### 函数返回闭包
```rust
fn make_multiplier(factor: i32) -> impl Fn(i32) -> i32 {
    move |x| x * factor
}

fn make_validator(min: i32, max: i32) -> impl Fn(i32) -> bool {
    move |value| value >= min && value <= max
}

fn compose<F, G, A, B, C>(f: F, g: G) -> impl Fn(A) -> C
where
    F: Fn(A) -> B,
    G: Fn(B) -> C,
{
    move |x| g(f(x))
}

fn main() {
    // 创建乘法器
    let double = make_multiplier(2);
    let triple = make_multiplier(3);
    
    println!("double(5) = {}", double(5));
    println!("triple(4) = {}", triple(4));
    
    // 创建验证器
    let is_valid_age = make_validator(0, 120);
    let is_valid_percentage = make_validator(0, 100);
    
    println!("25岁有效: {}", is_valid_age(25));
    println!("150岁有效: {}", is_valid_age(150));
    println!("85%有效: {}", is_valid_percentage(85));
    
    // 函数组合
    let add_one = |x| x + 1;
    let square = |x| x * x;
    let add_one_then_square = compose(add_one, square);
    
    println!("(5+1)² = {}", add_one_then_square(5));  // (5+1)² = 36
}
```

### 闭包作为配置
```rust
struct DataProcessor<F>
where
    F: Fn(&str) -> String,
{
    transformer: F,
}

impl<F> DataProcessor<F>
where
    F: Fn(&str) -> String,
{
    fn new(transformer: F) -> Self {
        Self { transformer }
    }
    
    fn process(&self, data: &[&str]) -> Vec<String> {
        data.iter()
            .map(|&item| (self.transformer)(item))
            .collect()
    }
}

fn main() {
    let data = vec!["hello", "world", "rust", "programming"];
    
    // 不同的处理器配置
    let uppercase_processor = DataProcessor::new(|s| s.to_uppercase());
    let length_processor = DataProcessor::new(|s| format!("{}({})", s, s.len()));
    let reverse_processor = DataProcessor::new(|s| s.chars().rev().collect());
    
    println!("大写: {:?}", uppercase_processor.process(&data));
    println!("长度: {:?}", length_processor.process(&data));
    println!("反转: {:?}", reverse_processor.process(&data));
}
```

## 实用闭包示例

### 事件处理系统
```rust
type EventHandler = Box<dyn Fn(&str) -> ()>;

struct EventSystem {
    handlers: std::collections::HashMap<String, Vec<EventHandler>>,
}

impl EventSystem {
    fn new() -> Self {
        Self {
            handlers: std::collections::HashMap::new(),
        }
    }
    
    fn on<F>(&mut self, event: &str, handler: F)
    where
        F: Fn(&str) + 'static,
    {
        self.handlers
            .entry(event.to_string())
            .or_insert_with(Vec::new)
            .push(Box::new(handler));
    }
    
    fn emit(&self, event: &str, data: &str) {
        if let Some(handlers) = self.handlers.get(event) {
            for handler in handlers {
                handler(data);
            }
        }
    }
}

fn main() {
    let mut event_system = EventSystem::new();
    
    // 注册事件处理器
    event_system.on("user_login", |data| {
        println!("用户登录: {}", data);
    });
    
    event_system.on("user_login", |data| {
        println!("记录日志: 用户 {} 已登录", data);
    });
    
    event_system.on("user_logout", |data| {
        println!("用户登出: {}", data);
    });
    
    // 触发事件
    event_system.emit("user_login", "张三");
    event_system.emit("user_logout", "李四");
}
```

### 缓存系统
```rust
use std::collections::HashMap;
use std::hash::Hash;

struct Cache<K, V, F>
where
    K: Eq + Hash + Clone,
    V: Clone,
    F: Fn(&K) -> V,
{
    store: HashMap<K, V>,
    loader: F,
}

impl<K, V, F> Cache<K, V, F>
where
    K: Eq + Hash + Clone,
    V: Clone,
    F: Fn(&K) -> V,
{
    fn new(loader: F) -> Self {
        Self {
            store: HashMap::new(),
            loader,
        }
    }
    
    fn get(&mut self, key: &K) -> V {
        if let Some(value) = self.store.get(key) {
            println!("缓存命中: {:?}", key);
            value.clone()
        } else {
            println!("缓存未命中，计算中: {:?}", key);
            let value = (self.loader)(key);
            self.store.insert(key.clone(), value.clone());
            value
        }
    }
}

fn expensive_computation(n: &i32) -> i32 {
    // 模拟昂贵的计算
    std::thread::sleep(std::time::Duration::from_millis(100));
    n * n
}

fn main() {
    let mut cache = Cache::new(expensive_computation);
    
    // 第一次计算会很慢
    println!("结果: {}", cache.get(&5));
    
    // 第二次从缓存获取，很快
    println!("结果: {}", cache.get(&5));
    
    // 新的计算
    println!("结果: {}", cache.get(&10));
    
    // 从缓存获取
    println!("结果: {}", cache.get(&10));
}
```

### 函数式编程工具
```rust
// 柯里化函数
fn curry<A, B, C, F>(f: F) -> impl Fn(A) -> Box<dyn Fn(B) -> C>
where
    F: Fn(A, B) -> C + 'static,
    A: 'static,
    B: 'static,
    C: 'static,
{
    move |a| Box::new(move |b| f(a, b))
}

// 部分应用
fn partial<A, B, C, F>(f: F, a: A) -> impl Fn(B) -> C
where
    F: Fn(A, B) -> C,
    A: Clone,
{
    move |b| f(a.clone(), b)
}

// 管道操作
trait Pipe<T> {
    fn pipe<U, F>(self, f: F) -> U
    where
        F: FnOnce(T) -> U;
}

impl<T> Pipe<T> for T {
    fn pipe<U, F>(self, f: F) -> U
    where
        F: FnOnce(T) -> U,
    {
        f(self)
    }
}

fn main() {
    // 柯里化示例
    let add = |x: i32, y: i32| x + y;
    let curried_add = curry(add);
    let add_5 = curried_add(5);
    println!("柯里化加法: {}", add_5(3));
    
    // 部分应用示例
    let multiply = |x: i32, y: i32| x * y;
    let double = partial(multiply, 2);
    println!("部分应用: {}", double(7));
    
    // 管道操作示例
    let result = 5
        .pipe(|x| x * 2)
        .pipe(|x| x + 1)
        .pipe(|x| x.to_string());
    
    println!("管道结果: {}", result);
    
    // 复杂的函数组合
    let numbers = vec![1, 2, 3, 4, 5];
    let result: i32 = numbers
        .into_iter()
        .pipe(|iter| iter.filter(|&x| x % 2 == 0))
        .pipe(|iter| iter.map(|x| x * x))
        .pipe(|iter| iter.sum());
    
    println!("复杂组合结果: {}", result);
}
```

## 性能考虑

### 闭包的零成本抽象
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];
    
    // 这两种写法在优化后的性能几乎相同
    
    // 使用闭包
    let sum1: i32 = numbers.iter().map(|x| x * x).sum();
    
    // 手写循环
    let mut sum2 = 0;
    for &x in &numbers {
        sum2 += x * x;
    }
    
    println!("闭包结果: {}, 循环结果: {}", sum1, sum2);
}
```

### 避免不必要的分配
```rust
fn main() {
    let data = vec![1, 2, 3, 4, 5];
    
    // 不好：创建了不必要的中间集合
    let result_bad: Vec<i32> = data
        .iter()
        .map(|x| x * 2)
        .collect::<Vec<_>>()  // 不必要的分配
        .into_iter()
        .filter(|&x| x > 4)
        .collect();
    
    // 好：直接链式处理
    let result_good: Vec<i32> = data
        .iter()
        .map(|x| x * 2)
        .filter(|&x| x > 4)
        .collect();
    
    println!("结果相同: {:?} == {:?}", result_bad, result_good);
}
```

## 闭包最佳实践

### 选择合适的捕获方式
```rust
fn main() {
    let data = vec![1, 2, 3, 4, 5];
    let multiplier = 2;
    
    // 1. 只读访问：使用借用
    let read_only = || {
        data.iter().map(|x| x * multiplier).collect::<Vec<_>>()
    };
    
    // 2. 需要修改：使用可变借用
    let mut counter = 0;
    let mut counting = || {
        counter += 1;
        counter
    };
    
    // 3. 需要所有权：使用 move
    let owned = move || {
        data.into_iter().map(|x| x * multiplier).collect::<Vec<_>>()
    };
    
    println!("只读结果: {:?}", read_only());
    println!("计数: {}", counting());
    println!("所有权结果: {:?}", owned());
}
```

### 错误处理与闭包
```rust
fn main() {
    let strings = vec!["1", "2", "not_a_number", "4"];
    
    // 使用 filter_map 处理可能失败的操作
    let numbers: Vec<i32> = strings
        .iter()
        .filter_map(|s| s.parse().ok())
        .collect();
    
    println!("成功解析的数字: {:?}", numbers);
    
    // 使用 map 和 collect 处理 Result
    let results: Result<Vec<i32>, _> = strings
        .iter()
        .map(|s| s.parse::<i32>())
        .collect();
    
    match results {
        Ok(nums) => println!("所有解析成功: {:?}", nums),
        Err(e) => println!("解析失败: {}", e),
    }
}
```

### 闭包的生命周期
```rust
fn create_closure<'a>(s: &'a str) -> impl Fn() -> &'a str {
    move || s
}

fn main() {
    let text = String::from("Hello, World!");
    
    {
        let closure = create_closure(&text);
        println!("闭包返回: {}", closure());
    }  // closure 在这里被销毁
    
    println!("原始文本仍然有效: {}", text);
}
```

## 总结

### 闭包的优势
1. **简洁语法** - 比函数更简洁的匿名函数
2. **环境捕获** - 可以访问定义时的作用域
3. **类型推断** - 编译器自动推断参数和返回类型
4. **零成本抽象** - 优化后性能与手写代码相当
5. **函数式编程** - 支持高阶函数和函数组合

### 使用指南
- **简单操作** - 使用闭包配合迭代器
- **事件处理** - 闭包作为回调函数
- **配置和策略** - 闭包作为可配置的行为
- **函数式编程** - 利用闭包进行函数组合

### 注意事项
1. **捕获方式** - 理解 Fn、FnMut、FnOnce 的区别
2. **生命周期** - 注意捕获变量的生命周期
3. **性能** - 避免不必要的分配和克隆
4. **可读性** - 复杂逻辑考虑使用具名函数

### 常用模式
```rust
// 迭代器中的闭包
let result: Vec<_> = data.iter().map(|x| transform(x)).collect();

// 条件过滤
let filtered: Vec<_> = data.iter().filter(|&x| predicate(x)).collect();

// 查找元素
let found = data.iter().find(|&x| condition(x));

// 折叠操作
let result = data.iter().fold(initial, |acc, x| combine(acc, x));
```

## 下一节预告

下一节我们将学习 **Rust 所有权** - 深入了解 Rust 最核心的内存管理机制！

---
*记住：闭包是 Rust 函数式编程的核心工具，掌握它们能让你的代码更优雅、更灵活！*