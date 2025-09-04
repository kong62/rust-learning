# Rust 教程 17：生命周期

## 生命周期概述

生命周期是 Rust 中确保引用有效性的机制，它防止悬垂引用（dangling references）并保证内存安全。生命周期注解描述了引用之间的关系，而不是改变引用的实际生命周期。理解生命周期是掌握 Rust 所有权系统的关键。

```rust
// 基本生命周期示例
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

fn main() {
    let string1 = String::from("long string is long");
    
    {
        let string2 = String::from("xyz");
        let result = longest(string1.as_str(), string2.as_str());
        println!("最长的字符串是 {}", result);
    }
    // result 在这里不再有效，因为 string2 已经被销毁
}
```

## 生命周期基础

### 为什么需要生命周期
```rust
// 这段代码无法编译，因为存在悬垂引用
/*
fn dangling_reference() -> &str {
    let s = String::from("hello");
    &s  // 错误：返回对局部变量的引用
}  // s 在这里被销毁，但我们试图返回对它的引用
*/

// 正确的做法：返回拥有所有权的值
fn correct_approach() -> String {
    let s = String::from("hello");
    s  // 返回所有权
}

// 或者接受引用参数
fn process_string(s: &str) -> &str {
    // 返回输入字符串的一部分
    &s[0..5.min(s.len())]
}

fn main() {
    // 演示生命周期问题
    let result;
    {
        let x = String::from("hello world");
        result = process_string(&x);
        println!("在作用域内: {}", result);
    }
    // result 在这里仍然有效，因为它指向 x 的数据
    // 但是 x 已经被销毁了，所以这会导致编译错误
    // println!("在作用域外: {}", result);  // 错误！
    
    // 正确的做法
    let x = String::from("hello world");
    let result = process_string(&x);
    println!("正确的用法: {}", result);
}
```

### 生命周期注解语法
```rust
// 生命周期参数以撇号开头，通常使用短小的名称
fn example<'a, 'b>(x: &'a str, y: &'b str) -> &'a str {
    x
}

// 多个引用可以有相同的生命周期
fn same_lifetime<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

// 生命周期可以有不同的名称
fn different_lifetimes<'a, 'b>(x: &'a str, y: &'b str) -> &'a str {
    println!("y 的值: {}", y);
    x  // 只返回 x，所以返回类型只需要 'a
}

// 复杂的生命周期关系
fn complex_lifetimes<'a, 'b>(
    x: &'a str, 
    y: &'b str, 
    flag: bool
) -> &'a str 
where 
    'b: 'a,  // 'b 的生命周期至少和 'a 一样长
{
    if flag {
        x
    } else {
        y  // 这里可以返回 y，因为 'b: 'a
    }
}

fn main() {
    let string1 = "hello";
    let string2 = "world";
    
    let result1 = same_lifetime(string1, string2);
    println!("相同生命周期: {}", result1);
    
    let result2 = different_lifetimes(string1, string2);
    println!("不同生命周期: {}", result2);
    
    let result3 = complex_lifetimes(string1, string2, true);
    println!("复杂生命周期: {}", result3);
}
```

### 结构体中的生命周期
```rust
// 包含引用的结构体必须指定生命周期
#[derive(Debug)]
struct ImportantExcerpt<'a> {
    part: &'a str,
}

impl<'a> ImportantExcerpt<'a> {
    // 方法中的生命周期
    fn level(&self) -> i32 {
        3
    }
    
    // 返回引用的方法
    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("注意！{}", announcement);
        self.part
    }
    
    // 更复杂的生命周期方法
    fn get_part(&self) -> &'a str {
        self.part
    }
}

// 多个生命周期参数的结构体
#[derive(Debug)]
struct DoubleRef<'a, 'b> {
    first: &'a str,
    second: &'b str,
}

impl<'a, 'b> DoubleRef<'a, 'b> {
    fn new(first: &'a str, second: &'b str) -> Self {
        DoubleRef { first, second }
    }
    
    fn get_first(&self) -> &'a str {
        self.first
    }
    
    fn get_second(&self) -> &'b str {
        self.second
    }
    
    // 返回较长的字符串，需要约束生命周期
    fn get_longer(&self) -> &str 
    where 
        'a: 'b,  // 'a 至少和 'b 一样长
    {
        if self.first.len() > self.second.len() {
            self.first
        } else {
            self.second
        }
    }
}

// 包含多种引用类型的结构体
#[derive(Debug)]
struct MixedRefs<'a> {
    text: &'a str,
    numbers: &'a [i32],
    flag: bool,
}

impl<'a> MixedRefs<'a> {
    fn new(text: &'a str, numbers: &'a [i32], flag: bool) -> Self {
        MixedRefs { text, numbers, flag }
    }
    
    fn get_summary(&self) -> String {
        format!(
            "文本: '{}', 数字数量: {}, 标志: {}",
            self.text,
            self.numbers.len(),
            self.flag
        )
    }
    
    fn get_first_number(&self) -> Option<&i32> {
        self.numbers.first()
    }
}

fn main() {
    // 测试 ImportantExcerpt
    let novel = String::from("很久很久以前，在一个遥远的星系中。有一群勇敢的探险者。");
    let first_sentence = novel.split('。').next().expect("找不到句号");
    
    let excerpt = ImportantExcerpt {
        part: first_sentence,
    };
    
    println!("摘录: {:?}", excerpt);
    println!("级别: {}", excerpt.level());
    
    let part = excerpt.announce_and_return_part("这是重要内容");
    println!("返回的部分: {}", part);
    
    // 测试 DoubleRef
    let text1 = "第一个字符串";
    let text2 = "第二个更长的字符串";
    
    let double_ref = DoubleRef::new(text1, text2);
    println!("双重引用: {:?}", double_ref);
    println!("第一个: {}", double_ref.get_first());
    println!("第二个: {}", double_ref.get_second());
    
    // 测试 MixedRefs
    let text = "示例文本";
    let numbers = [1, 2, 3, 4, 5];
    
    let mixed = MixedRefs::new(text, &numbers, true);
    println!("混合引用: {:?}", mixed);
    println!("摘要: {}", mixed.get_summary());
    
    if let Some(first) = mixed.get_first_number() {
        println!("第一个数字: {}", first);
    }
}
```

## 生命周期省略规则

### 自动推导的情况
```rust
// 这些函数不需要显式的生命周期注解

// 规则1: 每个引用参数都有自己的生命周期
fn first_word(s: &str) -> &str {  // 等价于 fn first_word<'a>(s: &'a str) -> &'a str
    let bytes = s.as_bytes();
    
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    
    &s[..]
}

// 规则2: 如果只有一个输入生命周期参数，它被赋予所有输出生命周期参数
fn get_prefix(s: &str, len: usize) -> &str {  // 等价于 <'a>(s: &'a str, len: usize) -> &'a str
    &s[0..len.min(s.len())]
}

// 规则3: 如果有多个输入生命周期参数，但其中一个是 &self 或 &mut self，
// 那么 self 的生命周期被赋予所有输出生命周期参数
struct StringProcessor {
    prefix: String,
}

impl StringProcessor {
    fn process(&self, input: &str) -> &str {  // 等价于 <'a>(&'a self, input: &str) -> &'a str
        // 这里实际上返回 input 的引用，但编译器假设返回 self 的引用
        input
    }
    
    fn get_prefix(&self) -> &str {  // 等价于 <'a>(&'a self) -> &'a str
        &self.prefix
    }
    
    // 当需要返回输入参数的引用时，需要显式标注
    fn process_explicit<'a>(&self, input: &'a str) -> &'a str {
        input
    }
}

// 需要显式生命周期注解的情况
fn needs_explicit_lifetime<'a>(x: &'a str, y: &str) -> &'a str {
    println!("处理 y: {}", y);
    x
}

fn main() {
    let text = "hello world rust programming";
    
    // 测试省略规则
    let word = first_word(text);
    println!("第一个单词: {}", word);
    
    let prefix = get_prefix(text, 5);
    println!("前缀: {}", prefix);
    
    // 测试结构体方法
    let processor = StringProcessor {
        prefix: "处理".to_string(),
    };
    
    let processed = processor.process(text);
    println!("处理结果: {}", processed);
    
    let prefix = processor.get_prefix();
    println!("处理器前缀: {}", prefix);
    
    let explicit = processor.process_explicit(text);
    println!("显式处理: {}", explicit);
}
```

### 复杂的省略情况
```rust
// 多种情况的组合
struct TextAnalyzer<'a> {
    content: &'a str,
    keywords: Vec<String>,
}

impl<'a> TextAnalyzer<'a> {
    fn new(content: &'a str) -> Self {
        TextAnalyzer {
            content,
            keywords: Vec::new(),
        }
    }
    
    // 省略规则适用：返回 self 的生命周期
    fn get_content(&self) -> &str {
        self.content
    }
    
    // 需要显式标注：返回参数的生命周期
    fn find_in_content<'b>(&self, pattern: &'b str) -> Option<&'a str> {
        if self.content.contains(pattern) {
            Some(self.content)
        } else {
            None
        }
    }
    
    // 复杂情况：多个引用参数
    fn compare_with<'b>(&self, other: &'b str) -> &str 
    where 
        'a: 'b,  // 确保 self.content 的生命周期足够长
    {
        if self.content.len() > other.len() {
            self.content
        } else {
            other
        }
    }
    
    // 返回新分配的数据，不涉及生命周期
    fn get_word_count(&self) -> usize {
        self.content.split_whitespace().count()
    }
    
    // 添加关键词，不涉及引用
    fn add_keyword(&mut self, keyword: String) {
        self.keywords.push(keyword);
    }
    
    // 检查关键词，返回对内部数据的引用
    fn has_keyword(&self, keyword: &str) -> bool {
        self.keywords.iter().any(|k| k == keyword)
    }
}

// 函数组合中的生命周期
fn process_and_return<'a>(
    analyzer: &TextAnalyzer<'a>, 
    input: &str
) -> &'a str {
    println!("处理输入: {}", input);
    analyzer.get_content()
}

fn chain_processing<'a, 'b>(
    first: &'a str,
    second: &'b str,
    use_first: bool
) -> &'a str 
where 
    'b: 'a,  // 确保可以返回 second
{
    if use_first {
        first
    } else {
        second
    }
}

fn main() {
    let content = "Rust 是一门系统编程语言，专注于安全、速度和并发。";
    let mut analyzer = TextAnalyzer::new(content);
    
    println!("内容: {}", analyzer.get_content());
    println!("单词数: {}", analyzer.get_word_count());
    
    analyzer.add_keyword("Rust".to_string());
    analyzer.add_keyword("安全".to_string());
    
    println!("包含 'Rust': {}", analyzer.has_keyword("Rust"));
    println!("包含 '性能': {}", analyzer.has_keyword("性能"));
    
    // 测试查找功能
    if let Some(found) = analyzer.find_in_content("系统") {
        println!("找到内容: {}", found);
    }
    
    // 测试比较功能
    let other_text = "短文本";
    let longer = analyzer.compare_with(other_text);
    println!("较长的文本: {}", longer);
    
    // 测试函数组合
    let result = process_and_return(&analyzer, "输入数据");
    println!("处理结果: {}", result);
}
```

## 高级生命周期特性

### 生命周期子类型
```rust
// 生命周期子类型：'long: 'short 表示 'long 至少和 'short 一样长
fn lifetime_subtyping_example() {
    let long_string = String::from("这是一个很长的字符串，会存在很久");
    
    {
        let short_string = String::from("短");
        
        // 这里 long_string 的生命周期比 short_string 长
        // 所以可以将 &long_string 用在需要较短生命周期的地方
        let result = choose_string(&long_string, &short_string, true);
        println!("选择的字符串: {}", result);
    }
    
    // long_string 仍然有效
    println!("长字符串仍然有效: {}", long_string);
}

fn choose_string<'a>(x: &'a str, y: &'a str, choose_first: bool) -> &'a str {
    if choose_first { x } else { y }
}

// 显式的生命周期约束
fn explicit_lifetime_bounds<'a, 'b>(x: &'a str, y: &'b str) -> &'a str 
where 
    'b: 'a,  // 'b 必须至少和 'a 一样长
{
    println!("y 的值: {}", y);
    x
}

// 复杂的生命周期关系
struct Container<'a, 'b> {
    first: &'a str,
    second: &'b str,
}

impl<'a, 'b> Container<'a, 'b> {
    fn new(first: &'a str, second: &'b str) -> Self {
        Container { first, second }
    }
    
    // 方法可以引入新的生命周期参数
    fn compare_with<'c>(&self, other: &'c str) -> &str 
    where 
        'a: 'c,
        'b: 'c,
    {
        if self.first.len() > other.len() {
            self.first
        } else if self.second.len() > other.len() {
            self.second
        } else {
            other
        }
    }
    
    // 返回较长生命周期的引用
    fn get_longer_lived(&self) -> &str 
    where 
        'a: 'b,
    {
        self.first  // 因为 'a: 'b，所以 first 的生命周期更长
    }
}

fn main() {
    lifetime_subtyping_example();
    
    // 测试显式约束
    let x = "第一个字符串";
    let y = "第二个字符串";
    let result = explicit_lifetime_bounds(x, y);
    println!("显式约束结果: {}", result);
    
    // 测试容器
    let first = "第一个";
    let second = "第二个";
    let container = Container::new(first, second);
    
    let other = "其他";
    let comparison = container.compare_with(other);
    println!("比较结果: {}", comparison);
}
```

### 高阶生命周期 trait bounds (HRTB)
```rust
// 高阶生命周期 trait bounds 允许我们表达"对于任何生命周期"的概念
use std::fmt::Debug;

// 定义一个 trait，它的方法接受任意生命周期的引用
trait Processor {
    fn process<'a>(&self, input: &'a str) -> &'a str;
}

struct UppercaseProcessor;

impl Processor for UppercaseProcessor {
    fn process<'a>(&self, input: &'a str) -> &'a str {
        // 在实际应用中，这里会返回转换后的字符串
        // 为了简化，我们直接返回输入
        input
    }
}

// 使用 HRTB 的函数
fn apply_processor<P>(processor: P, inputs: Vec<&str>) 
where 
    P: for<'a> Fn(&'a str) -> &'a str,
{
    for input in inputs {
        let result = processor(input);
        println!("处理 '{}' -> '{}'", input, result);
    }
}

// 更复杂的 HRTB 示例
fn process_with_closure<F>(f: F) 
where 
    F: for<'a> Fn(&'a str) -> &'a str,
{
    let test_strings = vec!["hello", "world", "rust"];
    
    for s in test_strings {
        let result = f(s);
        println!("闭包处理: {} -> {}", s, result);
    }
}

// 带有多个生命周期参数的 HRTB
trait Combiner {
    fn combine<'a, 'b>(&self, x: &'a str, y: &'b str) -> String;
}

struct SimpleCombiner;

impl Combiner for SimpleCombiner {
    fn combine<'a, 'b>(&self, x: &'a str, y: &'b str) -> String {
        format!("{} + {}", x, y)
    }
}

fn use_combiner<C>(combiner: C, pairs: Vec<(&str, &str)>) 
where 
    C: for<'a, 'b> Fn(&'a str, &'b str) -> String,
{
    for (x, y) in pairs {
        let result = combiner(x, y);
        println!("组合结果: {}", result);
    }
}

// 实际应用：字符串处理管道
struct Pipeline<F> {
    processor: F,
}

impl<F> Pipeline<F> 
where 
    F: for<'a> Fn(&'a str) -> &'a str,
{
    fn new(processor: F) -> Self {
        Pipeline { processor }
    }
    
    fn process(&self, input: &str) -> &str {
        (self.processor)(input)
    }
    
    fn process_batch(&self, inputs: &[&str]) -> Vec<&str> {
        inputs.iter().map(|&input| self.process(input)).collect()
    }
}

fn main() {
    // 测试基本 HRTB
    let inputs = vec!["hello", "world", "rust"];
    
    apply_processor(|s| {
        if s.len() > 4 {
            &s[..4]
        } else {
            s
        }
    }, inputs);
    
    // 测试闭包处理
    process_with_closure(|s| {
        if s.starts_with('h') {
            &s[1..]
        } else {
            s
        }
    });
    
    // 测试组合器
    let pairs = vec![("hello", "world"), ("rust", "programming")];
    use_combiner(|x, y| format!("{}_{}", x, y), pairs);
    
    // 测试处理管道
    let pipeline = Pipeline::new(|s: &str| {
        if s.len() > 3 {
            &s[..3]
        } else {
            s
        }
    });
    
    let test_inputs = ["hello", "world", "rust", "programming"];
    let results = pipeline.process_batch(&test_inputs);
    
    for (input, result) in test_inputs.iter().zip(results.iter()) {
        println!("管道处理: {} -> {}", input, result);
    }
}
```

### 静态生命周期
```rust
// 'static 生命周期表示引用在整个程序运行期间都有效
static GLOBAL_STRING: &str = "这是一个全局字符串";

fn get_static_str() -> &'static str {
    "这是一个静态字符串字面量"
}

// 函数可以返回 'static 引用
fn get_global_reference() -> &'static str {
    GLOBAL_STRING
}

// 结构体可以包含 'static 引用
#[derive(Debug)]
struct StaticContainer {
    message: &'static str,
    number: i32,
}

impl StaticContainer {
    fn new(message: &'static str, number: i32) -> Self {
        StaticContainer { message, number }
    }
    
    fn get_message(&self) -> &'static str {
        self.message
    }
}

// 泛型中的 'static 约束
fn process_static<T>(item: T) -> T 
where 
    T: 'static,
{
    item
}

// 'static 在 trait 对象中的使用
trait Display {
    fn display(&self) -> String;
}

struct Message {
    content: String,
}

impl Display for Message {
    fn display(&self) -> String {
        self.content.clone()
    }
}

fn create_display_object() -> Box<dyn Display + 'static> {
    Box::new(Message {
        content: "动态分发的消息".to_string(),
    })
}

// 'static 与线程安全
use std::thread;

fn spawn_thread_with_static() {
    let static_data = "线程共享数据";
    
    let handle = thread::spawn(move || {
        println!("线程中访问: {}", static_data);
        static_data
    });
    
    let result = handle.join().unwrap();
    println!("线程返回: {}", result);
}

// 区分 'static 生命周期和 'static 约束
fn demonstrate_static_differences() {
    // 1. 'static 生命周期：引用必须在整个程序期间有效
    let static_ref: &'static str = "字面量字符串";
    println!("静态引用: {}", static_ref);
    
    // 2. 'static 约束：类型不能包含非静态引用
    let owned_string = String::from("拥有的字符串");
    let processed = process_static(owned_string);  // String 满足 'static 约束
    println!("处理后的字符串: {}", processed);
    
    // 3. 这不会编译，因为引用不是 'static 的
    // let local_string = String::from("局部字符串");
    // let local_ref = &local_string;
    // let processed_ref = process_static(local_ref);  // 错误！
}

// 实际应用：配置管理
struct Config {
    app_name: &'static str,
    version: &'static str,
    debug_mode: bool,
}

impl Config {
    const fn new() -> Self {
        Config {
            app_name: "MyApp",
            version: "1.0.0",
            debug_mode: cfg!(debug_assertions),
        }
    }
    
    fn display_info(&self) {
        println!("应用: {} v{}", self.app_name, self.version);
        println!("调试模式: {}", self.debug_mode);
    }
}

static APP_CONFIG: Config = Config::new();

fn main() {
    // 测试静态字符串
    println!("全局字符串: {}", GLOBAL_STRING);
    println!("静态函数返回: {}", get_static_str());
    println!("全局引用: {}", get_global_reference());
    
    // 测试静态容器
    let container = StaticContainer::new("静态消息", 42);
    println!("容器: {:?}", container);
    println!("消息: {}", container.get_message());
    
    // 测试 trait 对象
    let display_obj = create_display_object();
    println!("显示对象: {}", display_obj.display());
    
    // 测试线程
    spawn_thread_with_static();
    
    // 演示不同的 'static 用法
    demonstrate_static_differences();
    
    // 测试全局配置
    APP_CONFIG.display_info();
}
```

## 实际应用示例

### 字符串处理库
```rust
// 高级字符串处理库，展示复杂的生命周期使用
use std::collections::HashMap;

#[derive(Debug)]
struct StringSlice<'a> {
    content: &'a str,
    start: usize,
    end: usize,
}

impl<'a> StringSlice<'a> {
    fn new(content: &'a str, start: usize, end: usize) -> Result<Self, &'static str> {
        if start <= end && end <= content.len() {
            Ok(StringSlice { content, start, end })
        } else {
            Err("无效的切片范围")
        }
    }
    
    fn as_str(&self) -> &'a str {
        &self.content[self.start..self.end]
    }
    
    fn len(&self) -> usize {
        self.end - self.start
    }
    
    fn is_empty(&self) -> bool {
        self.start == self.end
    }
    
    // 创建子切片
    fn slice(&self, start: usize, end: usize) -> Result<StringSlice<'a>, &'static str> {
        if start <= end && end <= self.len() {
            Ok(StringSlice {
                content: self.content,
                start: self.start + start,
                end: self.start + end,
            })
        } else {
            Err("无效的子切片范围")
        }
    }
    
    // 查找子字符串
    fn find(&self, pattern: &str) -> Option<StringSlice<'a>> {
        let slice_str = self.as_str();
        if let Some(pos) = slice_str.find(pattern) {
            StringSlice::new(
                self.content,
                self.start + pos,
                self.start + pos + pattern.len()
            ).ok()
        } else {
            None
        }
    }
}

// 字符串分析器
#[derive(Debug)]
struct StringAnalyzer<'a> {
    content: &'a str,
    words: Vec<StringSlice<'a>>,
    lines: Vec<StringSlice<'a>>,
}

impl<'a> StringAnalyzer<'a> {
    fn new(content: &'a str) -> Self {
        let mut analyzer = StringAnalyzer {
            content,
            words: Vec::new(),
            lines: Vec::new(),
        };
        
        analyzer.analyze();
        analyzer
    }
    
    fn analyze(&mut self) {
        // 分析行
        let mut line_start = 0;
        for (i, ch) in self.content.char_indices() {
            if ch == '\n' {
                if let Ok(line) = StringSlice::new(self.content, line_start, i) {
                    self.lines.push(line);
                }
                line_start = i + 1;
            }
        }
        
        // 添加最后一行
        if line_start < self.content.len() {
            if let Ok(line) = StringSlice::new(self.content, line_start, self.content.len()) {
                self.lines.push(line);
            }
        }
        
        // 分析单词
        let mut word_start = None;
        for (i, ch) in self.content.char_indices() {
            if ch.is_alphabetic() {
                if word_start.is_none() {
                    word_start = Some(i);
                }
            } else if let Some(start) = word_start {
                if let Ok(word) = StringSlice::new(self.content, start, i) {
                    self.words.push(word);
                }
                word_start = None;
            }
        }
        
        // 添加最后一个单词
        if let Some(start) = word_start {
            if let Ok(word) = StringSlice::new(self.content, start, self.content.len()) {
                self.words.push(word);
            }
        }
    }
    
    fn get_words(&self) -> &[StringSlice<'a>] {
        &self.words
    }
    
    fn get_lines(&self) -> &[StringSlice<'a>] {
        &self.lines
    }
    
    fn word_count(&self) -> usize {
        self.words.len()
    }
    
    fn line_count(&self) -> usize {
        self.lines.len()
    }
    
    // 查找包含特定模式的行
    fn find_lines_containing(&self, pattern: &str) -> Vec<&StringSlice<'a>> {
        self.lines
            .iter()
            .filter(|line| line.as_str().contains(pattern))
            .collect()
    }
    
    // 获取单词频率
    fn word_frequency(&self) -> HashMap<&'a str, usize> {
        let mut freq = HashMap::new();
        for word in &self.words {
            let word_str = word.as_str().to_lowercase();
            // 注意：这里我们使用原始字符串的引用
            *freq.entry(word.as_str()).or_insert(0) += 1;
        }
        freq
    }
}

// 文本处理管道
struct TextPipeline<'a> {
    stages: Vec<Box<dyn Fn(&'a str) -> &'a str + 'a>>,
}

impl<'a> TextPipeline<'a> {
    fn new() -> Self {
        TextPipeline { stages: Vec::new() }
    }
    
    fn add_stage<F>(mut self, stage: F) -> Self 
    where 
        F: Fn(&'a str) -> &'a str + 'a,
    {
        self.stages.push(Box::new(stage));
        self
    }
    
    fn process(&self, input: &'a str) -> &'a str {
        self.stages.iter().fold(input, |acc, stage| stage(acc))
    }
}

// 缓存系统
struct CachedProcessor<'a> {
    cache: HashMap<&'a str, &'a str>,
    processor: Box<dyn Fn(&'a str) -> &'a str + 'a>,
}

impl<'a> CachedProcessor<'a> {
    fn new<F>(processor: F) -> Self 
    where 
        F: Fn(&'a str) -> &'a str + 'a,
    {
        CachedProcessor {
            cache: HashMap::new(),
            processor: Box::new(processor),
        }
    }
    
    fn process(&mut self, input: &'a str) -> &'a str {
        if let Some(&cached) = self.cache.get(input) {
            cached
        } else {
            let result = (self.processor)(input);
            self.cache.insert(input, result);
            result
        }
    }
    
    fn cache_size(&self) -> usize {
        self.cache.len()
    }
}

fn main() {
    let text = "Hello world!\nThis is a test.\nRust is awesome!\nHello again.";
    
    // 测试字符串切片
    println!("=== 字符串切片测试 ===");
    if let Ok(slice) = StringSlice::new(text, 0, 12) {
        println!("切片内容: '{}'", slice.as_str());
        println!("切片长度: {}", slice.len());
        
        if let Some(found) = slice.find("world") {
            println!("找到 'world': '{}'", found.as_str());
        }
    }
    
    // 测试字符串分析器
    println!("\n=== 字符串分析器测试 ===");
    let analyzer = StringAnalyzer::new(text);
    
    println!("单词数: {}", analyzer.word_count());
    println!("行数: {}", analyzer.line_count());
    
    println!("所有单词:");
    for word in analyzer.get_words() {
        println!("  '{}'", word.as_str());
    }
    
    println!("所有行:");
    for (i, line) in analyzer.get_lines().iter().enumerate() {
        println!("  行 {}: '{}'", i + 1, line.as_str());
    }
    
    // 查找包含特定模式的行
    let hello_lines = analyzer.find_lines_containing("Hello");
    println!("包含 'Hello' 的行:");
    for line in hello_lines {
        println!("  '{}'", line.as_str());
    }
    
    // 单词频率
    let freq = analyzer.word_frequency();
    println!("单词频率:");
    for (word, count) in freq {
        println!("  '{}': {}", word, count);
    }
    
    // 测试文本处理管道
    println!("\n=== 文本处理管道测试 ===");
    let pipeline = TextPipeline::new()
        .add_stage(|s| {
            // 返回第一行
            s.lines().next().unwrap_or("")
        })
        .add_stage(|s| {
            // 返回前10个字符
            if s.len() > 10 { &s[..10] } else { s }
        });
    
    let result = pipeline.process(text);
    println!("管道处理结果: '{}'", result);
    
    // 测试缓存处理器
    println!("\n=== 缓存处理器测试 ===");
    let mut cached_processor = CachedProcessor::new(|s: &str| {
        println!("  实际处理: '{}'", s);
        if s.len() > 5 { &s[..5] } else { s }
    });
    
    let inputs = ["Hello world", "Test", "Hello world", "Rust"];
    for input in inputs {
        let result = cached_processor.process(input);
        println!("输入: '{}' -> 输出: '{}'", input, result);
    }
    
    println!("缓存大小: {}", cached_processor.cache_size());
}
```

### 数据库连接池
```rust
// 模拟数据库连接池，展示生命周期在资源管理中的应用
use std::collections::VecDeque;
use std::sync::{Arc, Mutex};
use std::time::{Duration, Instant};

// 模拟数据库连接
#[derive(Debug)]
struct Connection {
    id: u32,
    created_at: Instant,
    last_used: Instant,
}

impl Connection {
    fn new(id: u32) -> Self {
        let now = Instant::now();
        Connection {
            id,
            created_at: now,
            last_used: now,
        }
    }
    
    fn execute_query(&mut self, query: &str) -> String {
        self.last_used = Instant::now();
        format!("连接 {} 执行查询: {}", self.id, query)
    }
    
    fn is_expired(&self, max_idle: Duration) -> bool {
        self.last_used.elapsed() > max_idle
    }
}

// 连接池配置
#[derive(Clone)]
struct PoolConfig {
    max_connections: usize,
    max_idle_time: Duration,
    connection_timeout: Duration,
}

impl Default for PoolConfig {
    fn default() -> Self {
        PoolConfig {
            max_connections: 10,
            max_idle_time: Duration::from_secs(300),  // 5分钟
            connection_timeout: Duration::from_secs(30),
        }
    }
}

// 连接池
struct ConnectionPool {
    connections: Arc<Mutex<VecDeque<Connection>>>,
    config: PoolConfig,
    next_id: Arc<Mutex<u32>>,
}

impl ConnectionPool {
    fn new(config: PoolConfig) -> Self {
        ConnectionPool {
            connections: Arc::new(Mutex::new(VecDeque::new())),
            config,
            next_id: Arc::new(Mutex::new(1)),
        }
    }
    
    fn get_connection(&self) -> Result<PooledConnection, &'static str> {
        let mut connections = self.connections.lock().unwrap();
        
        // 清理过期连接
        connections.retain(|conn| !conn.is_expired(self.config.max_idle_time));
        
        // 尝试获取现有连接
        if let Some(conn) = connections.pop_front() {
            return Ok(PooledConnection::new(conn, self.connections.clone()));
        }
        
        // 创建新连接
        if connections.len() < self.config.max_connections {
            let mut next_id = self.next_id.lock().unwrap();
            let conn = Connection::new(*next_id);
            *next_id += 1;
            drop(next_id);
            
            Ok(PooledConnection::new(conn, self.connections.clone()))
        } else {
            Err("连接池已满")
        }
    }
    
    fn pool_size(&self) -> usize {
        self.connections.lock().unwrap().len()
    }
}

// 池化连接（带有生命周期管理）
struct PooledConnection<'a> {
    connection: Option<Connection>,
    pool: Arc<Mutex<VecDeque<Connection>>>,
    _phantom: std::marker::PhantomData<&'a ()>,
}

impl<'a> PooledConnection<'a> {
    fn new(connection: Connection, pool: Arc<Mutex<VecDeque<Connection>>>) -> Self {
        PooledConnection {
            connection: Some(connection),
            pool,
            _phantom: std::marker::PhantomData,
        }
    }
    
    fn execute_query(&mut self, query: &str) -> Result<String, &'static str> {
        if let Some(ref mut conn) = self.connection {
            Ok(conn.execute_query(query))
        } else {
            Err("连接已关闭")
        }
    }
    
    fn connection_id(&self) -> Option<u32> {
        self.connection.as_ref().map(|conn| conn.id)
    }
}

impl<'a> Drop for PooledConnection<'a> {
    fn drop(&mut self) {
        if let Some(conn) = self.connection.take() {
            let mut pool = self.pool.lock().unwrap();
            pool.push_back(conn);
        }
    }
}

// 数据库访问对象
struct DatabaseAccess<'pool> {
    pool: &'pool ConnectionPool,
}

impl<'pool> DatabaseAccess<'pool> {
    fn new(pool: &'pool ConnectionPool) -> Self {
        DatabaseAccess { pool }
    }
    
    fn execute_transaction<'a>(&'a self, queries: &[&str]) -> Result<Vec<String>, &'static str> {
        let mut conn = self.pool.get_connection()?;
        let mut results = Vec::new();
        
        for query in queries {
            let result = conn.execute_query(query)?;
            results.push(result);
        }
        
        Ok(results)
    }
    
    fn execute_single_query(&self, query: &str) -> Result<String, &'static str> {
        let mut conn = self.pool.get_connection()?;
        conn.execute_query(query)
    }
}

// 查询构建器
struct QueryBuilder<'a> {
    table: &'a str,
    fields: Vec<&'a str>,
    conditions: Vec<String>,
}

impl<'a> QueryBuilder<'a> {
    fn new(table: &'a str) -> Self {
        QueryBuilder {
            table,
            fields: Vec::new(),
            conditions: Vec::new(),
        }
    }
    
    fn select(mut self, fields: &[&'a str]) -> Self {
        self.fields.extend_from_slice(fields);
        self
    }
    
    fn where_clause(mut self, condition: &str) -> Self {
        self.conditions.push(condition.to_string());
        self
    }
    
    fn build(&self) -> String {
        let fields_str = if self.fields.is_empty() {
            "*".to_string()
        } else {
            self.fields.join(", ")
        };
        
        let mut query = format!("SELECT {} FROM {}", fields_str, self.table);
        
        if !self.conditions.is_empty() {
            query.push_str(" WHERE ");
            query.push_str(&self.conditions.join(" AND "));
        }
        
        query
    }
}

// 事务管理器
struct TransactionManager<'pool> {
    db_access: DatabaseAccess<'pool>,
}

impl<'pool> TransactionManager<'pool> {
    fn new(pool: &'pool ConnectionPool) -> Self {
        TransactionManager {
            db_access: DatabaseAccess::new(pool),
        }
    }
    
    fn run_transaction<F, R>(&self, transaction: F) -> Result<R, &'static str> 
    where 
        F: FnOnce(&DatabaseAccess<'pool>) -> Result<R, &'static str>,
    {
        // 开始事务
        self.db_access.execute_single_query("BEGIN TRANSACTION")?;
        
        match transaction(&self.db_access) {
            Ok(result) => {
                // 提交事务
                self.db_access.execute_single_query("COMMIT")?;
                Ok(result)
            }
            Err(error) => {
                // 回滚事务
                self.db_access.execute_single_query("ROLLBACK").ok();
                Err(error)
            }
        }
    }
}

fn main() {
    // 创建连接池
    let config = PoolConfig::default();
    let pool = ConnectionPool::new(config);
    
    println!("=== 连接池测试 ===");
    
    // 测试基本连接获取
    {
        let mut conn1 = pool.get_connection().unwrap();
        println!("获取连接 1: ID = {:?}", conn1.connection_id());
        
        let result = conn1.execute_query("SELECT * FROM users").unwrap();
        println!("查询结果: {}", result);
        
        let mut conn2 = pool.get_connection().unwrap();
        println!("获取连接 2: ID = {:?}", conn2.connection_id());
        
        println!("当前池大小: {}", pool.pool_size());
    } // 连接在这里自动返回池中
    
    println!("连接返回后池大小: {}", pool.pool_size());
    
    // 测试数据库访问对象
    println!("\n=== 数据库访问测试 ===");
    let db_access = DatabaseAccess::new(&pool);
    
    let result = db_access.execute_single_query("SELECT COUNT(*) FROM products").unwrap();
    println!("单个查询结果: {}", result);
    
    let queries = [
        "SELECT * FROM users WHERE active = 1",
        "SELECT * FROM orders WHERE status = 'pending'",
        "UPDATE users SET last_login = NOW()",
    ];
    
    let results = db_access.execute_transaction(&queries).unwrap();
    for (i, result) in results.iter().enumerate() {
        println!("事务查询 {}: {}", i + 1, result);
    }
    
    // 测试查询构建器
    println!("\n=== 查询构建器测试 ===");
    let query = QueryBuilder::new("users")
        .select(&["id", "name", "email"])
        .where_clause("active = 1")
        .where_clause("age > 18")
        .build();
    
    println!("构建的查询: {}", query);
    
    let result = db_access.execute_single_query(&query).unwrap();
    println!("查询结果: {}", result);
    
    // 测试事务管理器
    println!("\n=== 事务管理器测试 ===");
    let tx_manager = TransactionManager::new(&pool);
    
    let tx_result = tx_manager.run_transaction(|db| {
        let _result1 = db.execute_single_query("INSERT INTO users (name) VALUES ('Alice')")?;
        let _result2 = db.execute_single_query("INSERT INTO users (name) VALUES ('Bob')")?;
        let result3 = db.execute_single_query("SELECT COUNT(*) FROM users")?;
        
        Ok(result3)
    });
    
    match tx_result {
        Ok(result) => println!("事务成功: {}", result),
        Err(error) => println!("事务失败: {}", error),
    }
    
    println!("最终池大小: {}", pool.pool_size());
}
```

## 总结

### 生命周期的核心概念
1. **引用有效性** - 确保引用在使用时指向的数据仍然有效
2. **借用检查器** - 编译时验证生命周期规则
3. **生命周期注解** - 描述引用之间的关系
4. **省略规则** - 编译器自动推导常见情况的生命周期

### 生命周期规则
```rust
// 1. 每个引用都有生命周期
fn example<'a>(x: &'a str) -> &'a str { x }

// 2. 生命周期参数必须在泛型参数中声明
struct Struct<'a> { field: &'a str }

// 3. 输出生命周期必须与输入生命周期相关
fn valid<'a>(x: &'a str, y: &str) -> &'a str { x }

// 4. 'static 表示整个程序期间有效
static GLOBAL: &str = "全局数据";
```

### 最佳实践
1. **优先使用所有权** - 避免不必要的引用
2. **利用省略规则** - 让编译器自动推导
3. **明确生命周期关系** - 在复杂情况下使用显式注解
4. **避免过度复杂化** - 重构复杂的生命周期关系

### 常见模式
```rust
// 1. 返回输入引用的一部分
fn first_word(s: &str) -> &str { /* ... */ }

// 2. 结构体持有引用
struct Container<'a> { data: &'a str }

// 3. 生命周期约束
fn longer<'a, 'b: 'a>(x: &'a str, y: &'b str) -> &'a str { x }

// 4. 高阶生命周期 trait bounds
fn apply<F>(f: F) where F: for<'a> Fn(&'a str) -> &'a str { /* ... */ }
```

### 设计原则
- **内存安全** - 防止悬垂引用和数据竞争
- **零成本抽象** - 生命周期检查在编译时完成
- **表达力** - 准确描述数据的生命周期关系
- **可组合性** - 生命周期可以组合和约束

## 下一节预告

下一节我们将学习 **Rust 文件与 IO** - 深入了解文件操作、输入输出处理和系统交互！

---
*记住：生命周期是 Rust 内存安全的基石，理解它们是编写安全、高效 Rust 代码的关键！*