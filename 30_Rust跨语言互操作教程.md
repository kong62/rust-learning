# Rust 教程 30：跨语言互操作

## 跨语言互操作概述

Rust 具有出色的跨语言互操作能力，可以与多种编程语言无缝集成。这使得我们能够在现有项目中逐步引入 Rust，或者将 Rust 编写的高性能模块集成到其他语言的项目中。

### 互操作核心概念

- **FFI (Foreign Function Interface)** - 外部函数接口
- **C ABI** - C 应用程序二进制接口
- **动态链接库** - 跨语言共享代码
- **WebAssembly** - Web 平台的字节码格式
- **绑定生成** - 自动生成接口代码

### 依赖配置

```toml
# Cargo.toml
[lib]
crate-type = ["cdylib", "rlib"]  # 支持动态链接库

[dependencies]
# Python 绑定
pyo3 = { version = "0.20", features = ["extension-module"] }

# WebAssembly 绑定
wasm-bindgen = "0.2"
js-sys = "0.3"
web-sys = "0.3"

# 序列化支持
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# C 字符串处理
libc = "0.2"

[dependencies.web-sys]
version = "0.3"
features = [
  "console",
  "Document",
  "Element",
  "HtmlElement",
  "Window",
]
```

## C 语言互操作基础

### 导出 Rust 函数给 C

```rust
use std::ffi::{CStr, CString};
use std::os::raw::{c_char, c_int};

// 简单的数学函数
#[no_mangle]
pub extern "C" fn add_numbers(a: c_int, b: c_int) -> c_int {
    a + b
}

#[no_mangle]
pub extern "C" fn multiply(a: c_int, b: c_int) -> c_int {
    a * b
}

// 字符串处理函数
#[no_mangle]
pub extern "C" fn string_length(s: *const c_char) -> c_int {
    if s.is_null() {
        return -1;
    }
    
    unsafe {
        let c_str = CStr::from_ptr(s);
        match c_str.to_str() {
            Ok(str_slice) => str_slice.len() as c_int,
            Err(_) => -1,
        }
    }
}

#[no_mangle]
pub extern "C" fn reverse_string(input: *const c_char) -> *mut c_char {
    if input.is_null() {
        return std::ptr::null_mut();
    }
    
    unsafe {
        let c_str = CStr::from_ptr(input);
        if let Ok(str_slice) = c_str.to_str() {
            let reversed: String = str_slice.chars().rev().collect();
            match CString::new(reversed) {
                Ok(c_string) => c_string.into_raw(),
                Err(_) => std::ptr::null_mut(),
            }
        } else {
            std::ptr::null_mut()
        }
    }
}

// 释放字符串内存
#[no_mangle]
pub extern "C" fn free_string(s: *mut c_char) {
    if !s.is_null() {
        unsafe {
            let _ = CString::from_raw(s);
        }
    }
}

// 数组处理
#[no_mangle]
pub extern "C" fn sum_array(arr: *const c_int, len: c_int) -> c_int {
    if arr.is_null() || len <= 0 {
        return 0;
    }
    
    unsafe {
        let slice = std::slice::from_raw_parts(arr, len as usize);
        slice.iter().sum()
    }
}

// 结构体操作
#[repr(C)]
pub struct Point {
    pub x: f64,
    pub y: f64,
}

#[no_mangle]
pub extern "C" fn distance(p1: Point, p2: Point) -> f64 {
    let dx = p1.x - p2.x;
    let dy = p1.y - p2.y;
    (dx * dx + dy * dy).sqrt()
}

#[no_mangle]
pub extern "C" fn create_point(x: f64, y: f64) -> Point {
    Point { x, y }
}
```

### 头文件生成

```c
// rust_lib.h - 手动创建或使用 cbindgen 生成
#ifndef RUST_LIB_H
#define RUST_LIB_H

#include <stdint.h>

// 基础函数
int32_t add_numbers(int32_t a, int32_t b);
int32_t multiply(int32_t a, int32_t b);

// 字符串函数
int32_t string_length(const char* s);
char* reverse_string(const char* input);
void free_string(char* s);

// 数组函数
int32_t sum_array(const int32_t* arr, int32_t len);

// 结构体
typedef struct {
    double x;
    double y;
} Point;

double distance(Point p1, Point p2);
Point create_point(double x, double y);

#endif
```

## Go 语言互操作

### Go 调用 Rust

```go
// main.go
package main

/*
#cgo LDFLAGS: -L./target/release -lrust_interop
#include "rust_lib.h"
#include <stdlib.h>
*/
import "C"
import (
    "fmt"
    "unsafe"
)

func main() {
    fmt.Println("=== Go 调用 Rust 示例 ===")
    
    // 调用基础函数
    result := C.add_numbers(10, 20)
    fmt.Printf("10 + 20 = %d\n", int(result))
    
    product := C.multiply(5, 6)
    fmt.Printf("5 * 6 = %d\n", int(product))
    
    // 字符串操作
    goStr := "Hello, Rust!"
    cStr := C.CString(goStr)
    defer C.free(unsafe.Pointer(cStr))
    
    length := C.string_length(cStr)
    fmt.Printf("字符串 '%s' 长度: %d\n", goStr, int(length))
    
    // 字符串反转
    reversedCStr := C.reverse_string(cStr)
    if reversedCStr != nil {
        reversedGoStr := C.GoString(reversedCStr)
        fmt.Printf("反转后: %s\n", reversedGoStr)
        C.free_string(reversedCStr)
    }
    
    // 数组操作
    numbers := []C.int{1, 2, 3, 4, 5}
    sum := C.sum_array(&numbers[0], C.int(len(numbers)))
    fmt.Printf("数组 [1,2,3,4,5] 的和: %d\n", int(sum))
    
    // 结构体操作
    p1 := C.create_point(0.0, 0.0)
    p2 := C.create_point(3.0, 4.0)
    dist := C.distance(p1, p2)
    fmt.Printf("点 (0,0) 到 (3,4) 的距离: %.2f\n", float64(dist))
}
```

### Rust 调用 Go

```rust
// 调用 Go 函数（需要 Go 编译为 C 共享库）
use std::ffi::{CStr, CString};
use std::os::raw::{c_char, c_int};

// 声明 Go 导出的函数
extern "C" {
    fn go_process_string(input: *const c_char) -> *mut c_char;
    fn go_calculate(a: c_int, b: c_int) -> c_int;
    fn go_free_string(s: *mut c_char);
}

pub fn call_go_functions() {
    println!("=== Rust 调用 Go 示例 ===");
    
    unsafe {
        // 调用 Go 的计算函数
        let result = go_calculate(15, 25);
        println!("Go 计算结果: {}", result);
        
        // 调用 Go 的字符串处理函数
        let input = CString::new("Hello from Rust").unwrap();
        let output_ptr = go_process_string(input.as_ptr());
        
        if !output_ptr.is_null() {
            let output = CStr::from_ptr(output_ptr);
            if let Ok(output_str) = output.to_str() {
                println!("Go 处理结果: {}", output_str);
            }
            go_free_string(output_ptr);
        }
    }
}
```

### Go 端实现

```go
// go_lib.go
package main

import "C"
import (
    "fmt"
    "strings"
    "unsafe"
)

//export go_process_string
func go_process_string(input *C.char) *C.char {
    goStr := C.GoString(input)
    processed := fmt.Sprintf("Go 处理: %s", strings.ToUpper(goStr))
    return C.CString(processed)
}

//export go_calculate
func go_calculate(a, b C.int) C.int {
    return a * b + 10
}

//export go_free_string
func go_free_string(s *C.char) {
    C.free(unsafe.Pointer(s))
}

func main() {} // 需要 main 函数来编译为共享库
```

## Python 互操作

### 使用 PyO3 创建 Python 扩展

```rust
use pyo3::prelude::*;
use pyo3::types::{PyDict, PyList};
use std::collections::HashMap;

// 简单函数
#[pyfunction]
fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[pyfunction]
fn multiply(a: f64, b: f64) -> f64 {
    a * b
}

// 字符串处理
#[pyfunction]
fn process_text(text: &str) -> String {
    text.to_uppercase().replace(" ", "_")
}

#[pyfunction]
fn count_words(text: &str) -> usize {
    text.split_whitespace().count()
}

// 列表处理
#[pyfunction]
fn sum_list(numbers: Vec<i32>) -> i32 {
    numbers.iter().sum()
}

#[pyfunction]
fn filter_positive(numbers: Vec<i32>) -> Vec<i32> {
    numbers.into_iter().filter(|&x| x > 0).collect()
}

// 字典处理
#[pyfunction]
fn process_dict(py: Python, data: &PyDict) -> PyResult<Py<PyDict>> {
    let result = PyDict::new(py);
    
    for (key, value) in data.iter() {
        let key_str: String = key.extract()?;
        let value_int: i32 = value.extract()?;
        result.set_item(key_str, value_int * 2)?;
    }
    
    Ok(result.into())
}

// 类定义
#[pyclass]
struct Calculator {
    #[pyo3(get, set)]
    value: f64,
}

#[pymethods]
impl Calculator {
    #[new]
    fn new(initial_value: f64) -> Self {
        Calculator { value: initial_value }
    }
    
    fn add(&mut self, other: f64) -> f64 {
        self.value += other;
        self.value
    }
    
    fn multiply(&mut self, other: f64) -> f64 {
        self.value *= other;
        self.value
    }
    
    fn reset(&mut self) {
        self.value = 0.0;
    }
    
    fn __str__(&self) -> String {
        format!("Calculator({})", self.value)
    }
}

// 数据处理类
#[pyclass]
struct DataProcessor {
    data: Vec<f64>,
}

#[pymethods]
impl DataProcessor {
    #[new]
    fn new(data: Vec<f64>) -> Self {
        DataProcessor { data }
    }
    
    fn mean(&self) -> f64 {
        if self.data.is_empty() {
            0.0
        } else {
            self.data.iter().sum::<f64>() / self.data.len() as f64
        }
    }
    
    fn max(&self) -> Option<f64> {
        self.data.iter().cloned().fold(None, |acc, x| {
            Some(acc.map_or(x, |y| if x > y { x } else { y }))
        })
    }
    
    fn min(&self) -> Option<f64> {
        self.data.iter().cloned().fold(None, |acc, x| {
            Some(acc.map_or(x, |y| if x < y { x } else { y }))
        })
    }
    
    fn filter_range(&self, min_val: f64, max_val: f64) -> Vec<f64> {
        self.data.iter()
            .cloned()
            .filter(|&x| x >= min_val && x <= max_val)
            .collect()
    }
    
    fn add_data(&mut self, values: Vec<f64>) {
        self.data.extend(values);
    }
    
    #[getter]
    fn data(&self) -> Vec<f64> {
        self.data.clone()
    }
    
    fn __len__(&self) -> usize {
        self.data.len()
    }
}

// 异常处理示例
#[pyfunction]
fn divide(a: f64, b: f64) -> PyResult<f64> {
    if b == 0.0 {
        Err(PyErr::new::<pyo3::exceptions::PyZeroDivisionError, _>(
            "除数不能为零"
        ))
    } else {
        Ok(a / b)
    }
}

// 模块定义
#[pymodule]
fn rust_python_interop(_py: Python, m: &PyModule) -> PyResult<()> {
    // 添加函数
    m.add_function(wrap_pyfunction!(add, m)?)?;
    m.add_function(wrap_pyfunction!(multiply, m)?)?;
    m.add_function(wrap_pyfunction!(process_text, m)?)?;
    m.add_function(wrap_pyfunction!(count_words, m)?)?;
    m.add_function(wrap_pyfunction!(sum_list, m)?)?;
    m.add_function(wrap_pyfunction!(filter_positive, m)?)?;
    m.add_function(wrap_pyfunction!(process_dict, m)?)?;
    m.add_function(wrap_pyfunction!(divide, m)?)?;
    
    // 添加类
    m.add_class::<Calculator>()?;
    m.add_class::<DataProcessor>()?;
    
    // 添加常量
    m.add("VERSION", "1.0.0")?;
    m.add("PI", std::f64::consts::PI)?;
    
    Ok(())
}
```

### Python 使用示例

```python
# test_rust_module.py
import rust_python_interop as rust

def test_basic_functions():
    print("=== Python 调用 Rust 基础函数 ===")
    
    # 基础计算
    result = rust.add(10, 20)
    print(f"10 + 20 = {result}")
    
    product = rust.multiply(3.14, 2.0)
    print(f"3.14 * 2.0 = {product}")
    
    # 字符串处理
    text = "hello world"
    processed = rust.process_text(text)
    print(f"处理 '{text}' -> '{processed}'")
    
    word_count = rust.count_words("This is a test sentence")
    print(f"单词数量: {word_count}")

def test_list_operations():
    print("\n=== 列表操作 ===")
    
    numbers = [1, -2, 3, -4, 5]
    total = rust.sum_list(numbers)
    print(f"列表 {numbers} 的和: {total}")
    
    positive = rust.filter_positive(numbers)
    print(f"正数: {positive}")

def test_calculator():
    print("\n=== 计算器类 ===")
    
    calc = rust.Calculator(10.0)
    print(f"初始值: {calc}")
    
    result = calc.add(5.0)
    print(f"加 5: {result}")
    
    result = calc.multiply(2.0)
    print(f"乘 2: {result}")
    
    calc.reset()
    print(f"重置后: {calc}")

def test_data_processor():
    print("\n=== 数据处理器 ===")
    
    data = [1.0, 2.5, 3.7, 4.2, 5.8, 6.1]
    processor = rust.DataProcessor(data)
    
    print(f"数据长度: {len(processor)}")
    print(f"平均值: {processor.mean():.2f}")
    print(f"最大值: {processor.max()}")
    print(f"最小值: {processor.min()}")
    
    filtered = processor.filter_range(2.0, 5.0)
    print(f"范围 [2.0, 5.0] 的数据: {filtered}")
    
    processor.add_data([7.0, 8.0])
    print(f"添加数据后: {processor.data}")

def test_error_handling():
    print("\n=== 错误处理 ===")
    
    try:
        result = rust.divide(10.0, 2.0)
        print(f"10 / 2 = {result}")
        
        result = rust.divide(10.0, 0.0)  # 这会抛出异常
    except ZeroDivisionError as e:
        print(f"捕获异常: {e}")

if __name__ == "__main__":
    test_basic_functions()
    test_list_operations()
    test_calculator()
    test_data_processor()
    test_error_handling()
    
    print(f"\n模块版本: {rust.VERSION}")
    print(f"π 的值: {rust.PI}")
```

## WebAssembly 互操作

### Rust 编译为 WebAssembly

```rust
use wasm_bindgen::prelude::*;
use web_sys::console;

// 导入 JavaScript 函数
#[wasm_bindgen]
extern "C" {
    fn alert(s: &str);
    
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);
}

// 宏简化日志输出
macro_rules! console_log {
    ($($t:tt)*) => (log(&format_args!($($t)*).to_string()))
}

// 基础函数导出
#[wasm_bindgen]
pub fn greet(name: &str) {
    alert(&format!("Hello, {}!", name));
}

#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 {
    console_log!("计算 {} + {} = {}", a, b, a + b);
    a + b
}

#[wasm_bindgen]
pub fn fibonacci(n: u32) -> u32 {
    match n {
        0 => 0,
        1 => 1,
        _ => fibonacci(n - 1) + fibonacci(n - 2),
    }
}

// 字符串处理
#[wasm_bindgen]
pub fn reverse_string(s: &str) -> String {
    s.chars().rev().collect()
}

#[wasm_bindgen]
pub fn count_vowels(s: &str) -> usize {
    s.chars()
        .filter(|c| "aeiouAEIOU".contains(*c))
        .count()
}

// 数组处理
#[wasm_bindgen]
pub fn sum_array(numbers: &[i32]) -> i32 {
    numbers.iter().sum()
}

#[wasm_bindgen]
pub fn find_max(numbers: &[f64]) -> Option<f64> {
    numbers.iter().cloned().fold(None, |acc, x| {
        Some(acc.map_or(x, |y| if x > y { x } else { y }))
    })
}

// 结构体导出
#[wasm_bindgen]
pub struct Point {
    x: f64,
    y: f64,
}

#[wasm_bindgen]
impl Point {
    #[wasm_bindgen(constructor)]
    pub fn new(x: f64, y: f64) -> Point {
        Point { x, y }
    }
    
    #[wasm_bindgen(getter)]
    pub fn x(&self) -> f64 {
        self.x
    }
    
    #[wasm_bindgen(getter)]
    pub fn y(&self) -> f64 {
        self.y
    }
    
    #[wasm_bindgen(setter)]
    pub fn set_x(&mut self, x: f64) {
        self.x = x;
    }
    
    #[wasm_bindgen(setter)]
    pub fn set_y(&mut self, y: f64) {
        self.y = y;
    }
    
    pub fn distance_to(&self, other: &Point) -> f64 {
        let dx = self.x - other.x;
        let dy = self.y - other.y;
        (dx * dx + dy * dy).sqrt()
    }
}

// 图像处理示例
#[wasm_bindgen]
pub struct ImageProcessor {
    width: u32,
    height: u32,
    data: Vec<u8>,
}

#[wasm_bindgen]
impl ImageProcessor {
    #[wasm_bindgen(constructor)]
    pub fn new(width: u32, height: u32) -> ImageProcessor {
        let data = vec![0; (width * height * 4) as usize]; // RGBA
        ImageProcessor { width, height, data }
    }
    
    pub fn set_pixel(&mut self, x: u32, y: u32, r: u8, g: u8, b: u8, a: u8) {
        if x < self.width && y < self.height {
            let index = ((y * self.width + x) * 4) as usize;
            self.data[index] = r;
            self.data[index + 1] = g;
            self.data[index + 2] = b;
            self.data[index + 3] = a;
        }
    }
    
    pub fn get_data_ptr(&self) -> *const u8 {
        self.data.as_ptr()
    }
    
    pub fn get_data_len(&self) -> usize {
        self.data.len()
    }
    
    pub fn grayscale(&mut self) {
        for chunk in self.data.chunks_mut(4) {
            let gray = (0.299 * chunk[0] as f32 + 
                       0.587 * chunk[1] as f32 + 
                       0.114 * chunk[2] as f32) as u8;
            chunk[0] = gray;
            chunk[1] = gray;
            chunk[2] = gray;
        }
    }
}

// 性能测试
#[wasm_bindgen]
pub fn performance_test(size: usize) -> f64 {
    let start = web_sys::window()
        .unwrap()
        .performance()
        .unwrap()
        .now();
    
    // 执行一些计算密集的操作
    let mut sum = 0.0;
    for i in 0..size {
        sum += (i as f64).sin().cos();
    }
    
    let end = web_sys::window()
        .unwrap()
        .performance()
        .unwrap()
        .now();
    
    console_log!("性能测试完成，结果: {}, 耗时: {}ms", sum, end - start);
    end - start
}

// 初始化函数
#[wasm_bindgen(start)]
pub fn main() {
    console_log!("Rust WebAssembly 模块已加载");
}
```

### HTML 和 JavaScript 使用

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Rust WebAssembly 示例</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .section { margin: 20px 0; padding: 10px; border: 1px solid #ccc; }
        button { margin: 5px; padding: 5px 10px; }
        input { margin: 5px; padding: 5px; }
        canvas { border: 1px solid #000; }
    </style>
</head>
<body>
    <h1>Rust WebAssembly 互操作示例</h1>
    
    <div class="section">
        <h2>基础函数</h2>
        <button onclick="testGreet()">问候</button>
        <button onclick="testAdd()">加法</button>
        <button onclick="testFibonacci()">斐波那契</button>
    </div>
    
    <div class="section">
        <h2>字符串处理</h2>
        <input type="text" id="textInput" placeholder="输入文本" value="Hello World">
        <button onclick="testReverse()">反转</button>
        <button onclick="testVowels()">统计元音</button>
        <div id="stringResult"></div>
    </div>
    
    <div class="section">
        <h2>数组处理</h2>
        <input type="text" id="arrayInput" placeholder="输入数字，用逗号分隔" value="1,2,3,4,5">
        <button onclick="testSum()">求和</button>
        <button onclick="testMax()">最大值</button>
        <div id="arrayResult"></div>
    </div>
    
    <div class="section">
        <h2>Point 类</h2>
        <button onclick="testPoint()">测试点</button>
        <div id="pointResult"></div>
    </div>
    
    <div class="section">
        <h2>图像处理</h2>
        <canvas id="canvas" width="200" height="200"></canvas><br>
        <button onclick="drawImage()">绘制图像</button>
        <button onclick="applyGrayscale()">灰度化</button>
    </div>
    
    <div class="section">
        <h2>性能测试</h2>
        <button onclick="testPerformance()">运行性能测试</button>
        <div id="performanceResult"></div>
    </div>

    <script type="module">
        import init, * as wasm from './pkg/rust_wasm_interop.js';
        
        let imageProcessor = null;
        
        async function run() {
            await init();
            
            // 全局函数
            window.testGreet = () => {
                wasm.greet("WebAssembly");
            };
            
            window.testAdd = () => {
                const result = wasm.add(10, 20);
                alert(`10 + 20 = ${result}`);
            };
            
            window.testFibonacci = () => {
                const n = 10;
                const result = wasm.fibonacci(n);
                alert(`fibonacci(${n}) = ${result}`);
            };
            
            window.testReverse = () => {
                const text = document.getElementById('textInput').value;
                const result = wasm.reverse_string(text);
                document.getElementById('stringResult').innerHTML = 
                    `反转: "${text}" -> "${result}"`;
            };
            
            window.testVowels = () => {
                const text = document.getElementById('textInput').value;
                const count = wasm.count_vowels(text);
                document.getElementById('stringResult').innerHTML = 
                    `"${text}" 中有 ${count} 个元音字母`;
            };
            
            window.testSum = () => {
                const input = document.getElementById('arrayInput').value;
                const numbers = input.split(',').map(x => parseInt(x.trim()));
                const sum = wasm.sum_array(new Int32Array(numbers));
                document.getElementById('arrayResult').innerHTML = 
                    `数组 [${numbers}] 的和: ${sum}`;
            };
            
            window.testMax = () => {
                const input = document.getElementById('arrayInput').value;
                const numbers = input.split(',').map(x => parseFloat(x.trim()));
                const max = wasm.find_max(new Float64Array(numbers));
                document.getElementById('arrayResult').innerHTML = 
                    `数组 [${numbers}] 的最大值: ${max}`;
            };
            
            window.testPoint = () => {
                const p1 = new wasm.Point(0, 0);
                const p2 = new wasm.Point(3, 4);
                const distance = p1.distance_to(p2);
                document.getElementById('pointResult').innerHTML = 
                    `点 (0,0) 到 (3,4) 的距离: ${distance}`;
            };
            
            window.drawImage = () => {
                imageProcessor = new wasm.ImageProcessor(200, 200);
                
                // 绘制一个简单的图案
                for (let x = 0; x < 200; x++) {
                    for (let y = 0; y < 200; y++) {
                        const r = Math.floor(x * 255 / 200);
                        const g = Math.floor(y * 255 / 200);
                        const b = 128;
                        imageProcessor.set_pixel(x, y, r, g, b, 255);
                    }
                }
                
                displayImage();
            };
            
            window.applyGrayscale = () => {
                if (imageProcessor) {
                    imageProcessor.grayscale();
                    displayImage();
                }
            };
            
            function displayImage() {
                const canvas = document.getElementById('canvas');
                const ctx = canvas.getContext('2d');
                const imageData = ctx.createImageData(200, 200);
                
                const dataPtr = imageProcessor.get_data_ptr();
                const dataLen = imageProcessor.get_data_len();
                const wasmMemory = new Uint8Array(wasm.memory.buffer, dataPtr, dataLen);
                
                imageData.data.set(wasmMemory);
                ctx.putImageData(imageData, 0, 0);
            }
            
            window.testPerformance = () => {
                const size = 1000000;
                const time = wasm.performance_test(size);
                document.getElementById('performanceResult').innerHTML = 
                    `计算 ${size} 次三角函数耗时: ${time.toFixed(2)}ms`;
            };
        }
        
        run();
    </script>
</body>
</html>
```

### 构建配置

```toml
# Cargo.toml for WebAssembly
[package]
name = "rust-wasm-interop"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wasm-bindgen = "0.2"
js-sys = "0.3"
web-sys = "0.3"

[dependencies.web-sys]
version = "0.3"
features = [
  "console",
  "Performance",
  "Window",
]
```

## 实际应用案例

### 高性能数据处理库

```rust
// 为多语言提供高性能数据处理
use std::ffi::{CStr, CString};
use std::os::raw::{c_char, c_double, c_int};

#[repr(C)]
pub struct DataStats {
    pub mean: c_double,
    pub median: c_double,
    pub std_dev: c_double,
    pub min: c_double,
    pub max: c_double,
}

#[no_mangle]
pub extern "C" fn calculate_stats(data: *const c_double, len: c_int) -> DataStats {
    if data.is_null() || len <= 0 {
        return DataStats {
            mean: 0.0, median: 0.0, std_dev: 0.0, min: 0.0, max: 0.0
        };
    }
    
    unsafe {
        let slice = std::slice::from_raw_parts(data, len as usize);
        let mut sorted = slice.to_vec();
        sorted.sort_by(|a, b| a.partial_cmp(b).unwrap());
        
        let sum: f64 = slice.iter().sum();
        let mean = sum / len as f64;
        
        let median = if len % 2 == 0 {
            (sorted[len as usize / 2 - 1] + sorted[len as usize / 2]) / 2.0
        } else {
            sorted[len as usize / 2]
        };
        
        let variance: f64 = slice.iter()
            .map(|x| (x - mean).powi(2))
            .sum::<f64>() / len as f64;
        let std_dev = variance.sqrt();
        
        DataStats {
            mean,
            median,
            std_dev,
            min: sorted[0],
            max: sorted[len as usize - 1],
        }
    }
}

// Python 版本
#[cfg(feature = "python")]
use pyo3::prelude::*;

#[cfg(feature = "python")]
#[pyfunction]
fn py_calculate_stats(data: Vec<f64>) -> (f64, f64, f64, f64, f64) {
    let stats = calculate_stats(data.as_ptr(), data.len() as c_int);
    (stats.mean, stats.median, stats.std_dev, stats.min, stats.max)
}

#[cfg(feature = "python")]
#[pymodule]
fn data_processor(_py: Python, m: &PyModule) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(py_calculate_stats, m)?)?;
    Ok(())
}
```

## 练习题

### 基础练习

1. **简单计算器**
   - 创建 C 接口的四则运算函数
   - 在 Go 中调用这些函数
   - 处理除零错误

2. **字符串工具库**
   - 实现字符串反转、大小写转换
   - 创建 Python 扩展模块
   - 添加 Unicode 支持

3. **WebAssembly 游戏**
   - 实现简单的贪吃蛇游戏逻辑
   - 在浏览器中渲染和交互
   - 添加分数统计

### 进阶练习

4. **图像处理库**
   - 实现基础图像滤镜
   - 支持多种语言调用
   - 优化性能和内存使用

5. **数据分析工具**
   - 创建统计分析函数
   - 支持大数据集处理
   - 提供 Python 和 Go 接口

6. **加密库**
   - 实现常用加密算法
   - 确保跨语言安全性
   - 添加性能基准测试

## 总结

跨语言互操作是 Rust 的重要优势，通过本教程你应该掌握：

### 核心技能
- C ABI 和 FFI 的使用
- 与 Go、Python 的双向互操作
- WebAssembly 开发和部署
- 内存安全和错误处理

### 实践能力
- 设计跨语言 API 接口
- 处理不同语言的数据类型
- 优化跨语言调用性能
- 构建和分发跨语言库

### 应用场景
- 现有项目的性能优化
- 跨平台库开发
- Web 应用性能提升
- 系统集成和迁移

掌握这些技能将让你能够在多语言环境中充分发挥 Rust 的优势！