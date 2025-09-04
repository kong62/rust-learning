# Rust 教程 22：宏编程

## 宏编程概述

宏是 Rust 中的元编程工具，允许在编译时生成代码。与函数不同，宏在编译时展开，可以接受不同数量和类型的参数，并生成任意的 Rust 代码。

### 宏的优势

- **编译时代码生成** - 在编译时展开，零运行时开销
- **灵活的参数** - 可以接受表达式、语句、类型等
- **代码复用** - 减少重复代码，提高开发效率
- **DSL 支持** - 创建领域特定语言

### 宏的类型

1. **声明式宏** (`macro_rules!`) - 基于模式匹配的宏
2. **过程宏** - 更强大的宏，包括：
   - 派生宏 (Derive macros)
   - 属性宏 (Attribute macros)  
   - 函数式宏 (Function-like macros)

## 声明式宏 (macro_rules!)

### 基础语法

```rust
// 最简单的宏
macro_rules! say_hello {
    () => {
        println!("Hello from macro!");
    };
}

// 带参数的宏
macro_rules! create_function {
    ($func_name:ident) => {
        fn $func_name() {
            println!("你调用了函数: {}", stringify!($func_name));
        }
    };
}

// 使用宏
fn basic_macro_demo() {
    println!("=== 基础宏演示 ===");
    
    // 调用简单宏
    say_hello!();
    
    // 生成函数
    create_function!(foo);
    create_function!(bar);
    
    foo();
    bar();
}

fn main() {
    basic_macro_demo();
}
```

### 模式匹配和参数类型

```rust
// 不同参数类型的宏
macro_rules! print_type {
    // 表达式
    ($e:expr) => {
        println!("表达式: {} = {}", stringify!($e), $e);
    };
    
    // 标识符
    ($i:ident) => {
        println!("标识符: {}", stringify!($i));
    };
    
    // 类型
    ($t:ty) => {
        println!("类型: {}", stringify!($t));
    };
    
    // 语句
    ($s:stmt) => {
        $s
        println!("执行了语句: {}", stringify!($s));
    };
}

// 可变参数宏
macro_rules! print_all {
    // 单个参数
    ($x:expr) => {
        println!("{}", $x);
    };
    
    // 多个参数，递归处理
    ($x:expr, $($y:expr),+) => {
        println!("{}", $x);
        print_all!($($y),+);
    };
}

// 重复模式
macro_rules! vec_of_strings {
    ($($x:expr),*) => {
        {
            let mut temp_vec = Vec::new();
            $(
                temp_vec.push($x.to_string());
            )*
            temp_vec
        }
    };
}

fn pattern_matching_demo() {
    println!("\n=== 模式匹配演示 ===");
    
    // 不同类型的参数
    print_type!(42);
    print_type!(my_variable);
    print_type!(String);
    print_type!(let x = 10);
    
    // 可变参数
    println!("\n可变参数:");
    print_all!(1);
    print_all!(1, 2, 3, 4, 5);
    
    // 重复模式
    let strings = vec_of_strings!("hello", "world", "rust");
    println!("字符串向量: {:?}", strings);
}
```

### 高级宏模式

```rust
// 条件编译宏
macro_rules! debug_print {
    ($($arg:tt)*) => {
        #[cfg(debug_assertions)]
        {
            println!("[DEBUG] {}", format!($($arg)*));
        }
    };
}

// 创建结构体的宏
macro_rules! create_struct {
    ($name:ident { $($field:ident: $type:ty),* }) => {
        #[derive(Debug, Clone)]
        struct $name {
            $(
                $field: $type,
            )*
        }
        
        impl $name {
            fn new($($field: $type),*) -> Self {
                $name {
                    $(
                        $field,
                    )*
                }
            }
        }
    };
}

// 实现 trait 的宏
macro_rules! impl_display {
    ($type:ty, $format:expr) => {
        impl std::fmt::Display for $type {
            fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
                write!(f, $format, self)
            }
        }
    };
}

// 创建枚举和匹配的宏
macro_rules! create_enum_with_match {
    ($enum_name:ident { $($variant:ident),* }) => {
        #[derive(Debug, Clone, PartialEq)]
        enum $enum_name {
            $(
                $variant,
            )*
        }
        
        impl $enum_name {
            fn as_str(&self) -> &'static str {
                match self {
                    $(
                        $enum_name::$variant => stringify!($variant),
                    )*
                }
            }
            
            fn all_variants() -> Vec<$enum_name> {
                vec![
                    $(
                        $enum_name::$variant,
                    )*
                ]
            }
        }
    };
}

fn advanced_macro_demo() {
    println!("\n=== 高级宏演示 ===");
    
    // 调试打印
    debug_print!("这是调试信息: {}", 42);
    
    // 创建结构体
    create_struct!(Person {
        name: String,
        age: u32,
        email: String
    });
    
    let person = Person::new(
        "Alice".to_string(),
        30,
        "alice@example.com".to_string()
    );
    println!("创建的结构体: {:?}", person);
    
    // 实现 Display trait
    impl_display!(Person, "Person(name: {}, age: {}, email: {})", 
                 self.name, self.age, self.email);
    println!("Display 实现: {}", person);
    
    // 创建枚举
    create_enum_with_match!(Color {
        Red,
        Green,
        Blue,
        Yellow
    });
    
    let color = Color::Red;
    println!("颜色: {} -> {}", color.as_str(), format!("{:?}", color));
    
    let all_colors = Color::all_variants();
    println!("所有颜色: {:?}", all_colors);
}
```

### 实用宏示例

```rust
// HashMap 创建宏
macro_rules! hashmap {
    ($($key:expr => $value:expr),* $(,)?) => {
        {
            let mut map = std::collections::HashMap::new();
            $(
                map.insert($key, $value);
            )*
            map
        }
    };
}

// 计时宏
macro_rules! time_it {
    ($name:expr, $code:block) => {
        {
            let start = std::time::Instant::now();
            let result = $code;
            let elapsed = start.elapsed();
            println!("{} 耗时: {:?}", $name, elapsed);
            result
        }
    };
}

// 错误处理宏
macro_rules! try_or_return {
    ($expr:expr, $error_msg:expr) => {
        match $expr {
            Ok(val) => val,
            Err(err) => {
                eprintln!("{}: {:?}", $error_msg, err);
                return;
            }
        }
    };
}

// 配置宏
macro_rules! config {
    ($($key:ident: $value:expr),* $(,)?) => {
        {
            #[derive(Debug)]
            struct Config {
                $(
                    $key: String,
                )*
            }
            
            Config {
                $(
                    $key: $value.to_string(),
                )*
            }
        }
    };
}

// 测试宏
macro_rules! assert_approx_eq {
    ($left:expr, $right:expr, $epsilon:expr) => {
        {
            let diff = ($left - $right).abs();
            if diff > $epsilon {
                panic!("断言失败: {} 和 {} 的差值 {} 超过了容差 {}", 
                       $left, $right, diff, $epsilon);
            }
        }
    };
}

fn practical_macro_demo() {
    println!("\n=== 实用宏演示 ===");
    
    // HashMap 创建
    let map = hashmap! {
        "name" => "Rust",
        "version" => "1.70",
        "type" => "systems programming"
    };
    println!("创建的 HashMap: {:?}", map);
    
    // 计时
    let result = time_it!("计算斐波那契", {
        fn fibonacci(n: u32) -> u64 {
            match n {
                0 => 0,
                1 => 1,
                _ => fibonacci(n - 1) + fibonacci(n - 2),
            }
        }
        fibonacci(30)
    });
    println!("斐波那契结果: {}", result);
    
    // 错误处理
    fn parse_number(s: &str) {
        let num = try_or_return!(s.parse::<i32>(), "解析数字失败");
        println!("解析成功: {}", num);
    }
    
    parse_number("42");
    parse_number("invalid");
    
    // 配置
    let app_config = config! {
        database_url: "postgresql://localhost/mydb",
        redis_url: "redis://localhost:6379",
        log_level: "info",
    };
    println!("应用配置: {:?}", app_config);
    
    // 近似相等断言
    assert_approx_eq!(3.14159, 3.14160, 0.001);
    println!("近似相等断言通过");
}
```

## 过程宏基础

### 过程宏项目设置

```toml
# Cargo.toml
[lib]
proc-macro = true

[dependencies]
proc-macro2 = "1.0"
quote = "1.0"
syn = { version = "2.0", features = ["full"] }
```

### 派生宏 (Derive Macros)

```rust
// 在 lib.rs 中
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, DeriveInput, Data, Fields};

// 自定义 Debug 派生宏
#[proc_macro_derive(CustomDebug)]
pub fn custom_debug_derive(input: TokenStream) -> TokenStream {
    let input = parse_macro_input!(input as DeriveInput);
    let name = &input.ident;
    
    let debug_impl = match &input.data {
        Data::Struct(data_struct) => {
            match &data_struct.fields {
                Fields::Named(fields) => {
                    let field_debug = fields.named.iter().map(|field| {
                        let field_name = &field.ident;
                        let field_name_str = field_name.as_ref().unwrap().to_string();
                        quote! {
                            .field(#field_name_str, &self.#field_name)
                        }
                    });
                    
                    quote! {
                        impl std::fmt::Debug for #name {
                            fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
                                f.debug_struct(stringify!(#name))
                                    #(#field_debug)*
                                    .finish()
                            }
                        }
                    }
                }
                _ => {
                    quote! {
                        impl std::fmt::Debug for #name {
                            fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
                                write!(f, "{}", stringify!(#name))
                            }
                        }
                    }
                }
            }
        }
        _ => panic!("CustomDebug 只支持结构体"),
    };
    
    TokenStream::from(debug_impl)
}

// Builder 模式派生宏
#[proc_macro_derive(Builder)]
pub fn builder_derive(input: TokenStream) -> TokenStream {
    let input = parse_macro_input!(input as DeriveInput);
    let name = &input.ident;
    let builder_name = syn::Ident::new(&format!("{}Builder", name), name.span());
    
    let fields = match &input.data {
        Data::Struct(data_struct) => {
            match &data_struct.fields {
                Fields::Named(fields) => &fields.named,
                _ => panic!("Builder 只支持命名字段的结构体"),
            }
        }
        _ => panic!("Builder 只支持结构体"),
    };
    
    // 生成 builder 字段
    let builder_fields = fields.iter().map(|field| {
        let field_name = &field.ident;
        let field_type = &field.ty;
        quote! {
            #field_name: Option<#field_type>
        }
    });
    
    // 生成 setter 方法
    let setter_methods = fields.iter().map(|field| {
        let field_name = &field.ident;
        let field_type = &field.ty;
        quote! {
            pub fn #field_name(mut self, #field_name: #field_type) -> Self {
                self.#field_name = Some(#field_name);
                self
            }
        }
    });
    
    // 生成 build 方法
    let build_fields = fields.iter().map(|field| {
        let field_name = &field.ident;
        quote! {
            #field_name: self.#field_name.ok_or_else(|| {
                format!("字段 '{}' 未设置", stringify!(#field_name))
            })?
        }
    });
    
    let expanded = quote! {
        pub struct #builder_name {
            #(#builder_fields,)*
        }
        
        impl #builder_name {
            pub fn new() -> Self {
                Self {
                    #(#field_name: None,)*
                }
            }
            
            #(#setter_methods)*
            
            pub fn build(self) -> Result<#name, String> {
                Ok(#name {
                    #(#build_fields,)*
                })
            }
        }
        
        impl #name {
            pub fn builder() -> #builder_name {
                #builder_name::new()
            }
        }
    };
    
    TokenStream::from(expanded)
}
```

### 属性宏 (Attribute Macros)

```rust
// 计时属性宏
#[proc_macro_attribute]
pub fn timed(args: TokenStream, input: TokenStream) -> TokenStream {
    let input_fn = parse_macro_input!(input as syn::ItemFn);
    let fn_name = &input_fn.sig.ident;
    let fn_name_str = fn_name.to_string();
    
    // 解析参数（可选的标签）
    let label = if args.is_empty() {
        fn_name_str.clone()
    } else {
        args.to_string().trim_matches('"').to_string()
    };
    
    let fn_block = &input_fn.block;
    let fn_sig = &input_fn.sig;
    let fn_vis = &input_fn.vis;
    let fn_attrs = &input_fn.attrs;
    
    let expanded = quote! {
        #(#fn_attrs)*
        #fn_vis #fn_sig {
            let _start = std::time::Instant::now();
            let result = (|| #fn_block)();
            let _elapsed = _start.elapsed();
            println!("[TIMED] {} 耗时: {:?}", #label, _elapsed);
            result
        }
    };
    
    TokenStream::from(expanded)
}

// 缓存属性宏
#[proc_macro_attribute]
pub fn cached(_args: TokenStream, input: TokenStream) -> TokenStream {
    let input_fn = parse_macro_input!(input as syn::ItemFn);
    let fn_name = &input_fn.sig.ident;
    let fn_sig = &input_fn.sig;
    let fn_vis = &input_fn.vis;
    let fn_attrs = &input_fn.attrs;
    let fn_block = &input_fn.block;
    
    // 简化版本，实际实现需要更复杂的缓存逻辑
    let expanded = quote! {
        #(#fn_attrs)*
        #fn_vis #fn_sig {
            use std::collections::HashMap;
            use std::sync::Mutex;
            
            lazy_static::lazy_static! {
                static ref CACHE: Mutex<HashMap<String, String>> = Mutex::new(HashMap::new());
            }
            
            let cache_key = format!("{:?}", (#fn_name, /* 参数 */));
            
            {
                let cache = CACHE.lock().unwrap();
                if let Some(cached_result) = cache.get(&cache_key) {
                    println!("[CACHE] 缓存命中: {}", stringify!(#fn_name));
                    // 这里需要反序列化，简化处理
                }
            }
            
            let result = (|| #fn_block)();
            
            {
                let mut cache = CACHE.lock().unwrap();
                cache.insert(cache_key, format!("{:?}", result));
                println!("[CACHE] 缓存存储: {}", stringify!(#fn_name));
            }
            
            result
        }
    };
    
    TokenStream::from(expanded)
}

// 验证属性宏
#[proc_macro_attribute]
pub fn validate(args: TokenStream, input: TokenStream) -> TokenStream {
    let input_fn = parse_macro_input!(input as syn::ItemFn);
    let validation_rules = args.to_string();
    
    let fn_name = &input_fn.sig.ident;
    let fn_sig = &input_fn.sig;
    let fn_vis = &input_fn.vis;
    let fn_attrs = &input_fn.attrs;
    let fn_block = &input_fn.block;
    
    let expanded = quote! {
        #(#fn_attrs)*
        #fn_vis #fn_sig {
            println!("[VALIDATE] 验证规则: {}", #validation_rules);
            
            // 这里可以添加参数验证逻辑
            // 例如：检查参数范围、类型等
            
            let result = (|| #fn_block)();
            
            println!("[VALIDATE] 函数 {} 执行完成", stringify!(#fn_name));
            result
        }
    };
    
    TokenStream::from(expanded)
}
```

### 函数式宏 (Function-like Macros)

```rust
// SQL 查询宏
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
    let sql_query = input.to_string();
    
    // 简单的 SQL 解析和验证
    let cleaned_query = sql_query.trim_matches('"');
    
    let expanded = quote! {
        {
            println!("[SQL] 执行查询: {}", #cleaned_query);
            
            // 这里可以添加 SQL 验证逻辑
            if !#cleaned_query.to_uppercase().starts_with("SELECT") &&
               !#cleaned_query.to_uppercase().starts_with("INSERT") &&
               !#cleaned_query.to_uppercase().starts_with("UPDATE") &&
               !#cleaned_query.to_uppercase().starts_with("DELETE") {
                panic!("不支持的 SQL 语句");
            }
            
            #cleaned_query
        }
    };
    
    TokenStream::from(expanded)
}

// JSON 构建宏
#[proc_macro]
pub fn json(input: TokenStream) -> TokenStream {
    // 这里应该解析类似 JSON 的语法
    let json_content = input.to_string();
    
    let expanded = quote! {
        {
            use serde_json::json;
            println!("[JSON] 构建 JSON: {}", #json_content);
            
            // 实际实现需要解析输入并生成相应的 serde_json 调用
            serde_json::Value::String(#json_content.to_string())
        }
    };
    
    TokenStream::from(expanded)
}

// HTML 模板宏
#[proc_macro]
pub fn html(input: TokenStream) -> TokenStream {
    let html_content = input.to_string().trim_matches('"').to_string();
    
    let expanded = quote! {
        {
            println!("[HTML] 生成模板");
            
            // 简单的 HTML 验证
            if !#html_content.starts_with('<') || !#html_content.ends_with('>') {
                println!("警告: HTML 格式可能不正确");
            }
            
            format!("{}", #html_content)
        }
    };
    
    TokenStream::from(expanded)
}
```

## 宏的使用示例

### 使用派生宏

```rust
// 使用自定义派生宏
#[derive(CustomDebug, Builder)]
struct User {
    name: String,
    age: u32,
    email: String,
}

fn derive_macro_usage() {
    println!("=== 派生宏使用演示 ===");
    
    // 使用 Builder 模式
    let user = User::builder()
        .name("Alice".to_string())
        .age(30)
        .email("alice@example.com".to_string())
        .build()
        .expect("构建用户失败");
    
    // 使用自定义 Debug
    println!("用户信息: {:?}", user);
}
```

### 使用属性宏

```rust
// 使用计时宏
#[timed("斐波那契计算")]
fn fibonacci(n: u32) -> u64 {
    match n {
        0 => 0,
        1 => 1,
        _ => fibonacci(n - 1) + fibonacci(n - 2),
    }
}

// 使用验证宏
#[validate("age > 0 && age < 150")]
fn create_person(name: String, age: u32) -> String {
    format!("创建用户: {}, 年龄: {}", name, age)
}

// 使用缓存宏
#[cached]
fn expensive_calculation(x: i32) -> i32 {
    std::thread::sleep(std::time::Duration::from_millis(100));
    x * x
}

fn attribute_macro_usage() {
    println!("\n=== 属性宏使用演示 ===");
    
    // 计时函数调用
    let result = fibonacci(10);
    println!("斐波那契结果: {}", result);
    
    // 验证函数调用
    let person = create_person("Bob".to_string(), 25);
    println!("{}", person);
    
    // 缓存函数调用
    println!("第一次调用:");
    let result1 = expensive_calculation(5);
    println!("结果: {}", result1);
    
    println!("第二次调用:");
    let result2 = expensive_calculation(5);
    println!("结果: {}", result2);
}
```

### 使用函数式宏

```rust
fn function_like_macro_usage() {
    println!("\n=== 函数式宏使用演示 ===");
    
    // SQL 宏
    let query = sql!("SELECT * FROM users WHERE age > 18");
    println!("生成的查询: {}", query);
    
    // JSON 宏
    let json_data = json!({"name": "Alice", "age": 30});
    println!("生成的 JSON: {}", json_data);
    
    // HTML 宏
    let html_content = html!("<div><h1>Hello, World!</h1></div>");
    println!("生成的 HTML: {}", html_content);
}
```

## 宏的高级技巧

### 宏的递归和嵌套

```rust
// 递归宏：计算表达式
macro_rules! calculate {
    // 基础情况：单个数字
    ($num:expr) => {
        $num
    };
    
    // 加法
    ($left:expr + $($right:tt)*) => {
        $left + calculate!($($right)*)
    };
    
    // 乘法
    ($left:expr * $($right:tt)*) => {
        $left * calculate!($($right)*)
    };
}

// 嵌套宏：创建复杂数据结构
macro_rules! nested_struct {
    (
        struct $name:ident {
            $(
                $field:ident: $field_type:ty = $default:expr
            ),* $(,)?
        }
    ) => {
        #[derive(Debug)]
        struct $name {
            $(
                $field: $field_type,
            )*
        }
        
        impl Default for $name {
            fn default() -> Self {
                Self {
                    $(
                        $field: $default,
                    )*
                }
            }
        }
        
        impl $name {
            $(
                paste::paste! {
                    pub fn [<set_ $field>](mut self, value: $field_type) -> Self {
                        self.$field = value;
                        self
                    }
                    
                    pub fn [<get_ $field>](&self) -> &$field_type {
                        &self.$field
                    }
                }
            )*
        }
    };
}

fn advanced_macro_techniques() {
    println!("\n=== 高级宏技巧演示 ===");
    
    // 递归计算
    let result = calculate!(10 + 5 * 3);
    println!("计算结果: {}", result);
    
    // 嵌套结构体（需要 paste crate）
    // nested_struct! {
    //     struct Config {
    //         host: String = "localhost".to_string(),
    //         port: u16 = 8080,
    //         debug: bool = false,
    //     }
    // }
    
    // let config = Config::default()
    //     .set_host("0.0.0.0".to_string())
    //     .set_port(3000);
    // println!("配置: {:?}", config);
}
```

### 宏的调试技巧

```rust
// 调试宏：显示宏展开
macro_rules! debug_macro {
    ($($tt:tt)*) => {
        {
            println!("宏输入: {}", stringify!($($tt)*));
            let result = { $($tt)* };
            println!("宏结果: {:?}", result);
            result
        }
    };
}

// 条件编译宏
macro_rules! feature_gate {
    ($feature:literal, $code:block) => {
        #[cfg(feature = $feature)]
        {
            println!("功能 '{}' 已启用", $feature);
            $code
        }
        
        #[cfg(not(feature = $feature))]
        {
            println!("功能 '{}' 未启用", $feature);
        }
    };
}

// 版本检查宏
macro_rules! min_rust_version {
    ($major:literal, $minor:literal) => {
        const _: () = {
            #[cfg(not(rust_version_at_least($major, $minor)))]
            compile_error!(concat!(
                "此代码需要 Rust ",
                stringify!($major),
                ".",
                stringify!($minor),
                " 或更高版本"
            ));
        };
    };
}

fn macro_debugging_demo() {
    println!("\n=== 宏调试演示 ===");
    
    // 调试宏使用
    let value = debug_macro! {
        let x = 10;
        let y = 20;
        x + y
    };
    println!("最终值: {}", value);
    
    // 功能门控
    feature_gate!("advanced_features", {
        println!("执行高级功能代码");
    });
    
    // 版本检查（示例）
    // min_rust_version!(1, 70);
}
```

## 实际应用案例

### 配置管理宏

```rust
// 配置管理系统
macro_rules! config_struct {
    (
        $(#[$meta:meta])*
        $vis:vis struct $name:ident {
            $(
                $(#[$field_meta:meta])*
                $field:ident: $field_type:ty $(= $default:expr)?,
            )*
        }
    ) => {
        $(#[$meta])*
        #[derive(Debug, Clone)]
        $vis struct $name {
            $(
                $(#[$field_meta])*
                pub $field: $field_type,
            )*
        }
        
        impl $name {
            pub fn from_env() -> Result<Self, String> {
                Ok(Self {
                    $(
                        $field: Self::parse_env_var(
                            &format!("{}_{}", 
                                stringify!($name).to_uppercase(),
                                stringify!($field).to_uppercase()
                            )
                        ).unwrap_or_else(|| {
                            $(return Ok($default);)?
                            panic!("环境变量未设置且无默认值: {}", stringify!($field))
                        }),
                    )*
                })
            }
            
            fn parse_env_var<T: std::str::FromStr>(key: &str) -> Option<T> {
                std::env::var(key).ok()?.parse().ok()
            }
        }
        
        impl Default for $name {
            fn default() -> Self {
                Self {
                    $(
                        $field: {
                            $(let _default: $field_type = $default; _default)?
                            #[allow(unreachable_code)]
                            panic!("字段 {} 没有默认值", stringify!($field))
                        },
                    )*
                }
            }
        }
    };
}

// 使用配置宏
config_struct! {
    /// 应用程序配置
    pub struct AppConfig {
        /// 服务器主机地址
        host: String = "localhost".to_string(),
        /// 服务器端口
        port: u16 = 8080,
        /// 数据库 URL
        database_url: String,
        /// 调试模式
        debug: bool = false,
        /// 最大连接数
        max_connections: usize = 100,
    }
}

fn config_macro_demo() {
    println!("\n=== 配置管理宏演示 ===");
    
    // 使用默认配置
    let default_config = AppConfig {
        database_url: "postgresql://localhost/mydb".to_string(),
        ..Default::default()
    };
    
    println!("默认配置: {:#?}", default_config);
    
    // 从环境变量加载（模拟）
    std::env::set_var("APPCONFIG_HOST", "0.0.0.0");
    std::env::set_var("APPCONFIG_PORT", "3000");
    std::env::set_var("APPCONFIG_DATABASE_URL", "postgresql://prod/mydb");
    
    // let env_config = AppConfig::from_env().unwrap_or(default_config);
    // println!("环境配置: {:#?}", env_config);
}
```

### API 路由宏

```rust
// REST API 路由宏
macro_rules! api_routes {
    (
        $(
            $method:ident $path:literal => $handler:ident
        ),* $(,)?
    ) => {
        pub fn setup_routes() -> Vec<Route> {
            vec![
                $(
                    Route {
                        method: Method::$method,
                        path: $path.to_string(),
                        handler: Box::new($handler),
                    },
                )*
            ]
        }
        
        pub fn print_routes() {
            println!("API 路由:");
            $(
                println!("  {} {} -> {}", 
                    stringify!($method), 
                    $path, 
                    stringify!($handler)
                );
            )*
        }
    };
}

// 路由结构定义
#[derive(Debug)]
pub struct Route {
    pub method: Method,
    pub path: String,
    pub handler: Box<dyn Fn() -> String>,
}

#[derive(Debug)]
pub enum Method {
    GET,
    POST,
    PUT,
    DELETE,
}

// 处理函数
fn get_users() -> String {
    "获取用户列表".to_string()
}

fn create_user() -> String {
    "创建新用户".to_string()
}

fn update_user() -> String {
    "更新用户信息".to_string()
}

fn delete_user() -> String {
    "删除用户".to_string()
}

// 使用路由宏
api_routes! {
    GET "/api/users" => get_users,
    POST "/api/users" => create_user,
    PUT "/api/users/:id" => update_user,
    DELETE "/api/users/:id" => delete_user,
}

fn api_macro_demo() {
    println!("\n=== API 路由宏演示 ===");
    
    print_routes();
    
    let routes = setup_routes();
    println!("\n路由数量: {}", routes.len());
    
    // 模拟路由调用
    for route in &routes {
        let response = (route.handler)();
        println!("{:?} {} -> {}", route.method, route.path, response);
    }
}
```

### 测试宏

```rust
// 测试套件宏
macro_rules! test_suite {
    (
        $suite_name:ident {
            $(
                $test_name:ident: $test_body:block
            ),* $(,)?
        }
    ) => {
        mod $suite_name {
            use super::*;
            
            pub fn run_all_tests() {
                println!("运行测试套件: {}", stringify!($suite_name));
                let mut passed = 0;
                let mut failed = 0;
                
                $(
                    print!("  测试 {}: ", stringify!($test_name));
                    match std::panic::catch_unwind(|| $test_body) {
                        Ok(_) => {
                            println!("✓ 通过");
                            passed += 1;
                        }
                        Err(_) => {
                            println!("✗ 失败");
                            failed += 1;
                        }
                    }
                )*
                
                println!("测试结果: {} 通过, {} 失败", passed, failed);
            }
            
            $(
                #[allow(dead_code)]
                pub fn $test_name() {
                    $test_body
                }
            )*
        }
    };
}

// 断言宏
macro_rules! assert_eq_custom {
    ($left:expr, $right:expr) => {
        {
            let left_val = $left;
            let right_val = $right;
            if left_val != right_val {
                panic!("断言失败: {} != {}\n  左值: {:?}\n  右值: {:?}", 
                       stringify!($left), stringify!($right), left_val, right_val);
            }
        }
    };
}

// 使用测试宏
test_suite! {
    math_tests {
        test_addition: {
            assert_eq_custom!(2 + 2, 4);
            assert_eq_custom!(10 + 5, 15);
        },
        
        test_multiplication: {
            assert_eq_custom!(3 * 4, 12);
            assert_eq_custom!(7 * 8, 56);
        },
        
        test_division: {
            assert_eq_custom!(10 / 2, 5);
            assert_eq_custom!(15 / 3, 5);
        },
        
        test_failure_example: {
            // 这个测试会失败
            assert_eq_custom!(2 + 2, 5);
        },
    }
}

fn test_macro_demo() {
    println!("\n=== 测试宏演示 ===");
    
    math_tests::run_all_tests();
}
```

## 性能和最佳实践

### 宏性能优化

```rust
// 编译时计算宏
macro_rules! const_fibonacci {
    (0) => { 0 };
    (1) => { 1 };
    ($n:expr) => {
        {
            const fn fib(n: usize) -> usize {
                match n {
                    0 => 0,
                    1 => 1,
                    _ => fib(n - 1) + fib(n - 2),
                }
            }
            fib($n)
        }
    };
}

// 零成本抽象宏
macro_rules! for_each {
    ($item:ident in $iter:expr => $body:block) => {
        {
            let mut iter = $iter.into_iter();
            while let Some($item) = iter.next() {
                $body
            }
        }
    };
}

// 内联优化宏
macro_rules! fast_max {
    ($a:expr, $b:expr) => {
        {
            let a_val = $a;
            let b_val = $b;
            if a_val > b_val { a_val } else { b_val }
        }
    };
}

fn performance_demo() {
    println!("\n=== 性能优化演示 ===");
    
    // 编译时计算
    const FIB_10: usize = const_fibonacci!(10);
    println!("编译时斐波那契(10): {}", FIB_10);
    
    // 零成本迭代
    let numbers = vec![1, 2, 3, 4, 5];
    for_each!(num in numbers => {
        println!("处理数字: {}", num);
    });
    
    // 内联优化
    let max_val = fast_max!(42, 37);
    println!("最大值: {}", max_val);
}
```

### 宏的最佳实践

```rust
// 1. 使用 tt (token tree) 处理复杂输入
macro_rules! flexible_macro {
    ($($tt:tt)*) => {
        {
            println!("处理 token tree: {}", stringify!($($tt)*));
            // 可以处理任意复杂的输入
        }
    };
}

// 2. 提供清晰的错误信息
macro_rules! validate_input {
    (number: $n:expr) => {
        {
            let val = $n;
            if val < 0 {
                compile_error!("数字必须为非负数");
            }
            val
        }
    };
    
    ($invalid:tt) => {
        compile_error!("无效的输入格式，期望: number: <expression>");
    };
}

// 3. 使用 hygiene 避免名称冲突
macro_rules! hygienic_macro {
    ($name:ident) => {
        {
            let temp_var = 42; // 这个变量不会与外部冲突
            println!("{}: {}", stringify!($name), temp_var);
        }
    };
}

// 4. 文档化宏
/// 创建一个简单的计数器结构体
/// 
/// # 示例
/// 
/// ```
/// create_counter!(MyCounter);
/// let mut counter = MyCounter::new();
/// counter.increment();
/// assert_eq!(counter.get(), 1);
/// ```
macro_rules! create_counter {
    ($name:ident) => {
        pub struct $name {
            count: usize,
        }
        
        impl $name {
            pub fn new() -> Self {
                Self { count: 0 }
            }
            
            pub fn increment(&mut self) {
                self.count += 1;
            }
            
            pub fn get(&self) -> usize {
                self.count
            }
        }
    };
}

fn best_practices_demo() {
    println!("\n=== 最佳实践演示 ===");
    
    // 灵活的宏
    flexible_macro!(let x = 10; println!("x = {}", x););
    
    // 输入验证
    let valid_number = validate_input!(number: 42);
    println!("验证的数字: {}", valid_number);
    
    // 卫生宏
    let temp_var = "外部变量";
    hygienic_macro!(test);
    println!("外部变量仍然是: {}", temp_var);
    
    // 文档化的宏
    create_counter!(TestCounter);
    let mut counter = TestCounter::new();
    counter.increment();
    counter.increment();
    println!("计数器值: {}", counter.get());
}
```

## 练习题

### 基础练习

1. **简单宏练习**
   - 创建一个 `max!` 宏，找出多个数字中的最大值
   - 实现一个 `repeat!` 宏，重复执行代码块指定次数
   - 编写一个 `swap!` 宏，交换两个变量的值

2. **模式匹配练习**
   - 实现一个 `match_type!` 宏，根据类型执行不同代码
   - 创建一个 `enum_from_list!` 宏，从列表生成枚举
   - 编写一个 `struct_builder!` 宏，生成建造者模式代码

### 进阶练习

3. **过程宏练习**
   - 实现一个 `#[getter_setter]` 派生宏
   - 创建一个 `#[benchmark]` 属性宏
   - 编写一个 `route!` 函数式宏用于 Web 路由

4. **实用宏练习**
   - 实现一个配置管理宏系统
   - 创建一个简单的 ORM 宏
   - 编写一个测试框架宏

### 高级练习

5. **复杂宏系统**
   - 实现一个状态机宏
   - 创建一个 DSL 解析宏
   - 编写一个代码生成宏系统

## 总结

宏编程是 Rust 的强大特性，通过本教程你应该掌握：

### 核心概念
- 声明式宏的语法和模式匹配
- 过程宏的三种类型和实现
- 宏的展开机制和编译时执行

### 实践技能
- 编写各种类型的宏
- 宏的调试和错误处理
- 性能优化和最佳实践

### 应用场景
- 代码生成和模板
- DSL 创建和解析
- 框架和库的开发

宏让 Rust 具备了强大的元编程能力，是构建高级抽象和框架的重要工具。合理使用宏可以大大提高代码的复用性和表达力！