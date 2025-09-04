# Rust 教程 16：泛型与特性

## 泛型与特性概述

泛型（Generics）和特性（Traits）是 Rust 类型系统的核心特性，它们提供了强大的抽象能力，让我们能够编写灵活、可重用且类型安全的代码。泛型允许我们编写适用于多种类型的代码，而特性定义了类型必须实现的行为。

```rust
// 泛型函数示例
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}

// 特性定义示例
trait Drawable {
    fn draw(&self);
    fn area(&self) -> f64;
}

fn main() {
    let numbers = vec![34, 50, 25, 100, 65];
    let result = largest(&numbers);
    println!("最大的数字是 {}", result);
    
    let chars = vec!['y', 'm', 'a', 'q'];
    let result = largest(&chars);
    println!("最大的字符是 {}", result);
}
```

## 泛型基础

### 泛型函数
```rust
// 基本泛型函数
fn swap<T>(a: &mut T, b: &mut T) {
    std::mem::swap(a, b);
}

// 多个泛型参数
fn pair<T, U>(first: T, second: U) -> (T, U) {
    (first, second)
}

// 带约束的泛型函数
fn compare_and_display<T>(a: &T, b: &T) -> &T 
where 
    T: PartialOrd + std::fmt::Display,
{
    if a > b {
        println!("{} 大于 {}", a, b);
        a
    } else {
        println!("{} 小于等于 {}", a, b);
        b
    }
}

// 返回泛型的函数
fn create_vector<T: Clone>(item: T, count: usize) -> Vec<T> {
    vec![item; count]
}

fn main() {
    // 测试 swap 函数
    let mut x = 5;
    let mut y = 10;
    println!("交换前: x = {}, y = {}", x, y);
    swap(&mut x, &mut y);
    println!("交换后: x = {}, y = {}", x, y);
    
    // 测试 pair 函数
    let p1 = pair(42, "hello");
    let p2 = pair(3.14, true);
    println!("pair1: {:?}", p1);
    println!("pair2: {:?}", p2);
    
    // 测试 compare_and_display 函数
    let larger = compare_and_display(&100, &50);
    println!("较大的值: {}", larger);
    
    // 测试 create_vector 函数
    let numbers = create_vector(42, 5);
    let strings = create_vector("hello".to_string(), 3);
    println!("numbers: {:?}", numbers);
    println!("strings: {:?}", strings);
}
```

### 泛型结构体
```rust
// 基本泛型结构体
#[derive(Debug)]
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn new(x: T, y: T) -> Self {
        Point { x, y }
    }
    
    fn x(&self) -> &T {
        &self.x
    }
    
    fn y(&self) -> &T {
        &self.y
    }
}

// 特定类型的实现
impl Point<f64> {
    fn distance_from_origin(&self) -> f64 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}

// 多个泛型参数的结构体
#[derive(Debug)]
struct Pair<T, U> {
    first: T,
    second: U,
}

impl<T, U> Pair<T, U> {
    fn new(first: T, second: U) -> Self {
        Pair { first, second }
    }
    
    fn into_tuple(self) -> (T, U) {
        (self.first, self.second)
    }
    
    fn as_refs(&self) -> (&T, &U) {
        (&self.first, &self.second)
    }
}

// 带约束的泛型实现
impl<T, U> Pair<T, U> 
where 
    T: std::fmt::Display + PartialOrd,
    U: std::fmt::Display + PartialOrd,
{
    fn compare(&self) -> String {
        if self.first > self.second {
            format!("{} > {}", self.first, self.second)
        } else if self.first < self.second {
            format!("{} < {}", self.first, self.second)
        } else {
            format!("{} == {}", self.first, self.second)
        }
    }
}

// 复杂泛型结构体
#[derive(Debug)]
struct Container<T> {
    items: Vec<T>,
}

impl<T> Container<T> {
    fn new() -> Self {
        Container { items: Vec::new() }
    }
    
    fn add(&mut self, item: T) {
        self.items.push(item);
    }
    
    fn len(&self) -> usize {
        self.items.len()
    }
    
    fn is_empty(&self) -> bool {
        self.items.is_empty()
    }
    
    fn get(&self, index: usize) -> Option<&T> {
        self.items.get(index)
    }
    
    fn iter(&self) -> std::slice::Iter<T> {
        self.items.iter()
    }
}

impl<T: Clone> Container<T> {
    fn duplicate_all(&self) -> Container<T> {
        Container {
            items: self.items.clone(),
        }
    }
}

impl<T: PartialEq> Container<T> {
    fn contains(&self, item: &T) -> bool {
        self.items.contains(item)
    }
    
    fn remove(&mut self, item: &T) -> bool {
        if let Some(pos) = self.items.iter().position(|x| x == item) {
            self.items.remove(pos);
            true
        } else {
            false
        }
    }
}

fn main() {
    // 测试 Point
    let int_point = Point::new(5, 10);
    let float_point = Point::new(1.0, 4.0);
    
    println!("整数点: {:?}", int_point);
    println!("浮点数点: {:?}", float_point);
    println!("浮点数点到原点的距离: {:.2}", float_point.distance_from_origin());
    
    // 测试 Pair
    let pair1 = Pair::new(10, 20);
    let pair2 = Pair::new("hello", "world");
    
    println!("数字对: {:?}", pair1);
    println!("字符串对: {:?}", pair2);
    println!("数字对比较: {}", pair1.compare());
    
    // 测试 Container
    let mut numbers = Container::new();
    numbers.add(1);
    numbers.add(2);
    numbers.add(3);
    
    println!("容器: {:?}", numbers);
    println!("长度: {}", numbers.len());
    println!("包含2: {}", numbers.contains(&2));
    
    let duplicated = numbers.duplicate_all();
    println!("复制的容器: {:?}", duplicated);
    
    // 迭代容器
    print!("容器内容: ");
    for item in numbers.iter() {
        print!("{} ", item);
    }
    println!();
}
```

### 泛型枚举
```rust
// 标准库中的 Option 和 Result 是泛型枚举的经典例子
// 自定义泛型枚举

#[derive(Debug)]
enum MyResult<T, E> {
    Success(T),
    Failure(E),
}

impl<T, E> MyResult<T, E> {
    fn is_success(&self) -> bool {
        matches!(self, MyResult::Success(_))
    }
    
    fn is_failure(&self) -> bool {
        matches!(self, MyResult::Failure(_))
    }
    
    fn unwrap(self) -> T 
    where 
        E: std::fmt::Debug,
    {
        match self {
            MyResult::Success(value) => value,
            MyResult::Failure(error) => panic!("调用 unwrap 失败: {:?}", error),
        }
    }
    
    fn unwrap_or(self, default: T) -> T {
        match self {
            MyResult::Success(value) => value,
            MyResult::Failure(_) => default,
        }
    }
    
    fn map<U, F>(self, f: F) -> MyResult<U, E> 
    where 
        F: FnOnce(T) -> U,
    {
        match self {
            MyResult::Success(value) => MyResult::Success(f(value)),
            MyResult::Failure(error) => MyResult::Failure(error),
        }
    }
    
    fn map_err<F, G>(self, f: G) -> MyResult<T, F> 
    where 
        G: FnOnce(E) -> F,
    {
        match self {
            MyResult::Success(value) => MyResult::Success(value),
            MyResult::Failure(error) => MyResult::Failure(f(error)),
        }
    }
}

// 树形数据结构
#[derive(Debug)]
enum Tree<T> {
    Empty,
    Node {
        value: T,
        left: Box<Tree<T>>,
        right: Box<Tree<T>>,
    },
}

impl<T> Tree<T> {
    fn new() -> Self {
        Tree::Empty
    }
    
    fn leaf(value: T) -> Self {
        Tree::Node {
            value,
            left: Box::new(Tree::Empty),
            right: Box::new(Tree::Empty),
        }
    }
    
    fn node(value: T, left: Tree<T>, right: Tree<T>) -> Self {
        Tree::Node {
            value,
            left: Box::new(left),
            right: Box::new(right),
        }
    }
    
    fn is_empty(&self) -> bool {
        matches!(self, Tree::Empty)
    }
}

impl<T: PartialOrd> Tree<T> {
    fn insert(&mut self, value: T) {
        match self {
            Tree::Empty => {
                *self = Tree::leaf(value);
            }
            Tree::Node { value: node_value, left, right } => {
                if value <= *node_value {
                    left.insert(value);
                } else {
                    right.insert(value);
                }
            }
        }
    }
    
    fn contains(&self, value: &T) -> bool {
        match self {
            Tree::Empty => false,
            Tree::Node { value: node_value, left, right } => {
                if value == node_value {
                    true
                } else if value < node_value {
                    left.contains(value)
                } else {
                    right.contains(value)
                }
            }
        }
    }
}

impl<T: std::fmt::Display> Tree<T> {
    fn print_inorder(&self) {
        match self {
            Tree::Empty => {}
            Tree::Node { value, left, right } => {
                left.print_inorder();
                print!("{} ", value);
                right.print_inorder();
            }
        }
    }
}

fn main() {
    // 测试 MyResult
    let success: MyResult<i32, &str> = MyResult::Success(42);
    let failure: MyResult<i32, &str> = MyResult::Failure("出错了");
    
    println!("success: {:?}", success);
    println!("failure: {:?}", failure);
    
    let doubled = success.map(|x| x * 2);
    println!("doubled: {:?}", doubled);
    
    let default_value = failure.unwrap_or(0);
    println!("default_value: {}", default_value);
    
    // 测试 Tree
    let mut tree = Tree::new();
    let values = vec![5, 3, 7, 2, 4, 6, 8];
    
    for value in values {
        tree.insert(value);
    }
    
    println!("树结构: {:?}", tree);
    print!("中序遍历: ");
    tree.print_inorder();
    println!();
    
    println!("包含 4: {}", tree.contains(&4));
    println!("包含 9: {}", tree.contains(&9));
}
```

## Trait 基础

### 定义和实现 Trait
```rust
// 基本 trait 定义
trait Drawable {
    fn draw(&self);
    
    // 默认实现
    fn description(&self) -> String {
        "这是一个可绘制的对象".to_string()
    }
}

trait Calculable {
    fn area(&self) -> f64;
    fn perimeter(&self) -> f64;
    
    // 使用其他方法的默认实现
    fn info(&self) -> String {
        format!("面积: {:.2}, 周长: {:.2}", self.area(), self.perimeter())
    }
}

// 结构体定义
#[derive(Debug)]
struct Circle {
    radius: f64,
}

#[derive(Debug)]
struct Rectangle {
    width: f64,
    height: f64,
}

#[derive(Debug)]
struct Triangle {
    a: f64,
    b: f64,
    c: f64,
}

// 为 Circle 实现 trait
impl Drawable for Circle {
    fn draw(&self) {
        println!("绘制一个半径为 {} 的圆", self.radius);
    }
    
    fn description(&self) -> String {
        format!("半径为 {} 的圆", self.radius)
    }
}

impl Calculable for Circle {
    fn area(&self) -> f64 {
        std::f64::consts::PI * self.radius * self.radius
    }
    
    fn perimeter(&self) -> f64 {
        2.0 * std::f64::consts::PI * self.radius
    }
}

// 为 Rectangle 实现 trait
impl Drawable for Rectangle {
    fn draw(&self) {
        println!("绘制一个 {}x{} 的矩形", self.width, self.height);
    }
}

impl Calculable for Rectangle {
    fn area(&self) -> f64 {
        self.width * self.height
    }
    
    fn perimeter(&self) -> f64 {
        2.0 * (self.width + self.height)
    }
}

// 为 Triangle 实现 trait
impl Drawable for Triangle {
    fn draw(&self) {
        println!("绘制一个边长为 {}, {}, {} 的三角形", self.a, self.b, self.c);
    }
}

impl Calculable for Triangle {
    fn area(&self) -> f64 {
        // 使用海伦公式
        let s = (self.a + self.b + self.c) / 2.0;
        (s * (s - self.a) * (s - self.b) * (s - self.c)).sqrt()
    }
    
    fn perimeter(&self) -> f64 {
        self.a + self.b + self.c
    }
}

// 使用 trait 作为参数
fn draw_shape(shape: &dyn Drawable) {
    shape.draw();
    println!("描述: {}", shape.description());
}

fn calculate_shape(shape: &dyn Calculable) {
    println!("{}", shape.info());
}

// 使用 trait bound
fn process_shape<T>(shape: &T) 
where 
    T: Drawable + Calculable,
{
    shape.draw();
    println!("{}", shape.info());
}

fn main() {
    let circle = Circle { radius: 5.0 };
    let rectangle = Rectangle { width: 4.0, height: 6.0 };
    let triangle = Triangle { a: 3.0, b: 4.0, c: 5.0 };
    
    // 使用 trait 方法
    println!("=== 直接调用 trait 方法 ===");
    circle.draw();
    println!("圆的{}", circle.info());
    
    rectangle.draw();
    println!("矩形的{}", rectangle.info());
    
    triangle.draw();
    println!("三角形的{}", triangle.info());
    
    // 使用 trait 对象
    println!("\n=== 使用 trait 对象 ===");
    let shapes: Vec<&dyn Drawable> = vec![&circle, &rectangle, &triangle];
    for shape in shapes {
        draw_shape(shape);
    }
    
    let calculables: Vec<&dyn Calculable> = vec![&circle, &rectangle, &triangle];
    for calc in calculables {
        calculate_shape(calc);
    }
    
    // 使用 trait bound
    println!("\n=== 使用 trait bound ===");
    process_shape(&circle);
    process_shape(&rectangle);
    process_shape(&triangle);
}
```

### 高级 Trait 特性
```rust
// 关联类型
trait Iterator {
    type Item;
    
    fn next(&mut self) -> Option<Self::Item>;
    
    // 使用关联类型的默认方法
    fn collect<C: FromIterator<Self::Item>>(self) -> C 
    where 
        Self: Sized,
    {
        FromIterator::from_iter(self)
    }
}

// 自定义迭代器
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

// 泛型 trait
trait Converter<T> {
    fn convert(&self) -> T;
}

struct Temperature {
    celsius: f64,
}

impl Converter<f64> for Temperature {
    fn convert(&self) -> f64 {
        self.celsius * 9.0 / 5.0 + 32.0  // 转换为华氏度
    }
}

impl Converter<String> for Temperature {
    fn convert(&self) -> String {
        format!("{}°C", self.celsius)
    }
}

// Trait 继承
trait Animal {
    fn name(&self) -> &str;
    fn make_sound(&self);
}

trait Mammal: Animal {
    fn fur_color(&self) -> &str;
    fn give_birth(&self);
}

trait Flyable {
    fn fly(&self);
    fn max_altitude(&self) -> u32;
}

// 多重 trait 继承
trait Bird: Animal + Flyable {
    fn nest_type(&self) -> &str;
}

struct Dog {
    name: String,
    fur_color: String,
}

struct Eagle {
    name: String,
    max_altitude: u32,
}

impl Animal for Dog {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn make_sound(&self) {
        println!("汪汪！");
    }
}

impl Mammal for Dog {
    fn fur_color(&self) -> &str {
        &self.fur_color
    }
    
    fn give_birth(&self) {
        println!("{} 生了小狗", self.name);
    }
}

impl Animal for Eagle {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn make_sound(&self) {
        println!("啾啾！");
    }
}

impl Flyable for Eagle {
    fn fly(&self) {
        println!("{} 在天空中翱翔", self.name);
    }
    
    fn max_altitude(&self) -> u32 {
        self.max_altitude
    }
}

impl Bird for Eagle {
    fn nest_type(&self) -> &str {
        "树巢"
    }
}

// 条件实现
struct Wrapper<T>(T);

impl<T: std::fmt::Display> std::fmt::Display for Wrapper<T> {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(f, "Wrapper({})", self.0)
    }
}

impl<T: PartialEq> PartialEq for Wrapper<T> {
    fn eq(&self, other: &Self) -> bool {
        self.0 == other.0
    }
}

fn main() {
    // 测试自定义迭代器
    println!("=== 自定义迭代器 ===");
    let mut counter = Counter::new(5);
    while let Some(value) = counter.next() {
        println!("计数: {}", value);
    }
    
    // 测试转换器
    println!("\n=== 转换器 ===");
    let temp = Temperature { celsius: 25.0 };
    let fahrenheit: f64 = temp.convert();
    let display: String = temp.convert();
    println!("25°C = {:.1}°F", fahrenheit);
    println!("温度显示: {}", display);
    
    // 测试动物 trait
    println!("\n=== 动物 trait ===");
    let dog = Dog {
        name: "旺财".to_string(),
        fur_color: "棕色".to_string(),
    };
    
    let eagle = Eagle {
        name: "金雕".to_string(),
        max_altitude: 7000,
    };
    
    println!("狗的名字: {}", dog.name());
    dog.make_sound();
    println!("毛色: {}", dog.fur_color());
    dog.give_birth();
    
    println!("\n鹰的名字: {}", eagle.name());
    eagle.make_sound();
    eagle.fly();
    println!("最大飞行高度: {} 米", eagle.max_altitude());
    println!("巢穴类型: {}", eagle.nest_type());
    
    // 测试条件实现
    println!("\n=== 条件实现 ===");
    let w1 = Wrapper(42);
    let w2 = Wrapper(42);
    let w3 = Wrapper("hello");
    
    println!("w1: {}", w1);
    println!("w1 == w2: {}", w1 == w2);
    println!("w3: {}", w3);
}
```

## 高级泛型特性

### 生命周期参数
```rust
// 带生命周期的泛型结构体
#[derive(Debug)]
struct ImportantExcerpt<'a> {
    part: &'a str,
}

impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 {
        3
    }
    
    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("注意！{}", announcement);
        self.part
    }
}

// 泛型函数与生命周期
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

fn first_word<'a>(s: &'a str) -> &'a str {
    let bytes = s.as_bytes();
    
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    
    &s[..]
}

// 复杂的生命周期约束
struct Context<'s>(&'s str);

struct Parser<'c, 's> {
    context: &'c Context<'s>,
}

impl<'c, 's> Parser<'c, 's> {
    fn parse(&self) -> Result<Vec<&'s str>, &'static str> {
        let content = self.context.0;
        if content.is_empty() {
            Err("内容为空")
        } else {
            Ok(content.split_whitespace().collect())
        }
    }
}

fn main() {
    // 测试 ImportantExcerpt
    let novel = String::from("很久很久以前，在一个遥远的星系中...");
    let first_sentence = novel.split('.').next().expect("找不到句号");
    let excerpt = ImportantExcerpt {
        part: first_sentence,
    };
    
    println!("摘录: {:?}", excerpt);
    println!("级别: {}", excerpt.level());
    let part = excerpt.announce_and_return_part("这是重要内容");
    println!("返回的部分: {}", part);
    
    // 测试生命周期函数
    let string1 = String::from("abcd");
    let string2 = "xyz";
    
    let result = longest(string1.as_str(), string2);
    println!("较长的字符串是 '{}'", result);
    
    let sentence = "Hello world from Rust";
    let word = first_word(sentence);
    println!("第一个单词: '{}'", word);
    
    // 测试复杂生命周期
    let context = Context("hello world rust programming");
    let parser = Parser { context: &context };
    
    match parser.parse() {
        Ok(words) => println!("解析结果: {:?}", words),
        Err(error) => println!("解析错误: {}", error),
    }
}
```

### 高阶 Trait Bounds
```rust
use std::fmt::Display;

// 复杂的 trait bounds
fn compare_display<T>(t: &T, u: &T) -> &T 
where 
    T: Display + PartialOrd,
{
    if t > u {
        println!("{} > {}", t, u);
        t
    } else {
        println!("{} <= {}", t, u);
        u
    }
}

// 使用 impl Trait 语法
fn returns_summarizable() -> impl Display + Clone {
    String::from("这是一个可显示和可克隆的字符串")
}

fn notify(item: &impl Display) {
    println!("通知: {}", item);
}

// 更复杂的 impl Trait
fn make_adder(x: i32) -> impl Fn(i32) -> i32 {
    move |y| x + y
}

// 条件方法实现
struct Pair<T> {
    x: T,
    y: T,
}

impl<T> Pair<T> {
    fn new(x: T, y: T) -> Self {
        Self { x, y }
    }
}

impl<T: Display + PartialOrd> Pair<T> {
    fn cmp_display(&self) {
        if self.x >= self.y {
            println!("最大的成员是 x = {}", self.x);
        } else {
            println!("最大的成员是 y = {}", self.y);
        }
    }
}

// 关联类型与泛型的区别
trait Add<Rhs = Self> {
    type Output;
    
    fn add(self, rhs: Rhs) -> Self::Output;
}

#[derive(Debug, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

impl Add for Point {
    type Output = Point;
    
    fn add(self, other: Point) -> Point {
        Point {
            x: self.x + other.x,
            y: self.y + other.y,
        }
    }
}

impl Add<i32> for Point {
    type Output = Point;
    
    fn add(self, scalar: i32) -> Point {
        Point {
            x: self.x + scalar,
            y: self.y + scalar,
        }
    }
}

// 高阶生命周期 trait bounds (HRTB)
fn call_with_different_lifetimes() {
    let string1 = "hello";
    let string2 = "world";
    
    // 这个函数接受任何生命周期的函数
    fn apply_to_strings<F>(f: F) 
    where 
        F: for<'a> Fn(&'a str) -> &'a str,
    {
        let s1 = "first";
        let s2 = "second";
        println!("结果1: {}", f(s1));
        println!("结果2: {}", f(s2));
    }
    
    apply_to_strings(|s| {
        if s.len() > 4 {
            &s[..4]
        } else {
            s
        }
    });
}

fn main() {
    // 测试复杂 trait bounds
    let x = 10;
    let y = 20;
    let larger = compare_display(&x, &y);
    println!("较大的值: {}", larger);
    
    // 测试 impl Trait
    let summary = returns_summarizable();
    notify(&summary);
    println!("摘要: {}", summary);
    
    let add_5 = make_adder(5);
    println!("5 + 3 = {}", add_5(3));
    
    // 测试条件方法实现
    let pair = Pair::new(10, 20);
    pair.cmp_display();
    
    let string_pair = Pair::new("hello", "world");
    string_pair.cmp_display();
    
    // 测试关联类型
    let p1 = Point { x: 1, y: 2 };
    let p2 = Point { x: 3, y: 4 };
    let p3 = p1.add(p2);
    println!("点相加: {:?}", p3);
    
    let p4 = Point { x: 1, y: 2 };
    let p5 = p4.add(5);
    println!("点加标量: {:?}", p5);
    
    // 测试高阶生命周期 trait bounds
    call_with_different_lifetimes();
}
```

## 实际应用示例

### 泛型数据结构库
```rust
use std::fmt::Debug;

// 泛型链表
#[derive(Debug)]
pub struct LinkedList<T> {
    head: Option<Box<Node<T>>>,
    size: usize,
}

#[derive(Debug)]
struct Node<T> {
    data: T,
    next: Option<Box<Node<T>>>,
}

impl<T> LinkedList<T> {
    pub fn new() -> Self {
        LinkedList {
            head: None,
            size: 0,
        }
    }
    
    pub fn push_front(&mut self, data: T) {
        let new_node = Box::new(Node {
            data,
            next: self.head.take(),
        });
        self.head = Some(new_node);
        self.size += 1;
    }
    
    pub fn pop_front(&mut self) -> Option<T> {
        self.head.take().map(|node| {
            self.head = node.next;
            self.size -= 1;
            node.data
        })
    }
    
    pub fn len(&self) -> usize {
        self.size
    }
    
    pub fn is_empty(&self) -> bool {
        self.size == 0
    }
    
    pub fn peek(&self) -> Option<&T> {
        self.head.as_ref().map(|node| &node.data)
    }
}

impl<T: Clone> LinkedList<T> {
    pub fn clone_list(&self) -> LinkedList<T> {
        let mut new_list = LinkedList::new();
        let mut current = &self.head;
        let mut items = Vec::new();
        
        // 收集所有元素
        while let Some(node) = current {
            items.push(node.data.clone());
            current = &node.next;
        }
        
        // 反向插入以保持顺序
        for item in items.into_iter().rev() {
            new_list.push_front(item);
        }
        
        new_list
    }
}

impl<T: PartialEq> LinkedList<T> {
    pub fn contains(&self, item: &T) -> bool {
        let mut current = &self.head;
        while let Some(node) = current {
            if &node.data == item {
                return true;
            }
            current = &node.next;
        }
        false
    }
    
    pub fn remove(&mut self, item: &T) -> bool {
        if self.head.is_none() {
            return false;
        }
        
        // 检查头节点
        if let Some(ref head_node) = self.head {
            if &head_node.data == item {
                self.head = head_node.next.clone();
                self.size -= 1;
                return true;
            }
        }
        
        // 检查其他节点
        let mut current = self.head.as_mut();
        while let Some(node) = current {
            if let Some(ref next_node) = node.next {
                if &next_node.data == item {
                    node.next = next_node.next.clone();
                    self.size -= 1;
                    return true;
                }
            }
            current = node.next.as_mut();
        }
        
        false
    }
}

// 泛型栈
#[derive(Debug)]
pub struct Stack<T> {
    items: Vec<T>,
}

impl<T> Stack<T> {
    pub fn new() -> Self {
        Stack { items: Vec::new() }
    }
    
    pub fn push(&mut self, item: T) {
        self.items.push(item);
    }
    
    pub fn pop(&mut self) -> Option<T> {
        self.items.pop()
    }
    
    pub fn peek(&self) -> Option<&T> {
        self.items.last()
    }
    
    pub fn len(&self) -> usize {
        self.items.len()
    }
    
    pub fn is_empty(&self) -> bool {
        self.items.is_empty()
    }
}

impl<T: Clone> Stack<T> {
    pub fn duplicate_top(&mut self) -> Result<(), &'static str> {
        if let Some(top) = self.peek().cloned() {
            self.push(top);
            Ok(())
        } else {
            Err("栈为空")
        }
    }
}

// 泛型队列
#[derive(Debug)]
pub struct Queue<T> {
    items: std::collections::VecDeque<T>,
}

impl<T> Queue<T> {
    pub fn new() -> Self {
        Queue {
            items: std::collections::VecDeque::new(),
        }
    }
    
    pub fn enqueue(&mut self, item: T) {
        self.items.push_back(item);
    }
    
    pub fn dequeue(&mut self) -> Option<T> {
        self.items.pop_front()
    }
    
    pub fn front(&self) -> Option<&T> {
        self.items.front()
    }
    
    pub fn back(&self) -> Option<&T> {
        self.items.back()
    }
    
    pub fn len(&self) -> usize {
        self.items.len()
    }
    
    pub fn is_empty(&self) -> bool {
        self.items.is_empty()
    }
}

fn main() {
    // 测试链表
    println!("=== 测试链表 ===");
    let mut list = LinkedList::new();
    list.push_front(1);
    list.push_front(2);
    list.push_front(3);
    
    println!("链表: {:?}", list);
    println!("长度: {}", list.len());
    println!("包含2: {}", list.contains(&2));
    
    while let Some(item) = list.pop_front() {
        println!("弹出: {}", item);
    }
    
    // 测试栈
    println!("\n=== 测试栈 ===");
    let mut stack = Stack::new();
    stack.push("first");
    stack.push("second");
    stack.push("third");
    
    println!("栈: {:?}", stack);
    println!("栈顶: {:?}", stack.peek());
    
    if let Err(e) = stack.duplicate_top() {
        println!("复制失败: {}", e);
    } else {
        println!("复制成功，栈: {:?}", stack);
    }
    
    while let Some(item) = stack.pop() {
        println!("弹出: {}", item);
    }
    
    // 测试队列
    println!("\n=== 测试队列 ===");
    let mut queue = Queue::new();
    queue.enqueue(10);
    queue.enqueue(20);
    queue.enqueue(30);
    
    println!("队列: {:?}", queue);
    println!("队首: {:?}", queue.front());
    println!("队尾: {:?}", queue.back());
    
    while let Some(item) = queue.dequeue() {
        println!("出队: {}", item);
    }
}
```

### 泛型序列化系统
```rust
use std::collections::HashMap;

// 序列化 trait
trait Serialize {
    fn serialize(&self) -> String;
}

trait Deserialize<T> {
    fn deserialize(data: &str) -> Result<T, String>;
}

// 基本类型的序列化实现
impl Serialize for i32 {
    fn serialize(&self) -> String {
        self.to_string()
    }
}

impl Serialize for String {
    fn serialize(&self) -> String {
        format!("\"{}\"", self)
    }
}

impl Serialize for bool {
    fn serialize(&self) -> String {
        self.to_string()
    }
}

// 泛型容器的序列化
impl<T: Serialize> Serialize for Vec<T> {
    fn serialize(&self) -> String {
        let items: Vec<String> = self.iter().map(|item| item.serialize()).collect();
        format!("[{}]", items.join(", "))
    }
}

impl<T: Serialize> Serialize for Option<T> {
    fn serialize(&self) -> String {
        match self {
            Some(value) => format!("Some({})", value.serialize()),
            None => "None".to_string(),
        }
    }
}

// 自定义结构体
#[derive(Debug)]
struct Person {
    name: String,
    age: i32,
    active: bool,
}

impl Serialize for Person {
    fn serialize(&self) -> String {
        format!(
            "{{\"name\": {}, \"age\": {}, \"active\": {}}}",
            self.name.serialize(),
            self.age.serialize(),
            self.active.serialize()
        )
    }
}

// 泛型配置系统
#[derive(Debug)]
struct Config<T> {
    values: HashMap<String, T>,
}

impl<T> Config<T> {
    fn new() -> Self {
        Config {
            values: HashMap::new(),
        }
    }
    
    fn set(&mut self, key: String, value: T) {
        self.values.insert(key, value);
    }
    
    fn get(&self, key: &str) -> Option<&T> {
        self.values.get(key)
    }
    
    fn remove(&mut self, key: &str) -> Option<T> {
        self.values.remove(key)
    }
    
    fn keys(&self) -> Vec<&String> {
        self.values.keys().collect()
    }
}

impl<T: Serialize> Serialize for Config<T> {
    fn serialize(&self) -> String {
        let items: Vec<String> = self.values
            .iter()
            .map(|(k, v)| format!("{}: {}", k.serialize(), v.serialize()))
            .collect();
        format!("{{{}}}", items.join(", "))
    }
}

impl<T: Clone> Config<T> {
    fn clone_config(&self) -> Config<T> {
        Config {
            values: self.values.clone(),
        }
    }
}

impl<T: PartialEq> Config<T> {
    fn contains_value(&self, value: &T) -> bool {
        self.values.values().any(|v| v == value)
    }
}

// 泛型缓存系统
trait Cache<K, V> {
    fn get(&self, key: &K) -> Option<&V>;
    fn set(&mut self, key: K, value: V);
    fn remove(&mut self, key: &K) -> Option<V>;
    fn clear(&mut self);
    fn size(&self) -> usize;
}

struct SimpleCache<K, V> {
    data: HashMap<K, V>,
    max_size: usize,
}

impl<K, V> SimpleCache<K, V> 
where 
    K: std::hash::Hash + Eq + Clone,
{
    fn new(max_size: usize) -> Self {
        SimpleCache {
            data: HashMap::new(),
            max_size,
        }
    }
}

impl<K, V> Cache<K, V> for SimpleCache<K, V> 
where 
    K: std::hash::Hash + Eq + Clone,
{
    fn get(&self, key: &K) -> Option<&V> {
        self.data.get(key)
    }
    
    fn set(&mut self, key: K, value: V) {
        if self.data.len() >= self.max_size && !self.data.contains_key(&key) {
            // 简单的 LRU：移除第一个元素
            if let Some(first_key) = self.data.keys().next().cloned() {
                self.data.remove(&first_key);
            }
        }
        self.data.insert(key, value);
    }
    
    fn remove(&mut self, key: &K) -> Option<V> {
        self.data.remove(key)
    }
    
    fn clear(&mut self) {
        self.data.clear();
    }
    
    fn size(&self) -> usize {
        self.data.len()
    }
}

fn main() {
    // 测试序列化
    println!("=== 测试序列化 ===");
    
    let person = Person {
        name: "Alice".to_string(),
        age: 30,
        active: true,
    };
    
    println!("Person: {}", person.serialize());
    
    let numbers = vec![1, 2, 3, 4, 5];
    println!("Numbers: {}", numbers.serialize());
    
    let optional_string = Some("hello".to_string());
    println!("Optional: {}", optional_string.serialize());
    
    let empty_option: Option<i32> = None;
    println!("Empty: {}", empty_option.serialize());
    
    // 测试配置系统
    println!("\n=== 测试配置系统 ===");
    
    let mut config = Config::new();
    config.set("host".to_string(), "localhost".to_string());
    config.set("port".to_string(), "8080".to_string());
    config.set("debug".to_string(), "true".to_string());
    
    println!("配置: {}", config.serialize());
    println!("主机: {:?}", config.get("host"));
    println!("所有键: {:?}", config.keys());
    
    // 测试缓存系统
    println!("\n=== 测试缓存系统 ===");
    
    let mut cache = SimpleCache::new(3);
    cache.set("key1", "value1");
    cache.set("key2", "value2");
    cache.set("key3", "value3");
    
    println!("缓存大小: {}", cache.size());
    println!("key1: {:?}", cache.get(&"key1"));
    
    // 添加第四个元素，应该移除第一个
    cache.set("key4", "value4");
    println!("添加key4后，key1: {:?}", cache.get(&"key1"));
    println!("key4: {:?}", cache.get(&"key4"));
    println!("缓存大小: {}", cache.size());
}
```

## 总结

### 泛型的核心概念
1. **类型参数** - 使用 `<T>` 语法定义泛型类型
2. **约束** - 使用 trait bounds 限制泛型类型的能力
3. **生命周期** - 管理引用的有效期
4. **关联类型** - 在 trait 中定义相关的类型

### Trait 的核心概念
1. **行为定义** - 定义类型必须实现的方法
2. **默认实现** - 提供方法的默认行为
3. **trait 对象** - 动态分发的多态性
4. **trait bounds** - 静态分发的多态性

### 最佳实践
```rust
// 1. 使用有意义的类型参数名
struct Container<Item> {  // 而不是 Container<T>
    items: Vec<Item>,
}

// 2. 合理使用 trait bounds
fn process<T: Display + Debug>(item: T) {
    println!("Processing: {:?}", item);
}

// 3. 优先使用 impl Trait
fn create_iterator() -> impl Iterator<Item = i32> {
    (0..10).map(|x| x * 2)
}

// 4. 使用关联类型而不是泛型参数（当只有一种相关类型时）
trait Iterator {
    type Item;  // 而不是 Iterator<Item>
    fn next(&mut self) -> Option<Self::Item>;
}
```

### 设计原则
- **零成本抽象** - 泛型在编译时被单态化，没有运行时开销
- **类型安全** - 编译时检查确保类型正确性
- **代码重用** - 一份代码适用于多种类型
- **表达力** - trait 系统提供强大的抽象能力

## 下一节预告

下一节我们将学习 **Rust 生命周期** - 深入了解 Rust 的内存安全机制和引用管理！

---
*记住：泛型和 trait 是 Rust 类型系统的精髓，掌握它们是编写高质量 Rust 代码的关键！*