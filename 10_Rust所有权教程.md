# Rust 教程 10：所有权

## 所有权概述

所有权是 Rust 最独特和重要的特性，它让 Rust 能够在没有垃圾回收器的情况下保证内存安全。所有权系统在编译时检查内存使用，防止内存泄漏、悬垂指针和数据竞争。

```rust
fn main() {
    let s1 = String::from("hello");  // s1 拥有字符串的所有权
    let s2 = s1;                     // 所有权转移给 s2
    
    // println!("{}", s1);           // 错误！s1 不再有效
    println!("{}", s2);              // 正确：s2 拥有所有权
}
```

## 所有权规则

### 三个基本规则
1. **每个值都有一个所有者**
2. **同一时间只能有一个所有者**
3. **当所有者离开作用域时，值被丢弃**

```rust
fn main() {
    {                        // s 不在作用域内，还未声明
        let s = "hello";     // s 进入作用域
        println!("{}", s);   // s 有效
    }                        // s 离开作用域，被丢弃
    
    // println!("{}", s);    // 错误！s 已经不在作用域内
}
```

### 变量作用域
```rust
fn main() {
    let x = 5;               // x 进入作用域
    
    {
        let y = 10;          // y 进入作用域
        println!("x: {}, y: {}", x, y);  // 都有效
    }                        // y 离开作用域
    
    println!("x: {}", x);    // x 仍然有效
    // println!("y: {}", y); // 错误！y 已离开作用域
}
```

## 移动语义

### String 类型的移动
```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1 的值移动到 s2
    
    println!("s2: {}", s2);
    // println!("s1: {}", s1);  // 错误！s1 已被移动
    
    // 为什么会移动？
    // String 在堆上分配内存，包含：
    // - 指向堆数据的指针
    // - 长度
    // - 容量
    // 移动避免了双重释放问题
}
```

### 移动 vs 复制
```rust
fn main() {
    // 基本类型：实现了 Copy trait，会复制而不是移动
    let x = 5;
    let y = x;  // x 被复制到 y
    println!("x: {}, y: {}", x, y);  // 都有效
    
    // 复杂类型：没有实现 Copy trait，会移动
    let s1 = String::from("hello");
    let s2 = s1;  // s1 被移动到 s2
    // println!("s1: {}", s1);  // 错误！
    println!("s2: {}", s2);
    
    // 向量也会移动
    let v1 = vec![1, 2, 3];
    let v2 = v1;  // v1 被移动到 v2
    // println!("v1: {:?}", v1);  // 错误！
    println!("v2: {:?}", v2);
}
```

### 函数调用中的移动
```rust
fn take_ownership(s: String) {
    println!("函数内部: {}", s);
}  // s 在这里被丢弃

fn makes_copy(x: i32) {
    println!("函数内部: {}", x);
}  // x 离开作用域，但因为是 Copy 类型，没有特殊处理

fn main() {
    let s = String::from("hello");
    take_ownership(s);  // s 的所有权移动到函数中
    // println!("{}", s);  // 错误！s 已被移动
    
    let x = 5;
    makes_copy(x);  // x 被复制到函数中
    println!("{}", x);  // x 仍然有效
}
```

### 返回值和所有权
```rust
fn gives_ownership() -> String {
    let s = String::from("hello");
    s  // 返回 s，所有权移动给调用者
}

fn takes_and_gives_back(s: String) -> String {
    s  // 返回 s，所有权移动给调用者
}

fn main() {
    let s1 = gives_ownership();  // 函数返回值移动给 s1
    
    let s2 = String::from("world");
    let s3 = takes_and_gives_back(s2);  // s2 移动到函数，返回值移动给 s3
    
    println!("s1: {}, s3: {}", s1, s3);
    // println!("s2: {}", s2);  // 错误！s2 已被移动
}
```

## 借用和引用

### 不可变引用
```rust
fn calculate_length(s: &String) -> usize {
    s.len()  // s 是引用，不拥有所有权
}  // s 离开作用域，但不会丢弃它指向的数据

fn main() {
    let s1 = String::from("hello");
    let len = calculate_length(&s1);  // 传递引用，不转移所有权
    
    println!("'{}' 的长度是 {}", s1, len);  // s1 仍然有效
}
```

### 可变引用
```rust
fn change(s: &mut String) {
    s.push_str(", world");
}

fn main() {
    let mut s = String::from("hello");
    change(&mut s);  // 传递可变引用
    println!("{}", s);  // 输出: hello, world
}
```

### 引用规则
```rust
fn main() {
    let mut s = String::from("hello");
    
    // 规则1：可以有多个不可变引用
    let r1 = &s;
    let r2 = &s;
    println!("{} and {}", r1, r2);
    
    // 规则2：不可变引用和可变引用不能同时存在
    // let r3 = &mut s;  // 错误！不能在有不可变引用时创建可变引用
    
    // 规则3：同一时间只能有一个可变引用
    let r3 = &mut s;
    // let r4 = &mut s;  // 错误！不能有多个可变引用
    println!("{}", r3);
}
```

### 引用的作用域
```rust
fn main() {
    let mut s = String::from("hello");
    
    {
        let r1 = &s;      // 不可变引用
        let r2 = &s;      // 另一个不可变引用
        println!("{} and {}", r1, r2);
    }  // r1 和 r2 离开作用域
    
    let r3 = &mut s;      // 现在可以创建可变引用
    println!("{}", r3);
}
```

### 悬垂引用
```rust
// 这个函数会产生编译错误
// fn dangle() -> &String {
//     let s = String::from("hello");
//     &s  // 返回 s 的引用，但 s 即将被丢弃
// }  // s 离开作用域并被丢弃，引用变成悬垂的

// 正确的做法：返回 String 本身
fn no_dangle() -> String {
    let s = String::from("hello");
    s  // 返回 s，所有权移动给调用者
}

fn main() {
    // let reference_to_nothing = dangle();  // 错误！
    let string = no_dangle();  // 正确
    println!("{}", string);
}
```

## 切片类型

### 字符串切片
```rust
fn first_word(s: &String) -> &str {
    let bytes = s.as_bytes();
    
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];  // 返回第一个单词的切片
        }
    }
    
    &s[..]  // 返回整个字符串的切片
}

fn main() {
    let s = String::from("hello world");
    
    let word = first_word(&s);
    println!("第一个单词: {}", word);
    
    // 字符串切片的不同写法
    let hello = &s[0..5];   // "hello"
    let world = &s[6..11];  // "world"
    let hello2 = &s[..5];   // 等同于 &s[0..5]
    let world2 = &s[6..];   // 从索引6到结尾
    let whole = &s[..];     // 整个字符串
    
    println!("{}, {}, {}, {}, {}", hello, world, hello2, world2, whole);
}
```

### 字符串字面量是切片
```rust
fn main() {
    let s = "Hello, world!";  // s 的类型是 &str
    
    // 字符串字面量是不可变的，存储在程序的二进制文件中
    println!("字符串字面量: {}", s);
    
    // 更通用的函数签名
    fn first_word_improved(s: &str) -> &str {
        let bytes = s.as_bytes();
        
        for (i, &item) in bytes.iter().enumerate() {
            if item == b' ' {
                return &s[0..i];
            }
        }
        
        &s[..]
    }
    
    let my_string = String::from("hello world");
    let word1 = first_word_improved(&my_string[..]);  // String 的切片
    let word2 = first_word_improved(&my_string);      // String 的引用
    let word3 = first_word_improved(s);               // 字符串字面量
    
    println!("单词: {}, {}, {}", word1, word2, word3);
}
```

### 数组切片
```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    
    let slice = &a[1..3];  // 类型是 &[i32]
    println!("数组切片: {:?}", slice);  // [2, 3]
    
    // 切片的不同用法
    let first_three = &a[..3];   // [1, 2, 3]
    let last_two = &a[3..];      // [4, 5]
    let middle = &a[1..4];       // [2, 3, 4]
    let all = &a[..];            // [1, 2, 3, 4, 5]
    
    println!("前三个: {:?}", first_three);
    println!("后两个: {:?}", last_two);
    println!("中间的: {:?}", middle);
    println!("全部: {:?}", all);
}
```

## 实用所有权示例

### 字符串处理函数
```rust
// 获取所有权并返回修改后的字符串
fn add_prefix_owned(mut s: String, prefix: &str) -> String {
    s.insert_str(0, prefix);
    s
}

// 借用字符串并返回新的字符串
fn add_prefix_borrowed(s: &str, prefix: &str) -> String {
    format!("{}{}", prefix, s)
}

// 就地修改字符串
fn add_prefix_in_place(s: &mut String, prefix: &str) {
    s.insert_str(0, prefix);
}

fn main() {
    // 方法1：转移所有权
    let s1 = String::from("world");
    let s1_with_prefix = add_prefix_owned(s1, "hello ");
    println!("方法1: {}", s1_with_prefix);
    // println!("{}", s1);  // 错误！s1 已被移动
    
    // 方法2：借用
    let s2 = String::from("world");
    let s2_with_prefix = add_prefix_borrowed(&s2, "hello ");
    println!("方法2: {}", s2_with_prefix);
    println!("原字符串仍可用: {}", s2);
    
    // 方法3：就地修改
    let mut s3 = String::from("world");
    add_prefix_in_place(&mut s3, "hello ");
    println!("方法3: {}", s3);
}
```

### 向量操作
```rust
fn process_numbers(numbers: Vec<i32>) -> Vec<i32> {
    numbers.into_iter().map(|x| x * 2).collect()
}

fn process_numbers_borrowed(numbers: &[i32]) -> Vec<i32> {
    numbers.iter().map(|x| x * 2).collect()
}

fn modify_numbers_in_place(numbers: &mut Vec<i32>) {
    for num in numbers.iter_mut() {
        *num *= 2;
    }
}

fn main() {
    // 转移所有权
    let vec1 = vec![1, 2, 3, 4, 5];
    let doubled1 = process_numbers(vec1);
    println!("转移所有权: {:?}", doubled1);
    // println!("{:?}", vec1);  // 错误！vec1 已被移动
    
    // 借用
    let vec2 = vec![1, 2, 3, 4, 5];
    let doubled2 = process_numbers_borrowed(&vec2);
    println!("借用: {:?}", doubled2);
    println!("原向量: {:?}", vec2);
    
    // 就地修改
    let mut vec3 = vec![1, 2, 3, 4, 5];
    modify_numbers_in_place(&mut vec3);
    println!("就地修改: {:?}", vec3);
}
```

### 结构体和所有权
```rust
#[derive(Debug)]
struct Person {
    name: String,
    age: u32,
}

impl Person {
    fn new(name: String, age: u32) -> Self {
        Self { name, age }
    }
    
    // 借用 self
    fn greet(&self) {
        println!("Hello, I'm {}", self.name);
    }
    
    // 可变借用 self
    fn have_birthday(&mut self) {
        self.age += 1;
        println!("{} is now {} years old", self.name, self.age);
    }
    
    // 获取 self 的所有权
    fn into_name(self) -> String {
        self.name  // 返回 name，Person 被消费
    }
}

fn main() {
    let mut person = Person::new("Alice".to_string(), 25);
    
    person.greet();           // 借用
    person.have_birthday();   // 可变借用
    
    let name = person.into_name();  // 消费 person
    println!("Name: {}", name);
    
    // println!("{:?}", person);  // 错误！person 已被移动
}
```

## 高级所有权模式

### 克隆避免移动
```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();  // 深拷贝，s1 仍然有效
    
    println!("s1: {}, s2: {}", s1, s2);
    
    // 对于实现了 Copy 的类型，= 就是复制
    let x = 5;
    let y = x;  // 复制，不是移动
    println!("x: {}, y: {}", x, y);
}
```

### 多重所有权：Rc<T>
```rust
use std::rc::Rc;

fn main() {
    let s = Rc::new(String::from("hello"));
    
    let s1 = Rc::clone(&s);  // 增加引用计数
    let s2 = Rc::clone(&s);  // 再次增加引用计数
    
    println!("引用计数: {}", Rc::strong_count(&s));  // 3
    
    println!("s: {}, s1: {}, s2: {}", s, s1, s2);
    
    {
        let s3 = Rc::clone(&s);
        println!("内部作用域引用计数: {}", Rc::strong_count(&s));  // 4
    }  // s3 离开作用域，引用计数减1
    
    println!("外部作用域引用计数: {}", Rc::strong_count(&s));  // 3
}
```

### 内部可变性：RefCell<T>
```rust
use std::cell::RefCell;

fn main() {
    let data = RefCell::new(5);
    
    // 运行时借用检查
    {
        let mut borrowed = data.borrow_mut();
        *borrowed += 1;
    }  // 可变借用在这里结束
    
    let borrowed = data.borrow();
    println!("值: {}", *borrowed);
    
    // 组合使用 Rc 和 RefCell
    use std::rc::Rc;
    
    let shared_data = Rc::new(RefCell::new(vec![1, 2, 3]));
    let shared1 = Rc::clone(&shared_data);
    let shared2 = Rc::clone(&shared_data);
    
    shared1.borrow_mut().push(4);
    shared2.borrow_mut().push(5);
    
    println!("共享数据: {:?}", shared_data.borrow());
}
```

## 所有权与函数设计

### 设计原则
```rust
// 1. 如果函数需要读取数据但不需要所有权，使用借用
fn read_data(data: &[i32]) -> i32 {
    data.iter().sum()
}

// 2. 如果函数需要修改数据，使用可变借用
fn modify_data(data: &mut Vec<i32>) {
    data.sort();
}

// 3. 如果函数需要消费数据或返回修改后的数据，获取所有权
fn consume_and_transform(mut data: Vec<i32>) -> Vec<i32> {
    data.sort();
    data.into_iter().map(|x| x * 2).collect()
}

// 4. 如果需要返回借用的数据，确保生命周期正确
fn find_max(data: &[i32]) -> Option<&i32> {
    data.iter().max()
}

fn main() {
    let mut numbers = vec![3, 1, 4, 1, 5, 9];
    
    let sum = read_data(&numbers);
    println!("总和: {}", sum);
    
    modify_data(&mut numbers);
    println!("排序后: {:?}", numbers);
    
    let doubled = consume_and_transform(numbers.clone());
    println!("翻倍: {:?}", doubled);
    
    if let Some(max) = find_max(&numbers) {
        println!("最大值: {}", max);
    }
}
```

### 构建器模式
```rust
#[derive(Debug)]
struct Config {
    name: String,
    version: String,
    debug: bool,
}

struct ConfigBuilder {
    name: Option<String>,
    version: Option<String>,
    debug: bool,
}

impl ConfigBuilder {
    fn new() -> Self {
        Self {
            name: None,
            version: None,
            debug: false,
        }
    }
    
    fn name(mut self, name: String) -> Self {
        self.name = Some(name);
        self
    }
    
    fn version(mut self, version: String) -> Self {
        self.version = Some(version);
        self
    }
    
    fn debug(mut self, debug: bool) -> Self {
        self.debug = debug;
        self
    }
    
    fn build(self) -> Result<Config, String> {
        Ok(Config {
            name: self.name.ok_or("Name is required")?,
            version: self.version.ok_or("Version is required")?,
            debug: self.debug,
        })
    }
}

fn main() {
    let config = ConfigBuilder::new()
        .name("MyApp".to_string())
        .version("1.0.0".to_string())
        .debug(true)
        .build()
        .unwrap();
    
    println!("配置: {:?}", config);
}
```

## 常见所有权错误

### 错误1：使用已移动的值
```rust
fn main() {
    let s = String::from("hello");
    let s2 = s;  // s 被移动到 s2
    
    // println!("{}", s);  // 错误！s 已被移动
    
    // 解决方案1：使用克隆
    let s = String::from("hello");
    let s2 = s.clone();
    println!("{} {}", s, s2);  // 正确
    
    // 解决方案2：使用引用
    let s = String::from("hello");
    let s2 = &s;
    println!("{} {}", s, s2);  // 正确
}
```

### 错误2：借用检查失败
```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &s;
    // let r2 = &mut s;  // 错误！不能在有不可变引用时创建可变引用
    
    // 解决方案：确保引用不重叠
    let r1 = &s;
    println!("{}", r1);  // r1 的最后使用
    
    let r2 = &mut s;     // 现在可以创建可变引用
    r2.push_str(" world");
    println!("{}", r2);
}
```

### 错误3：悬垂引用
```rust
fn main() {
    // let r;
    // {
    //     let x = 5;
    //     r = &x;  // 错误！x 将在作用域结束时被丢弃
    // }
    // println!("{}", r);
    
    // 解决方案：确保被引用的值有足够长的生命周期
    let x = 5;
    let r = &x;
    println!("{}", r);  // 正确
}
```

## 性能考虑

### 避免不必要的克隆
```rust
// 不好：不必要的克隆
fn process_bad(data: Vec<String>) -> Vec<String> {
    data.clone()  // 不必要的克隆
        .into_iter()
        .map(|s| s.to_uppercase())
        .collect()
}

// 好：直接使用所有权
fn process_good(data: Vec<String>) -> Vec<String> {
    data.into_iter()
        .map(|s| s.to_uppercase())
        .collect()
}

// 如果需要保留原数据，使用借用
fn process_borrowed(data: &[String]) -> Vec<String> {
    data.iter()
        .map(|s| s.to_uppercase())
        .collect()
}

fn main() {
    let data = vec!["hello".to_string(), "world".to_string()];
    
    // 如果不需要原数据
    let result1 = process_good(data);
    println!("结果: {:?}", result1);
    
    // 如果需要保留原数据
    let data2 = vec!["hello".to_string(), "world".to_string()];
    let result2 = process_borrowed(&data2);
    println!("结果: {:?}", result2);
    println!("原数据: {:?}", data2);
}
```

### 字符串处理优化
```rust
fn main() {
    // 不好：多次分配
    let mut result = String::new();
    result.push_str("Hello");
    result.push_str(" ");
    result.push_str("World");
    
    // 好：预分配容量
    let mut result = String::with_capacity(50);
    result.push_str("Hello");
    result.push_str(" ");
    result.push_str("World");
    
    // 更好：使用 format! 或 join
    let parts = ["Hello", "World"];
    let result = parts.join(" ");
    
    println!("{}", result);
}
```

## 总结

### 所有权的核心概念
1. **所有权转移** - 值只能有一个所有者
2. **借用** - 临时访问而不获取所有权
3. **生命周期** - 引用的有效期
4. **内存安全** - 编译时防止内存错误

### 最佳实践
1. **优先使用借用** - 除非需要所有权
2. **明确所有权语义** - 函数签名要清晰表达意图
3. **避免不必要的克隆** - 性能考虑
4. **理解移动语义** - 避免使用已移动的值

### 选择指南
- **只读访问** → 使用不可变引用 `&T`
- **修改数据** → 使用可变引用 `&mut T`
- **需要所有权** → 直接传递值 `T`
- **返回数据** → 考虑所有权转移或借用

### 常用模式
```rust
// 读取数据
fn read(data: &[T]) -> SomeResult

// 修改数据
fn modify(data: &mut Vec<T>)

// 消费并转换
fn transform(data: Vec<T>) -> Vec<U>

// 构建新数据
fn build() -> T
```

## 下一节预告

下一节我们将学习 **Rust Slice（切片）类型** - 深入了解切片的高级用法和模式匹配！

---
*记住：所有权是 Rust 的核心特性，理解它是掌握 Rust 的关键！*