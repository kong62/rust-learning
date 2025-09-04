# Rust 教程 02：基础语法

## 变量声明

### 不可变变量（默认）
```rust
fn main() {
    let x = 5;
    println!("x 的值是：{}", x);
    // x = 6;  // 错误！不能修改不可变变量
}
```

### 可变变量
```rust
fn main() {
    let mut y = 5;
    println!("y 的初始值：{}", y);
    
    y = 10;  // 可以修改
    println!("y 的新值：{}", y);
}
```

### 常量
```rust
const MAX_POINTS: u32 = 100_000;

fn main() {
    println!("最大分数：{}", MAX_POINTS);
}
```

**重点区别：**
- `let` - 不可变变量（推荐）
- `let mut` - 可变变量
- `const` - 编译时常量，必须指定类型

## 数据类型

### 整数类型
```rust
fn main() {
    let small_number: i8 = 127;      // 8位有符号整数
    let big_number: i64 = 1000000;   // 64位有符号整数
    let positive: u32 = 42;          // 32位无符号整数
    
    println!("小数字：{}", small_number);
    println!("大数字：{}", big_number);
    println!("正数：{}", positive);
}
```

### 浮点数类型
```rust
fn main() {
    let pi: f64 = 3.14159;    // 64位浮点数（默认）
    let e: f32 = 2.718;       // 32位浮点数
    
    println!("π ≈ {}", pi);
    println!("e ≈ {}", e);
}
```

### 布尔类型
```rust
fn main() {
    let is_sunny = true;
    let is_raining = false;
    
    println!("今天晴天吗？{}", is_sunny);
    println!("今天下雨吗？{}", is_raining);
}
```

### 字符类型
```rust
fn main() {
    let letter = 'A';
    let emoji = '😊';
    let chinese = '中';
    
    println!("字母：{}", letter);
    println!("表情：{}", emoji);
    println!("汉字：{}", chinese);
}
```

## 字符串

### 字符串字面量
```rust
fn main() {
    let greeting = "你好，世界！";
    println!("{}", greeting);
}
```

### 可变字符串
```rust
fn main() {
    let mut message = String::from("Hello");
    message.push_str(", World!");
    
    println!("{}", message);
}
```

## 元组（Tuple）

### 基本用法
```rust
fn main() {
    let person = ("张三", 25, true);
    
    println!("姓名：{}", person.0);
    println!("年龄：{}", person.1);
    println!("是学生：{}", person.2);
}
```

### 解构元组
```rust
fn main() {
    let coordinates = (3.0, 4.0);
    let (x, y) = coordinates;
    
    println!("x坐标：{}", x);
    println!("y坐标：{}", y);
}
```

## 数组

### 固定长度数组
```rust
fn main() {
    let numbers = [1, 2, 3, 4, 5];
    let months = ["一月", "二月", "三月"];
    
    println!("第一个数字：{}", numbers[0]);
    println!("第二个月份：{}", months[1]);
    println!("数组长度：{}", numbers.len());
}
```

### 初始化相同值的数组
```rust
fn main() {
    let zeros = [0; 5];  // 创建5个0的数组
    println!("数组内容：{:?}", zeros);
}
```

## 函数

### 基本函数
```rust
fn greet() {
    println!("你好！");
}

fn main() {
    greet();
}
```

### 带参数的函数
```rust
fn greet_person(name: &str) {
    println!("你好，{}！", name);
}

fn main() {
    greet_person("小明");
    greet_person("小红");
}
```

### 带返回值的函数
```rust
fn add(a: i32, b: i32) -> i32 {
    a + b  // 注意：没有分号！
}

fn main() {
    let result = add(5, 3);
    println!("5 + 3 = {}", result);
}
```

## 控制流

### if 条件语句
```rust
fn main() {
    let age = 18;
    
    if age >= 18 {
        println!("你是成年人");
    } else {
        println!("你还未成年");
    }
}
```

### if-else if-else
```rust
fn main() {
    let score = 85;
    
    if score >= 90 {
        println!("优秀！");
    } else if score >= 80 {
        println!("良好！");
    } else if score >= 60 {
        println!("及格");
    } else {
        println!("需要努力");
    }
}
```

### loop 无限循环
```rust
fn main() {
    let mut count = 0;
    
    loop {
        count += 1;
        println!("计数：{}", count);
        
        if count == 3 {
            break;  // 跳出循环
        }
    }
}
```

### while 条件循环
```rust
fn main() {
    let mut number = 3;
    
    while number != 0 {
        println!("倒计时：{}", number);
        number -= 1;
    }
    
    println!("发射！🚀");
}
```

### for 遍历循环
```rust
fn main() {
    let fruits = ["苹果", "香蕉", "橙子"];
    
    for fruit in fruits {
        println!("我喜欢吃{}", fruit);
    }
    
    // 数字范围循环
    for i in 1..=5 {
        println!("数字：{}", i);
    }
}
```

## 注释

### 单行注释
```rust
fn main() {
    // 这是单行注释
    let x = 5; // 行末注释
    println!("x = {}", x);
}
```

### 多行注释
```rust
fn main() {
    /*
     * 这是多行注释
     * 可以写很多行
     * 用于详细说明
     */
    println!("Hello, Rust!");
}
```

## 实践练习

试着运行这个综合示例：

```rust
fn calculate_area(length: f64, width: f64) -> f64 {
    length * width
}

fn main() {
    let room_length = 5.0;
    let room_width = 4.0;
    
    let area = calculate_area(room_length, room_width);
    
    println!("房间长度：{}米", room_length);
    println!("房间宽度：{}米", room_width);
    println!("房间面积：{}平方米", area);
    
    if area > 20.0 {
        println!("这是一个大房间！");
    } else {
        println!("这是一个小房间");
    }
}
```

## 语法要点总结

### 重要符号
- `;` - 语句结束符
- `{}` - 代码块
- `!` - 宏调用标识
- `->` - 函数返回类型
- `::` - 路径分隔符

### 命名规范
- 变量和函数：`snake_case`（下划线命名）
- 常量：`SCREAMING_SNAKE_CASE`（大写下划线）
- 类型：`PascalCase`（帕斯卡命名）

### 内存安全特性
- 默认不可变 - 防止意外修改
- 所有权系统 - 防止内存泄漏
- 类型安全 - 编译时检查错误

## 下一节预告

下一节我们将学习 **Rust 所有权系统** - 这是 Rust 最独特和重要的特性！

---
*小贴士：多写代码，多实践！Rust 的编译器会帮你发现很多潜在问题。*