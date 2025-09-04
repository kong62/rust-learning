# Rust 教程 01：输出

## 什么是输出？
输出就是让程序在屏幕上显示文字，这是学习任何编程语言的第一步！

## 基础输出：println!

### 最简单的输出
```rust
fn main() {
    println!("Hello, World!");
}
```
**运行结果：**
```
Hello, World!
```

### 重点说明
- `println!` 是一个**宏**（注意感叹号！）
- 会自动在末尾添加换行符
- 双引号内的内容会原样输出

## 输出变量

### 基本变量输出
```rust
fn main() {
    let name = "小明";
    let age = 25;
    
    println!("姓名：{}", name);
    println!("年龄：{}", age);
}
```
**运行结果：**
```
姓名：小明
年龄：25
```

### 多个变量一起输出
```rust
fn main() {
    let name = "小红";
    let age = 22;
    let city = "北京";
    
    println!("我叫{}，今年{}岁，住在{}", name, age, city);
}
```
**运行结果：**
```
我叫小红，今年22岁，住在北京
```

## 格式化输出

### 指定位置输出
```rust
fn main() {
    println!("{1} 比 {0} 大", 5, 10);
    println!("{0} + {0} = {1}", 3, 6);
}
```
**运行结果：**
```
10 比 5 大
3 + 3 = 6
```

### 命名参数输出
```rust
fn main() {
    println!("{name} 的分数是 {score} 分", 
             name = "张三", 
             score = 95);
}
```
**运行结果：**
```
张三 的分数是 95 分
```

## 不换行输出：print!

```rust
fn main() {
    print!("这是第一行 ");
    print!("这还是第一行");
    println!();  // 手动换行
    println!("这是第二行");
}
```
**运行结果：**
```
这是第一行 这还是第一行
这是第二行
```

## 常用格式化选项

### 数字格式化
```rust
fn main() {
    let number = 42;
    
    println!("十进制：{}", number);      // 42
    println!("二进制：{:b}", number);    // 101010
    println!("八进制：{:o}", number);    // 52
    println!("十六进制：{:x}", number);  // 2a
    println!("十六进制大写：{:X}", number); // 2A
}
```

### 小数格式化
```rust
fn main() {
    let pi = 3.14159;
    
    println!("原始值：{}", pi);          // 3.14159
    println!("保留2位小数：{:.2}", pi);   // 3.14
    println!("保留4位小数：{:.4}", pi);   // 3.1416
}
```

## 实用小技巧

### 调试输出：{:?}
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];
    println!("数组内容：{:?}", numbers);
}
```
**运行结果：**
```
数组内容：[1, 2, 3, 4, 5]
```

### 美化调试输出：{:#?}
```rust
fn main() {
    let person = ("张三", 25, "程序员");
    println!("详细信息：{:#?}", person);
}
```
**运行结果：**
```
详细信息：(
    "张三",
    25,
    "程序员",
)
```

## 练习题

试着运行这些代码，看看输出结果：

```rust
fn main() {
    let favorite_number = 7;
    let favorite_color = "蓝色";
    
    println!("我最喜欢的数字是{}，最喜欢的颜色是{}", 
             favorite_number, favorite_color);
    
    println!("数字{}的平方是{}", favorite_number, favorite_number * favorite_number);
}
```

## 总结

- `println!()` - 输出并换行
- `print!()` - 输出不换行  
- `{}` - 占位符，按顺序填入变量
- `{:?}` - 调试格式输出
- 记住感叹号！这很重要

**下一节预告：** 我们将学习 Rust 的变量和数据类型！

---
*提示：在 VS Code 中安装 rust-analyzer 插件，可以获得更好的 Rust 开发体验！*