# Rust 教程 08：迭代器

## 迭代器概述

迭代器是 Rust 中处理数据集合的强大工具，它提供了函数式编程的方式来处理数据。迭代器是惰性的（lazy），只有在被消费时才会执行计算。

```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];
    
    // 创建迭代器（惰性，不会立即执行）
    let iter = numbers
        .iter()
        .map(|x| x * 2)
        .filter(|&&x| x > 4);
    
    // 消费迭代器（这时才真正执行）
    let result: Vec<i32> = iter.collect();
    println!("结果: {:?}", result);  // [6, 8, 10]
}
```

## 创建迭代器

### 从集合创建迭代器
```rust
fn main() {
    let vec = vec![1, 2, 3, 4, 5];
    
    // iter() - 创建不可变引用的迭代器
    let iter1 = vec.iter();
    for item in iter1 {
        println!("不可变引用: {}", item);  // item 类型是 &i32
    }
    
    // into_iter() - 创建获取所有权的迭代器
    let iter2 = vec.clone().into_iter();
    for item in iter2 {
        println!("所有权: {}", item);  // item 类型是 i32
    }
    
    // iter_mut() - 创建可变引用的迭代器
    let mut vec_mut = vec![1, 2, 3, 4, 5];
    let iter3 = vec_mut.iter_mut();
    for item in iter3 {
        *item *= 2;  // item 类型是 &mut i32
    }
    println!("修改后: {:?}", vec_mut);
}
```

### 从范围创建迭代器
```rust
fn main() {
    // 范围迭代器
    let range_iter = (1..6);
    let numbers: Vec<i32> = range_iter.collect();
    println!("范围: {:?}", numbers);
    
    // 无限迭代器
    let infinite = (0..).take(5);
    let first_five: Vec<i32> = infinite.collect();
    println!("前5个数: {:?}", first_five);
    
    // 步长迭代器
    let step_iter = (0..10).step_by(2);
    let even_numbers: Vec<i32> = step_iter.collect();
    println!("偶数位置: {:?}", even_numbers);
}
```

### 自定义迭代器
```rust
struct Counter {
    current: usize,
    max: usize,
}

impl Counter {
    fn new(max: usize) -> Counter {
        Counter { current: 0, max }
    }
}

impl Iterator for Counter {
    type Item = usize;
    
    fn next(&mut self) -> Option<Self::Item> {
        if self.current < self.max {
            let current = self.current;
            self.current += 1;
            Some(current)
        } else {
            None
        }
    }
}

fn main() {
    let counter = Counter::new(5);
    
    for num in counter {
        println!("计数: {}", num);
    }
    
    // 使用自定义迭代器的方法
    let counter2 = Counter::new(10);
    let sum: usize = counter2.filter(|&x| x % 2 == 0).sum();
    println!("偶数和: {}", sum);
}
```

## 迭代器适配器

### map - 转换每个元素
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];
    
    // 简单映射
    let doubled: Vec<i32> = numbers
        .iter()
        .map(|x| x * 2)
        .collect();
    println!("翻倍: {:?}", doubled);
    
    // 复杂映射
    let words = vec!["hello", "world", "rust"];
    let lengths: Vec<usize> = words
        .iter()
        .map(|s| s.len())
        .collect();
    println!("长度: {:?}", lengths);
    
    // 映射到不同类型
    let numbers_str: Vec<String> = numbers
        .iter()
        .map(|n| format!("数字{}", n))
        .collect();
    println!("字符串: {:?}", numbers_str);
}
```

### filter - 过滤元素
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    
    // 过滤偶数
    let evens: Vec<&i32> = numbers
        .iter()
        .filter(|&&x| x % 2 == 0)
        .collect();
    println!("偶数: {:?}", evens);
    
    // 过滤大于5的数
    let greater_than_five: Vec<&i32> = numbers
        .iter()
        .filter(|&&x| x > 5)
        .collect();
    println!("大于5: {:?}", greater_than_five);
    
    // 复杂过滤条件
    let words = vec!["apple", "banana", "cherry", "date"];
    let long_words: Vec<&str> = words
        .iter()
        .filter(|word| word.len() > 5)
        .cloned()
        .collect();
    println!("长单词: {:?}", long_words);
}
```

### enumerate - 添加索引
```rust
fn main() {
    let fruits = vec!["苹果", "香蕉", "橙子"];
    
    // 获取索引和值
    for (index, fruit) in fruits.iter().enumerate() {
        println!("{}: {}", index, fruit);
    }
    
    // 在链式调用中使用
    let indexed_fruits: Vec<(usize, &str)> = fruits
        .iter()
        .enumerate()
        .filter(|(i, _)| i % 2 == 0)  // 只要偶数索引
        .map(|(i, &fruit)| (i, fruit))
        .collect();
    
    println!("偶数索引的水果: {:?}", indexed_fruits);
}
```

### zip - 组合两个迭代器
```rust
fn main() {
    let names = vec!["张三", "李四", "王五"];
    let ages = vec![25, 30, 28];
    let cities = vec!["北京", "上海", "广州"];
    
    // 组合两个迭代器
    let people: Vec<(&str, &i32)> = names
        .iter()
        .zip(ages.iter())
        .collect();
    println!("姓名和年龄: {:?}", people);
    
    // 组合多个迭代器
    for ((name, age), city) in names.iter().zip(ages.iter()).zip(cities.iter()) {
        println!("{}, {}岁, 住在{}", name, age, city);
    }
    
    // 使用 zip 进行计算
    let vec1 = vec![1, 2, 3, 4];
    let vec2 = vec![10, 20, 30, 40];
    let sums: Vec<i32> = vec1
        .iter()
        .zip(vec2.iter())
        .map(|(a, b)| a + b)
        .collect();
    println!("对应元素相加: {:?}", sums);
}
```

### take 和 skip - 限制和跳过元素
```rust
fn main() {
    let numbers: Vec<i32> = (1..=20).collect();
    
    // 取前5个元素
    let first_five: Vec<i32> = numbers
        .iter()
        .take(5)
        .cloned()
        .collect();
    println!("前5个: {:?}", first_five);
    
    // 跳过前5个元素
    let skip_five: Vec<i32> = numbers
        .iter()
        .skip(5)
        .cloned()
        .collect();
    println!("跳过前5个: {:?}", skip_five);
    
    // 组合使用：跳过前5个，然后取5个
    let middle_five: Vec<i32> = numbers
        .iter()
        .skip(5)
        .take(5)
        .cloned()
        .collect();
    println!("中间5个: {:?}", middle_five);
    
    // take_while 和 skip_while
    let take_while_small: Vec<i32> = numbers
        .iter()
        .take_while(|&&x| x < 8)
        .cloned()
        .collect();
    println!("小于8的连续元素: {:?}", take_while_small);
}
```

### chain - 连接迭代器
```rust
fn main() {
    let vec1 = vec![1, 2, 3];
    let vec2 = vec![4, 5, 6];
    let vec3 = vec![7, 8, 9];
    
    // 连接两个迭代器
    let chained: Vec<i32> = vec1
        .iter()
        .chain(vec2.iter())
        .cloned()
        .collect();
    println!("连接两个: {:?}", chained);
    
    // 连接多个迭代器
    let all_chained: Vec<i32> = vec1
        .iter()
        .chain(vec2.iter())
        .chain(vec3.iter())
        .cloned()
        .collect();
    println!("连接三个: {:?}", all_chained);
    
    // 与其他适配器组合
    let filtered_chained: Vec<i32> = vec1
        .iter()
        .chain(vec2.iter())
        .filter(|&&x| x % 2 == 0)
        .cloned()
        .collect();
    println!("连接后过滤偶数: {:?}", filtered_chained);
}
```

## 迭代器消费器

### collect - 收集到集合
```rust
use std::collections::{HashMap, HashSet};

fn main() {
    let numbers = vec![1, 2, 3, 4, 5];
    
    // 收集到 Vec
    let doubled_vec: Vec<i32> = numbers
        .iter()
        .map(|x| x * 2)
        .collect();
    println!("Vec: {:?}", doubled_vec);
    
    // 收集到 HashSet
    let number_set: HashSet<i32> = numbers
        .iter()
        .cloned()
        .collect();
    println!("HashSet: {:?}", number_set);
    
    // 收集到 HashMap
    let number_map: HashMap<i32, String> = numbers
        .iter()
        .map(|&n| (n, format!("数字{}", n)))
        .collect();
    println!("HashMap: {:?}", number_map);
    
    // 收集到字符串
    let chars = vec!['H', 'e', 'l', 'l', 'o'];
    let word: String = chars.iter().collect();
    println!("字符串: {}", word);
}
```

### reduce 和 fold - 累积操作
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];
    
    // reduce - 使用第一个元素作为初始值
    let sum = numbers.iter().cloned().reduce(|acc, x| acc + x);
    println!("reduce 求和: {:?}", sum);  // Some(15)
    
    // fold - 指定初始值
    let sum_fold = numbers.iter().fold(0, |acc, x| acc + x);
    println!("fold 求和: {}", sum_fold);  // 15
    
    // 计算乘积
    let product = numbers.iter().fold(1, |acc, x| acc * x);
    println!("乘积: {}", product);
    
    // 构建字符串
    let words = vec!["Hello", "World", "Rust"];
    let sentence = words.iter().fold(String::new(), |mut acc, word| {
        if !acc.is_empty() {
            acc.push(' ');
        }
        acc.push_str(word);
        acc
    });
    println!("句子: {}", sentence);
    
    // 找最大值
    let max = numbers.iter().fold(i32::MIN, |acc, &x| acc.max(x));
    println!("最大值: {}", max);
}
```

### find 和 position - 查找元素
```rust
fn main() {
    let numbers = vec![1, 3, 5, 8, 9, 12];
    
    // find - 查找第一个满足条件的元素
    let first_even = numbers.iter().find(|&&x| x % 2 == 0);
    println!("第一个偶数: {:?}", first_even);  // Some(&8)
    
    // position - 查找第一个满足条件的元素位置
    let even_position = numbers.iter().position(|&x| x % 2 == 0);
    println!("第一个偶数的位置: {:?}", even_position);  // Some(3)
    
    // 查找字符串
    let words = vec!["apple", "banana", "cherry", "date"];
    let long_word = words.iter().find(|word| word.len() > 6);
    println!("长单词: {:?}", long_word);
    
    // 复杂查找条件
    #[derive(Debug)]
    struct Person {
        name: String,
        age: u32,
    }
    
    let people = vec![
        Person { name: "Alice".to_string(), age: 25 },
        Person { name: "Bob".to_string(), age: 30 },
        Person { name: "Charlie".to_string(), age: 35 },
    ];
    
    let adult = people.iter().find(|person| person.age >= 30);
    println!("第一个30岁以上的人: {:?}", adult);
}
```

### any 和 all - 条件检查
```rust
fn main() {
    let numbers = vec![2, 4, 6, 8, 10];
    let mixed = vec![1, 2, 3, 4, 5];
    
    // any - 检查是否有任何元素满足条件
    let has_even = mixed.iter().any(|&x| x % 2 == 0);
    println!("包含偶数: {}", has_even);  // true
    
    let has_large = numbers.iter().any(|&x| x > 100);
    println!("包含大于100的数: {}", has_large);  // false
    
    // all - 检查是否所有元素都满足条件
    let all_even = numbers.iter().all(|&x| x % 2 == 0);
    println!("全部是偶数: {}", all_even);  // true
    
    let all_positive = mixed.iter().all(|&x| x > 0);
    println!("全部是正数: {}", all_positive);  // true
    
    // 字符串检查
    let words = vec!["hello", "world", "rust"];
    let all_lowercase = words.iter().all(|word| {
        word.chars().all(|c| c.is_lowercase())
    });
    println!("全部小写: {}", all_lowercase);
}
```

### count 和 sum - 统计操作
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    
    // count - 计算元素数量
    let even_count = numbers.iter().filter(|&&x| x % 2 == 0).count();
    println!("偶数个数: {}", even_count);
    
    // sum - 求和
    let total: i32 = numbers.iter().sum();
    println!("总和: {}", total);
    
    // product - 求积
    let product: i32 = numbers.iter().take(4).product();
    println!("前4个数的乘积: {}", product);
    
    // 复杂统计
    let words = vec!["hello", "world", "rust", "programming"];
    let total_chars = words.iter().map(|word| word.len()).sum::<usize>();
    println!("总字符数: {}", total_chars);
    
    let long_words_count = words.iter().filter(|word| word.len() > 5).count();
    println!("长单词数量: {}", long_words_count);
}
```

## 高级迭代器技巧

### 扁平化 - flatten 和 flat_map
```rust
fn main() {
    // flatten - 扁平化嵌套结构
    let nested = vec![vec![1, 2], vec![3, 4], vec![5, 6]];
    let flattened: Vec<i32> = nested.iter().flatten().cloned().collect();
    println!("扁平化: {:?}", flattened);
    
    // flat_map - 映射后扁平化
    let words = vec!["hello", "world"];
    let chars: Vec<char> = words
        .iter()
        .flat_map(|word| word.chars())
        .collect();
    println!("所有字符: {:?}", chars);
    
    // 处理 Option
    let options = vec![Some(1), None, Some(2), Some(3), None];
    let values: Vec<i32> = options.iter().flatten().cloned().collect();
    println!("有效值: {:?}", values);
    
    // 复杂的 flat_map 示例
    let sentences = vec!["Hello world", "Rust is great"];
    let all_words: Vec<&str> = sentences
        .iter()
        .flat_map(|sentence| sentence.split_whitespace())
        .collect();
    println!("所有单词: {:?}", all_words);
}
```

### 分组和分区 - partition
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    
    // partition - 根据条件分成两组
    let (evens, odds): (Vec<i32>, Vec<i32>) = numbers
        .iter()
        .cloned()
        .partition(|&x| x % 2 == 0);
    
    println!("偶数: {:?}", evens);
    println!("奇数: {:?}", odds);
    
    // 字符串分区
    let words = vec!["apple", "banana", "cherry", "date", "elderberry"];
    let (short, long): (Vec<&str>, Vec<&str>) = words
        .iter()
        .cloned()
        .partition(|word| word.len() <= 5);
    
    println!("短单词: {:?}", short);
    println!("长单词: {:?}", long);
}
```

### 自定义收集器
```rust
use std::collections::HashMap;

fn main() {
    let words = vec!["apple", "banana", "apple", "cherry", "banana", "date"];
    
    // 统计单词出现次数
    let word_count: HashMap<&str, usize> = words
        .iter()
        .fold(HashMap::new(), |mut acc, &word| {
            *acc.entry(word).or_insert(0) += 1;
            acc
        });
    
    println!("单词计数: {:?}", word_count);
    
    // 按长度分组
    let grouped_by_length: HashMap<usize, Vec<&str>> = words
        .iter()
        .fold(HashMap::new(), |mut acc, &word| {
            acc.entry(word.len()).or_insert_with(Vec::new).push(word);
            acc
        });
    
    println!("按长度分组: {:?}", grouped_by_length);
}
```

## 实用迭代器示例

### 数据处理管道
```rust
#[derive(Debug, Clone)]
struct Sale {
    product: String,
    amount: f64,
    quantity: i32,
    region: String,
}

impl Sale {
    fn new(product: &str, amount: f64, quantity: i32, region: &str) -> Self {
        Self {
            product: product.to_string(),
            amount,
            quantity,
            region: region.to_string(),
        }
    }
    
    fn total_value(&self) -> f64 {
        self.amount * self.quantity as f64
    }
}

fn analyze_sales(sales: &[Sale]) {
    println!("销售数据分析");
    println!("=" .repeat(50));
    
    // 总销售额
    let total_revenue: f64 = sales
        .iter()
        .map(|sale| sale.total_value())
        .sum();
    println!("总销售额: ¥{:.2}", total_revenue);
    
    // 按地区统计
    use std::collections::HashMap;
    let region_revenue: HashMap<String, f64> = sales
        .iter()
        .fold(HashMap::new(), |mut acc, sale| {
            *acc.entry(sale.region.clone()).or_insert(0.0) += sale.total_value();
            acc
        });
    
    println!("\n按地区统计:");
    for (region, revenue) in &region_revenue {
        println!("  {}: ¥{:.2}", region, revenue);
    }
    
    // 最畅销产品
    let product_sales: HashMap<String, i32> = sales
        .iter()
        .fold(HashMap::new(), |mut acc, sale| {
            *acc.entry(sale.product.clone()).or_insert(0) += sale.quantity;
            acc
        });
    
    let best_selling = product_sales
        .iter()
        .max_by_key(|(_, &quantity)| quantity);
    
    if let Some((product, quantity)) = best_selling {
        println!("\n最畅销产品: {} (销量: {})", product, quantity);
    }
    
    // 高价值订单（单笔超过1000元）
    let high_value_orders: Vec<&Sale> = sales
        .iter()
        .filter(|sale| sale.total_value() > 1000.0)
        .collect();
    
    println!("\n高价值订单数量: {}", high_value_orders.len());
    
    // 平均订单价值
    let avg_order_value = total_revenue / sales.len() as f64;
    println!("平均订单价值: ¥{:.2}", avg_order_value);
}

fn main() {
    let sales = vec![
        Sale::new("笔记本电脑", 5000.0, 2, "北京"),
        Sale::new("鼠标", 50.0, 10, "上海"),
        Sale::new("键盘", 200.0, 5, "北京"),
        Sale::new("显示器", 1500.0, 3, "广州"),
        Sale::new("笔记本电脑", 5000.0, 1, "上海"),
        Sale::new("鼠标", 50.0, 20, "广州"),
        Sale::new("键盘", 200.0, 8, "深圳"),
    ];
    
    analyze_sales(&sales);
}
```

### 文本处理示例
```rust
use std::collections::{HashMap, HashSet};

fn analyze_text(text: &str) {
    println!("文本分析");
    println!("=" .repeat(40));
    
    // 基本统计
    let char_count = text.chars().count();
    let word_count = text.split_whitespace().count();
    let line_count = text.lines().count();
    
    println!("字符数: {}", char_count);
    println!("单词数: {}", word_count);
    println!("行数: {}", line_count);
    
    // 单词频率统计
    let word_freq: HashMap<String, usize> = text
        .split_whitespace()
        .map(|word| word.to_lowercase().trim_matches(|c: char| !c.is_alphabetic()).to_string())
        .filter(|word| !word.is_empty())
        .fold(HashMap::new(), |mut acc, word| {
            *acc.entry(word).or_insert(0) += 1;
            acc
        });
    
    // 最常见的5个单词
    let mut word_freq_vec: Vec<_> = word_freq.iter().collect();
    word_freq_vec.sort_by(|a, b| b.1.cmp(a.1));
    
    println!("\n最常见的单词:");
    for (word, count) in word_freq_vec.iter().take(5) {
        println!("  {}: {} 次", word, count);
    }
    
    // 唯一单词数
    let unique_words: HashSet<String> = text
        .split_whitespace()
        .map(|word| word.to_lowercase())
        .collect();
    println!("\n唯一单词数: {}", unique_words.len());
    
    // 平均单词长度
    let avg_word_length: f64 = text
        .split_whitespace()
        .map(|word| word.len())
        .sum::<usize>() as f64 / word_count as f64;
    println!("平均单词长度: {:.2} 字符", avg_word_length);
    
    // 最长的单词
    let longest_word = text
        .split_whitespace()
        .max_by_key(|word| word.len());
    if let Some(word) = longest_word {
        println!("最长单词: {} ({} 字符)", word, word.len());
    }
    
    // 字符频率分析
    let char_freq: HashMap<char, usize> = text
        .chars()
        .filter(|c| c.is_alphabetic())
        .map(|c| c.to_lowercase().next().unwrap())
        .fold(HashMap::new(), |mut acc, c| {
            *acc.entry(c).or_insert(0) += 1;
            acc
        });
    
    let most_common_char = char_freq
        .iter()
        .max_by_key(|(_, &count)| count);
    
    if let Some((ch, count)) = most_common_char {
        println!("最常见字母: '{}' ({} 次)", ch, count);
    }
}

fn main() {
    let text = "
        Rust is a systems programming language that runs blazingly fast,
        prevents segfaults, and guarantees thread safety. It accomplishes
        these goals by being memory safe without using garbage collection.
        Rust is fast and memory-efficient: with no runtime or garbage
        collector, it can power performance-critical services, run on
        embedded devices, and easily integrate with other languages.
    ";
    
    analyze_text(text);
}
```

### 数据转换管道
```rust
#[derive(Debug, Clone)]
struct Employee {
    id: u32,
    name: String,
    department: String,
    salary: f64,
    years_experience: u32,
}

impl Employee {
    fn new(id: u32, name: &str, department: &str, salary: f64, years_experience: u32) -> Self {
        Self {
            id,
            name: name.to_string(),
            department: department.to_string(),
            salary,
            years_experience,
        }
    }
}

fn process_employee_data(employees: &[Employee]) {
    println!("员工数据处理");
    println!("=" .repeat(50));
    
    // 高级员工筛选和排序
    let senior_employees: Vec<&Employee> = employees
        .iter()
        .filter(|emp| emp.years_experience >= 5)
        .filter(|emp| emp.salary > 50000.0)
        .collect();
    
    println!("高级员工数量: {}", senior_employees.len());
    
    // 按部门分组并计算平均薪资
    use std::collections::HashMap;
    let dept_stats: HashMap<String, (f64, usize)> = employees
        .iter()
        .fold(HashMap::new(), |mut acc, emp| {
            let entry = acc.entry(emp.department.clone()).or_insert((0.0, 0));
            entry.0 += emp.salary;
            entry.1 += 1;
            acc
        });
    
    println!("\n部门平均薪资:");
    for (dept, (total_salary, count)) in dept_stats {
        let avg_salary = total_salary / count as f64;
        println!("  {}: ¥{:.2} ({}人)", dept, avg_salary, count);
    }
    
    // 薪资分布分析
    let salary_ranges = [
        (0.0, 30000.0, "入门级"),
        (30000.0, 50000.0, "中级"),
        (50000.0, 80000.0, "高级"),
        (80000.0, f64::INFINITY, "专家级"),
    ];
    
    println!("\n薪资分布:");
    for (min, max, label) in salary_ranges {
        let count = employees
            .iter()
            .filter(|emp| emp.salary >= min && emp.salary < max)
            .count();
        println!("  {}: {} 人", label, count);
    }
    
    // 经验与薪资相关性
    let exp_salary_pairs: Vec<(u32, f64)> = employees
        .iter()
        .map(|emp| (emp.years_experience, emp.salary))
        .collect();
    
    let avg_salary_by_exp: HashMap<u32, f64> = exp_salary_pairs
        .iter()
        .fold(HashMap::new(), |mut acc, &(exp, salary)| {
            let entry = acc.entry(exp).or_insert_with(Vec::new);
            entry.push(salary);
            acc
        })
        .into_iter()
        .map(|(exp, salaries)| {
            let avg = salaries.iter().sum::<f64>() / salaries.len() as f64;
            (exp, avg)
        })
        .collect();
    
    println!("\n经验年限与平均薪资:");
    let mut exp_salary_vec: Vec<_> = avg_salary_by_exp.iter().collect();
    exp_salary_vec.sort_by_key(|(exp, _)| *exp);
    
    for (exp, avg_salary) in exp_salary_vec {
        println!("  {}年: ¥{:.2}", exp, avg_salary);
    }
}

fn main() {
    let employees = vec![
        Employee::new(1, "张三", "技术部", 45000.0, 3),
        Employee::new(2, "李四", "技术部", 65000.0, 7),
        Employee::new(3, "王五", "销售部", 35000.0, 2),
        Employee::new(4, "赵六", "销售部", 55000.0, 5),
        Employee::new(5, "钱七", "人事部", 40000.0, 4),
        Employee::new(6, "孙八", "技术部", 85000.0, 10),
        Employee::new(7, "周九", "财务部", 50000.0, 6),
        Employee::new(8, "吴十", "技术部", 75000.0, 8),
    ];
    
    process_employee_data(&employees);
}
```

## 性能优化

### 惰性求值的优势
```rust
fn main() {
    let numbers: Vec<i32> = (1..1_000_000).collect();
    
    // 惰性求值：只处理需要的元素
    let result: Option<i32> = numbers
        .iter()
        .map(|x| {
            println!("处理: {}", x);  // 这行只会执行很少次
            x * x
        })
        .find(|&&x| x > 100);
    
    println!("找到的第一个平方大于100的数: {:?}", result);
    
    // 对比：如果使用 collect() 会处理所有元素
    // let all_squares: Vec<i32> = numbers
    //     .iter()
    //     .map(|x| x * x)  // 这会处理所有100万个元素
    //     .collect();
}
```

### 避免不必要的分配
```rust
fn main() {
    let words = vec!["hello", "world", "rust", "programming"];
    
    // 不好：创建了中间 Vec
    let lengths_bad: Vec<usize> = words
        .iter()
        .map(|s| s.len())
        .collect::<Vec<_>>()  // 不必要的分配
        .into_iter()
        .filter(|&len| len > 4)
        .collect();
    
    // 好：直接链式处理
    let lengths_good: Vec<usize> = words
        .iter()
        .map(|s| s.len())
        .filter(|&len| len > 4)
        .collect();
    
    println!("结果相同: {:?} == {:?}", lengths_bad, lengths_good);
}
```

### 并行迭代器（需要 rayon crate）
```rust
// 注意：这需要在 Cargo.toml 中添加 rayon = "1.5"
// use rayon::prelude::*;

fn sequential_processing(numbers: &[i32]) -> Vec<i32> {
    numbers
        .iter()
        .map(|&x| x * x)
        .filter(|&x| x % 2 == 0)
        .collect()
}

// fn parallel_processing(numbers: &[i32]) -> Vec<i32> {
//     numbers
//         .par_iter()  // 并行迭代器
//         .map(|&x| x * x)
//         .filter(|&x| x % 2 == 0)
//         .collect()
// }

fn main() {
    let numbers: Vec<i32> = (1..=10000).collect();
    
    let result = sequential_processing(&numbers);
    println!("处理了 {} 个元素", result.len());
    
    // 并行版本会更快处理大数据集
    // let parallel_result = parallel_processing(&numbers);
    // println!("并行处理了 {} 个元素", parallel_result.len());
}
```

## 迭代器最佳实践

### 选择合适的迭代器方法
```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];
    
    // 1. 需要索引时使用 enumerate
    for (i, value) in numbers.iter().enumerate() {
        println!("索引 {}: 值 {}", i, value);
    }
    
    // 2. 需要转换时使用 map
    let doubled: Vec<i32> = numbers.iter().map(|x| x * 2).collect();
    
    // 3. 需要过滤时使用 filter
    let evens: Vec<&i32> = numbers.iter().filter(|&&x| x % 2 == 0).collect();
    
    // 4. 需要查找时使用 find
    let first_even = numbers.iter().find(|&&x| x % 2 == 0);
    
    // 5. 需要检查条件时使用 any/all
    let has_even = numbers.iter().any(|&x| x % 2 == 0);
    let all_positive = numbers.iter().all(|&x| x > 0);
    
    println!("结果: {:?}, {:?}, {:?}, {}, {}", 
             doubled, evens, first_even, has_even, all_positive);
}
```

### 错误处理与迭代器
```rust
fn main() {
    let strings = vec!["1", "2", "not_a_number", "4", "5"];
    
    // 收集所有成功的解析结果
    let numbers: Vec<i32> = strings
        .iter()
        .filter_map(|s| s.parse().ok())
        .collect();
    println!("成功解析的数字: {:?}", numbers);
    
    // 处理错误，收集到 Result
    let results: Result<Vec<i32>, _> = strings
        .iter()
        .map(|s| s.parse::<i32>())
        .collect();
    
    match results {
        Ok(nums) => println!("所有解析成功: {:?}", nums),
        Err(e) => println!("解析失败: {}", e),
    }
    
    // 分别收集成功和失败的结果
    let (successes, failures): (Vec<_>, Vec<_>) = strings
        .iter()
        .map(|s| s.parse::<i32>())
        .partition(Result::is_ok);
    
    let success_values: Vec<i32> = successes.into_iter().map(Result::unwrap).collect();
    let error_count = failures.len();
    
    println!("成功: {:?}, 失败数量: {}", success_values, error_count);
}
```

## 总结

### 迭代器优势
1. **惰性求值** - 只在需要时计算
2. **零成本抽象** - 编译后性能与手写循环相当
3. **函数式风格** - 代码更简洁、可读性更好
4. **组合性强** - 可以轻松链式调用
5. **类型安全** - 编译时检查错误

### 选择指南
- **简单遍历** - 使用 `for` 循环
- **数据转换** - 使用迭代器链式调用
- **复杂逻辑** - 结合使用迭代器和传统控制流
- **性能关键** - 考虑并行迭代器

### 常用模式
```rust
// 转换 -> 过滤 -> 收集
let result: Vec<_> = data.iter().map(transform).filter(predicate).collect();

// 查找第一个匹配项
let found = data.iter().find(predicate);

// 统计和聚合
let sum: i32 = data.iter().sum();
let count = data.iter().filter(predicate).count();

// 分组和分区
let (group1, group2) = data.iter().partition(predicate);
```

## 下一节预告

下一节我们将学习 **Rust 闭包** - 深入了解匿名函数、捕获环境和函数式编程！

---
*记住：迭代器是 Rust 中处理数据的强大工具，掌握它们能让你的代码更优雅、更高效！*