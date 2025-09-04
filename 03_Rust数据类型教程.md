# Rust 教程 03：数据类型

## 类型系统概述

Rust 是**静态类型**语言，编译时必须知道所有变量的类型。Rust 有强大的**类型推断**能力，但有时需要显式指定类型。

```rust
fn main() {
    let guess = "42".parse().expect("不是数字！"); // 编译错误！类型不明确
    let guess: i32 = "42".parse().expect("不是数字！"); // 正确！
}
```

## 标量类型（Scalar Types）

### 整数类型详解

#### 有符号整数（可以是负数）
```rust
fn main() {
    let tiny: i8 = -128;        // 8位：-128 到 127
    let small: i16 = -32768;    // 16位：-32,768 到 32,767
    let medium: i32 = -2000000; // 32位：-2^31 到 2^31-1（默认）
    let big: i64 = -9000000000; // 64位：-2^63 到 2^63-1
    let huge: i128 = -170000000000000000000; // 128位
    let arch: isize = -1000;    // 架构相关（32位或64位）
    
    println!("i8: {}, i16: {}, i32: {}", tiny, small, medium);
    println!("i64: {}, i128: {}, isize: {}", big, huge, arch);
}
```

#### 无符号整数（只能是正数）
```rust
fn main() {
    let tiny: u8 = 255;         // 8位：0 到 255
    let small: u16 = 65535;     // 16位：0 到 65,535
    let medium: u32 = 4000000;  // 32位：0 到 2^32-1
    let big: u64 = 18000000000; // 64位：0 到 2^64-1
    let huge: u128 = 340000000000000000000000000000000000000; // 128位
    let arch: usize = 1000;     // 架构相关，常用于索引
    
    println!("u8: {}, u16: {}, u32: {}", tiny, small, medium);
    println!("u64: {}, u128: {}, usize: {}", big, huge, arch);
}
```

#### 整数字面量的不同写法
```rust
fn main() {
    let decimal = 98_222;        // 十进制，下划线提高可读性
    let hex = 0xff;              // 十六进制
    let octal = 0o77;            // 八进制
    let binary = 0b1111_0000;    // 二进制
    let byte = b'A';             // 字节（仅限u8）
    
    println!("十进制: {}", decimal);
    println!("十六进制: {}", hex);
    println!("八进制: {}", octal);
    println!("二进制: {}", binary);
    println!("字节: {}", byte);
}
```

#### 整数溢出处理
```rust
fn main() {
    let mut x: u8 = 255;
    
    // 调试模式下会 panic，发布模式下会环绕
    // x = x + 1; // 危险！
    
    // 安全的处理方式
    x = x.wrapping_add(1);      // 环绕：255 + 1 = 0
    println!("环绕结果: {}", x);
    
    let y: u8 = 200;
    match y.checked_add(100) {  // 检查溢出
        Some(result) => println!("结果: {}", result),
        None => println!("溢出了！"),
    }
    
    let (result, overflow) = y.overflowing_add(100); // 返回结果和溢出标志
    println!("结果: {}, 是否溢出: {}", result, overflow);
}
```

### 浮点数类型详解

```rust
fn main() {
    let x = 2.0;        // f64（默认，双精度）
    let y: f32 = 3.0;   // f32（单精度）
    
    // 浮点数运算
    let sum = x + y as f64;     // 类型转换
    let difference = x - 1.0;
    let product = x * 2.0;
    let quotient = x / 3.0;
    
    println!("加法: {}", sum);
    println!("减法: {}", difference);
    println!("乘法: {}", product);
    println!("除法: {}", quotient);
    
    // 特殊浮点数值
    let infinity = f64::INFINITY;
    let neg_infinity = f64::NEG_INFINITY;
    let nan = f64::NAN;
    
    println!("无穷大: {}", infinity);
    println!("负无穷大: {}", neg_infinity);
    println!("非数字: {}", nan);
    println!("是否为NaN: {}", nan.is_nan());
}
```

### 布尔类型

```rust
fn main() {
    let t = true;
    let f: bool = false; // 显式类型注解
    
    // 布尔运算
    let and_result = t && f;    // 逻辑与
    let or_result = t || f;     // 逻辑或
    let not_result = !t;        // 逻辑非
    
    println!("true && false = {}", and_result);
    println!("true || false = {}", or_result);
    println!("!true = {}", not_result);
    
    // 布尔值在条件中的使用
    if t {
        println!("条件为真");
    }
    
    // 布尔值占用1个字节
    println!("bool 大小: {} 字节", std::mem::size_of::<bool>());
}
```

### 字符类型

```rust
fn main() {
    let c = 'z';
    let z = 'ℤ';
    let heart_eyed_cat = '😻';
    let chinese = '中';
    
    println!("字符: {}", c);
    println!("数学符号: {}", z);
    println!("表情符号: {}", heart_eyed_cat);
    println!("中文字符: {}", chinese);
    
    // 字符占用4个字节（UTF-8编码）
    println!("char 大小: {} 字节", std::mem::size_of::<char>());
    
    // 字符的数值表示
    let a = 'A';
    println!("'A' 的 Unicode 值: {}", a as u32);
    
    // 从数值创建字符
    let emoji = char::from(0x1F60A); // 😊
    println!("从 Unicode 创建: {}", emoji);
}
```

## 复合类型（Compound Types）

### 元组类型详解

#### 基本元组操作
```rust
fn main() {
    let tup: (i32, f64, u8) = (500, 6.4, 1);
    
    // 解构元组
    let (x, y, z) = tup;
    println!("x: {}, y: {}, z: {}", x, y, z);
    
    // 通过索引访问
    let five_hundred = tup.0;
    let six_point_four = tup.1;
    let one = tup.2;
    
    println!("索引访问: {}, {}, {}", five_hundred, six_point_four, one);
}
```

#### 单元类型
```rust
fn main() {
    let unit = ();  // 单元类型，表示空值
    println!("单元类型: {:?}", unit);
    
    // 函数没有返回值时，实际返回单元类型
    fn do_nothing() {
        println!("什么都不做");
        // 隐式返回 ()
    }
    
    let result = do_nothing();
    println!("函数返回: {:?}", result);
}
```

#### 嵌套元组
```rust
fn main() {
    let nested = ((1, 2), (3, 4), (5, 6));
    
    println!("嵌套元组: {:?}", nested);
    println!("访问嵌套元素: {}", nested.0.1); // 第一个元组的第二个元素
    
    // 解构嵌套元组
    let ((a, b), (c, d), (e, f)) = nested;
    println!("解构结果: a={}, b={}, c={}, d={}, e={}, f={}", a, b, c, d, e, f);
}
```

### 数组类型详解

#### 数组基础
```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    let months = ["一月", "二月", "三月", "四月", "五月", "六月",
                  "七月", "八月", "九月", "十月", "十一月", "十二月"];
    
    // 显式类型和长度
    let b: [i32; 5] = [1, 2, 3, 4, 5];
    
    // 初始化相同值
    let c = [3; 5]; // [3, 3, 3, 3, 3]
    
    println!("数组 a: {:?}", a);
    println!("数组长度: {}", a.len());
    println!("第一个元素: {}", a[0]);
    println!("最后一个元素: {}", a[a.len() - 1]);
    
    println!("相同值数组: {:?}", c);
}
```

#### 数组遍历
```rust
fn main() {
    let arr = [10, 20, 30, 40, 50];
    
    // 方法1：通过索引
    for i in 0..arr.len() {
        println!("索引 {} 的值: {}", i, arr[i]);
    }
    
    // 方法2：直接遍历值
    for value in arr {
        println!("值: {}", value);
    }
    
    // 方法3：遍历值的引用
    for value in &arr {
        println!("引用值: {}", value);
    }
    
    // 方法4：同时获取索引和值
    for (index, value) in arr.iter().enumerate() {
        println!("索引 {} 的值: {}", index, value);
    }
}
```

#### 数组切片
```rust
fn main() {
    let arr = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    
    let slice1 = &arr[1..4];    // [2, 3, 4]
    let slice2 = &arr[..3];     // [1, 2, 3]
    let slice3 = &arr[3..];     // [4, 5, 6, 7, 8, 9, 10]
    let slice4 = &arr[..];      // 整个数组
    
    println!("原数组: {:?}", arr);
    println!("切片 [1..4]: {:?}", slice1);
    println!("切片 [..3]: {:?}", slice2);
    println!("切片 [3..]: {:?}", slice3);
    println!("切片 [..]: {:?}", slice4);
}
```

## 字符串类型详解

### 字符串字面量 (&str)
```rust
fn main() {
    let s1 = "Hello, world!";           // 字符串字面量
    let s2: &str = "你好，世界！";        // 显式类型
    
    println!("s1: {}", s1);
    println!("s2: {}", s2);
    println!("s1 长度: {} 字节", s1.len());
    println!("s2 长度: {} 字节", s2.len()); // 中文字符占用更多字节
    
    // 字符串字面量是不可变的
    // s1.push_str("!"); // 编译错误！
}
```

### String 类型
```rust
fn main() {
    // 创建 String
    let mut s1 = String::new();                    // 空字符串
    let mut s2 = String::from("Hello");           // 从字面量创建
    let mut s3 = "World".to_string();             // 转换为 String
    
    // 修改 String
    s1.push_str("Rust");        // 添加字符串
    s1.push('!');               // 添加单个字符
    
    s2.push_str(", ");
    s2.push_str(&s3);
    
    println!("s1: {}", s1);
    println!("s2: {}", s2);
    
    // 字符串连接
    let s4 = s2 + "!";          // s2 被移动，不能再使用
    println!("s4: {}", s4);
    // println!("s2: {}", s2);  // 编译错误！s2 已被移动
    
    // 使用 format! 宏
    let s5 = format!("{} {} {}", "Hello", "Rust", "World");
    println!("s5: {}", s5);
}
```

### 字符串索引和遍历
```rust
fn main() {
    let s = String::from("Hello, 世界!");
    
    // Rust 不支持字符串索引！
    // let c = s[0]; // 编译错误！
    
    // 正确的遍历方式
    
    // 1. 按字符遍历
    println!("按字符遍历:");
    for c in s.chars() {
        println!("{}", c);
    }
    
    // 2. 按字节遍历
    println!("按字节遍历:");
    for b in s.bytes() {
        println!("{}", b);
    }
    
    // 3. 字符串切片（小心使用！）
    let hello = &s[0..5];       // "Hello"
    println!("切片: {}", hello);
    
    // let world = &s[7..10];   // 危险！可能切断UTF-8字符
    let world = &s[7..];        // 安全的方式
    println!("切片: {}", world);
}
```

## 类型转换

### 数值类型转换
```rust
fn main() {
    let x: i32 = 42;
    let y: f64 = x as f64;      // 显式转换
    
    let a: u8 = 255;
    let b: u16 = a as u16;      // 小类型到大类型
    
    let c: f64 = 3.14;
    let d: i32 = c as i32;      // 浮点到整数（截断）
    
    println!("i32 to f64: {} -> {}", x, y);
    println!("u8 to u16: {} -> {}", a, b);
    println!("f64 to i32: {} -> {}", c, d);
    
    // 安全转换方法
    let big_number: i64 = 1000;
    match i32::try_from(big_number) {
        Ok(small) => println!("转换成功: {}", small),
        Err(_) => println!("转换失败，数值太大"),
    }
}
```

### 字符串转换
```rust
fn main() {
    // 数字到字符串
    let num = 42;
    let s1 = num.to_string();
    let s2 = format!("{}", num);
    
    println!("数字转字符串: {} -> '{}'", num, s1);
    
    // 字符串到数字
    let s = "123";
    let num1: i32 = s.parse().expect("解析失败");
    
    match s.parse::<i32>() {
        Ok(n) => println!("字符串转数字: '{}' -> {}", s, n),
        Err(_) => println!("解析失败"),
    }
    
    // 字符串类型转换
    let str_literal = "Hello";
    let string_obj = str_literal.to_string();
    let str_slice: &str = &string_obj;
    
    println!("&str: {}", str_literal);
    println!("String: {}", string_obj);
    println!("&str from String: {}", str_slice);
}
```

## 类型别名

```rust
type Kilometers = i32;      // 类型别名
type Thunk = Box<dyn Fn() + Send + 'static>;

fn main() {
    let distance: Kilometers = 100;
    println!("距离: {} 公里", distance);
    
    // 类型别名不创建新类型，只是别名
    let x: i32 = 5;
    let y: Kilometers = 10;
    let sum = x + y;        // 可以直接相加
    println!("总和: {}", sum);
}
```

## 实践练习

```rust
fn main() {
    // 练习1：类型推断
    let guess = "42".parse::<i32>().unwrap();
    println!("猜测的数字: {}", guess);
    
    // 练习2：复合数据处理
    let student_info = ("张三", 20, 85.5, true);
    let (name, age, score, is_passed) = student_info;
    
    println!("学生信息:");
    println!("姓名: {}", name);
    println!("年龄: {}", age);
    println!("分数: {}", score);
    println!("是否通过: {}", if is_passed { "是" } else { "否" });
    
    // 练习3：数组操作
    let grades = [88, 92, 76, 89, 95];
    let mut sum = 0;
    
    for grade in grades {
        sum += grade;
    }
    
    let average = sum as f64 / grades.len() as f64;
    println!("平均分: {:.2}", average);
    
    // 练习4：字符串处理
    let mut message = String::from("Rust");
    message.push_str(" 编程语言");
    message.push('!');
    
    println!("消息: {}", message);
    println!("消息长度: {} 字符", message.chars().count());
    println!("消息字节数: {} 字节", message.len());
}
```

## 重要概念总结

### 内存布局
- **栈上数据**: 基本类型、数组、元组（固定大小）
- **堆上数据**: String、Vec 等（动态大小）
- **静态区**: 字符串字面量

### 类型安全
- 编译时类型检查
- 不允许隐式类型转换
- 防止缓冲区溢出
- UTF-8 字符串安全

### 性能考虑
- 零成本抽象
- 无垃圾回收
- 栈分配优先
- 编译时优化

## 下一节预告

下一节我们将学习 **Rust 所有权系统** - 理解借用、移动和生命周期！

---
*记住：Rust 的类型系统是你的朋友，它帮助你在编译时发现错误！*