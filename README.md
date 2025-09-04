# Rust 编程教程系列 🦀

[![Rust](https://img.shields.io/badge/Rust-1.70+-orange.svg)](https://www.rust-lang.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/username/rust-tutorial-series.svg)](https://github.com/username/rust-tutorial-series/stargazers)

一套完整的 Rust 编程教程系列，专为中文开发者设计，内容简洁明了，新手一看就懂。从基础语法到高级应用，涵盖 Rust 开发的方方面面。

## 📚 教程目录

### 🚀 基础篇 (01-08)
- [01. Rust 输出](01_Rust输出教程.md) - println! 和 print! 宏的使用
- [02. Rust 基础语法](02_Rust基础语法教程.md) - 变量、数据类型、函数基础
- [03. Rust 数据类型](03_Rust数据类型教程.md) - 标量类型、复合类型、类型转换
- [04. Rust 注释](04_Rust注释教程.md) - 行注释、块注释、文档注释
- [05. Rust 函数](05_Rust函数教程.md) - 函数定义、参数、返回值
- [06. Rust 条件语句](06_Rust条件语句教程.md) - if/else、match 表达式
- [07. Rust 循环](07_Rust循环教程.md) - loop、while、for 循环
- [08. Rust 迭代器](08_Rust迭代器教程.md) - 迭代器适配器和消费器

### 🔧 进阶篇 (09-17)
- [09. Rust 闭包](09_Rust闭包教程.md) - 闭包语法、捕获模式、函数 trait
- [10. Rust 所有权](10_Rust所有权教程.md) - 所有权系统、借用、生命周期
- [11. Rust 切片类型](11_Rust切片类型教程.md) - 字符串切片、数组切片
- [12. Rust 结构体](12_Rust结构体教程.md) - 结构体定义、方法、关联函数
- [13. Rust 枚举类](13_Rust枚举类教程.md) - 枚举定义、Option、Result
- [14. Rust 组织管理](14_Rust组织管理教程.md) - 模块、包、crate
- [15. Rust 错误处理](15_Rust错误处理教程.md) - Result 类型、错误传播
- [16. Rust 泛型与特性](16_Rust泛型与特性教程.md) - 泛型、trait、生命周期参数
- [17. Rust 生命周期](17_Rust生命周期教程.md) - 生命周期注解、静态生命周期

### 🏗️ 应用篇 (18-24)
- [18. Rust 文件与 IO](18_Rust文件与IO教程.md) - 文件操作、标准输入输出
- [19. Rust 集合与字符串](19_Rust集合与字符串教程.md) - Vec、HashMap、String
- [20. Rust 面向对象](20_Rust面向对象教程.md) - 封装、继承、多态
- [21. Rust 并发编程](21_Rust并发编程教程.md) - 线程、消息传递、共享状态
- [22. Rust 宏编程](22_Rust宏编程教程.md) - 声明式宏、过程宏
- [23. Rust 智能指针](23_Rust智能指针教程.md) - Box、Rc、Arc、RefCell
- [24. Rust 异步编程](24_Rust异步编程教程.md) - async/await、Future、Stream

### 🌐 实战篇 (25-30)
- [25. Rust 包管理与项目结构](25_Rust包管理与项目结构教程.md) - Cargo、工作空间、发布
- [26. Rust 网络编程](26_Rust网络编程教程.md) - TCP/UDP、TLS、网络工具
- [27. Rust Web 编程](27_Rust Web编程教程.md) - HTTP、WebSocket、gRPC、Web 框架
- [28. Rust 系统编程](28_Rust系统编程教程.md) - 文件系统、进程管理、系统调用
- [29. Rust 数据库编程](29_Rust数据库编程教程.md) - SQL/NoSQL、ORM、连接池
- [30. Rust 跨语言互操作](30_Rust跨语言互操作教程.md) - Go、Python、WebAssembly

## ✨ 特色亮点

### 🎯 新手友好
- **简洁明了**：每个概念都用最简单的方式解释
- **循序渐进**：从基础到高级，逐步深入
- **实例丰富**：大量代码示例和实际应用场景
- **中文教学**：专为中文开发者设计

### 🛠️ 实用导向
- **项目实战**：每章都包含完整的项目示例
- **最佳实践**：涵盖 Rust 开发的最佳实践和常见陷阱
- **性能优化**：关注代码性能和内存安全
- **现代工具**：使用最新的 Rust 生态工具

### 📖 内容全面
- **30 个章节**：覆盖 Rust 开发的各个方面
- **600+ 代码示例**：丰富的实际代码演示
- **100+ 练习题**：巩固学习效果
- **实际项目**：包含多个完整的应用项目

## 🚀 快速开始

### 环境准备

1. **安装 Rust**
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   source ~/.cargo/env
   ```

2. **验证安装**
   ```bash
   rustc --version
   cargo --version
   ```

3. **创建项目**
   ```bash
   cargo new hello_rust
   cd hello_rust
   cargo run
   ```

### 学习路径

#### 🔰 初学者路径 (2-3 周)
```
01 输出 → 02 基础语法 → 03 数据类型 → 04 注释 → 05 函数 
→ 06 条件语句 → 07 循环 → 10 所有权 → 12 结构体 → 13 枚举
```

#### 🎓 进阶路径 (3-4 周)
```
08 迭代器 → 09 闭包 → 11 切片 → 14 组织管理 → 15 错误处理 
→ 16 泛型与特性 → 17 生命周期 → 18 文件与IO → 19 集合与字符串
```

#### 🚀 高级路径 (4-6 周)
```
20 面向对象 → 21 并发编程 → 22 宏编程 → 23 智能指针 
→ 24 异步编程 → 25-30 实战应用
```

## 📋 使用说明

### 阅读建议

1. **按顺序学习**：建议按照章节顺序学习，每个章节都有前置知识要求
2. **动手实践**：每个示例都要亲自运行和修改
3. **完成练习**：认真完成每章的练习题
4. **项目实战**：尝试构建完整的项目应用

### 代码运行

每个教程中的代码都可以直接运行：

```bash
# 创建新项目
cargo new tutorial_example
cd tutorial_example

# 复制代码到 src/main.rs
# 运行代码
cargo run
```

### 依赖管理

部分高级教程需要额外依赖，在 `Cargo.toml` 中添加：

```toml
[dependencies]
tokio = { version = "1.0", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
sqlx = { version = "0.7", features = ["runtime-tokio-rustls", "sqlite"] }
```

## 🎯 学习目标

完成本教程系列后，你将能够：

### 🔧 核心技能
- ✅ 掌握 Rust 语法和核心概念
- ✅ 理解所有权系统和内存安全
- ✅ 熟练使用 Rust 标准库
- ✅ 编写安全、高效的 Rust 代码

### 🏗️ 开发能力
- ✅ 构建命令行工具和系统程序
- ✅ 开发 Web 应用和 API 服务
- ✅ 实现并发和异步程序
- ✅ 进行跨语言互操作

### 🚀 高级应用
- ✅ 性能优化和内存管理
- ✅ 网络编程和分布式系统
- ✅ 数据库操作和 ORM 使用
- ✅ WebAssembly 和前端集成

## 📊 项目统计

| 类别 | 数量 | 说明 |
|------|------|------|
| 教程章节 | 30 个 | 从基础到高级的完整覆盖 |
| 代码示例 | 600+ 个 | 丰富的实际代码演示 |
| 练习题 | 100+ 道 | 巩固学习效果 |
| 实战项目 | 20+ 个 | 完整的应用项目 |
| 总字数 | 50万+ 字 | 详细的技术说明 |

## 🤝 贡献指南

欢迎为本教程系列贡献内容！

### 贡献方式

1. **报告问题**：发现错误或改进建议，请提交 Issue
2. **修复错误**：修复文档中的错误，提交 Pull Request
3. **添加内容**：补充新的示例或练习题
4. **翻译工作**：帮助翻译成其他语言

### 贡献流程

```bash
# 1. Fork 本仓库
# 2. 创建特性分支
git checkout -b feature/new-tutorial

# 3. 提交更改
git commit -m "添加新的教程内容"

# 4. 推送到分支
git push origin feature/new-tutorial

# 5. 创建 Pull Request
```

### 内容规范

- **简洁明了**：保持代码和说明的简洁性
- **实用导向**：专注于实际应用场景
- **中文优先**：使用中文进行说明和注释
- **代码规范**：遵循 Rust 官方代码规范

## 📞 联系方式

- **GitHub Issues**：[提交问题和建议](https://github.com/username/rust-tutorial-series/issues)
- **讨论区**：[参与社区讨论](https://github.com/username/rust-tutorial-series/discussions)
- **邮箱**：your-email@example.com

## 📄 许可证

本项目采用 [MIT 许可证](LICENSE)，你可以自由使用、修改和分发。

## 🙏 致谢

感谢以下项目和社区的支持：

- [Rust 官方文档](https://doc.rust-lang.org/)
- [Rust 程序设计语言](https://kaisery.github.io/trpl-zh-cn/)
- [Rust By Example](https://rustwiki.org/zh-CN/rust-by-example/)
- [Rustlings](https://github.com/rust-lang/rustlings)

## ⭐ 支持项目

如果这个教程系列对你有帮助，请：

- ⭐ 给项目点个 Star
- 🍴 Fork 并分享给更多人
- 📢 推荐给你的朋友和同事
- 💬 在社交媒体上分享

---

<div align="center">

**让我们一起学习 Rust，构建更安全、更快速的软件！** 🦀

[开始学习](01_Rust输出教程.md) | [加入讨论](https://github.com/username/rust-tutorial-series/discussions) | [报告问题](https://github.com/username/rust-tutorial-series/issues)

</div>