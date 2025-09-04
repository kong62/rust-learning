# Rust 教程 18：文件与 IO

## 文件与 IO 概述

Rust 提供了强大而安全的文件和 IO 操作能力，通过 `std::fs` 和 `std::io` 模块提供了丰富的 API。Rust 的 IO 系统设计注重性能、安全性和错误处理，所有 IO 操作都返回 `Result` 类型来处理可能的错误。

```rust
use std::fs::File;
use std::io::{self, Read, Write};

fn basic_file_operations() -> io::Result<()> {
    // 创建文件并写入内容
    let mut file = File::create("example.txt")?;
    file.write_all(b"Hello, Rust IO!")?;
    
    // 读取文件内容
    let mut file = File::open("example.txt")?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    
    println!("文件内容: {}", contents);
    
    // 清理
    std::fs::remove_file("example.txt")?;
    
    Ok(())
}

fn main() {
    if let Err(e) = basic_file_operations() {
        eprintln!("文件操作失败: {}", e);
    }
}
```

## 基础文件操作

### 文件读取
```rust
use std::fs::{File, read_to_string, read};
use std::io::{self, Read, BufReader, BufRead};
use std::path::Path;

// 方法1: 一次性读取整个文件到字符串
fn read_file_to_string(path: &str) -> io::Result<String> {
    read_to_string(path)
}

// 方法2: 一次性读取整个文件到字节向量
fn read_file_to_bytes(path: &str) -> io::Result<Vec<u8>> {
    read(path)
}

// 方法3: 使用 File 和 Read trait
fn read_file_with_file(path: &str) -> io::Result<String> {
    let mut file = File::open(path)?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

// 方法4: 逐行读取（内存友好）
fn read_file_lines(path: &str) -> io::Result<Vec<String>> {
    let file = File::open(path)?;
    let reader = BufReader::new(file);
    let mut lines = Vec::new();
    
    for line in reader.lines() {
        lines.push(line?);
    }
    
    Ok(lines)
}

// 方法5: 分块读取大文件
fn read_file_chunks(path: &str, chunk_size: usize) -> io::Result<Vec<Vec<u8>>> {
    let mut file = File::open(path)?;
    let mut chunks = Vec::new();
    let mut buffer = vec![0; chunk_size];
    
    loop {
        let bytes_read = file.read(&mut buffer)?;
        if bytes_read == 0 {
            break;
        }
        chunks.push(buffer[..bytes_read].to_vec());
    }
    
    Ok(chunks)
}

// 安全的文件读取函数
fn safe_read_file(path: &str) -> io::Result<String> {
    // 检查文件是否存在
    if !Path::new(path).exists() {
        return Err(io::Error::new(
            io::ErrorKind::NotFound,
            format!("文件不存在: {}", path)
        ));
    }
    
    // 检查是否是文件（不是目录）
    let metadata = std::fs::metadata(path)?;
    if !metadata.is_file() {
        return Err(io::Error::new(
            io::ErrorKind::InvalidInput,
            format!("路径不是文件: {}", path)
        ));
    }
    
    // 检查文件大小
    if metadata.len() > 100 * 1024 * 1024 {  // 100MB 限制
        return Err(io::Error::new(
            io::ErrorKind::InvalidData,
            "文件太大"
        ));
    }
    
    read_to_string(path)
}

fn main() -> io::Result<()> {
    // 创建测试文件
    let test_content = "第一行\n第二行\n第三行\nRust 文件 IO 测试";
    std::fs::write("test.txt", test_content)?;
    
    // 测试不同的读取方法
    println!("=== 文件读取测试 ===");
    
    // 方法1: 读取到字符串
    let content1 = read_file_to_string("test.txt")?;
    println!("方法1 - 字符串内容:\n{}", content1);
    
    // 方法2: 读取到字节
    let bytes = read_file_to_bytes("test.txt")?;
    println!("方法2 - 字节数量: {}", bytes.len());
    
    // 方法3: 使用 File
    let content3 = read_file_with_file("test.txt")?;
    println!("方法3 - 内容长度: {}", content3.len());
    
    // 方法4: 逐行读取
    let lines = read_file_lines("test.txt")?;
    println!("方法4 - 逐行读取:");
    for (i, line) in lines.iter().enumerate() {
        println!("  行 {}: {}", i + 1, line);
    }
    
    // 方法5: 分块读取
    let chunks = read_file_chunks("test.txt", 10)?;
    println!("方法5 - 分块读取 ({} 块):", chunks.len());
    for (i, chunk) in chunks.iter().enumerate() {
        println!("  块 {}: {} 字节", i + 1, chunk.len());
    }
    
    // 测试安全读取
    match safe_read_file("test.txt") {
        Ok(content) => println!("安全读取成功: {} 字符", content.len()),
        Err(e) => println!("安全读取失败: {}", e),
    }
    
    // 清理
    std::fs::remove_file("test.txt")?;
    
    Ok(())
}
```

### 文件写入
```rust
use std::fs::{File, OpenOptions};
use std::io::{self, Write, BufWriter, Seek, SeekFrom};

// 方法1: 一次性写入字符串
fn write_string_to_file(path: &str, content: &str) -> io::Result<()> {
    std::fs::write(path, content)
}

// 方法2: 一次性写入字节
fn write_bytes_to_file(path: &str, data: &[u8]) -> io::Result<()> {
    std::fs::write(path, data)
}

// 方法3: 使用 File 和 Write trait
fn write_with_file(path: &str, content: &str) -> io::Result<()> {
    let mut file = File::create(path)?;
    file.write_all(content.as_bytes())?;
    file.flush()?;  // 确保数据写入磁盘
    Ok(())
}

// 方法4: 追加写入
fn append_to_file(path: &str, content: &str) -> io::Result<()> {
    let mut file = OpenOptions::new()
        .create(true)
        .append(true)
        .open(path)?;
    
    writeln!(file, "{}", content)?;
    Ok(())
}

// 方法5: 使用 BufWriter 提高性能
fn write_with_buffer(path: &str, lines: &[&str]) -> io::Result<()> {
    let file = File::create(path)?;
    let mut writer = BufWriter::new(file);
    
    for line in lines {
        writeln!(writer, "{}", line)?;
    }
    
    writer.flush()?;
    Ok(())
}

// 方法6: 随机访问写入
fn write_at_position(path: &str, position: u64, data: &str) -> io::Result<()> {
    let mut file = OpenOptions::new()
        .create(true)
        .write(true)
        .open(path)?;
    
    file.seek(SeekFrom::Start(position))?;
    file.write_all(data.as_bytes())?;
    Ok(())
}

// 安全的文件写入
fn safe_write_file(path: &str, content: &str) -> io::Result<()> {
    // 检查父目录是否存在
    if let Some(parent) = std::path::Path::new(path).parent() {
        if !parent.exists() {
            std::fs::create_dir_all(parent)?;
        }
    }
    
    // 创建临时文件
    let temp_path = format!("{}.tmp", path);
    
    // 写入临时文件
    {
        let mut file = File::create(&temp_path)?;
        file.write_all(content.as_bytes())?;
        file.sync_all()?;  // 强制同步到磁盘
    }
    
    // 原子性重命名
    std::fs::rename(&temp_path, path)?;
    
    Ok(())
}

// 带备份的文件写入
fn write_with_backup(path: &str, content: &str) -> io::Result<()> {
    let backup_path = format!("{}.backup", path);
    
    // 如果原文件存在，创建备份
    if std::path::Path::new(path).exists() {
        std::fs::copy(path, &backup_path)?;
    }
    
    // 尝试写入新内容
    match safe_write_file(path, content) {
        Ok(()) => {
            // 写入成功，删除备份
            if std::path::Path::new(&backup_path).exists() {
                std::fs::remove_file(&backup_path)?;
            }
            Ok(())
        }
        Err(e) => {
            // 写入失败，恢复备份
            if std::path::Path::new(&backup_path).exists() {
                std::fs::rename(&backup_path, path)?;
            }
            Err(e)
        }
    }
}

fn main() -> io::Result<()> {
    println!("=== 文件写入测试 ===");
    
    // 方法1: 简单写入
    write_string_to_file("simple.txt", "简单写入测试")?;
    println!("简单写入完成");
    
    // 方法2: 字节写入
    let data = b"Hello, bytes!";
    write_bytes_to_file("bytes.txt", data)?;
    println!("字节写入完成");
    
    // 方法3: 使用 File
    write_with_file("file.txt", "使用 File 写入")?;
    println!("File 写入完成");
    
    // 方法4: 追加写入
    append_to_file("append.txt", "第一行")?;
    append_to_file("append.txt", "第二行")?;
    append_to_file("append.txt", "第三行")?;
    println!("追加写入完成");
    
    // 验证追加结果
    let append_content = std::fs::read_to_string("append.txt")?;
    println!("追加文件内容:\n{}", append_content);
    
    // 方法5: 缓冲写入
    let lines = vec!["行1", "行2", "行3", "行4", "行5"];
    write_with_buffer("buffered.txt", &lines)?;
    println!("缓冲写入完成");
    
    // 方法6: 随机位置写入
    write_at_position("random.txt", 0, "开始")?;
    write_at_position("random.txt", 10, "中间")?;
    write_at_position("random.txt", 20, "结束")?;
    println!("随机位置写入完成");
    
    // 验证随机写入结果
    let random_bytes = std::fs::read("random.txt")?;
    println!("随机写入文件内容: {:?}", random_bytes);
    
    // 测试安全写入
    safe_write_file("safe.txt", "安全写入测试内容")?;
    println!("安全写入完成");
    
    // 测试带备份的写入
    write_with_backup("backup_test.txt", "原始内容")?;
    write_with_backup("backup_test.txt", "更新内容")?;
    println!("备份写入完成");
    
    // 验证最终内容
    let final_content = std::fs::read_to_string("backup_test.txt")?;
    println!("最终内容: {}", final_content);
    
    // 清理测试文件
    let test_files = [
        "simple.txt", "bytes.txt", "file.txt", "append.txt",
        "buffered.txt", "random.txt", "safe.txt", "backup_test.txt"
    ];
    
    for file in &test_files {
        if std::path::Path::new(file).exists() {
            std::fs::remove_file(file)?;
        }
    }
    
    println!("清理完成");
    
    Ok(())
}
```

### 目录操作
```rust
use std::fs::{self, DirEntry};
use std::io;
use std::path::{Path, PathBuf};

// 创建目录
fn create_directories() -> io::Result<()> {
    // 创建单个目录
    fs::create_dir("test_dir")?;
    
    // 创建多级目录
    fs::create_dir_all("deep/nested/directory")?;
    
    // 检查目录是否存在
    if Path::new("test_dir").exists() {
        println!("test_dir 创建成功");
    }
    
    Ok(())
}

// 列出目录内容
fn list_directory(path: &str) -> io::Result<Vec<PathBuf>> {
    let mut entries = Vec::new();
    
    for entry in fs::read_dir(path)? {
        let entry = entry?;
        entries.push(entry.path());
    }
    
    // 排序以获得一致的输出
    entries.sort();
    Ok(entries)
}

// 递归列出目录内容
fn list_directory_recursive(path: &Path, entries: &mut Vec<PathBuf>) -> io::Result<()> {
    for entry in fs::read_dir(path)? {
        let entry = entry?;
        let path = entry.path();
        
        entries.push(path.clone());
        
        if path.is_dir() {
            list_directory_recursive(&path, entries)?;
        }
    }
    
    Ok(())
}

// 获取目录信息
fn analyze_directory(path: &str) -> io::Result<DirectoryInfo> {
    let mut info = DirectoryInfo::new();
    
    for entry in fs::read_dir(path)? {
        let entry = entry?;
        let metadata = entry.metadata()?;
        
        if metadata.is_file() {
            info.file_count += 1;
            info.total_size += metadata.len();
        } else if metadata.is_dir() {
            info.dir_count += 1;
            
            // 递归分析子目录
            let sub_info = analyze_directory(&entry.path().to_string_lossy())?;
            info.file_count += sub_info.file_count;
            info.dir_count += sub_info.dir_count;
            info.total_size += sub_info.total_size;
        }
    }
    
    Ok(info)
}

#[derive(Debug, Default)]
struct DirectoryInfo {
    file_count: usize,
    dir_count: usize,
    total_size: u64,
}

impl DirectoryInfo {
    fn new() -> Self {
        Self::default()
    }
}

// 查找文件
fn find_files_by_extension(dir: &str, extension: &str) -> io::Result<Vec<PathBuf>> {
    let mut found_files = Vec::new();
    
    fn search_recursive(
        dir: &Path, 
        extension: &str, 
        found: &mut Vec<PathBuf>
    ) -> io::Result<()> {
        for entry in fs::read_dir(dir)? {
            let entry = entry?;
            let path = entry.path();
            
            if path.is_file() {
                if let Some(ext) = path.extension() {
                    if ext == extension {
                        found.push(path);
                    }
                }
            } else if path.is_dir() {
                search_recursive(&path, extension, found)?;
            }
        }
        Ok(())
    }
    
    search_recursive(Path::new(dir), extension, &mut found_files)?;
    Ok(found_files)
}

// 复制目录
fn copy_directory(src: &Path, dst: &Path) -> io::Result<()> {
    if !dst.exists() {
        fs::create_dir_all(dst)?;
    }
    
    for entry in fs::read_dir(src)? {
        let entry = entry?;
        let src_path = entry.path();
        let dst_path = dst.join(entry.file_name());
        
        if src_path.is_file() {
            fs::copy(&src_path, &dst_path)?;
        } else if src_path.is_dir() {
            copy_directory(&src_path, &dst_path)?;
        }
    }
    
    Ok(())
}

// 删除目录及其内容
fn remove_directory_recursive(path: &Path) -> io::Result<()> {
    if path.is_dir() {
        for entry in fs::read_dir(path)? {
            let entry = entry?;
            let entry_path = entry.path();
            
            if entry_path.is_dir() {
                remove_directory_recursive(&entry_path)?;
            } else {
                fs::remove_file(&entry_path)?;
            }
        }
        fs::remove_dir(path)?;
    } else {
        fs::remove_file(path)?;
    }
    
    Ok(())
}

fn main() -> io::Result<()> {
    println!("=== 目录操作测试 ===");
    
    // 创建测试目录结构
    create_directories()?;
    
    // 创建一些测试文件
    fs::write("test_dir/file1.txt", "文件1内容")?;
    fs::write("test_dir/file2.rs", "fn main() {}")?;
    fs::write("deep/nested/directory/file3.txt", "深层文件")?;
    fs::write("deep/nested/directory/file4.rs", "// Rust 代码")?;
    
    println!("测试目录结构创建完成");
    
    // 列出目录内容
    let entries = list_directory("test_dir")?;
    println!("test_dir 内容:");
    for entry in entries {
        println!("  {}", entry.display());
    }
    
    // 递归列出所有内容
    let mut all_entries = Vec::new();
    list_directory_recursive(Path::new("deep"), &mut all_entries)?;
    println!("deep 目录递归内容:");
    for entry in all_entries {
        println!("  {}", entry.display());
    }
    
    // 分析目录
    let info = analyze_directory(".")?;
    println!("当前目录分析: {:?}", info);
    
    // 查找特定扩展名的文件
    let rust_files = find_files_by_extension(".", "rs")?;
    println!("找到的 .rs 文件:");
    for file in rust_files {
        println!("  {}", file.display());
    }
    
    let txt_files = find_files_by_extension(".", "txt")?;
    println!("找到的 .txt 文件:");
    for file in txt_files {
        println!("  {}", file.display());
    }
    
    // 复制目录
    copy_directory(Path::new("test_dir"), Path::new("test_dir_copy"))?;
    println!("目录复制完成");
    
    // 验证复制结果
    let copied_entries = list_directory("test_dir_copy")?;
    println!("复制的目录内容:");
    for entry in copied_entries {
        println!("  {}", entry.display());
    }
    
    // 清理测试目录
    remove_directory_recursive(Path::new("test_dir"))?;
    remove_directory_recursive(Path::new("test_dir_copy"))?;
    remove_directory_recursive(Path::new("deep"))?;
    
    println!("清理完成");
    
    Ok(())
}
```

## 高级 IO 操作

### 缓冲 IO
```rust
use std::fs::File;
use std::io::{self, BufReader, BufWriter, BufRead, Write, Read};
use std::time::Instant;

// 比较缓冲和非缓冲 IO 的性能
fn compare_io_performance() -> io::Result<()> {
    let test_data = "这是测试数据\n".repeat(10000);
    
    // 测试非缓冲写入
    let start = Instant::now();
    {
        let mut file = File::create("unbuffered.txt")?;
        for line in test_data.lines() {
            file.write_all(line.as_bytes())?;
            file.write_all(b"\n")?;
        }
    }
    let unbuffered_time = start.elapsed();
    
    // 测试缓冲写入
    let start = Instant::now();
    {
        let file = File::create("buffered.txt")?;
        let mut writer = BufWriter::new(file);
        for line in test_data.lines() {
            writeln!(writer, "{}", line)?;
        }
        writer.flush()?;
    }
    let buffered_time = start.elapsed();
    
    println!("非缓冲写入时间: {:?}", unbuffered_time);
    println!("缓冲写入时间: {:?}", buffered_time);
    println!("性能提升: {:.2}x", 
             unbuffered_time.as_nanos() as f64 / buffered_time.as_nanos() as f64);
    
    // 测试缓冲读取
    let start = Instant::now();
    {
        let file = File::open("buffered.txt")?;
        let reader = BufReader::new(file);
        let mut line_count = 0;
        
        for _line in reader.lines() {
            line_count += 1;
        }
        
        println!("缓冲读取行数: {}", line_count);
    }
    let buffered_read_time = start.elapsed();
    
    // 测试非缓冲读取
    let start = Instant::now();
    {
        let mut file = File::open("unbuffered.txt")?;
        let mut contents = String::new();
        file.read_to_string(&mut contents)?;
        let line_count = contents.lines().count();
        
        println!("非缓冲读取行数: {}", line_count);
    }
    let unbuffered_read_time = start.elapsed();
    
    println!("缓冲读取时间: {:?}", buffered_read_time);
    println!("非缓冲读取时间: {:?}", unbuffered_read_time);
    
    // 清理
    std::fs::remove_file("buffered.txt")?;
    std::fs::remove_file("unbuffered.txt")?;
    
    Ok(())
}

// 自定义缓冲区大小
fn custom_buffer_size_demo() -> io::Result<()> {
    let test_data = "x".repeat(1024 * 1024);  // 1MB 数据
    
    // 使用不同缓冲区大小测试性能
    let buffer_sizes = [1024, 4096, 8192, 16384, 65536];
    
    for &buffer_size in &buffer_sizes {
        let start = Instant::now();
        
        {
            let file = File::create("test_buffer.txt")?;
            let mut writer = BufWriter::with_capacity(buffer_size, file);
            writer.write_all(test_data.as_bytes())?;
            writer.flush()?;
        }
        
        let write_time = start.elapsed();
        
        let start = Instant::now();
        
        {
            let file = File::open("test_buffer.txt")?;
            let mut reader = BufReader::with_capacity(buffer_size, file);
            let mut buffer = String::new();
            reader.read_to_string(&mut buffer)?;
        }
        
        let read_time = start.elapsed();
        
        println!("缓冲区大小 {}: 写入 {:?}, 读取 {:?}", 
                 buffer_size, write_time, read_time);
    }
    
    std::fs::remove_file("test_buffer.txt")?;
    
    Ok(())
}

// 逐行处理大文件
fn process_large_file_line_by_line(filename: &str) -> io::Result<()> {
    let file = File::open(filename)?;
    let reader = BufReader::new(file);
    
    let mut line_count = 0;
    let mut word_count = 0;
    let mut char_count = 0;
    
    for line_result in reader.lines() {
        let line = line_result?;
        line_count += 1;
        word_count += line.split_whitespace().count();
        char_count += line.chars().count();
        
        // 每处理1000行显示一次进度
        if line_count % 1000 == 0 {
            println!("已处理 {} 行", line_count);
        }
    }
    
    println!("文件统计:");
    println!("  行数: {}", line_count);
    println!("  单词数: {}", word_count);
    println!("  字符数: {}", char_count);
    
    Ok(())
}

fn main() -> io::Result<()> {
    println!("=== 缓冲 IO 测试 ===");
    
    // 比较性能
    compare_io_performance()?;
    
    println!("\n=== 自定义缓冲区大小测试 ===");
    custom_buffer_size_demo()?;
    
    // 创建测试文件用于逐行处理
    println!("\n=== 创建大文件测试 ===");
    {
        let file = File::create("large_test.txt")?;
        let mut writer = BufWriter::new(file);
        
        for i in 0..5000 {
            writeln!(writer, "这是第 {} 行，包含一些测试数据和随机内容", i)?;
        }
        writer.flush()?;
    }
    
    println!("=== 逐行处理大文件测试 ===");
    process_large_file_line_by_line("large_test.txt")?;
    
    // 清理
    std::fs::remove_file("large_test.txt")?;
    
    Ok(())
}
```

### 标准输入输出
```rust
use std::io::{self, stdin, stdout, stderr, Write, BufRead};

// 基本输入输出
fn basic_stdin_stdout() -> io::Result<()> {
    print!("请输入您的姓名: ");
    stdout().flush()?;  // 确保提示信息立即显示
    
    let mut input = String::new();
    stdin().read_line(&mut input)?;
    
    let name = input.trim();
    println!("您好, {}!", name);
    
    Ok(())
}

// 读取多行输入
fn read_multiple_lines() -> io::Result<()> {
    println!("请输入多行文本 (输入 'quit' 结束):");
    
    let stdin = stdin();
    let mut lines = Vec::new();
    
    for line_result in stdin.lock().lines() {
        let line = line_result?;
        
        if line.trim() == "quit" {
            break;
        }
        
        lines.push(line);
    }
    
    println!("您输入了 {} 行:", lines.len());
    for (i, line) in lines.iter().enumerate() {
        println!("  {}: {}", i + 1, line);
    }
    
    Ok(())
}

// 密码输入（隐藏输入）
fn read_password() -> io::Result<()> {
    print!("请输入密码: ");
    stdout().flush()?;
    
    // 注意：这个示例不会真正隐藏输入，实际应用中需要使用专门的库
    let mut password = String::new();
    stdin().read_line(&mut password)?;
    
    let password = password.trim();
    println!("密码长度: {} 字符", password.len());
    
    Ok(())
}

// 菜单系统
fn interactive_menu() -> io::Result<()> {
    loop {
        println!("\n=== 主菜单 ===");
        println!("1. 选项一");
        println!("2. 选项二");
        println!("3. 选项三");
        println!("0. 退出");
        print!("请选择 (0-3): ");
        stdout().flush()?;
        
        let mut input = String::new();
        stdin().read_line(&mut input)?;
        
        match input.trim() {
            "1" => {
                println!("您选择了选项一");
                handle_option_one()?;
            }
            "2" => {
                println!("您选择了选项二");
                handle_option_two()?;
            }
            "3" => {
                println!("您选择了选项三");
                handle_option_three()?;
            }
            "0" => {
                println!("再见!");
                break;
            }
            _ => {
                eprintln!("无效选择，请重试");
            }
        }
    }
    
    Ok(())
}

fn handle_option_one() -> io::Result<()> {
    println!("执行选项一的功能...");
    print!("按回车键继续...");
    stdout().flush()?;
    
    let mut _input = String::new();
    stdin().read_line(&mut _input)?;
    
    Ok(())
}

fn handle_option_two() -> io::Result<()> {
    print!("请输入一个数字: ");
    stdout().flush()?;
    
    let mut input = String::new();
    stdin().read_line(&mut input)?;
    
    match input.trim().parse::<i32>() {
        Ok(number) => println!("您输入的数字是: {}", number),
        Err(_) => eprintln!("无效的数字格式"),
    }
    
    Ok(())
}

fn handle_option_three() -> io::Result<()> {
    println!("选项三：文件操作");
    
    print!("请输入文件名: ");
    stdout().flush()?;
    
    let mut filename = String::new();
    stdin().read_line(&mut filename)?;
    let filename = filename.trim();
    
    if std::path::Path::new(filename).exists() {
        let content = std::fs::read_to_string(filename)?;
        println!("文件内容 ({} 字符):", content.len());
        println!("{}", content);
    } else {
        eprintln!("文件不存在: {}", filename);
    }
    
    Ok(())
}

// 输入验证
fn input_validation_demo() -> io::Result<()> {
    // 验证数字输入
    let number = loop {
        print!("请输入一个 1-100 之间的数字: ");
        stdout().flush()?;
        
        let mut input = String::new();
        stdin().read_line(&mut input)?;
        
        match input.trim().parse::<i32>() {
            Ok(n) if n >= 1 && n <= 100 => break n,
            Ok(_) => eprintln!("数字必须在 1-100 之间"),
            Err(_) => eprintln!("请输入有效的数字"),
        }
    };
    
    println!("您输入的数字是: {}", number);
    
    // 验证邮箱输入
    let email = loop {
        print!("请输入邮箱地址: ");
        stdout().flush()?;
        
        let mut input = String::new();
        stdin().read_line(&mut input)?;
        let input = input.trim();
        
        if input.contains('@') && input.contains('.') {
            break input.to_string();
        } else {
            eprintln!("请输入有效的邮箱地址");
        }
    };
    
    println!("您的邮箱是: {}", email);
    
    Ok(())
}

// 错误输出到 stderr
fn error_output_demo() -> io::Result<()> {
    println!("这是正常输出到 stdout");
    eprintln!("这是错误输出到 stderr");
    
    // 直接写入 stderr
    writeln!(stderr(), "直接写入 stderr 的消息")?;
    
    // 模拟错误情况
    let result: Result<i32, &str> = Err("模拟错误");
    
    match result {
        Ok(value) => println!("成功: {}", value),
        Err(error) => {
            eprintln!("错误: {}", error);
            writeln!(stderr(), "详细错误信息: 操作失败")?;
        }
    }
    
    Ok(())
}

fn main() -> io::Result<()> {
    println!("=== 标准输入输出测试 ===");
    
    // 基本输入输出
    basic_stdin_stdout()?;
    
    // 注意：以下交互式功能在自动化环境中可能无法正常工作
    // 在实际使用时请取消注释
    
    /*
    // 多行输入
    read_multiple_lines()?;
    
    // 密码输入
    read_password()?;
    
    // 交互式菜单
    interactive_menu()?;
    
    // 输入验证
    input_validation_demo()?;
    */
    
    // 错误输出演示
    error_output_demo()?;
    
    println!("标准输入输出测试完成");
    
    Ok(())
}
```

## 实际应用示例

### 日志系统
```rust
use std::fs::{File, OpenOptions};
use std::io::{self, Write, BufWriter};
use std::path::Path;
use std::time::{SystemTime, UNIX_EPOCH};

#[derive(Debug, Clone, Copy)]
enum LogLevel {
    Debug,
    Info,
    Warning,
    Error,
}

impl LogLevel {
    fn as_str(&self) -> &'static str {
        match self {
            LogLevel::Debug => "DEBUG",
            LogLevel::Info => "INFO",
            LogLevel::Warning => "WARN",
            LogLevel::Error => "ERROR",
        }
    }
    
    fn color_code(&self) -> &'static str {
        match self {
            LogLevel::Debug => "\x1b[36m",    // 青色
            LogLevel::Info => "\x1b[32m",     // 绿色
            LogLevel::Warning => "\x1b[33m",  // 黄色
            LogLevel::Error => "\x1b[31m",    // 红色
        }
    }
}

struct Logger {
    file_writer: Option<BufWriter<File>>,
    console_output: bool,
    min_level: LogLevel,
    use_colors: bool,
}

impl Logger {
    fn new() -> Self {
        Logger {
            file_writer: None,
            console_output: true,
            min_level: LogLevel::Info,
            use_colors: true,
        }
    }
    
    fn with_file<P: AsRef<Path>>(mut self, path: P) -> io::Result<Self> {
        let file = OpenOptions::new()
            .create(true)
            .append(true)
            .open(path)?;
        
        self.file_writer = Some(BufWriter::new(file));
        Ok(self)
    }
    
    fn with_console(mut self, enabled: bool) -> Self {
        self.console_output = enabled;
        self
    }
    
    fn with_min_level(mut self, level: LogLevel) -> Self {
        self.min_level = level;
        self
    }
    
    fn with_colors(mut self, enabled: bool) -> Self {
        self.use_colors = enabled;
        self
    }
    
    fn should_log(&self, level: LogLevel) -> bool {
        match (self.min_level, level) {
            (LogLevel::Debug, _) => true,
            (LogLevel::Info, LogLevel::Debug) => false,
            (LogLevel::Info, _) => true,
            (LogLevel::Warning, LogLevel::Debug | LogLevel::Info) => false,
            (LogLevel::Warning, _) => true,
            (LogLevel::Error, LogLevel::Error) => true,
            (LogLevel::Error, _) => false,
        }
    }
    
    fn log(&mut self, level: LogLevel, message: &str) -> io::Result<()> {
        if !self.should_log(level) {
            return Ok(());
        }
        
        let timestamp = SystemTime::now()
            .duration_since(UNIX_EPOCH)
            .unwrap()
            .as_secs();
        
        let formatted_message = format!(
            "[{}] [{}] {}",
            timestamp,
            level.as_str(),
            message
        );
        
        // 写入文件
        if let Some(ref mut writer) = self.file_writer {
            writeln!(writer, "{}", formatted_message)?;
            writer.flush()?;
        }
        
        // 输出到控制台
        if self.console_output {
            if self.use_colors {
                println!("{}{}[0m", level.color_code(), formatted_message);
            } else {
                println!("{}", formatted_message);
            }
        }
        
        Ok(())
    }
    
    fn debug(&mut self, message: &str) -> io::Result<()> {
        self.log(LogLevel::Debug, message)
    }
    
    fn info(&mut self, message: &str) -> io::Result<()> {
        self.log(LogLevel::Info, message)
    }
    
    fn warning(&mut self, message: &str) -> io::Result<()> {
        self.log(LogLevel::Warning, message)
    }
    
    fn error(&mut self, message: &str) -> io::Result<()> {
        self.log(LogLevel::Error, message)
    }
}

impl Drop for Logger {
    fn drop(&mut self) {
        if let Some(ref mut writer) = self.file_writer {
            let _ = writer.flush();
        }
    }
}

// 日志轮转功能
struct RotatingLogger {
    base_path: String,
    max_file_size: u64,
    max_files: usize,
    current_logger: Logger,
    current_size: u64,
}

impl RotatingLogger {
    fn new(base_path: &str, max_file_size: u64, max_files: usize) -> io::Result<Self> {
        let current_path = format!("{}.0", base_path);
        let logger = Logger::new()
            .with_file(&current_path)?
            .with_console(true);
        
        let current_size = if Path::new(&current_path).exists() {
            std::fs::metadata(&current_path)?.len()
        } else {
            0
        };
        
        Ok(RotatingLogger {
            base_path: base_path.to_string(),
            max_file_size,
            max_files,
            current_logger: logger,
            current_size,
        })
    }
    
    fn rotate_if_needed(&mut self) -> io::Result<()> {
        if self.current_size >= self.max_file_size {
            self.rotate_files()?;
        }
        Ok(())
    }
    
    fn rotate_files(&mut self) -> io::Result<()> {
        // 删除最老的文件
        let oldest_file = format!("{}.{}", self.base_path, self.max_files - 1);
        if Path::new(&oldest_file).exists() {
            std::fs::remove_file(&oldest_file)?;
        }
        
        // 重命名现有文件
        for i in (1..self.max_files).rev() {
            let old_name = format!("{}.{}", self.base_path, i - 1);
            let new_name = format!("{}.{}", self.base_path, i);
            
            if Path::new(&old_name).exists() {
                std::fs::rename(&old_name, &new_name)?;
            }
        }
        
        // 创建新的日志文件
        let new_path = format!("{}.0", self.base_path);
        self.current_logger = Logger::new()
            .with_file(&new_path)?
            .with_console(true);
        self.current_size = 0;
        
        Ok(())
    }
    
    fn log(&mut self, level: LogLevel, message: &str) -> io::Result<()> {
        self.rotate_if_needed()?;
        
        let message_size = message.len() as u64 + 50; // 估算格式化后的大小
        self.current_size += message_size;
        
        self.current_logger.log(level, message)
    }
}

fn main() -> io::Result<()> {
    println!("=== 日志系统测试 ===");
    
    // 基本日志记录
    let mut logger = Logger::new()
        .with_file("app.log")?
        .with_min_level(LogLevel::Debug)
        .with_colors(true);
    
    logger.debug("这是调试信息")?;
    logger.info("应用程序启动")?;
    logger.warning("这是一个警告")?;
    logger.error("发生了错误")?;
    
    // 模拟应用程序运行
    for i in 0..10 {
        logger.info(&format!("处理任务 {}", i))?;
        
        if i % 3 == 0 {
            logger.warning(&format!("任务 {} 需要注意", i))?;
        }
        
        if i == 7 {
            logger.error(&format!("任务 {} 失败", i))?;
        }
    }
    
    logger.info("应用程序结束")?;
    
    // 测试轮转日志
    println!("\n=== 轮转日志测试 ===");
    let mut rotating_logger = RotatingLogger::new("rotating.log", 200, 3)?;
    
    for i in 0..50 {
        rotating_logger.log(
            LogLevel::Info,
            &format!("这是一条比较长的日志消息，用于测试日志轮转功能 - 消息 {}", i)
        )?;
    }
    
    // 检查生成的日志文件
    println!("生成的日志文件:");
    for i in 0..3 {
        let filename = format!("rotating.log.{}", i);
        if Path::new(&filename).exists() {
            let size = std::fs::metadata(&filename)?.len();
            println!("  {}: {} 字节", filename, size);
        }
    }
    
    // 读取并显示主日志文件内容
    if Path::new("app.log").exists() {
        println!("\n=== 主日志文件内容 ===");
        let content = std::fs::read_to_string("app.log")?;
        println!("{}", content);
    }
    
    // 清理测试文件
    let log_files = ["app.log", "rotating.log.0", "rotating.log.1", "rotating.log.2"];
    for file in &log_files {
        if Path::new(file).exists() {
            std::fs::remove_file(file)?;
        }
    }
    
    println!("日志系统测试完成");
    
    Ok(())
}
```

### 配置文件管理器
```rust
use std::collections::HashMap;
use std::fs::{File, OpenOptions};
use std::io::{self, Read, Write, BufReader, BufRead};
use std::path::Path;

#[derive(Debug, Clone)]
enum ConfigValue {
    String(String),
    Integer(i64),
    Float(f64),
    Boolean(bool),
    Array(Vec<ConfigValue>),
}

impl ConfigValue {
    fn as_string(&self) -> Option<&str> {
        match self {
            ConfigValue::String(s) => Some(s),
            _ => None,
        }
    }
    
    fn as_integer(&self) -> Option<i64> {
        match self {
            ConfigValue::Integer(i) => Some(*i),
            _ => None,
        }
    }
    
    fn as_float(&self) -> Option<f64> {
        match self {
            ConfigValue::Float(f) => Some(*f),
            _ => None,
        }
    }
    
    fn as_boolean(&self) -> Option<bool> {
        match self {
            ConfigValue::Boolean(b) => Some(*b),
            _ => None,
        }
    }
    
    fn as_array(&self) -> Option<&Vec<ConfigValue>> {
        match self {
            ConfigValue::Array(arr) => Some(arr),
            _ => None,
        }
    }
    
    fn to_string_representation(&self) -> String {
        match self {
            ConfigValue::String(s) => format!("\"{}\"", s),
            ConfigValue::Integer(i) => i.to_string(),
            ConfigValue::Float(f) => f.to_string(),
            ConfigValue::Boolean(b) => b.to_string(),
            ConfigValue::Array(arr) => {
                let items: Vec<String> = arr.iter()
                    .map(|v| v.to_string_representation())
                    .collect();
                format!("[{}]", items.join(", "))
            }
        }
    }
}

struct ConfigManager {
    data: HashMap<String, ConfigValue>,
    file_path: Option<String>,
}

impl ConfigManager {
    fn new() -> Self {
        ConfigManager {
            data: HashMap::new(),
            file_path: None,
        }
    }
    
    fn with_file<P: AsRef<Path>>(mut self, path: P) -> Self {
        self.file_path = Some(path.as_ref().to_string_lossy().to_string());
        self
    }
    
    // 加载配置文件
    fn load(&mut self) -> io::Result<()> {
        if let Some(ref path) = self.file_path {
            if Path::new(path).exists() {
                let file = File::open(path)?;
                let reader = BufReader::new(file);
                
                for line_result in reader.lines() {
                    let line = line_result?;
                    let line = line.trim();
                    
                    // 跳过空行和注释
                    if line.is_empty() || line.starts_with('#') {
                        continue;
                    }
                    
                    // 解析键值对
                    if let Some(eq_pos) = line.find('=') {
                        let key = line[..eq_pos].trim().to_string();
                        let value_str = line[eq_pos + 1..].trim();
                        
                        if let Some(value) = self.parse_value(value_str) {
                            self.data.insert(key, value);
                        }
                    }
                }
            }
        }
        
        Ok(())
    }
    
    // 保存配置文件
    fn save(&self) -> io::Result<()> {
        if let Some(ref path) = self.file_path {
            let mut file = File::create(path)?;
            
            // 写入文件头注释
            writeln!(file, "# 配置文件")?;
            writeln!(file, "# 自动生成，请谨慎手动编辑")?;
            writeln!(file)?;
            
            // 写入配置项
            let mut keys: Vec<_> = self.data.keys().collect();
            keys.sort();
            
            for key in keys {
                if let Some(value) = self.data.get(key) {
                    writeln!(file, "{} = {}", key, value.to_string_representation())?;
                }
            }
        }
        
        Ok(())
    }
    
    // 解析配置值
    fn parse_value(&self, value_str: &str) -> Option<ConfigValue> {
        let value_str = value_str.trim();
        
        // 字符串值（带引号）
        if value_str.starts_with('"') && value_str.ends_with('"') {
            let content = &value_str[1..value_str.len()-1];
            return Some(ConfigValue::String(content.to_string()));
        }
        
        // 布尔值
        match value_str.to_lowercase().as_str() {
            "true" => return Some(ConfigValue::Boolean(true)),
            "false" => return Some(ConfigValue::Boolean(false)),
            _ => {}
        }
        
        // 数组值
        if value_str.starts_with('[') && value_str.ends_with(']') {
            let content = &value_str[1..value_str.len()-1];
            let mut array = Vec::new();
            
            for item in content.split(',') {
                if let Some(parsed_item) = self.parse_value(item.trim()) {
                    array.push(parsed_item);
                }
            }
            
            return Some(ConfigValue::Array(array));
        }
        
        // 整数值
        if let Ok(int_val) = value_str.parse::<i64>() {
            return Some(ConfigValue::Integer(int_val));
        }
        
        // 浮点数值
        if let Ok(float_val) = value_str.parse::<f64>() {
            return Some(ConfigValue::Float(float_val));
        }
        
        // 默认作为字符串处理
        Some(ConfigValue::String(value_str.to_string()))
    }
    
    // 设置配置值
    fn set<K: Into<String>>(&mut self, key: K, value: ConfigValue) {
        self.data.insert(key.into(), value);
    }
    
    // 获取配置值
    fn get(&self, key: &str) -> Option<&ConfigValue> {
        self.data.get(key)
    }
    
    // 获取字符串配置
    fn get_string(&self, key: &str) -> Option<&str> {
        self.get(key)?.as_string()
    }
    
    // 获取整数配置
    fn get_integer(&self, key: &str) -> Option<i64> {
        self.get(key)?.as_integer()
    }
    
    // 获取浮点数配置
    fn get_float(&self, key: &str) -> Option<f64> {
        self.get(key)?.as_float()
    }
    
    // 获取布尔配置
    fn get_boolean(&self, key: &str) -> Option<bool> {
        self.get(key)?.as_boolean()
    }
    
    // 获取数组配置
    fn get_array(&self, key: &str) -> Option<&Vec<ConfigValue>> {
        self.get(key)?.as_array()
    }
    
    // 获取带默认值的配置
    fn get_string_or(&self, key: &str, default: &str) -> String {
        self.get_string(key).unwrap_or(default).to_string()
    }
    
    fn get_integer_or(&self, key: &str, default: i64) -> i64 {
        self.get_integer(key).unwrap_or(default)
    }
    
    fn get_boolean_or(&self, key: &str, default: bool) -> bool {
        self.get_boolean(key).unwrap_or(default)
    }
    
    // 删除配置项
    fn remove(&mut self, key: &str) -> Option<ConfigValue> {
        self.data.remove(key)
    }
    
    // 列出所有配置项
    fn list_all(&self) -> Vec<(&String, &ConfigValue)> {
        let mut items: Vec<_> = self.data.iter().collect();
        items.sort_by_key(|(k, _)| *k);
        items
    }
    
    // 检查配置项是否存在
    fn contains(&self, key: &str) -> bool {
        self.data.contains_key(key)
    }
    
    // 清空所有配置
    fn clear(&mut self) {
        self.data.clear();
    }
    
    // 合并另一个配置
    fn merge(&mut self, other: &ConfigManager) {
        for (key, value) in &other.data {
            self.data.insert(key.clone(), value.clone());
        }
    }
}

// 应用程序配置结构
struct AppConfig {
    manager: ConfigManager,
}

impl AppConfig {
    fn new(config_file: &str) -> io::Result<Self> {
        let mut manager = ConfigManager::new().with_file(config_file);
        manager.load()?;
        
        Ok(AppConfig { manager })
    }
    
    fn ensure_defaults(&mut self) {
        // 设置默认配置值
        if !self.manager.contains("app_name") {
            self.manager.set("app_name", ConfigValue::String("MyApp".to_string()));
        }
        
        if !self.manager.contains("version") {
            self.manager.set("version", ConfigValue::String("1.0.0".to_string()));
        }
        
        if !self.manager.contains("debug_mode") {
            self.manager.set("debug_mode", ConfigValue::Boolean(false));
        }
        
        if !self.manager.contains("max_connections") {
            self.manager.set("max_connections", ConfigValue::Integer(100));
        }
        
        if !self.manager.contains("timeout") {
            self.manager.set("timeout", ConfigValue::Float(30.0));
        }
        
        if !self.manager.contains("allowed_hosts") {
            self.manager.set("allowed_hosts", ConfigValue::Array(vec![
                ConfigValue::String("localhost".to_string()),
                ConfigValue::String("127.0.0.1".to_string()),
            ]));
        }
    }
    
    fn save(&self) -> io::Result<()> {
        self.manager.save()
    }
    
    fn display_config(&self) {
        println!("当前配置:");
        for (key, value) in self.manager.list_all() {
            println!("  {} = {}", key, value.to_string_representation());
        }
    }
    
    // 获取应用程序特定的配置
    fn app_name(&self) -> String {
        self.manager.get_string_or("app_name", "Unknown")
    }
    
    fn version(&self) -> String {
        self.manager.get_string_or("version", "0.0.0")
    }
    
    fn is_debug_mode(&self) -> bool {
        self.manager.get_boolean_or("debug_mode", false)
    }
    
    fn max_connections(&self) -> i64 {
        self.manager.get_integer_or("max_connections", 10)
    }
    
    fn timeout(&self) -> f64 {
        self.manager.get_float("timeout").unwrap_or(30.0)
    }
    
    fn allowed_hosts(&self) -> Vec<String> {
        if let Some(array) = self.manager.get_array("allowed_hosts") {
            array.iter()
                .filter_map(|v| v.as_string())
                .map(|s| s.to_string())
                .collect()
        } else {
            vec!["localhost".to_string()]
        }
    }
}

fn main() -> io::Result<()> {
    println!("=== 配置文件管理器测试 ===");
    
    // 创建应用程序配置
    let mut app_config = AppConfig::new("app.conf")?;
    app_config.ensure_defaults();
    
    println!("默认配置:");
    app_config.display_config();
    
    // 修改一些配置
    app_config.manager.set("debug_mode", ConfigValue::Boolean(true));
    app_config.manager.set("max_connections", ConfigValue::Integer(200));
    app_config.manager.set("custom_setting", ConfigValue::String("自定义值".to_string()));
    
    println!("\n修改后的配置:");
    app_config.display_config();
    
    // 保存配置
    app_config.save()?;
    println!("\n配置已保存到文件");
    
    // 重新加载配置验证
    let reloaded_config = AppConfig::new("app.conf")?;
    println!("\n重新加载的配置:");
    reloaded_config.display_config();
    
    // 使用配置
    println!("\n应用程序信息:");
    println!("  名称: {}", reloaded_config.app_name());
    println!("  版本: {}", reloaded_config.version());
    println!("  调试模式: {}", reloaded_config.is_debug_mode());
    println!("  最大连接数: {}", reloaded_config.max_connections());
    println!("  超时时间: {:.1} 秒", reloaded_config.timeout());
    println!("  允许的主机: {:?}", reloaded_config.allowed_hosts());
    
    // 显示配置文件内容
    if Path::new("app.conf").exists() {
        println!("\n配置文件内容:");
        let content = std::fs::read_to_string("app.conf")?;
        println!("{}", content);
    }
    
    // 清理
    std::fs::remove_file("app.conf")?;
    
    println!("配置文件管理器测试完成");
    
    Ok(())
}
```

## 总结

### 文件 IO 的核心概念
1. **错误处理** - 所有 IO 操作都返回 `Result` 类型
2. **缓冲 IO** - 使用 `BufReader` 和 `BufWriter` 提高性能
3. **资源管理** - 文件句柄自动关闭（RAII）
4. **路径处理** - 使用 `Path` 和 `PathBuf` 进行路径操作

### 最佳实践
```rust
// 1. 使用 ? 操作符简化错误处理
fn read_config() -> io::Result<String> {
    std::fs::read_to_string("config.txt")
}

// 2. 使用缓冲 IO 处理大文件
fn process_large_file() -> io::Result<()> {
    let file = File::open("large.txt")?;
    let reader = BufReader::new(file);
    
    for line in reader.lines() {
        let line = line?;
        // 处理每一行
    }
    
    Ok(())
}

// 3. 使用 RAII 确保资源清理
fn safe_file_operation() -> io::Result<()> {
    let mut file = File::create("temp.txt")?;
    file.write_all(b"data")?;
    // 文件在作用域结束时自动关闭
    Ok(())
}
```

### 性能优化
- **使用缓冲 IO** - 减少系统调用次数
- **选择合适的缓冲区大小** - 根据数据特点调整
- **批量操作** - 一次处理多个文件或大块数据
- **异步 IO** - 对于高并发场景使用 `tokio`

### 设计原则
- **安全性** - 编译时检查防止资源泄露
- **性能** - 零成本抽象和高效的缓冲机制
- **可组合性** - trait 系统提供灵活的 IO 抽象
- **跨平台** - 统一的 API 处理不同操作系统差异

## 下一节预告

下一节我们将学习 **Rust 集合与字符串** - 深入了解 Vec、HashMap、HashSet 等集合类型和字符串处理！

---
*记住：良好的 IO 处理是系统编程的基础，Rust 的 IO 系统既安全又高效！*