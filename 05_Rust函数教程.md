# Rust 教程 05：函数

## 函数基础

### 什么是函数？
函数是可重复使用的代码块，用于执行特定任务。函数让代码更模块化、更易维护。

```rust
// 最简单的函数
fn say_hello() {
    println!("Hello, World!");
}

fn main() {
    say_hello(); // 调用函数
    say_hello(); // 可以多次调用
}
```

### 函数命名规范
```rust
// 正确的函数命名（snake_case）
fn calculate_area() {}
fn get_user_name() {}
fn is_valid_email() {}

// 错误的命名方式
// fn calculateArea() {}  // 驼峰命名不符合 Rust 规范
// fn GetUserName() {}    // 大写开头是类型命名
```

## 函数参数

### 单个参数
```rust
fn greet(name: &str) {
    println!("Hello, {}!", name);
}

fn square(x: i32) {
    println!("{} 的平方是 {}", x, x * x);
}

fn main() {
    greet("张三");
    greet("李四");
    
    square(5);
    square(10);
}
```

### 多个参数
```rust
fn add(a: i32, b: i32) {
    println!("{} + {} = {}", a, b, a + b);
}

fn introduce_person(name: &str, age: u32, city: &str) {
    println!("我叫{}，今年{}岁，来自{}", name, age, city);
}

fn main() {
    add(10, 20);
    add(5, 15);
    
    introduce_person("王五", 25, "北京");
    introduce_person("赵六", 30, "上海");
}
```

### 参数类型必须明确
```rust
// 正确：明确指定参数类型
fn multiply(x: f64, y: f64) {
    println!("{} × {} = {}", x, y, x * y);
}

// 错误：不能省略参数类型
// fn multiply(x, y) {  // 编译错误！
//     println!("{} × {} = {}", x, y, x * y);
// }

fn main() {
    multiply(3.14, 2.0);
}
```

## 函数返回值

### 基本返回值
```rust
// 返回整数
fn add(a: i32, b: i32) -> i32 {
    a + b  // 注意：没有分号！
}

// 返回字符串
fn get_greeting() -> String {
    String::from("Hello, Rust!")
}

// 返回布尔值
fn is_even(n: i32) -> bool {
    n % 2 == 0
}

fn main() {
    let sum = add(5, 3);
    println!("5 + 3 = {}", sum);
    
    let message = get_greeting();
    println!("{}", message);
    
    println!("4 是偶数吗？{}", is_even(4));
    println!("7 是偶数吗？{}", is_even(7));
}
```

### return 语句
```rust
fn max(a: i32, b: i32) -> i32 {
    if a > b {
        return a;  // 提前返回
    }
    b  // 最后的表达式作为返回值
}

fn divide(a: f64, b: f64) -> f64 {
    if b == 0.0 {
        println!("错误：除数不能为零！");
        return 0.0;  // 错误情况下的返回值
    }
    a / b
}

fn main() {
    println!("max(10, 5) = {}", max(10, 5));
    println!("max(3, 8) = {}", max(3, 8));
    
    println!("10.0 ÷ 2.0 = {}", divide(10.0, 2.0));
    println!("10.0 ÷ 0.0 = {}", divide(10.0, 0.0));
}
```

### 返回元组（多个值）
```rust
fn get_name_and_age() -> (String, u32) {
    (String::from("张三"), 25)
}

fn calculate_stats(numbers: &[i32]) -> (i32, i32, f64) {
    let min = *numbers.iter().min().unwrap();
    let max = *numbers.iter().max().unwrap();
    let avg = numbers.iter().sum::<i32>() as f64 / numbers.len() as f64;
    
    (min, max, avg)
}

fn main() {
    let (name, age) = get_name_and_age();
    println!("姓名: {}, 年龄: {}", name, age);
    
    let numbers = [1, 5, 3, 9, 2, 7];
    let (min, max, avg) = calculate_stats(&numbers);
    println!("最小值: {}, 最大值: {}, 平均值: {:.2}", min, max, avg);
}
```

## 表达式 vs 语句

### 理解表达式和语句的区别
```rust
fn main() {
    // 语句：执行操作但不返回值
    let x = 5;  // 这是一个语句
    
    // 表达式：计算并返回值
    let y = {
        let x = 3;
        x + 1  // 这是表达式，没有分号
    };  // y = 4
    
    println!("y = {}", y);
    
    // 函数调用也是表达式
    let z = add_one(5);
    println!("z = {}", z);
}

fn add_one(x: i32) -> i32 {
    x + 1  // 表达式，作为返回值
}
```

### 代码块作为表达式
```rust
fn get_discount_rate(is_member: bool, purchase_amount: f64) -> f64 {
    // 整个 if 表达式的结果作为返回值
    if is_member {
        if purchase_amount > 100.0 {
            0.15  // 会员且购买超过100元，15%折扣
        } else {
            0.10  // 会员，10%折扣
        }
    } else {
        if purchase_amount > 200.0 {
            0.05  // 非会员但购买超过200元，5%折扣
        } else {
            0.0   // 无折扣
        }
    }
}

fn main() {
    println!("会员购买150元的折扣: {:.0}%", get_discount_rate(true, 150.0) * 100.0);
    println!("非会员购买80元的折扣: {:.0}%", get_discount_rate(false, 80.0) * 100.0);
}
```

## 函数作为参数

### 函数指针
```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn multiply(a: i32, b: i32) -> i32 {
    a * b
}

// 接受函数作为参数
fn calculate(a: i32, b: i32, operation: fn(i32, i32) -> i32) -> i32 {
    operation(a, b)
}

fn main() {
    let x = 10;
    let y = 5;
    
    let sum = calculate(x, y, add);
    let product = calculate(x, y, multiply);
    
    println!("{} + {} = {}", x, y, sum);
    println!("{} × {} = {}", x, y, product);
}
```

### 高阶函数示例
```rust
fn apply_operation(numbers: &[i32], operation: fn(i32) -> i32) -> Vec<i32> {
    numbers.iter().map(|&x| operation(x)).collect()
}

fn double(x: i32) -> i32 {
    x * 2
}

fn square(x: i32) -> i32 {
    x * x
}

fn main() {
    let numbers = [1, 2, 3, 4, 5];
    
    let doubled = apply_operation(&numbers, double);
    let squared = apply_operation(&numbers, square);
    
    println!("原数组: {:?}", numbers);
    println!("翻倍后: {:?}", doubled);
    println!("平方后: {:?}", squared);
}
```

## 递归函数

### 基本递归
```rust
fn factorial(n: u32) -> u32 {
    if n <= 1 {
        1  // 基础情况
    } else {
        n * factorial(n - 1)  // 递归调用
    }
}

fn fibonacci(n: u32) -> u32 {
    match n {
        0 => 0,
        1 => 1,
        _ => fibonacci(n - 1) + fibonacci(n - 2),
    }
}

fn main() {
    println!("5! = {}", factorial(5));
    println!("10! = {}", factorial(10));
    
    for i in 0..10 {
        println!("fibonacci({}) = {}", i, fibonacci(i));
    }
}
```

### 尾递归优化
```rust
// 普通递归（可能导致栈溢出）
fn sum_recursive(n: u32) -> u32 {
    if n == 0 {
        0
    } else {
        n + sum_recursive(n - 1)
    }
}

// 尾递归版本（更高效）
fn sum_tail_recursive(n: u32) -> u32 {
    sum_tail_helper(n, 0)
}

fn sum_tail_helper(n: u32, acc: u32) -> u32 {
    if n == 0 {
        acc
    } else {
        sum_tail_helper(n - 1, acc + n)
    }
}

fn main() {
    let n = 100;
    println!("普通递归 sum({}): {}", n, sum_recursive(n));
    println!("尾递归 sum({}): {}", n, sum_tail_recursive(n));
}
```

## 函数重载（不支持）

Rust 不支持函数重载，但有替代方案：

### 使用不同的函数名
```rust
fn add_integers(a: i32, b: i32) -> i32 {
    a + b
}

fn add_floats(a: f64, b: f64) -> f64 {
    a + b
}

fn add_strings(a: &str, b: &str) -> String {
    format!("{}{}", a, b)
}

fn main() {
    println!("整数相加: {}", add_integers(5, 3));
    println!("浮点数相加: {}", add_floats(3.14, 2.86));
    println!("字符串相加: {}", add_strings("Hello, ", "World!"));
}
```

### 使用泛型（后续章节详细介绍）
```rust
fn add<T>(a: T, b: T) -> T 
where 
    T: std::ops::Add<Output = T>,
{
    a + b
}

fn main() {
    println!("整数: {}", add(5, 3));
    println!("浮点数: {}", add(3.14, 2.86));
}
```

## 函数的作用域和生命周期

### 局部变量作用域
```rust
fn outer_function() {
    let x = 10;  // 外层作用域
    
    println!("外层 x: {}", x);
    
    {
        let y = 20;  // 内层作用域
        let x = 30;  // 遮蔽外层的 x
        
        println!("内层 x: {}, y: {}", x, y);
    }  // y 在这里被销毁
    
    println!("外层 x: {}", x);  // 恢复原来的 x
    // println!("y: {}", y);  // 编译错误！y 已经不存在
}

fn main() {
    outer_function();
}
```

### 参数的所有权
```rust
fn take_ownership(s: String) {
    println!("函数内部: {}", s);
}  // s 在这里被销毁

fn borrow_string(s: &String) {
    println!("借用字符串: {}", s);
}  // s 的引用在这里结束，但原始数据不被销毁

fn main() {
    let s1 = String::from("Hello");
    take_ownership(s1);  // s1 的所有权被转移
    // println!("{}", s1);  // 编译错误！s1 已经被移动
    
    let s2 = String::from("World");
    borrow_string(&s2);  // 只是借用，不转移所有权
    println!("仍然可以使用: {}", s2);  // 正常使用
}
```

## 实用函数示例

### 字符串处理函数
```rust
/// 检查字符串是否为回文
fn is_palindrome(s: &str) -> bool {
    let s = s.to_lowercase();
    let chars: Vec<char> = s.chars().collect();
    let len = chars.len();
    
    for i in 0..len / 2 {
        if chars[i] != chars[len - 1 - i] {
            return false;
        }
    }
    true
}

/// 统计字符串中的单词数量
fn count_words(s: &str) -> usize {
    s.split_whitespace().count()
}

/// 首字母大写
fn capitalize_first_letter(s: &str) -> String {
    let mut chars = s.chars();
    match chars.next() {
        None => String::new(),
        Some(first) => first.to_uppercase().collect::<String>() + chars.as_str(),
    }
}

fn main() {
    let text1 = "level";
    let text2 = "hello world";
    let text3 = "rust programming language";
    
    println!("'{}' 是回文吗？{}", text1, is_palindrome(text1));
    println!("'{}' 是回文吗？{}", text2, is_palindrome(text2));
    
    println!("'{}' 有 {} 个单词", text3, count_words(text3));
    
    println!("首字母大写: '{}'", capitalize_first_letter("rust"));
}
```

### 数学计算函数
```rust
/// 计算最大公约数
fn gcd(mut a: u32, mut b: u32) -> u32 {
    while b != 0 {
        let temp = b;
        b = a % b;
        a = temp;
    }
    a
}

/// 计算最小公倍数
fn lcm(a: u32, b: u32) -> u32 {
    a * b / gcd(a, b)
}

/// 判断是否为质数
fn is_prime(n: u32) -> bool {
    if n < 2 {
        return false;
    }
    
    for i in 2..=(n as f64).sqrt() as u32 {
        if n % i == 0 {
            return false;
        }
    }
    true
}

/// 计算圆的面积和周长
fn circle_properties(radius: f64) -> (f64, f64) {
    let pi = std::f64::consts::PI;
    let area = pi * radius * radius;
    let circumference = 2.0 * pi * radius;
    (area, circumference)
}

fn main() {
    println!("gcd(48, 18) = {}", gcd(48, 18));
    println!("lcm(12, 8) = {}", lcm(12, 8));
    
    for n in 2..20 {
        if is_prime(n) {
            println!("{} 是质数", n);
        }
    }
    
    let radius = 5.0;
    let (area, circumference) = circle_properties(radius);
    println!("半径 {} 的圆：面积 = {:.2}, 周长 = {:.2}", radius, area, circumference);
}
```

## 函数设计原则

### 单一职责原则
```rust
// 好的设计：每个函数只做一件事
fn calculate_tax(price: f64, tax_rate: f64) -> f64 {
    price * tax_rate
}

fn format_currency(amount: f64) -> String {
    format!("¥{:.2}", amount)
}

fn print_receipt(price: f64, tax: f64) {
    let total = price + tax;
    println!("商品价格: {}", format_currency(price));
    println!("税费: {}", format_currency(tax));
    println!("总计: {}", format_currency(total));
}

// 不好的设计：一个函数做太多事情
fn process_purchase_bad(price: f64, tax_rate: f64) {
    let tax = price * tax_rate;
    let total = price + tax;
    println!("商品价格: ¥{:.2}", price);
    println!("税费: ¥{:.2}", tax);
    println!("总计: ¥{:.2}", total);
    // 还可能包含其他不相关的逻辑...
}

fn main() {
    let price = 100.0;
    let tax_rate = 0.08;
    
    // 好的方式：组合简单函数
    let tax = calculate_tax(price, tax_rate);
    print_receipt(price, tax);
}
```

### 纯函数 vs 副作用函数
```rust
// 纯函数：相同输入总是产生相同输出，无副作用
fn pure_add(a: i32, b: i32) -> i32 {
    a + b
}

// 有副作用的函数：会影响外部状态
fn impure_add_and_print(a: i32, b: i32) -> i32 {
    let result = a + b;
    println!("计算结果: {}", result);  // 副作用：打印输出
    result
}

// 更复杂的纯函数示例
fn calculate_compound_interest(principal: f64, rate: f64, years: u32) -> f64 {
    principal * (1.0 + rate).powi(years as i32)
}

fn main() {
    // 纯函数调用
    let sum1 = pure_add(5, 3);
    let sum2 = pure_add(5, 3);  // 总是返回相同结果
    
    // 有副作用的函数调用
    let sum3 = impure_add_and_print(10, 20);
    
    // 复合利息计算
    let final_amount = calculate_compound_interest(1000.0, 0.05, 10);
    println!("10年后的金额: ¥{:.2}", final_amount);
}
```

## 综合练习：学生成绩管理系统

```rust
/// 学生结构体
#[derive(Debug)]
struct Student {
    name: String,
    grades: Vec<f64>,
}

/// 创建新学生
fn create_student(name: String) -> Student {
    Student {
        name,
        grades: Vec::new(),
    }
}

/// 添加成绩
fn add_grade(student: &mut Student, grade: f64) -> bool {
    if grade >= 0.0 && grade <= 100.0 {
        student.grades.push(grade);
        true
    } else {
        false
    }
}

/// 计算平均分
fn calculate_average(grades: &[f64]) -> f64 {
    if grades.is_empty() {
        0.0
    } else {
        grades.iter().sum::<f64>() / grades.len() as f64
    }
}

/// 获取最高分
fn get_highest_grade(grades: &[f64]) -> Option<f64> {
    grades.iter().copied().fold(None, |max, x| {
        Some(max.map_or(x, |m| if x > m { x } else { m }))
    })
}

/// 获取最低分
fn get_lowest_grade(grades: &[f64]) -> Option<f64> {
    grades.iter().copied().fold(None, |min, x| {
        Some(min.map_or(x, |m| if x < m { x } else { m }))
    })
}

/// 判断成绩等级
fn get_grade_level(average: f64) -> &'static str {
    match average {
        90.0..=100.0 => "优秀",
        80.0..=89.9 => "良好", 
        70.0..=79.9 => "中等",
        60.0..=69.9 => "及格",
        _ => "不及格",
    }
}

/// 打印学生报告
fn print_student_report(student: &Student) {
    println!("\n=== {} 的成绩报告 ===", student.name);
    
    if student.grades.is_empty() {
        println!("暂无成绩记录");
        return;
    }
    
    println!("所有成绩: {:?}", student.grades);
    
    let average = calculate_average(&student.grades);
    println!("平均分: {:.2}", average);
    
    if let Some(highest) = get_highest_grade(&student.grades) {
        println!("最高分: {:.2}", highest);
    }
    
    if let Some(lowest) = get_lowest_grade(&student.grades) {
        println!("最低分: {:.2}", lowest);
    }
    
    println!("等级: {}", get_grade_level(average));
}

/// 比较两个学生的平均分
fn compare_students(student1: &Student, student2: &Student) {
    let avg1 = calculate_average(&student1.grades);
    let avg2 = calculate_average(&student2.grades);
    
    println!("\n=== 学生对比 ===");
    println!("{} 平均分: {:.2}", student1.name, avg1);
    println!("{} 平均分: {:.2}", student2.name, avg2);
    
    match avg1.partial_cmp(&avg2) {
        Some(std::cmp::Ordering::Greater) => {
            println!("{} 的成绩更好", student1.name);
        }
        Some(std::cmp::Ordering::Less) => {
            println!("{} 的成绩更好", student2.name);
        }
        Some(std::cmp::Ordering::Equal) => {
            println!("两人成绩相同");
        }
        None => {
            println!("无法比较（可能存在无效成绩）");
        }
    }
}

fn main() {
    // 创建学生
    let mut student1 = create_student("张三".to_string());
    let mut student2 = create_student("李四".to_string());
    
    // 添加成绩
    add_grade(&mut student1, 85.5);
    add_grade(&mut student1, 92.0);
    add_grade(&mut student1, 78.5);
    add_grade(&mut student1, 88.0);
    
    add_grade(&mut student2, 90.0);
    add_grade(&mut student2, 87.5);
    add_grade(&mut student2, 93.0);
    
    // 打印报告
    print_student_report(&student1);
    print_student_report(&student2);
    
    // 比较学生
    compare_students(&student1, &student2);
}
```

## 函数最佳实践总结

### 函数设计原则
1. **单一职责** - 每个函数只做一件事
2. **纯函数优先** - 尽量避免副作用
3. **明确的输入输出** - 参数和返回值类型要清晰
4. **合理的函数长度** - 一般不超过 20-30 行
5. **有意义的命名** - 函数名要能表达其功能

### 性能考虑
1. **避免不必要的克隆** - 使用引用而不是所有权转移
2. **合理使用递归** - 注意栈溢出风险
3. **内联小函数** - 编译器会自动优化
4. **避免过深的调用链** - 影响可读性和性能

### 错误处理
1. **使用 Result 类型** - 处理可能失败的操作
2. **提供默认值** - 使用 Option 类型
3. **及早返回** - 减少嵌套层次
4. **清晰的错误信息** - 帮助调试

## 下一节预告

下一节我们将学习 **Rust 条件语句** - 深入了解 if/else、match 和模式匹配！

---
*记住：好的函数是程序的基石，写出清晰、可复用的函数是优秀程序员的标志！*