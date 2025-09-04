# Rust 教程 04：注释

## 为什么需要注释？

注释是写给人看的，不是写给计算机看的。好的注释能让代码更容易理解和维护。

```rust
fn main() {
    let x = 42; // 没有注释，不知道这个数字的含义
    let max_users = 42; // 有注释，清楚表达意图
}
```

## 单行注释

### 基本用法
```rust
fn main() {
    // 这是一个单行注释
    println!("Hello, World!");
    
    let x = 5; // 行末注释，解释这个变量的作用
    
    // 可以写多个单行注释
    // 来解释复杂的逻辑
    let result = x * 2;
}
```

### 注释代码（临时禁用）
```rust
fn main() {
    println!("这行会执行");
    // println!("这行被注释掉了，不会执行");
    
    let x = 10;
    // let y = 20; // 临时禁用这个变量
    
    println!("x = {}", x);
}
```

### 注释的最佳实践
```rust
fn calculate_tax(price: f64) -> f64 {
    // 税率为 8.5%
    let tax_rate = 0.085;
    
    // 计算税额并返回
    price * tax_rate
}

fn main() {
    let item_price = 100.0;
    
    // 计算商品税费
    let tax = calculate_tax(item_price);
    
    // 显示结果
    println!("商品价格: {:.2}", item_price);
    println!("税费: {:.2}", tax);
    println!("总价: {:.2}", item_price + tax);
}
```

## 多行注释

### 基本语法
```rust
fn main() {
    /*
     * 这是一个多行注释
     * 可以写很多行
     * 用于详细说明
     */
    println!("Hello, Rust!");
    
    /*
    也可以不用星号
    这样写也是有效的
    */
    let x = 42;
}
```

### 嵌套多行注释
```rust
fn main() {
    /*
     * 外层注释开始
     * 
     * /* 内层注释
     *    Rust 支持嵌套注释！
     *    这在其他语言中很少见
     * */
     * 
     * 外层注释结束
     */
    println!("嵌套注释演示");
}
```

### 注释大块代码
```rust
fn main() {
    println!("程序开始");
    
    /*
    // 这整块代码都被注释掉了
    let mut numbers = vec![1, 2, 3, 4, 5];
    
    for num in &mut numbers {
        *num *= 2;
    }
    
    println!("处理后的数组: {:?}", numbers);
    */
    
    println!("程序结束");
}
```

## 文档注释

### 外部文档注释（///）
```rust
/// 计算两个数的和
/// 
/// # 参数
/// 
/// * `a` - 第一个数字
/// * `b` - 第二个数字
/// 
/// # 返回值
/// 
/// 返回两个数的和
/// 
/// # 示例
/// 
/// ```
/// let result = add(2, 3);
/// assert_eq!(result, 5);
/// ```
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn main() {
    let sum = add(10, 20);
    println!("10 + 20 = {}", sum);
}
```

### 内部文档注释（//!）
```rust
//! # 数学工具库
//! 
//! 这个模块提供了基本的数学运算功能
//! 
//! ## 功能特性
//! 
//! - 基本四则运算
//! - 数学常数定义
//! - 实用工具函数

/// 数学常数 π
const PI: f64 = 3.14159265359;

/// 计算圆的面积
/// 
/// # 参数
/// 
/// * `radius` - 圆的半径
/// 
/// # 返回值
/// 
/// 圆的面积
fn circle_area(radius: f64) -> f64 {
    PI * radius * radius
}

fn main() {
    let area = circle_area(5.0);
    println!("半径为 5 的圆的面积: {:.2}", area);
}
```

### 文档注释的 Markdown 支持
```rust
/// # 用户管理系统
/// 
/// 这个结构体用于管理用户信息
/// 
/// ## 字段说明
/// 
/// | 字段 | 类型 | 说明 |
/// |------|------|------|
/// | name | String | 用户姓名 |
/// | age | u32 | 用户年龄 |
/// | email | String | 电子邮箱 |
/// 
/// ## 使用示例
/// 
/// ```rust
/// let user = User {
///     name: String::from("张三"),
///     age: 25,
///     email: String::from("zhangsan@example.com"),
/// };
/// 
/// println!("用户: {}", user.name);
/// ```
/// 
/// > **注意**: 邮箱格式需要符合标准格式
struct User {
    name: String,
    age: u32,
    email: String,
}

fn main() {
    let user = User {
        name: String::from("李四"),
        age: 30,
        email: String::from("lisi@example.com"),
    };
    
    println!("用户姓名: {}", user.name);
}
```

## 条件编译注释

### 使用属性进行条件编译
```rust
fn main() {
    // 只在调试模式下执行
    #[cfg(debug_assertions)]
    println!("这是调试信息");
    
    // 只在发布模式下执行
    #[cfg(not(debug_assertions))]
    println!("这是发布版本");
    
    // 根据操作系统条件编译
    #[cfg(target_os = "windows")]
    println!("运行在 Windows 系统");
    
    #[cfg(target_os = "linux")]
    println!("运行在 Linux 系统");
    
    #[cfg(target_os = "macos")]
    println!("运行在 macOS 系统");
}
```

## 注释风格指南

### 好的注释示例
```rust
/// 银行账户结构体
struct BankAccount {
    /// 账户余额（单位：分）
    balance: i64,
    /// 账户持有人姓名
    owner: String,
}

impl BankAccount {
    /// 创建新的银行账户
    /// 
    /// # 参数
    /// 
    /// * `owner` - 账户持有人姓名
    /// * `initial_balance` - 初始余额（单位：元）
    fn new(owner: String, initial_balance: f64) -> Self {
        Self {
            // 将元转换为分，避免浮点数精度问题
            balance: (initial_balance * 100.0) as i64,
            owner,
        }
    }
    
    /// 存款操作
    /// 
    /// # 参数
    /// 
    /// * `amount` - 存款金额（单位：元）
    /// 
    /// # 返回值
    /// 
    /// 操作成功返回 true，否则返回 false
    fn deposit(&mut self, amount: f64) -> bool {
        if amount <= 0.0 {
            return false; // 存款金额必须大于0
        }
        
        // 转换为分并添加到余额
        self.balance += (amount * 100.0) as i64;
        true
    }
    
    /// 获取账户余额
    /// 
    /// # 返回值
    /// 
    /// 账户余额（单位：元）
    fn get_balance(&self) -> f64 {
        // 将分转换回元
        self.balance as f64 / 100.0
    }
}

fn main() {
    // 创建张三的账户，初始余额1000元
    let mut account = BankAccount::new(
        String::from("张三"), 
        1000.0
    );
    
    // 存入500元
    if account.deposit(500.0) {
        println!("存款成功");
    }
    
    // 显示当前余额
    println!("当前余额: {:.2} 元", account.get_balance());
}
```

### 避免的注释风格
```rust
fn main() {
    // 不好的注释：重复代码内容
    let x = 5; // 设置 x 为 5
    
    // 不好的注释：显而易见的内容
    x + 1; // 给 x 加 1
    
    // 不好的注释：过时的信息
    let y = 10; // TODO: 这里需要改成动态值（但代码已经是动态的了）
    
    // 好的注释：解释为什么这样做
    let buffer_size = 8192; // 8KB 缓冲区，平衡内存使用和性能
    
    // 好的注释：解释复杂的业务逻辑
    let tax_rate = if income > 50000.0 {
        0.25 // 高收入税率 25%
    } else {
        0.15 // 普通税率 15%
    };
}
```

## 注释的实用技巧

### TODO 和 FIXME 标记
```rust
fn main() {
    // TODO: 添加用户输入验证
    let user_input = "some input";
    
    // FIXME: 这里有潜在的除零错误
    let result = 10 / 0;
    
    // NOTE: 这个算法的时间复杂度是 O(n²)
    let numbers = vec![1, 2, 3, 4, 5];
    
    // HACK: 临时解决方案，需要重构
    let temp_fix = "temporary solution";
    
    println!("程序运行中...");
}
```

### 分段注释
```rust
fn process_data() {
    // ========================================
    // 第一阶段：数据预处理
    // ========================================
    
    let raw_data = vec![1, 2, 3, 4, 5];
    println!("原始数据: {:?}", raw_data);
    
    // ========================================
    // 第二阶段：数据转换
    // ========================================
    
    let processed_data: Vec<i32> = raw_data
        .iter()
        .map(|x| x * 2)
        .collect();
    
    // ========================================
    // 第三阶段：结果输出
    // ========================================
    
    println!("处理后数据: {:?}", processed_data);
}

fn main() {
    process_data();
}
```

### 版本和作者信息
```rust
//! # 数据处理工具
//! 
//! 版本: 1.0.0
//! 作者: 张三 <zhangsan@example.com>
//! 创建日期: 2024-01-15
//! 最后修改: 2024-03-20
//! 
//! ## 更新日志
//! 
//! - v1.0.0: 初始版本
//! - v0.9.0: 添加错误处理
//! - v0.8.0: 性能优化

/// 数据处理的主要函数
/// 
/// 版本: 1.0.0
/// 最后修改: 2024-03-20
fn process() {
    println!("数据处理中...");
}

fn main() {
    process();
}
```

## 生成文档

### 使用 cargo doc 命令
```bash
# 生成项目文档
cargo doc

# 生成文档并在浏览器中打开
cargo doc --open

# 包含私有项的文档
cargo doc --document-private-items
```

### 文档测试
```rust
/// 计算阶乘
/// 
/// # 示例
/// 
/// ```
/// // 这些代码会在 cargo test 时运行
/// assert_eq!(factorial(0), 1);
/// assert_eq!(factorial(1), 1);
/// assert_eq!(factorial(5), 120);
/// ```
fn factorial(n: u32) -> u32 {
    match n {
        0 | 1 => 1,
        _ => n * factorial(n - 1),
    }
}

fn main() {
    println!("5! = {}", factorial(5));
}
```

## 实践练习

```rust
//! 学生成绩管理系统
//! 
//! 这个程序演示了如何使用注释来提高代码可读性

/// 学生信息结构体
struct Student {
    /// 学生姓名
    name: String,
    /// 学生年龄
    age: u8,
    /// 各科成绩
    grades: Vec<f64>,
}

impl Student {
    /// 创建新学生
    /// 
    /// # 参数
    /// 
    /// * `name` - 学生姓名
    /// * `age` - 学生年龄
    /// 
    /// # 示例
    /// 
    /// ```
    /// let student = Student::new("张三".to_string(), 18);
    /// ```
    fn new(name: String, age: u8) -> Self {
        Self {
            name,
            age,
            grades: Vec::new(), // 初始化空的成绩列表
        }
    }
    
    /// 添加成绩
    /// 
    /// # 参数
    /// 
    /// * `grade` - 成绩分数 (0.0-100.0)
    fn add_grade(&mut self, grade: f64) {
        // 验证成绩范围
        if grade >= 0.0 && grade <= 100.0 {
            self.grades.push(grade);
        }
    }
    
    /// 计算平均分
    /// 
    /// # 返回值
    /// 
    /// 平均分，如果没有成绩则返回 0.0
    fn average_grade(&self) -> f64 {
        if self.grades.is_empty() {
            return 0.0; // 没有成绩时返回0
        }
        
        // 计算总分
        let total: f64 = self.grades.iter().sum();
        
        // 返回平均分
        total / self.grades.len() as f64
    }
}

fn main() {
    // 创建学生实例
    let mut student = Student::new("李明".to_string(), 17);
    
    // 添加各科成绩
    student.add_grade(85.5); // 数学
    student.add_grade(92.0); // 语文
    student.add_grade(78.5); // 英语
    student.add_grade(88.0); // 物理
    
    // 计算并显示平均分
    let avg = student.average_grade();
    
    /*
     * 输出学生信息和成绩统计
     * 格式化输出，保留两位小数
     */
    println!("学生姓名: {}", student.name);
    println!("学生年龄: {}", student.age);
    println!("各科成绩: {:?}", student.grades);
    println!("平均分: {:.2}", avg);
    
    // TODO: 添加成绩等级判定功能
    // FIXME: 需要添加成绩输入验证
}
```

## 注释最佳实践总结

### 什么时候写注释
✅ **应该写注释的情况：**
- 解释复杂的业务逻辑
- 说明算法的工作原理
- 记录重要的设计决策
- 标记临时解决方案
- 提供使用示例
- 解释非显而易见的代码

❌ **不应该写注释的情况：**
- 重复代码的内容
- 解释显而易见的操作
- 过时或错误的信息
- 无意义的占位符

### 注释风格建议
1. **保持简洁明了** - 用最少的文字表达最多的信息
2. **及时更新** - 代码改变时同步更新注释
3. **使用统一格式** - 团队内保持一致的注释风格
4. **避免冗余** - 不要为了注释而注释

## 下一节预告

下一节我们将学习 **Rust 函数** - 深入了解函数定义、参数、返回值和高级特性！

---
*记住：好的注释是写给未来的自己和团队成员的礼物！*