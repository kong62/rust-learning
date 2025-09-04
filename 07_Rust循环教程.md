# Rust 教程 07：循环

## 循环概述

循环让程序能够重复执行代码块，是处理重复任务的核心工具。Rust 提供了三种主要的循环结构：`loop`、`while` 和 `for`。

```rust
fn main() {
    // 三种循环的简单示例
    
    // 1. loop - 无限循环
    let mut count = 0;
    loop {
        count += 1;
        if count == 3 {
            break;
        }
        println!("loop: {}", count);
    }
    
    // 2. while - 条件循环
    let mut n = 3;
    while n > 0 {
        println!("while: {}", n);
        n -= 1;
    }
    
    // 3. for - 遍历循环
    for i in 1..=3 {
        println!("for: {}", i);
    }
}
```

## loop 循环

### 基本 loop 循环
```rust
fn main() {
    let mut counter = 0;
    
    loop {
        counter += 1;
        println!("计数: {}", counter);
        
        if counter == 5 {
            break;  // 跳出循环
        }
    }
    
    println!("循环结束，最终计数: {}", counter);
}
```

### loop 作为表达式
```rust
fn main() {
    let mut counter = 0;
    
    // loop 可以返回值
    let result = loop {
        counter += 1;
        
        if counter == 10 {
            break counter * 2;  // 返回值
        }
    };
    
    println!("循环返回值: {}", result);  // 输出: 20
}
```

### 嵌套循环和标签
```rust
fn main() {
    let mut count = 0;
    
    'outer: loop {
        println!("外层循环开始");
        
        'inner: loop {
            count += 1;
            println!("  内层循环: {}", count);
            
            if count == 3 {
                break 'inner;  // 跳出内层循环
            }
            
            if count == 5 {
                break 'outer;  // 跳出外层循环
            }
        }
        
        println!("外层循环继续");
        
        if count >= 10 {
            break;
        }
    }
    
    println!("所有循环结束");
}
```

### 实用的 loop 示例
```rust
use std::io;

fn get_valid_number() -> i32 {
    loop {
        println!("请输入一个1到10之间的数字:");
        
        let mut input = String::new();
        io::stdin().read_line(&mut input).expect("读取输入失败");
        
        match input.trim().parse::<i32>() {
            Ok(num) if num >= 1 && num <= 10 => {
                return num;  // 返回有效数字
            }
            Ok(_) => {
                println!("数字必须在1到10之间！");
            }
            Err(_) => {
                println!("请输入有效的数字！");
            }
        }
    }
}

fn main() {
    let number = get_valid_number();
    println!("你输入的数字是: {}", number);
}
```

## while 循环

### 基本 while 循环
```rust
fn main() {
    let mut number = 3;
    
    while number != 0 {
        println!("倒计时: {}", number);
        number -= 1;
    }
    
    println!("发射! 🚀");
}
```

### while 条件判断
```rust
fn main() {
    let mut stack = vec![1, 2, 3, 4, 5];
    
    // 处理栈中的所有元素
    while !stack.is_empty() {
        if let Some(value) = stack.pop() {
            println!("处理元素: {}", value);
        }
    }
    
    println!("栈已清空");
}
```

### while let 模式匹配
```rust
fn main() {
    let mut optional = Some(0);
    
    // 使用 while let 处理 Option
    while let Some(i) = optional {
        if i > 9 {
            println!("大于9，退出循环");
            optional = None;
        } else {
            println!("当前值: {}", i);
            optional = Some(i + 1);
        }
    }
    
    // 处理向量
    let mut vec = vec![1, 2, 3, 4, 5];
    while let Some(value) = vec.pop() {
        println!("弹出: {}", value);
    }
}
```

### 复杂条件的 while 循环
```rust
fn simulate_game() {
    let mut health = 100;
    let mut energy = 50;
    let mut round = 1;
    
    while health > 0 && energy > 0 && round <= 10 {
        println!("第 {} 回合", round);
        println!("  生命值: {}, 能量: {}", health, energy);
        
        // 模拟战斗
        health -= 15;
        energy -= 10;
        
        // 每3回合恢复一些能量
        if round % 3 == 0 {
            energy += 20;
            println!("  恢复能量! 当前能量: {}", energy);
        }
        
        round += 1;
    }
    
    // 判断游戏结束原因
    if health <= 0 {
        println!("游戏结束: 生命值耗尽");
    } else if energy <= 0 {
        println!("游戏结束: 能量耗尽");
    } else {
        println!("游戏结束: 达到最大回合数");
    }
}

fn main() {
    simulate_game();
}
```

## for 循环

### 遍历范围
```rust
fn main() {
    // 遍历范围 (不包含结束值)
    println!("1..5:");
    for i in 1..5 {
        println!("  {}", i);  // 1, 2, 3, 4
    }
    
    // 遍历范围 (包含结束值)
    println!("1..=5:");
    for i in 1..=5 {
        println!("  {}", i);  // 1, 2, 3, 4, 5
    }
    
    // 反向遍历
    println!("反向 (5..=1).rev():");
    for i in (1..=5).rev() {
        println!("  {}", i);  // 5, 4, 3, 2, 1
    }
}
```

### 遍历集合
```rust
fn main() {
    let fruits = ["苹果", "香蕉", "橙子", "葡萄"];
    
    // 遍历值
    println!("遍历值:");
    for fruit in fruits {
        println!("  {}", fruit);
    }
    
    // 遍历索引和值
    println!("遍历索引和值:");
    for (index, fruit) in fruits.iter().enumerate() {
        println!("  {}: {}", index, fruit);
    }
    
    // 遍历向量
    let numbers = vec![10, 20, 30, 40, 50];
    println!("遍历向量:");
    for number in &numbers {  // 借用，不获取所有权
        println!("  {}", number);
    }
    
    println!("向量仍然可用: {:?}", numbers);
}
```

### 遍历字符串
```rust
fn main() {
    let text = "Hello, 世界!";
    
    // 遍历字符
    println!("遍历字符:");
    for ch in text.chars() {
        println!("  '{}'", ch);
    }
    
    // 遍历字节
    println!("遍历字节:");
    for byte in text.bytes() {
        println!("  {}", byte);
    }
    
    // 遍历字符和索引
    println!("字符和索引:");
    for (i, ch) in text.char_indices() {
        println!("  位置 {}: '{}'", i, ch);
    }
}
```

### 修改集合元素
```rust
fn main() {
    let mut numbers = vec![1, 2, 3, 4, 5];
    
    // 修改每个元素
    for number in &mut numbers {
        *number *= 2;
    }
    
    println!("翻倍后: {:?}", numbers);
    
    // 使用索引修改
    for i in 0..numbers.len() {
        numbers[i] += 1;
    }
    
    println!("加1后: {:?}", numbers);
}
```

## 循环控制

### break 和 continue
```rust
fn main() {
    println!("跳过偶数，遇到10停止:");
    
    for i in 1..20 {
        if i % 2 == 0 {
            continue;  // 跳过当前迭代
        }
        
        if i == 11 {
            break;  // 跳出循环
        }
        
        println!("  {}", i);
    }
    
    println!("循环结束");
}
```

### 带标签的 break 和 continue
```rust
fn main() {
    'outer: for i in 1..5 {
        'inner: for j in 1..5 {
            if i == 2 && j == 2 {
                continue 'outer;  // 跳到外层循环的下一次迭代
            }
            
            if i == 3 && j == 3 {
                break 'outer;  // 跳出外层循环
            }
            
            println!("i: {}, j: {}", i, j);
        }
    }
    
    println!("嵌套循环结束");
}
```

### 从循环返回值
```rust
fn find_first_even(numbers: &[i32]) -> Option<i32> {
    for &number in numbers {
        if number % 2 == 0 {
            return Some(number);  // 找到第一个偶数就返回
        }
    }
    None  // 没找到偶数
}

fn find_sum_until_target(numbers: &[i32], target: i32) -> i32 {
    let mut sum = 0;
    
    for &number in numbers {
        sum += number;
        if sum >= target {
            break;
        }
    }
    
    sum
}

fn main() {
    let numbers = [1, 3, 7, 8, 9, 12];
    
    match find_first_even(&numbers) {
        Some(even) => println!("第一个偶数: {}", even),
        None => println!("没有找到偶数"),
    }
    
    let sum = find_sum_until_target(&numbers, 15);
    println!("累加到目标值的和: {}", sum);
}
```

## 迭代器基础

### 创建和使用迭代器
```rust
fn main() {
    let vec = vec![1, 2, 3, 4, 5];
    
    // 创建迭代器
    let iter = vec.iter();
    
    // 使用 for 循环消费迭代器
    for value in iter {
        println!("值: {}", value);
    }
    
    // 链式调用
    let doubled: Vec<i32> = vec
        .iter()
        .map(|x| x * 2)
        .collect();
    
    println!("翻倍后: {:?}", doubled);
}
```

### 迭代器适配器
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    
    // 过滤偶数并平方
    let even_squares: Vec<i32> = numbers
        .iter()
        .filter(|&&x| x % 2 == 0)  // 过滤偶数
        .map(|&x| x * x)           // 平方
        .collect();
    
    println!("偶数的平方: {:?}", even_squares);
    
    // 取前3个奇数
    let first_three_odds: Vec<i32> = numbers
        .iter()
        .filter(|&&x| x % 2 == 1)
        .take(3)
        .cloned()
        .collect();
    
    println!("前3个奇数: {:?}", first_three_odds);
}
```

### 迭代器消费器
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];
    
    // reduce/fold - 累积操作
    let sum: i32 = numbers.iter().sum();
    let product: i32 = numbers.iter().product();
    
    println!("和: {}", sum);
    println!("积: {}", product);
    
    // find - 查找元素
    let found = numbers.iter().find(|&&x| x > 3);
    println!("第一个大于3的数: {:?}", found);
    
    // any/all - 条件检查
    let has_even = numbers.iter().any(|&x| x % 2 == 0);
    let all_positive = numbers.iter().all(|&x| x > 0);
    
    println!("包含偶数: {}", has_even);
    println!("全部为正数: {}", all_positive);
    
    // count - 计数
    let even_count = numbers.iter().filter(|&&x| x % 2 == 0).count();
    println!("偶数个数: {}", even_count);
}
```

## 实用循环示例

### 数据处理和统计
```rust
#[derive(Debug)]
struct Student {
    name: String,
    grades: Vec<f64>,
}

impl Student {
    fn new(name: &str, grades: Vec<f64>) -> Self {
        Self {
            name: name.to_string(),
            grades,
        }
    }
    
    fn average(&self) -> f64 {
        if self.grades.is_empty() {
            0.0
        } else {
            self.grades.iter().sum::<f64>() / self.grades.len() as f64
        }
    }
}

fn analyze_class(students: &[Student]) {
    println!("班级成绩分析");
    println!("=" .repeat(40));
    
    let mut total_average = 0.0;
    let mut highest_average = 0.0;
    let mut lowest_average = 100.0;
    let mut best_student = "";
    
    // 分析每个学生
    for student in students {
        let avg = student.average();
        total_average += avg;
        
        if avg > highest_average {
            highest_average = avg;
            best_student = &student.name;
        }
        
        if avg < lowest_average {
            lowest_average = avg;
        }
        
        println!("{}: 平均分 {:.2}", student.name, avg);
    }
    
    // 计算班级统计
    let class_average = total_average / students.len() as f64;
    
    println!("\n班级统计:");
    println!("班级平均分: {:.2}", class_average);
    println!("最高平均分: {:.2} ({})", highest_average, best_student);
    println!("最低平均分: {:.2}", lowest_average);
    
    // 统计各分数段人数
    let mut grade_distribution = [0; 5];  // A, B, C, D, F
    
    for student in students {
        let avg = student.average();
        let grade_index = match avg {
            90.0..=100.0 => 0,  // A
            80.0..=89.9 => 1,   // B
            70.0..=79.9 => 2,   // C
            60.0..=69.9 => 3,   // D
            _ => 4,             // F
        };
        grade_distribution[grade_index] += 1;
    }
    
    println!("\n成绩分布:");
    let grade_labels = ["A (90-100)", "B (80-89)", "C (70-79)", "D (60-69)", "F (<60)"];
    for (i, &count) in grade_distribution.iter().enumerate() {
        println!("{}: {} 人", grade_labels[i], count);
    }
}

fn main() {
    let students = vec![
        Student::new("张三", vec![85.0, 92.0, 78.0, 88.0]),
        Student::new("李四", vec![90.0, 87.0, 93.0, 89.0]),
        Student::new("王五", vec![76.0, 82.0, 79.0, 85.0]),
        Student::new("赵六", vec![95.0, 91.0, 88.0, 94.0]),
        Student::new("钱七", vec![68.0, 72.0, 75.0, 70.0]),
    ];
    
    analyze_class(&students);
}
```

### 游戏循环示例
```rust
use std::io;

#[derive(Debug)]
struct Player {
    name: String,
    health: i32,
    score: i32,
}

impl Player {
    fn new(name: String) -> Self {
        Self {
            name,
            health: 100,
            score: 0,
        }
    }
    
    fn is_alive(&self) -> bool {
        self.health > 0
    }
    
    fn take_damage(&mut self, damage: i32) {
        self.health -= damage;
        if self.health < 0 {
            self.health = 0;
        }
    }
    
    fn heal(&mut self, amount: i32) {
        self.health += amount;
        if self.health > 100 {
            self.health = 100;
        }
    }
    
    fn add_score(&mut self, points: i32) {
        self.score += points;
    }
}

fn get_player_choice() -> String {
    println!("\n选择行动:");
    println!("1. 攻击怪物");
    println!("2. 使用治疗药水");
    println!("3. 查看状态");
    println!("4. 退出游戏");
    print!("请输入选择 (1-4): ");
    
    let mut input = String::new();
    io::stdin().read_line(&mut input).expect("读取输入失败");
    input.trim().to_string()
}

fn game_loop() {
    println!("欢迎来到冒险游戏!");
    
    let mut player = Player::new("勇者".to_string());
    let mut round = 1;
    let mut potions = 3;
    
    while player.is_alive() {
        println!("\n" + &"=".repeat(50));
        println!("第 {} 回合", round);
        println!("生命值: {} | 分数: {} | 药水: {}", 
                 player.health, player.score, potions);
        
        match get_player_choice().as_str() {
            "1" => {
                // 攻击怪物
                println!("你攻击了怪物!");
                player.add_score(10);
                
                // 怪物反击
                let damage = (round % 3 + 1) * 5;  // 伤害随回合增加
                player.take_damage(damage);
                println!("怪物对你造成了 {} 点伤害!", damage);
                
                if !player.is_alive() {
                    println!("你被怪物击败了!");
                    break;
                }
            }
            
            "2" => {
                // 使用治疗药水
                if potions > 0 {
                    player.heal(30);
                    potions -= 1;
                    println!("你使用了治疗药水，恢复了30点生命值!");
                } else {
                    println!("你没有治疗药水了!");
                    continue;  // 不消耗回合
                }
            }
            
            "3" => {
                // 查看状态
                println!("玩家状态:");
                println!("  姓名: {}", player.name);
                println!("  生命值: {}/100", player.health);
                println!("  分数: {}", player.score);
                println!("  剩余药水: {}", potions);
                continue;  // 不消耗回合
            }
            
            "4" => {
                // 退出游戏
                println!("感谢游戏!");
                break;
            }
            
            _ => {
                println!("无效选择，请重新输入!");
                continue;  // 不消耗回合
            }
        }
        
        round += 1;
        
        // 每5回合获得一个药水
        if round % 5 == 0 {
            potions += 1;
            println!("你找到了一个治疗药水!");
        }
    }
    
    println!("\n游戏结束!");
    println!("最终分数: {}", player.score);
    println!("存活回合: {}", round - 1);
}

fn main() {
    game_loop();
}
```

### 文件处理循环
```rust
use std::fs::File;
use std::io::{BufRead, BufReader, Result};

fn count_words_in_file(filename: &str) -> Result<()> {
    let file = File::open(filename)?;
    let reader = BufReader::new(file);
    
    let mut line_count = 0;
    let mut word_count = 0;
    let mut char_count = 0;
    
    for line in reader.lines() {
        let line = line?;
        line_count += 1;
        char_count += line.len();
        
        // 统计单词数
        let words: Vec<&str> = line.split_whitespace().collect();
        word_count += words.len();
    }
    
    println!("文件统计 ({}):", filename);
    println!("  行数: {}", line_count);
    println!("  单词数: {}", word_count);
    println!("  字符数: {}", char_count);
    
    Ok(())
}

fn process_csv_data(data: &str) {
    let mut headers = Vec::new();
    let mut rows = Vec::new();
    
    for (index, line) in data.lines().enumerate() {
        let fields: Vec<&str> = line.split(',').collect();
        
        if index == 0 {
            headers = fields;
            println!("CSV 表头: {:?}", headers);
        } else {
            rows.push(fields);
        }
    }
    
    println!("数据行数: {}", rows.len());
    
    // 处理每一行数据
    for (row_index, row) in rows.iter().enumerate() {
        println!("第 {} 行:", row_index + 1);
        for (col_index, &value) in row.iter().enumerate() {
            if col_index < headers.len() {
                println!("  {}: {}", headers[col_index], value);
            }
        }
    }
}

fn main() {
    // 模拟 CSV 数据
    let csv_data = "姓名,年龄,城市\n张三,25,北京\n李四,30,上海\n王五,28,广州";
    
    println!("处理 CSV 数据:");
    process_csv_data(csv_data);
    
    // 如果有实际文件，可以这样使用：
    // if let Err(e) = count_words_in_file("example.txt") {
    //     println!("处理文件时出错: {}", e);
    // }
}
```

## 性能优化

### 迭代器 vs 传统循环
```rust
fn sum_traditional(numbers: &[i32]) -> i32 {
    let mut sum = 0;
    for i in 0..numbers.len() {
        sum += numbers[i];
    }
    sum
}

fn sum_iterator(numbers: &[i32]) -> i32 {
    numbers.iter().sum()
}

fn filter_and_map_traditional(numbers: &[i32]) -> Vec<i32> {
    let mut result = Vec::new();
    for &num in numbers {
        if num % 2 == 0 {
            result.push(num * num);
        }
    }
    result
}

fn filter_and_map_iterator(numbers: &[i32]) -> Vec<i32> {
    numbers
        .iter()
        .filter(|&&x| x % 2 == 0)
        .map(|&x| x * x)
        .collect()
}

fn main() {
    let numbers: Vec<i32> = (1..=1000).collect();
    
    // 两种方式的结果应该相同
    let sum1 = sum_traditional(&numbers);
    let sum2 = sum_iterator(&numbers);
    println!("传统循环求和: {}", sum1);
    println!("迭代器求和: {}", sum2);
    
    let filtered1 = filter_and_map_traditional(&numbers[..10]);
    let filtered2 = filter_and_map_iterator(&numbers[..10]);
    println!("传统方式: {:?}", filtered1);
    println!("迭代器方式: {:?}", filtered2);
}
```

### 避免不必要的分配
```rust
fn process_strings_bad(strings: &[String]) -> Vec<String> {
    let mut result = Vec::new();
    
    for s in strings {
        // 不好：每次都创建新字符串
        let processed = s.to_uppercase();
        if processed.len() > 3 {
            result.push(processed);
        }
    }
    
    result
}

fn process_strings_good(strings: &[String]) -> Vec<String> {
    strings
        .iter()
        .filter(|s| s.len() > 3)  // 先过滤，减少处理量
        .map(|s| s.to_uppercase())
        .collect()
}

fn main() {
    let strings = vec![
        "hi".to_string(),
        "hello".to_string(),
        "world".to_string(),
        "rust".to_string(),
    ];
    
    let result1 = process_strings_bad(&strings);
    let result2 = process_strings_good(&strings);
    
    println!("结果1: {:?}", result1);
    println!("结果2: {:?}", result2);
}
```

## 循环最佳实践

### 选择合适的循环类型
```rust
fn main() {
    // 1. 已知迭代次数 -> 使用 for 和范围
    for i in 0..10 {
        println!("计数: {}", i);
    }
    
    // 2. 遍历集合 -> 使用 for
    let items = vec![1, 2, 3, 4, 5];
    for item in &items {
        println!("项目: {}", item);
    }
    
    // 3. 条件循环 -> 使用 while
    let mut count = 0;
    while count < 5 {
        println!("while 计数: {}", count);
        count += 1;
    }
    
    // 4. 无限循环或复杂退出条件 -> 使用 loop
    let mut attempts = 0;
    loop {
        attempts += 1;
        if attempts > 3 {
            break;
        }
        println!("尝试: {}", attempts);
    }
}
```

### 避免常见陷阱
```rust
fn main() {
    let mut vec = vec![1, 2, 3, 4, 5];
    
    // 错误：在循环中修改正在遍历的集合
    // for item in &vec {
    //     vec.push(*item);  // 编译错误！
    // }
    
    // 正确：使用索引或先收集要添加的元素
    let items_to_add: Vec<i32> = vec.iter().cloned().collect();
    for item in items_to_add {
        vec.push(item);
    }
    
    println!("修改后的向量: {:?}", vec);
    
    // 避免不必要的克隆
    let strings = vec!["hello".to_string(), "world".to_string()];
    
    // 不好：不必要的克隆
    // for s in strings.clone() {
    //     println!("{}", s);
    // }
    
    // 好：使用引用
    for s in &strings {
        println!("{}", s);
    }
}
```

## 总结

### 循环类型选择指南
1. **for 循环** - 遍历集合或已知范围
2. **while 循环** - 基于条件的循环
3. **loop 循环** - 无限循环或复杂退出逻辑
4. **迭代器** - 函数式编程风格，通常更高效

### 性能提示
- 迭代器通常比手写循环更快
- 避免在循环中进行昂贵的操作
- 使用引用而不是所有权转移
- 考虑使用并行迭代器处理大数据

### 最佳实践
- 优先使用 for 循环遍历集合
- 使用有意义的变量名
- 避免深层嵌套循环
- 合理使用 break 和 continue
- 利用迭代器的链式调用

## 下一节预告

下一节我们将学习 **Rust 迭代器** - 深入了解迭代器的高级用法、适配器和消费器！

---
*记住：选择合适的循环结构能让代码更清晰、更高效！*