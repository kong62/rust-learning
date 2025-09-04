# Rust 教程 11：Slice（切片）类型

## 切片概述

切片是对连续内存序列的引用，它不拥有数据的所有权。切片让我们能够安全高效地访问数组、向量或字符串的一部分，而无需复制数据。

```rust
fn main() {
    let arr = [1, 2, 3, 4, 5];
    let slice = &arr[1..4];  // 切片包含索引 1, 2, 3 的元素
    println!("数组: {:?}", arr);
    println!("切片: {:?}", slice);  // [2, 3, 4]
    
    let s = String::from("hello world");
    let hello = &s[0..5];   // 字符串切片
    let world = &s[6..11];
    println!("字符串切片: '{}' '{}'", hello, world);
}
```

## 数组切片

### 基本数组切片操作
```rust
fn main() {
    let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    
    // 不同的切片语法
    let slice1 = &numbers[2..5];    // [3, 4, 5]
    let slice2 = &numbers[..3];     // [1, 2, 3] - 从开始到索引3
    let slice3 = &numbers[7..];     // [8, 9, 10] - 从索引7到结尾
    let slice4 = &numbers[..];      // [1, 2, 3, 4, 5, 6, 7, 8, 9, 10] - 整个数组
    
    println!("原数组: {:?}", numbers);
    println!("slice1 [2..5]: {:?}", slice1);
    println!("slice2 [..3]: {:?}", slice2);
    println!("slice3 [7..]: {:?}", slice3);
    println!("slice4 [..]: {:?}", slice4);
    
    // 切片的长度
    println!("slice1 长度: {}", slice1.len());
    println!("slice1 是否为空: {}", slice1.is_empty());
}
```

### 可变切片
```rust
fn main() {
    let mut numbers = [1, 2, 3, 4, 5];
    
    // 创建可变切片
    let slice = &mut numbers[1..4];
    println!("修改前: {:?}", slice);
    
    // 修改切片中的元素
    slice[0] = 10;  // 修改原数组中索引1的元素
    slice[1] = 20;  // 修改原数组中索引2的元素
    
    println!("修改后的切片: {:?}", slice);
    println!("修改后的数组: {:?}", numbers);
}
```

### 切片作为函数参数
```rust
fn sum_slice(slice: &[i32]) -> i32 {
    slice.iter().sum()
}

fn find_max(slice: &[i32]) -> Option<&i32> {
    slice.iter().max()
}

fn modify_slice(slice: &mut [i32]) {
    for item in slice.iter_mut() {
        *item *= 2;
    }
}

fn main() {
    let numbers = [1, 2, 3, 4, 5];
    let mut mutable_numbers = [1, 2, 3, 4, 5];
    
    // 传递整个数组的切片
    println!("总和: {}", sum_slice(&numbers));
    
    // 传递部分切片
    println!("前三个数的总和: {}", sum_slice(&numbers[..3]));
    
    // 查找最大值
    if let Some(max) = find_max(&numbers) {
        println!("最大值: {}", max);
    }
    
    // 修改可变切片
    modify_slice(&mut mutable_numbers[1..4]);
    println!("修改后: {:?}", mutable_numbers);
}
```

## 向量切片

### 向量与切片的转换
```rust
fn main() {
    let vec = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    
    // 从向量创建切片
    let slice1 = &vec[2..6];        // [3, 4, 5, 6]
    let slice2 = vec.as_slice();    // 整个向量的切片
    let slice3 = &vec[..];          // 等同于 as_slice()
    
    println!("向量: {:?}", vec);
    println!("部分切片: {:?}", slice1);
    println!("完整切片: {:?}", slice2);
    
    // 切片可以传递给接受数组切片的函数
    fn process_data(data: &[i32]) -> Vec<i32> {
        data.iter().map(|x| x * 2).collect()
    }
    
    let doubled = process_data(&vec[3..7]);
    println!("处理结果: {:?}", doubled);
}
```

### 动态切片操作
```rust
fn get_slice_by_condition(data: &[i32], condition: fn(i32) -> bool) -> Vec<&i32> {
    data.iter().filter(|&&x| condition(x)).collect()
}

fn split_at_value(data: &[i32], value: i32) -> (&[i32], &[i32]) {
    if let Some(pos) = data.iter().position(|&x| x == value) {
        data.split_at(pos)
    } else {
        (data, &[])
    }
}

fn main() {
    let numbers = vec![1, 5, 3, 8, 2, 9, 4, 7, 6];
    
    // 根据条件获取元素
    let evens = get_slice_by_condition(&numbers, |x| x % 2 == 0);
    let large_numbers = get_slice_by_condition(&numbers, |x| x > 5);
    
    println!("偶数: {:?}", evens);
    println!("大于5的数: {:?}", large_numbers);
    
    // 在特定值处分割
    let (before, after) = split_at_value(&numbers, 8);
    println!("8之前: {:?}", before);
    println!("8之后: {:?}", after);
    
    // 使用内置的分割方法
    let (left, right) = numbers.split_at(4);
    println!("前4个: {:?}", left);
    println!("后面的: {:?}", right);
}
```

## 字符串切片

### 字符串切片基础
```rust
fn main() {
    let s = String::from("Hello, 世界! 🦀");
    
    // 字符串切片（注意UTF-8编码）
    let hello = &s[0..5];       // "Hello"
    let comma_space = &s[5..7]; // ", "
    
    println!("完整字符串: {}", s);
    println!("Hello: '{}'", hello);
    println!("逗号和空格: '{}'", comma_space);
    
    // 安全的字符串切片方法
    if let Some(slice) = s.get(0..5) {
        println!("安全切片: '{}'", slice);
    }
    
    // 字符串字面量就是切片
    let literal: &str = "这是字符串字面量";
    println!("字面量: {}", literal);
}
```

### 字符串切片的安全操作
```rust
fn safe_slice(s: &str, start: usize, end: usize) -> Option<&str> {
    s.get(start..end)
}

fn find_word_boundaries(s: &str) -> Vec<(usize, usize)> {
    let mut boundaries = Vec::new();
    let mut start = 0;
    
    for (i, ch) in s.char_indices() {
        if ch.is_whitespace() {
            if start < i {
                boundaries.push((start, i));
            }
            start = i + ch.len_utf8();
        }
    }
    
    // 添加最后一个单词
    if start < s.len() {
        boundaries.push((start, s.len()));
    }
    
    boundaries
}

fn main() {
    let text = "Hello world Rust programming";
    
    // 安全切片
    if let Some(slice) = safe_slice(text, 6, 11) {
        println!("安全切片: '{}'", slice);
    }
    
    // 查找单词边界
    let boundaries = find_word_boundaries(text);
    println!("单词边界: {:?}", boundaries);
    
    // 提取所有单词
    for (start, end) in boundaries {
        let word = &text[start..end];
        println!("单词: '{}'", word);
    }
    
    // 使用内置方法分割
    let words: Vec<&str> = text.split_whitespace().collect();
    println!("分割的单词: {:?}", words);
}
```

### 多字节字符处理
```rust
fn main() {
    let chinese = "你好世界";
    let emoji = "Hello 🦀 World 🌍";
    
    println!("中文字符串: {}", chinese);
    println!("字节长度: {}", chinese.len());
    println!("字符数量: {}", chinese.chars().count());
    
    // 按字符索引（安全）
    let chars: Vec<char> = chinese.chars().collect();
    println!("第一个字符: {}", chars[0]);
    println!("第二个字符: {}", chars[1]);
    
    // 表情符号处理
    println!("表情符号字符串: {}", emoji);
    println!("字节长度: {}", emoji.len());
    println!("字符数量: {}", emoji.chars().count());
    
    // 遍历字符和字节位置
    for (i, ch) in emoji.char_indices() {
        println!("位置 {}: '{}' ({}字节)", i, ch, ch.len_utf8());
    }
}
```

## 切片模式匹配

### 数组切片的模式匹配
```rust
fn analyze_slice(slice: &[i32]) {
    match slice {
        [] => println!("空切片"),
        [x] => println!("单个元素: {}", x),
        [x, y] => println!("两个元素: {}, {}", x, y),
        [x, y, z] => println!("三个元素: {}, {}, {}", x, y, z),
        [first, .., last] => println!("首元素: {}, 尾元素: {}, 总长度: {}", first, last, slice.len()),
    }
}

fn process_pattern(slice: &[i32]) -> String {
    match slice {
        [1, rest @ ..] => format!("以1开头，后面有{}个元素", rest.len()),
        [.., 9] => format!("以9结尾，前面有{}个元素", slice.len() - 1),
        [x, y, ..] if x + y == 10 => format!("前两个元素和为10: {} + {}", x, y),
        _ => "其他模式".to_string(),
    }
}

fn main() {
    let test_cases = [
        &[][..],                    // 空切片
        &[42][..],                  // 单个元素
        &[1, 2][..],               // 两个元素
        &[1, 2, 3][..],            // 三个元素
        &[1, 2, 3, 4, 5][..],      // 多个元素
        &[1, 5, 7, 9][..],         // 以1开头
        &[3, 7, 9][..],            // 以9结尾
        &[4, 6, 8][..],            // 前两个和为10
    ];
    
    for (i, slice) in test_cases.iter().enumerate() {
        println!("测试用例 {}:", i + 1);
        analyze_slice(slice);
        println!("  {}", process_pattern(slice));
        println!();
    }
}
```

### 字符串切片的模式匹配
```rust
fn analyze_string(s: &str) -> &'static str {
    match s {
        "" => "空字符串",
        "hello" => "问候语",
        "goodbye" => "告别语",
        s if s.starts_with("http") => "网址",
        s if s.ends_with(".rs") => "Rust源文件",
        s if s.len() < 5 => "短字符串",
        s if s.len() > 20 => "长字符串",
        _ => "普通字符串",
    }
}

fn extract_file_info(filename: &str) -> (Option<&str>, Option<&str>) {
    match filename.rfind('.') {
        Some(dot_pos) => {
            let name = &filename[..dot_pos];
            let extension = &filename[dot_pos + 1..];
            (Some(name), Some(extension))
        }
        None => (Some(filename), None),
    }
}

fn main() {
    let test_strings = [
        "",
        "hello",
        "goodbye", 
        "https://www.rust-lang.org",
        "main.rs",
        "hi",
        "this is a very long string that exceeds twenty characters",
        "normal",
    ];
    
    for s in test_strings {
        println!("'{}' -> {}", s, analyze_string(s));
    }
    
    // 文件名解析
    let filenames = ["document.txt", "script.py", "README", "config.json"];
    for filename in filenames {
        let (name, ext) = extract_file_info(filename);
        match (name, ext) {
            (Some(n), Some(e)) => println!("文件: '{}', 扩展名: '{}'", n, e),
            (Some(n), None) => println!("文件: '{}', 无扩展名", n),
            _ => println!("无效文件名"),
        }
    }
}
```

## 切片的高级操作

### 切片分割和组合
```rust
fn main() {
    let data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    
    // split_at - 在指定位置分割
    let (left, right) = data.split_at(5);
    println!("分割结果: {:?} | {:?}", left, right);
    
    // chunks - 按固定大小分块
    let chunks: Vec<&[i32]> = data.chunks(3).collect();
    println!("按3分块: {:?}", chunks);
    
    // windows - 滑动窗口
    let windows: Vec<&[i32]> = data.windows(3).collect();
    println!("滑动窗口(大小3): {:?}", windows);
    
    // split - 按条件分割
    let parts: Vec<&[i32]> = data.split(|&x| x % 3 == 0).collect();
    println!("按3的倍数分割: {:?}", parts);
    
    // rchunks - 从右开始分块
    let rchunks: Vec<&[i32]> = data.rchunks(3).collect();
    println!("从右分块: {:?}", rchunks);
}
```

### 切片搜索和查找
```rust
fn main() {
    let numbers = [1, 3, 5, 7, 5, 9, 5, 11];
    let target = 5;
    
    // 查找第一个匹配
    if let Some(pos) = numbers.iter().position(|&x| x == target) {
        println!("第一个{}在位置: {}", target, pos);
    }
    
    // 查找最后一个匹配
    if let Some(pos) = numbers.iter().rposition(|&x| x == target) {
        println!("最后一个{}在位置: {}", target, pos);
    }
    
    // 查找所有匹配位置
    let positions: Vec<usize> = numbers
        .iter()
        .enumerate()
        .filter(|(_, &x)| x == target)
        .map(|(i, _)| i)
        .collect();
    println!("所有{}的位置: {:?}", target, positions);
    
    // 二分查找（需要排序的切片）
    let sorted = [1, 3, 5, 7, 9, 11, 13, 15];
    match sorted.binary_search(&7) {
        Ok(pos) => println!("二分查找找到7在位置: {}", pos),
        Err(pos) => println!("7应该插入在位置: {}", pos),
    }
    
    // 检查是否包含
    println!("是否包含5: {}", numbers.contains(&5));
    println!("是否以1开头: {}", numbers.starts_with(&[1]));
    println!("是否以[5, 11]结尾: {}", numbers.ends_with(&[5, 11]));
}
```

### 切片排序和去重
```rust
fn main() {
    let mut numbers = [5, 2, 8, 1, 9, 3, 7, 4, 6];
    println!("原始数组: {:?}", numbers);
    
    // 排序
    numbers.sort();
    println!("排序后: {:?}", numbers);
    
    // 自定义排序
    let mut words = ["banana", "apple", "cherry", "date"];
    words.sort_by(|a, b| a.len().cmp(&b.len()));
    println!("按长度排序: {:?}", words);
    
    // 带重复的数组
    let mut with_duplicates = [3, 1, 4, 1, 5, 9, 2, 6, 5, 3];
    with_duplicates.sort();
    println!("排序后（有重复）: {:?}", with_duplicates);
    
    // 去重（需要先排序）
    with_duplicates.dedup();
    println!("去重后: {:?}", with_duplicates);
    
    // 使用向量进行更复杂的去重
    let original = vec![3, 1, 4, 1, 5, 9, 2, 6, 5, 3];
    let mut unique: Vec<i32> = original.clone();
    unique.sort();
    unique.dedup();
    println!("原始: {:?}", original);
    println!("去重: {:?}", unique);
}
```

## 实用切片示例

### 文本处理工具
```rust
fn word_count(text: &str) -> usize {
    text.split_whitespace().count()
}

fn line_count(text: &str) -> usize {
    text.lines().count()
}

fn find_longest_word(text: &str) -> Option<&str> {
    text.split_whitespace()
        .max_by_key(|word| word.len())
}

fn extract_sentences(text: &str) -> Vec<&str> {
    text.split(|c| c == '.' || c == '!' || c == '?')
        .map(|s| s.trim())
        .filter(|s| !s.is_empty())
        .collect()
}

fn highlight_word(text: &str, target: &str) -> String {
    text.split_whitespace()
        .map(|word| {
            if word.to_lowercase().contains(&target.to_lowercase()) {
                format!("**{}**", word)
            } else {
                word.to_string()
            }
        })
        .collect::<Vec<_>>()
        .join(" ")
}

fn main() {
    let text = "Hello world! This is a sample text. How are you today? Rust is amazing!";
    
    println!("原文: {}", text);
    println!("单词数: {}", word_count(text));
    println!("行数: {}", line_count(text));
    
    if let Some(longest) = find_longest_word(text) {
        println!("最长单词: '{}'", longest);
    }
    
    let sentences = extract_sentences(text);
    println!("句子:");
    for (i, sentence) in sentences.iter().enumerate() {
        println!("  {}: {}", i + 1, sentence);
    }
    
    let highlighted = highlight_word(text, "is");
    println!("高亮 'is': {}", highlighted);
}
```

### 数据分析工具
```rust
fn calculate_statistics(data: &[f64]) -> (f64, f64, f64, f64) {
    if data.is_empty() {
        return (0.0, 0.0, 0.0, 0.0);
    }
    
    let sum: f64 = data.iter().sum();
    let mean = sum / data.len() as f64;
    
    let min = data.iter().fold(f64::INFINITY, |a, &b| a.min(b));
    let max = data.iter().fold(f64::NEG_INFINITY, |a, &b| a.max(b));
    
    // 计算标准差
    let variance: f64 = data.iter()
        .map(|x| (x - mean).powi(2))
        .sum::<f64>() / data.len() as f64;
    let std_dev = variance.sqrt();
    
    (mean, std_dev, min, max)
}

fn find_outliers(data: &[f64], threshold: f64) -> Vec<(usize, f64)> {
    let (mean, std_dev, _, _) = calculate_statistics(data);
    
    data.iter()
        .enumerate()
        .filter(|(_, &value)| (value - mean).abs() > threshold * std_dev)
        .map(|(i, &value)| (i, value))
        .collect()
}

fn moving_average(data: &[f64], window_size: usize) -> Vec<f64> {
    if window_size == 0 || window_size > data.len() {
        return Vec::new();
    }
    
    data.windows(window_size)
        .map(|window| window.iter().sum::<f64>() / window_size as f64)
        .collect()
}

fn main() {
    let data = [1.2, 2.3, 1.8, 2.1, 15.0, 2.0, 1.9, 2.2, 1.7, 2.4, 1.6, 20.0];
    
    println!("数据: {:?}", data);
    
    let (mean, std_dev, min, max) = calculate_statistics(&data);
    println!("统计信息:");
    println!("  平均值: {:.2}", mean);
    println!("  标准差: {:.2}", std_dev);
    println!("  最小值: {:.2}", min);
    println!("  最大值: {:.2}", max);
    
    let outliers = find_outliers(&data, 2.0);
    println!("异常值 (2σ):");
    for (index, value) in outliers {
        println!("  位置 {}: {:.2}", index, value);
    }
    
    let ma = moving_average(&data, 3);
    println!("移动平均 (窗口=3): {:?}", ma);
}
```

### 图像处理示例（简化版）
```rust
#[derive(Debug, Clone)]
struct Image {
    width: usize,
    height: usize,
    pixels: Vec<u8>,
}

impl Image {
    fn new(width: usize, height: usize) -> Self {
        Self {
            width,
            height,
            pixels: vec![0; width * height],
        }
    }
    
    fn get_row(&self, row: usize) -> Option<&[u8]> {
        if row < self.height {
            let start = row * self.width;
            let end = start + self.width;
            Some(&self.pixels[start..end])
        } else {
            None
        }
    }
    
    fn get_row_mut(&mut self, row: usize) -> Option<&mut [u8]> {
        if row < self.height {
            let start = row * self.width;
            let end = start + self.width;
            Some(&mut self.pixels[start..end])
        } else {
            None
        }
    }
    
    fn apply_filter(&mut self, filter: &[f32]) {
        if filter.len() != 9 {
            return; // 简化：只支持3x3滤波器
        }
        
        let original = self.pixels.clone();
        
        for y in 1..self.height - 1 {
            for x in 1..self.width - 1 {
                let mut sum = 0.0;
                
                for fy in 0..3 {
                    for fx in 0..3 {
                        let py = y + fy - 1;
                        let px = x + fx - 1;
                        let pixel_value = original[py * self.width + px] as f32;
                        sum += pixel_value * filter[fy * 3 + fx];
                    }
                }
                
                self.pixels[y * self.width + x] = sum.max(0.0).min(255.0) as u8;
            }
        }
    }
}

fn main() {
    let mut image = Image::new(5, 5);
    
    // 创建一个简单的图案
    for y in 0..5 {
        if let Some(row) = image.get_row_mut(y) {
            for (x, pixel) in row.iter_mut().enumerate() {
                *pixel = ((x + y) * 50) as u8;
            }
        }
    }
    
    println!("原始图像:");
    for y in 0..image.height {
        if let Some(row) = image.get_row(y) {
            println!("{:?}", row);
        }
    }
    
    // 应用模糊滤波器
    let blur_filter = [
        0.1, 0.1, 0.1,
        0.1, 0.2, 0.1,
        0.1, 0.1, 0.1,
    ];
    
    image.apply_filter(&blur_filter);
    
    println!("\n应用模糊滤波器后:");
    for y in 0..image.height {
        if let Some(row) = image.get_row(y) {
            println!("{:?}", row);
        }
    }
}
```

## 性能优化

### 避免不必要的分配
```rust
fn main() {
    let data = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    
    // 不好：创建新的向量
    fn process_bad(data: &[i32]) -> Vec<i32> {
        let mut result = Vec::new();
        for &item in data {
            if item % 2 == 0 {
                result.push(item * 2);
            }
        }
        result
    }
    
    // 好：使用迭代器，延迟计算
    fn process_good(data: &[i32]) -> impl Iterator<Item = i32> + '_ {
        data.iter()
            .filter(|&&x| x % 2 == 0)
            .map(|&x| x * 2)
    }
    
    // 如果需要向量，只在最后收集
    let result1 = process_bad(&data);
    let result2: Vec<i32> = process_good(&data).collect();
    
    println!("结果1: {:?}", result1);
    println!("结果2: {:?}", result2);
}
```

### 切片操作的性能考虑
```rust
use std::time::Instant;

fn main() {
    let large_data: Vec<i32> = (0..1_000_000).collect();
    
    // 测试不同的搜索方法
    let target = 500_000;
    
    // 线性搜索
    let start = Instant::now();
    let pos1 = large_data.iter().position(|&x| x == target);
    let duration1 = start.elapsed();
    
    // 二分搜索（数据已排序）
    let start = Instant::now();
    let pos2 = large_data.binary_search(&target);
    let duration2 = start.elapsed();
    
    println!("线性搜索: {:?} in {:?}", pos1, duration1);
    println!("二分搜索: {:?} in {:?}", pos2, duration2);
    
    // 切片操作 vs 索引访问
    let start = Instant::now();
    let _sum1: i32 = large_data[100_000..200_000].iter().sum();
    let slice_duration = start.elapsed();
    
    let start = Instant::now();
    let mut sum2 = 0;
    for i in 100_000..200_000 {
        sum2 += large_data[i];
    }
    let index_duration = start.elapsed();
    
    println!("切片求和: {:?}", slice_duration);
    println!("索引求和: {:?}", index_duration);
}
```

## 总结

### 切片的核心概念
1. **引用语义** - 切片不拥有数据，只是引用
2. **连续内存** - 切片指向连续的内存区域
3. **运行时大小** - 切片的大小在运行时确定
4. **类型安全** - 编译时检查边界和类型

### 最佳实践
1. **优先使用切片** - 函数参数使用 `&[T]` 而不是 `Vec<T>`
2. **注意UTF-8** - 字符串切片要考虑多字节字符
3. **边界检查** - 使用 `get()` 方法进行安全访问
4. **性能考虑** - 切片操作通常比索引访问更高效

### 常用模式
```rust
// 函数参数
fn process(data: &[T]) -> Result

// 字符串处理
fn analyze(text: &str) -> Info

// 模式匹配
match slice {
    [] => handle_empty(),
    [x] => handle_single(x),
    [first, .., last] => handle_multiple(first, last),
}

// 安全访问
if let Some(item) = slice.get(index) {
    // 处理 item
}
```

### 性能提示
- 切片操作是零成本抽象
- 避免不必要的 `to_vec()` 调用
- 使用迭代器进行链式操作
- 考虑使用 `chunks()` 和 `windows()` 进行批处理

## 下一节预告

下一节我们将学习 **Rust 结构体** - 深入了解自定义数据类型、方法和关联函数！

---
*记住：切片是 Rust 中处理序列数据的强大工具，掌握它们能让你的代码更安全、更高效！*