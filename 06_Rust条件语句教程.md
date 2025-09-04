# Rust 教程 06：条件语句

## 条件语句概述

条件语句让程序能够根据不同情况执行不同的代码路径，是程序逻辑控制的核心。

```rust
fn main() {
    let temperature = 25;
    
    if temperature > 30 {
        println!("天气很热！");
    } else if temperature > 20 {
        println!("天气温暖");
    } else {
        println!("天气凉爽");
    }
}
```

## if 表达式

### 基本 if 语句
```rust
fn main() {
    let number = 6;
    
    if number % 4 == 0 {
        println!("数字能被 4 整除");
    } else if number % 3 == 0 {
        println!("数字能被 3 整除");
    } else if number % 2 == 0 {
        println!("数字能被 2 整除");
    } else {
        println!("数字不能被 4、3、2 整除");
    }
}
```

### 条件必须是布尔值
```rust
fn main() {
    let number = 3;
    
    // 正确：条件是布尔表达式
    if number != 0 {
        println!("数字不为零");
    }
    
    // 错误：Rust 不会自动转换类型
    // if number {  // 编译错误！
    //     println!("这在 Rust 中不工作");
    // }
    
    // 正确的写法
    if number != 0 {
        println!("数字不为零");
    }
}
```

### if 作为表达式
```rust
fn main() {
    let condition = true;
    
    // if 表达式可以赋值给变量
    let number = if condition { 5 } else { 6 };
    println!("number 的值是: {}", number);
    
    // 更实用的例子
    let weather = "sunny";
    let activity = if weather == "sunny" {
        "去公园"
    } else if weather == "rainy" {
        "在家看书"
    } else {
        "去咖啡厅"
    };
    
    println!("今天的活动: {}", activity);
}
```

### if 表达式的类型一致性
```rust
fn main() {
    let condition = true;
    
    // 正确：两个分支返回相同类型
    let number = if condition { 5 } else { 6 };
    
    // 错误：两个分支返回不同类型
    // let number = if condition { 5 } else { "six" }; // 编译错误！
    
    // 正确：使用相同的类型
    let message = if condition { "是" } else { "否" };
    println!("结果: {}", message);
}
```

## 复杂条件判断

### 逻辑运算符
```rust
fn main() {
    let age = 25;
    let has_license = true;
    let has_car = false;
    
    // 逻辑与 (&&)
    if age >= 18 && has_license {
        println!("可以开车");
    }
    
    // 逻辑或 (||)
    if has_car || age > 21 {
        println!("可以租车");
    }
    
    // 逻辑非 (!)
    if !has_car {
        println!("需要买车或租车");
    }
    
    // 复合条件
    if (age >= 18 && has_license) || (age >= 21 && !has_license) {
        println!("符合某种驾驶条件");
    }
}
```

### 短路求值
```rust
fn expensive_function() -> bool {
    println!("执行了昂贵的函数");
    true
}

fn main() {
    let quick_check = false;
    
    // 短路求值：如果第一个条件为 false，不会执行第二个函数
    if quick_check && expensive_function() {
        println!("两个条件都为真");
    } else {
        println!("至少一个条件为假");
    }
    
    // 这里 expensive_function 不会被调用
    println!("程序继续执行");
}
```

### 条件判断函数
```rust
fn is_leap_year(year: u32) -> bool {
    (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0)
}

fn get_season(month: u32) -> &'static str {
    if month >= 3 && month <= 5 {
        "春天"
    } else if month >= 6 && month <= 8 {
        "夏天"
    } else if month >= 9 && month <= 11 {
        "秋天"
    } else {
        "冬天"
    }
}

fn classify_temperature(temp: f64) -> &'static str {
    if temp < 0.0 {
        "冰冻"
    } else if temp < 10.0 {
        "寒冷"
    } else if temp < 20.0 {
        "凉爽"
    } else if temp < 30.0 {
        "温暖"
    } else {
        "炎热"
    }
}

fn main() {
    // 测试闰年判断
    let years = [2020, 2021, 2022, 2024];
    for year in years {
        println!("{} 年是闰年吗？{}", year, is_leap_year(year));
    }
    
    // 测试季节判断
    for month in 1..=12 {
        println!("{} 月是 {}", month, get_season(month));
    }
    
    // 测试温度分类
    let temperatures = [-5.0, 5.0, 15.0, 25.0, 35.0];
    for temp in temperatures {
        println!("{}°C 是 {}", temp, classify_temperature(temp));
    }
}
```

## match 表达式

### 基本 match 用法
```rust
fn main() {
    let number = 3;
    
    match number {
        1 => println!("一"),
        2 => println!("二"),
        3 => println!("三"),
        4 => println!("四"),
        5 => println!("五"),
        _ => println!("其他数字"),  // 默认分支
    }
}
```

### match 作为表达式
```rust
fn number_to_chinese(n: u32) -> &'static str {
    match n {
        1 => "一",
        2 => "二", 
        3 => "三",
        4 => "四",
        5 => "五",
        6 => "六",
        7 => "七",
        8 => "八",
        9 => "九",
        0 => "零",
        _ => "未知",
    }
}

fn main() {
    for i in 0..=10 {
        println!("{} -> {}", i, number_to_chinese(i));
    }
    
    // match 表达式赋值
    let day = 3;
    let day_name = match day {
        1 => "星期一",
        2 => "星期二",
        3 => "星期三",
        4 => "星期四",
        5 => "星期五",
        6 => "星期六",
        7 => "星期日",
        _ => "无效日期",
    };
    
    println!("第 {} 天是 {}", day, day_name);
}
```

### 匹配多个值
```rust
fn main() {
    let number = 4;
    
    match number {
        1 | 2 => println!("一或二"),
        3 | 4 | 5 => println!("三、四或五"),
        6..=10 => println!("六到十"),
        _ => println!("其他"),
    }
    
    // 字符匹配
    let letter = 'c';
    match letter {
        'a'..='z' => println!("小写字母"),
        'A'..='Z' => println!("大写字母"),
        '0'..='9' => println!("数字字符"),
        _ => println!("其他字符"),
    }
}
```

### 匹配守卫（Match Guards）
```rust
fn main() {
    let number = 4;
    let is_even = true;
    
    match number {
        x if x < 5 && is_even => println!("小于5的偶数: {}", x),
        x if x < 5 => println!("小于5的奇数: {}", x),
        x => println!("大于等于5的数: {}", x),
    }
    
    // 更复杂的守卫条件
    let point = (3, 4);
    match point {
        (x, y) if x == y => println!("对角线上的点: ({}, {})", x, y),
        (x, y) if x > y => println!("x大于y: ({}, {})", x, y),
        (x, y) if x < y => println!("x小于y: ({}, {})", x, y),
        (x, y) => println!("其他情况: ({}, {})", x, y),
    }
}
```

## 模式匹配

### 解构元组
```rust
fn main() {
    let point = (3, 5);
    
    match point {
        (0, 0) => println!("原点"),
        (0, y) => println!("在y轴上，y = {}", y),
        (x, 0) => println!("在x轴上，x = {}", x),
        (x, y) => println!("点的坐标: ({}, {})", x, y),
    }
    
    // 忽略某些值
    let triple = (1, 2, 3);
    match triple {
        (1, _, 3) => println!("第一个是1，第三个是3"),
        (_, 2, _) => println!("第二个是2"),
        _ => println!("其他情况"),
    }
}
```

### 解构数组和切片
```rust
fn main() {
    let array = [1, 2, 3, 4, 5];
    
    match array {
        [1, 2, 3, 4, 5] => println!("完全匹配"),
        [1, 2, ..] => println!("以1, 2开头"),
        [.., 4, 5] => println!("以4, 5结尾"),
        [first, .., last] => println!("第一个: {}, 最后一个: {}", first, last),
    }
    
    // 切片匹配
    let slice = &array[1..4];
    match slice {
        [2, 3, 4] => println!("匹配切片 [2, 3, 4]"),
        [x, y, z] => println!("三个元素: {}, {}, {}", x, y, z),
        _ => println!("其他情况"),
    }
}
```

### 匹配字符串
```rust
fn analyze_string(s: &str) -> &'static str {
    match s {
        "" => "空字符串",
        "hello" => "问候语",
        "goodbye" => "告别语",
        s if s.len() < 5 => "短字符串",
        s if s.len() > 10 => "长字符串",
        _ => "普通字符串",
    }
}

fn main() {
    let strings = ["", "hello", "goodbye", "hi", "this is a long string", "medium"];
    
    for s in strings {
        println!("'{}' -> {}", s, analyze_string(s));
    }
}
```

## Option 和 Result 的模式匹配

### Option 匹配
```rust
fn divide(a: f64, b: f64) -> Option<f64> {
    if b == 0.0 {
        None
    } else {
        Some(a / b)
    }
}

fn main() {
    let results = [
        divide(10.0, 2.0),
        divide(10.0, 0.0),
        divide(5.0, 2.5),
    ];
    
    for result in results {
        match result {
            Some(value) => println!("结果: {:.2}", value),
            None => println!("除数为零，无法计算"),
        }
    }
    
    // 使用 if let 简化
    let maybe_number = Some(42);
    if let Some(number) = maybe_number {
        println!("数字是: {}", number);
    } else {
        println!("没有数字");
    }
}
```

### Result 匹配
```rust
fn parse_number(s: &str) -> Result<i32, std::num::ParseIntError> {
    s.parse()
}

fn main() {
    let inputs = ["42", "abc", "123", ""];
    
    for input in inputs {
        match parse_number(input) {
            Ok(number) => println!("'{}' 解析为: {}", input, number),
            Err(error) => println!("'{}' 解析失败: {}", input, error),
        }
    }
    
    // 使用 if let 处理成功情况
    if let Ok(number) = parse_number("456") {
        println!("成功解析: {}", number);
    }
}
```

## if let 和 while let

### if let 语法糖
```rust
fn main() {
    let some_option = Some(5);
    
    // 使用 match
    match some_option {
        Some(value) => println!("值是: {}", value),
        None => (),
    }
    
    // 使用 if let（更简洁）
    if let Some(value) = some_option {
        println!("值是: {}", value);
    }
    
    // 带 else 的 if let
    let maybe_string = Some("hello".to_string());
    if let Some(s) = maybe_string {
        println!("字符串: {}", s);
    } else {
        println!("没有字符串");
    }
}
```

### while let 循环
```rust
fn main() {
    let mut stack = vec![1, 2, 3, 4, 5];
    
    // 使用 while let 处理 Option
    while let Some(value) = stack.pop() {
        println!("弹出: {}", value);
    }
    
    println!("栈现在是空的");
    
    // 处理迭代器
    let mut iter = vec!["a", "b", "c"].into_iter();
    while let Some(item) = iter.next() {
        println!("项目: {}", item);
    }
}
```

## 实用条件判断示例

### 用户权限检查
```rust
#[derive(Debug, PartialEq)]
enum UserRole {
    Admin,
    Moderator,
    User,
    Guest,
}

#[derive(Debug)]
struct User {
    name: String,
    role: UserRole,
    is_active: bool,
}

fn check_permission(user: &User, action: &str) -> bool {
    if !user.is_active {
        return false;
    }
    
    match (&user.role, action) {
        (UserRole::Admin, _) => true,  // 管理员可以做任何事
        (UserRole::Moderator, "delete") => true,
        (UserRole::Moderator, "edit") => true,
        (UserRole::Moderator, "view") => true,
        (UserRole::User, "edit") => true,
        (UserRole::User, "view") => true,
        (UserRole::Guest, "view") => true,
        _ => false,
    }
}

fn main() {
    let users = vec![
        User { name: "Alice".to_string(), role: UserRole::Admin, is_active: true },
        User { name: "Bob".to_string(), role: UserRole::Moderator, is_active: true },
        User { name: "Charlie".to_string(), role: UserRole::User, is_active: false },
        User { name: "David".to_string(), role: UserRole::Guest, is_active: true },
    ];
    
    let actions = ["view", "edit", "delete"];
    
    for user in &users {
        println!("\n用户: {} ({:?})", user.name, user.role);
        for action in &actions {
            let can_do = check_permission(user, action);
            println!("  {} {}: {}", action, "权限", if can_do { "✓" } else { "✗" });
        }
    }
}
```

### 成绩等级判定系统
```rust
#[derive(Debug)]
enum Grade {
    A,
    B,
    C,
    D,
    F,
}

impl Grade {
    fn from_score(score: f64) -> Grade {
        match score {
            90.0..=100.0 => Grade::A,
            80.0..=89.9 => Grade::B,
            70.0..=79.9 => Grade::C,
            60.0..=69.9 => Grade::D,
            _ => Grade::F,
        }
    }
    
    fn to_gpa(&self) -> f64 {
        match self {
            Grade::A => 4.0,
            Grade::B => 3.0,
            Grade::C => 2.0,
            Grade::D => 1.0,
            Grade::F => 0.0,
        }
    }
    
    fn description(&self) -> &'static str {
        match self {
            Grade::A => "优秀",
            Grade::B => "良好",
            Grade::C => "中等",
            Grade::D => "及格",
            Grade::F => "不及格",
        }
    }
}

fn calculate_final_grade(scores: &[f64], weights: &[f64]) -> Option<f64> {
    if scores.len() != weights.len() || scores.is_empty() {
        return None;
    }
    
    let total_weight: f64 = weights.iter().sum();
    if total_weight == 0.0 {
        return None;
    }
    
    let weighted_sum: f64 = scores.iter()
        .zip(weights.iter())
        .map(|(score, weight)| score * weight)
        .sum();
    
    Some(weighted_sum / total_weight)
}

fn main() {
    // 学生成绩数据：[期中考试, 期末考试, 作业, 出勤]
    let student_scores = [
        ("张三", vec![85.0, 92.0, 88.0, 95.0]),
        ("李四", vec![78.0, 85.0, 90.0, 88.0]),
        ("王五", vec![92.0, 88.0, 85.0, 92.0]),
        ("赵六", vec![65.0, 70.0, 75.0, 80.0]),
    ];
    
    // 权重：期中30%，期末40%，作业20%，出勤10%
    let weights = vec![0.3, 0.4, 0.2, 0.1];
    
    println!("学生成绩报告");
    println!("=" .repeat(50));
    
    for (name, scores) in student_scores {
        if let Some(final_score) = calculate_final_grade(&scores, &weights) {
            let grade = Grade::from_score(final_score);
            let gpa = grade.to_gpa();
            
            println!("学生: {}", name);
            println!("  各项成绩: {:?}", scores);
            println!("  最终成绩: {:.1}", final_score);
            println!("  等级: {:?} ({})", grade, grade.description());
            println!("  GPA: {:.1}", gpa);
            
            // 根据成绩给出建议
            match grade {
                Grade::A => println!("  建议: 继续保持优秀！"),
                Grade::B => println!("  建议: 很好，再努力一点可以达到优秀"),
                Grade::C => println!("  建议: 需要更加努力学习"),
                Grade::D => println!("  建议: 成绩刚好及格，需要大幅提升"),
                Grade::F => println!("  建议: 成绩不及格，需要重修或补考"),
            }
            println!();
        }
    }
}
```

### 状态机示例
```rust
#[derive(Debug, PartialEq)]
enum TrafficLight {
    Red,
    Yellow,
    Green,
}

impl TrafficLight {
    fn next(&self) -> TrafficLight {
        match self {
            TrafficLight::Red => TrafficLight::Green,
            TrafficLight::Green => TrafficLight::Yellow,
            TrafficLight::Yellow => TrafficLight::Red,
        }
    }
    
    fn duration(&self) -> u32 {
        match self {
            TrafficLight::Red => 30,    // 30秒
            TrafficLight::Yellow => 5,  // 5秒
            TrafficLight::Green => 25,  // 25秒
        }
    }
    
    fn action(&self) -> &'static str {
        match self {
            TrafficLight::Red => "停止",
            TrafficLight::Yellow => "准备",
            TrafficLight::Green => "通行",
        }
    }
}

fn simulate_traffic_light() {
    let mut current_light = TrafficLight::Red;
    let mut total_time = 0;
    
    for cycle in 1..=3 {
        println!("第 {} 个周期:", cycle);
        
        for _ in 0..3 {  // 每个周期3个状态
            println!("  {:?} 灯亮起 - {} ({}秒)", 
                     current_light, 
                     current_light.action(), 
                     current_light.duration());
            
            total_time += current_light.duration();
            current_light = current_light.next();
        }
        
        println!("  周期结束\n");
    }
    
    println!("总运行时间: {} 秒", total_time);
}

fn main() {
    simulate_traffic_light();
}
```

## 条件语句最佳实践

### 避免深层嵌套
```rust
// 不好的写法：深层嵌套
fn process_user_bad(age: Option<u32>, name: Option<String>) {
    if let Some(age) = age {
        if age >= 18 {
            if let Some(name) = name {
                if !name.is_empty() {
                    println!("处理成年用户: {}", name);
                } else {
                    println!("姓名不能为空");
                }
            } else {
                println!("缺少姓名");
            }
        } else {
            println!("用户未成年");
        }
    } else {
        println!("缺少年龄信息");
    }
}

// 好的写法：提前返回
fn process_user_good(age: Option<u32>, name: Option<String>) {
    let age = match age {
        Some(age) => age,
        None => {
            println!("缺少年龄信息");
            return;
        }
    };
    
    if age < 18 {
        println!("用户未成年");
        return;
    }
    
    let name = match name {
        Some(name) if !name.is_empty() => name,
        Some(_) => {
            println!("姓名不能为空");
            return;
        }
        None => {
            println!("缺少姓名");
            return;
        }
    };
    
    println!("处理成年用户: {}", name);
}

fn main() {
    process_user_good(Some(25), Some("张三".to_string()));
    process_user_good(Some(16), Some("李四".to_string()));
    process_user_good(None, Some("王五".to_string()));
}
```

### 使用枚举替代布尔标志
```rust
// 不好的写法：多个布尔标志
struct UserBad {
    is_admin: bool,
    is_moderator: bool,
    is_premium: bool,
}

// 好的写法：使用枚举
#[derive(Debug)]
enum UserType {
    Admin,
    Moderator,
    Premium,
    Regular,
}

struct UserGood {
    user_type: UserType,
}

impl UserGood {
    fn can_delete_posts(&self) -> bool {
        matches!(self.user_type, UserType::Admin | UserType::Moderator)
    }
    
    fn can_access_premium_features(&self) -> bool {
        matches!(self.user_type, UserType::Admin | UserType::Premium)
    }
}

fn main() {
    let user = UserGood { user_type: UserType::Moderator };
    
    println!("用户类型: {:?}", user.user_type);
    println!("可以删除帖子: {}", user.can_delete_posts());
    println!("可以访问高级功能: {}", user.can_access_premium_features());
}
```

## 性能考虑

### match vs if-else 性能
```rust
// 对于简单的数值比较，if-else 可能更快
fn classify_number_if(n: i32) -> &'static str {
    if n < 0 {
        "负数"
    } else if n == 0 {
        "零"
    } else {
        "正数"
    }
}

// 对于复杂的模式匹配，match 更高效
fn classify_number_match(n: i32) -> &'static str {
    match n {
        i32::MIN..=-1 => "负数",
        0 => "零",
        1..=i32::MAX => "正数",
    }
}

// 对于枚举，match 是最佳选择
#[derive(Debug)]
enum Color {
    Red,
    Green,
    Blue,
    RGB(u8, u8, u8),
}

fn describe_color(color: &Color) -> String {
    match color {
        Color::Red => "红色".to_string(),
        Color::Green => "绿色".to_string(),
        Color::Blue => "蓝色".to_string(),
        Color::RGB(r, g, b) => format!("RGB({}, {}, {})", r, g, b),
    }
}

fn main() {
    let numbers = [-5, 0, 10];
    for n in numbers {
        println!("{}: {} / {}", n, classify_number_if(n), classify_number_match(n));
    }
    
    let colors = [
        Color::Red,
        Color::Green,
        Color::RGB(255, 128, 0),
    ];
    
    for color in colors {
        println!("{:?}: {}", color, describe_color(&color));
    }
}
```

## 总结

### 条件语句选择指南
1. **简单条件** - 使用 `if/else`
2. **多个离散值** - 使用 `match`
3. **Option/Result** - 优先使用 `if let` 或 `match`
4. **复杂模式** - 使用 `match` 和模式匹配
5. **循环中的条件** - 考虑 `while let`

### 最佳实践
- 避免深层嵌套，使用提前返回
- 优先使用 `match` 处理枚举
- 利用模式匹配的强大功能
- 保持条件表达式的简洁性
- 使用有意义的变量名

### 性能提示
- 编译器会优化简单的条件语句
- `match` 对枚举的匹配非常高效
- 避免在条件中进行昂贵的计算
- 利用短路求值优化性能

## 下一节预告

下一节我们将学习 **Rust 循环** - 深入了解 for、while、loop 循环和迭代器的使用！

---
*记住：选择合适的条件语句能让代码更清晰、更高效！*