# Rust 教程 19：集合与字符串

## 集合与字符串概述

Rust 标准库提供了丰富的集合类型，用于存储和操作多个值。主要的集合类型包括：
- **Vec<T>** - 动态数组
- **HashMap<K, V>** - 哈希映射
- **HashSet<T>** - 哈希集合
- **BTreeMap<K, V>** - 有序映射
- **BTreeSet<T>** - 有序集合
- **VecDeque<T>** - 双端队列

字符串处理是编程中的重要部分，Rust 提供了 `String` 和 `&str` 两种主要的字符串类型。

```rust
use std::collections::{HashMap, HashSet, BTreeMap, VecDeque};

fn collections_overview() {
    // 动态数组
    let mut vec = Vec::new();
    vec.push(1);
    vec.push(2);
    vec.push(3);
    
    // 哈希映射
    let mut map = HashMap::new();
    map.insert("key1", "value1");
    map.insert("key2", "value2");
    
    // 哈希集合
    let mut set = HashSet::new();
    set.insert("item1");
    set.insert("item2");
    
    // 字符串
    let string = String::from("Hello, Rust!");
    let str_slice = "Hello, World!";
    
    println!("Vec: {:?}", vec);
    println!("HashMap: {:?}", map);
    println!("HashSet: {:?}", set);
    println!("String: {}", string);
    println!("&str: {}", str_slice);
}

fn main() {
    collections_overview();
}
```

## Vec<T> - 动态数组

### 基础操作
```rust
fn vec_basic_operations() {
    println!("=== Vec 基础操作 ===");
    
    // 创建 Vec 的多种方式
    let mut vec1: Vec<i32> = Vec::new();
    let mut vec2 = vec![1, 2, 3, 4, 5];
    let mut vec3 = Vec::with_capacity(10);  // 预分配容量
    
    println!("空 Vec: {:?}", vec1);
    println!("宏创建的 Vec: {:?}", vec2);
    println!("预分配容量的 Vec: {:?} (容量: {})", vec3, vec3.capacity());
    
    // 添加元素
    vec1.push(10);
    vec1.push(20);
    vec1.push(30);
    println!("添加元素后: {:?}", vec1);
    
    // 插入元素
    vec1.insert(1, 15);  // 在索引 1 处插入 15
    println!("插入元素后: {:?}", vec1);
    
    // 删除元素
    let removed = vec1.remove(2);  // 删除索引 2 的元素
    println!("删除的元素: {}, 剩余: {:?}", removed, vec1);
    
    let popped = vec1.pop();  // 删除最后一个元素
    println!("弹出的元素: {:?}, 剩余: {:?}", popped, vec1);
    
    // 访问元素
    println!("第一个元素: {}", vec2[0]);
    println!("安全访问第二个元素: {:?}", vec2.get(1));
    println!("安全访问不存在的元素: {:?}", vec2.get(10));
    
    // 修改元素
    vec2[0] = 100;
    println!("修改后: {:?}", vec2);
    
    // 长度和容量
    println!("长度: {}, 容量: {}", vec2.len(), vec2.capacity());
    
    // 清空和收缩
    vec2.clear();
    println!("清空后长度: {}", vec2.len());
    vec2.shrink_to_fit();
    println!("收缩后容量: {}", vec2.capacity());
}

fn vec_iteration() {
    println!("\n=== Vec 迭代 ===");
    
    let vec = vec![1, 2, 3, 4, 5];
    
    // 不可变迭代
    println!("不可变迭代:");
    for item in &vec {
        print!("{} ", item);
    }
    println!();
    
    // 可变迭代
    let mut vec_mut = vec![1, 2, 3, 4, 5];
    println!("可变迭代 (每个元素 * 2):");
    for item in &mut vec_mut {
        *item *= 2;
    }
    println!("{:?}", vec_mut);
    
    // 消费迭代
    println!("消费迭代:");
    for item in vec {  // vec 被移动
        print!("{} ", item);
    }
    println!();
    
    // 使用迭代器方法
    let vec2 = vec![1, 2, 3, 4, 5];
    let doubled: Vec<i32> = vec2.iter().map(|x| x * 2).collect();
    println!("使用 map: {:?}", doubled);
    
    let filtered: Vec<&i32> = vec2.iter().filter(|&&x| x > 2).collect();
    println!("使用 filter: {:?}", filtered);
    
    let sum: i32 = vec2.iter().sum();
    println!("求和: {}", sum);
}

fn vec_advanced_operations() {
    println!("\n=== Vec 高级操作 ===");
    
    let mut vec1 = vec![1, 2, 3];
    let mut vec2 = vec![4, 5, 6];
    
    // 连接向量
    vec1.append(&mut vec2);
    println!("连接后 vec1: {:?}", vec1);
    println!("连接后 vec2: {:?}", vec2);  // vec2 被清空
    
    // 扩展向量
    let mut vec3 = vec![1, 2, 3];
    vec3.extend(vec![4, 5, 6]);
    println!("扩展后: {:?}", vec3);
    
    // 分割向量
    let vec4 = vec![1, 2, 3, 4, 5, 6];
    let (left, right) = vec4.split_at(3);
    println!("分割: 左 {:?}, 右 {:?}", left, right);
    
    // 切片操作
    let slice = &vec4[1..4];
    println!("切片 [1..4]: {:?}", slice);
    
    // 查找元素
    let vec5 = vec![10, 20, 30, 40, 50];
    if let Some(pos) = vec5.iter().position(|&x| x == 30) {
        println!("找到 30 在位置: {}", pos);
    }
    
    // 排序
    let mut vec6 = vec![3, 1, 4, 1, 5, 9, 2, 6];
    vec6.sort();
    println!("排序后: {:?}", vec6);
    
    // 去重
    vec6.dedup();
    println!("去重后: {:?}", vec6);
    
    // 反转
    vec6.reverse();
    println!("反转后: {:?}", vec6);
}

fn main() {
    vec_basic_operations();
    vec_iteration();
    vec_advanced_operations();
}
```

### Vec 性能优化
```rust
use std::time::Instant;

fn vec_performance_tips() {
    println!("=== Vec 性能优化 ===");
    
    // 1. 预分配容量
    let start = Instant::now();
    let mut vec_no_capacity = Vec::new();
    for i in 0..100000 {
        vec_no_capacity.push(i);
    }
    let time_no_capacity = start.elapsed();
    
    let start = Instant::now();
    let mut vec_with_capacity = Vec::with_capacity(100000);
    for i in 0..100000 {
        vec_with_capacity.push(i);
    }
    let time_with_capacity = start.elapsed();
    
    println!("无预分配时间: {:?}", time_no_capacity);
    println!("预分配时间: {:?}", time_with_capacity);
    println!("性能提升: {:.2}x", 
             time_no_capacity.as_nanos() as f64 / time_with_capacity.as_nanos() as f64);
    
    // 2. 批量操作 vs 单个操作
    let data = vec![1, 2, 3, 4, 5];
    
    let start = Instant::now();
    let mut vec_single = Vec::new();
    for &item in &data {
        vec_single.push(item);
    }
    let time_single = start.elapsed();
    
    let start = Instant::now();
    let vec_batch = data.clone();
    let time_batch = start.elapsed();
    
    println!("单个添加时间: {:?}", time_single);
    println!("批量创建时间: {:?}", time_batch);
    
    // 3. 避免不必要的克隆
    let large_strings = vec![
        "很长的字符串1".repeat(1000),
        "很长的字符串2".repeat(1000),
        "很长的字符串3".repeat(1000),
    ];
    
    // 低效：克隆整个向量
    let start = Instant::now();
    let _cloned_vec = large_strings.clone();
    let clone_time = start.elapsed();
    
    // 高效：使用引用
    let start = Instant::now();
    let _ref_vec: Vec<&String> = large_strings.iter().collect();
    let ref_time = start.elapsed();
    
    println!("克隆时间: {:?}", clone_time);
    println!("引用时间: {:?}", ref_time);
}

// 自定义 Vec 包装器
struct OptimizedVec<T> {
    data: Vec<T>,
    growth_factor: f32,
}

impl<T> OptimizedVec<T> {
    fn new() -> Self {
        OptimizedVec {
            data: Vec::new(),
            growth_factor: 1.5,
        }
    }
    
    fn with_capacity(capacity: usize) -> Self {
        OptimizedVec {
            data: Vec::with_capacity(capacity),
            growth_factor: 1.5,
        }
    }
    
    fn push(&mut self, item: T) {
        if self.data.len() == self.data.capacity() {
            let new_capacity = ((self.data.capacity() as f32) * self.growth_factor) as usize;
            self.data.reserve(new_capacity.saturating_sub(self.data.capacity()));
        }
        self.data.push(item);
    }
    
    fn len(&self) -> usize {
        self.data.len()
    }
    
    fn capacity(&self) -> usize {
        self.data.capacity()
    }
    
    fn get(&self, index: usize) -> Option<&T> {
        self.data.get(index)
    }
}

fn main() {
    vec_performance_tips();
    
    // 测试自定义 Vec
    println!("\n=== 自定义 Vec 测试 ===");
    let mut opt_vec = OptimizedVec::new();
    
    for i in 0..10 {
        opt_vec.push(i);
        println!("添加 {}: 长度 {}, 容量 {}", i, opt_vec.len(), opt_vec.capacity());
    }
}
```

## HashMap<K, V> - 哈希映射

### 基础操作
```rust
use std::collections::HashMap;

fn hashmap_basic_operations() {
    println!("=== HashMap 基础操作 ===");
    
    // 创建 HashMap 的多种方式
    let mut map1: HashMap<String, i32> = HashMap::new();
    let mut map2 = HashMap::with_capacity(10);
    
    // 使用宏创建
    let map3: HashMap<&str, i32> = [
        ("apple", 3),
        ("banana", 2),
        ("orange", 5),
    ].iter().cloned().collect();
    
    println!("宏创建的 HashMap: {:?}", map3);
    
    // 插入键值对
    map1.insert("Alice".to_string(), 25);
    map1.insert("Bob".to_string(), 30);
    map1.insert("Charlie".to_string(), 35);
    
    println!("插入后: {:?}", map1);
    
    // 访问值
    if let Some(age) = map1.get("Alice") {
        println!("Alice 的年龄: {}", age);
    }
    
    println!("Bob 的年龄: {:?}", map1.get("Bob"));
    println!("David 的年龄: {:?}", map1.get("David"));
    
    // 修改值
    map1.insert("Alice".to_string(), 26);  // 覆盖现有值
    println!("修改 Alice 年龄后: {:?}", map1.get("Alice"));
    
    // 条件插入
    map1.entry("David".to_string()).or_insert(28);
    map1.entry("Alice".to_string()).or_insert(99);  // 不会覆盖
    
    println!("条件插入后: {:?}", map1);
    
    // 删除键值对
    let removed = map1.remove("Charlie");
    println!("删除的值: {:?}", removed);
    println!("删除后: {:?}", map1);
    
    // 检查键是否存在
    println!("包含 Alice: {}", map1.contains_key("Alice"));
    println!("包含 Charlie: {}", map1.contains_key("Charlie"));
    
    // 长度
    println!("HashMap 长度: {}", map1.len());
    println!("HashMap 是否为空: {}", map1.is_empty());
}

fn hashmap_iteration() {
    println!("\n=== HashMap 迭代 ===");
    
    let mut map: HashMap<&str, i32> = HashMap::new();
    map.insert("apple", 3);
    map.insert("banana", 2);
    map.insert("orange", 5);
    
    // 迭代键值对
    println!("迭代键值对:");
    for (key, value) in &map {
        println!("  {}: {}", key, value);
    }
    
    // 迭代键
    println!("迭代键:");
    for key in map.keys() {
        print!("{} ", key);
    }
    println!();
    
    // 迭代值
    println!("迭代值:");
    for value in map.values() {
        print!("{} ", value);
    }
    println!();
    
    // 可变迭代值
    println!("可变迭代 (每个值 * 2):");
    for value in map.values_mut() {
        *value *= 2;
    }
    println!("{:?}", map);
    
    // 消费迭代
    println!("消费迭代:");
    for (key, value) in map {  // map 被移动
        println!("  {}: {}", key, value);
    }
}

fn hashmap_advanced_operations() {
    println!("\n=== HashMap 高级操作 ===");
    
    let mut scores: HashMap<String, i32> = HashMap::new();
    
    // Entry API 的高级用法
    let team_names = vec!["Blue", "Yellow", "Red", "Blue", "Yellow", "Blue"];
    
    for team in team_names {
        let counter = scores.entry(team.to_string()).or_insert(0);
        *counter += 1;
    }
    
    println!("团队计数: {:?}", scores);
    
    // 复杂的 entry 操作
    let mut word_count: HashMap<String, usize> = HashMap::new();
    let text = "hello world hello rust world rust";
    
    for word in text.split_whitespace() {
        *word_count.entry(word.to_string()).or_insert(0) += 1;
    }
    
    println!("单词计数: {:?}", word_count);
    
    // 合并两个 HashMap
    let mut map1: HashMap<&str, i32> = [("a", 1), ("b", 2)].iter().cloned().collect();
    let map2: HashMap<&str, i32> = [("b", 3), ("c", 4)].iter().cloned().collect();
    
    for (key, value) in map2 {
        *map1.entry(key).or_insert(0) += value;
    }
    
    println!("合并后: {:?}", map1);
    
    // 根据值排序
    let mut count_vec: Vec<(&String, &usize)> = word_count.iter().collect();
    count_vec.sort_by(|a, b| b.1.cmp(a.1));  // 按值降序排序
    
    println!("按计数排序的单词:");
    for (word, count) in count_vec {
        println!("  {}: {}", word, count);
    }
    
    // 过滤和转换
    let filtered: HashMap<String, usize> = word_count
        .into_iter()
        .filter(|(_, &count)| count > 1)
        .collect();
    
    println!("出现次数 > 1 的单词: {:?}", filtered);
}

fn main() {
    hashmap_basic_operations();
    hashmap_iteration();
    hashmap_advanced_operations();
}
```

### 自定义哈希和相等性
```rust
use std::collections::HashMap;
use std::hash::{Hash, Hasher};
use std::collections::hash_map::DefaultHasher;

// 自定义结构体作为 HashMap 的键
#[derive(Debug, Clone)]
struct Person {
    name: String,
    age: u32,
}

// 实现 PartialEq 和 Eq
impl PartialEq for Person {
    fn eq(&self, other: &Self) -> bool {
        self.name == other.name  // 只根据姓名判断相等
    }
}

impl Eq for Person {}

// 实现 Hash
impl Hash for Person {
    fn hash<H: Hasher>(&self, state: &mut H) {
        self.name.hash(state);  // 只根据姓名计算哈希
    }
}

// 案例敏感的字符串包装器
#[derive(Debug, Clone)]
struct CaseInsensitiveString(String);

impl PartialEq for CaseInsensitiveString {
    fn eq(&self, other: &Self) -> bool {
        self.0.to_lowercase() == other.0.to_lowercase()
    }
}

impl Eq for CaseInsensitiveString {}

impl Hash for CaseInsensitiveString {
    fn hash<H: Hasher>(&self, state: &mut H) {
        self.0.to_lowercase().hash(state);
    }
}

fn custom_hash_demo() {
    println!("=== 自定义哈希演示 ===");
    
    // 使用自定义 Person 作为键
    let mut person_scores: HashMap<Person, i32> = HashMap::new();
    
    let alice1 = Person { name: "Alice".to_string(), age: 25 };
    let alice2 = Person { name: "Alice".to_string(), age: 30 };  // 不同年龄
    let bob = Person { name: "Bob".to_string(), age: 28 };
    
    person_scores.insert(alice1.clone(), 95);
    person_scores.insert(bob.clone(), 87);
    
    // alice2 和 alice1 被认为是相同的键（因为姓名相同）
    person_scores.insert(alice2.clone(), 98);
    
    println!("Person 分数: {:?}", person_scores);
    println!("Alice 的分数: {:?}", person_scores.get(&alice1));
    
    // 使用大小写不敏感的字符串
    let mut case_insensitive_map: HashMap<CaseInsensitiveString, i32> = HashMap::new();
    
    case_insensitive_map.insert(CaseInsensitiveString("Hello".to_string()), 1);
    case_insensitive_map.insert(CaseInsensitiveString("HELLO".to_string()), 2);  // 覆盖前一个
    case_insensitive_map.insert(CaseInsensitiveString("world".to_string()), 3);
    
    println!("大小写不敏感 Map: {:?}", case_insensitive_map);
    
    // 查找时也是大小写不敏感的
    let key = CaseInsensitiveString("hello".to_string());
    println!("查找 'hello': {:?}", case_insensitive_map.get(&key));
}

// 哈希性能分析
fn hash_performance_analysis() {
    println!("\n=== 哈希性能分析 ===");
    
    // 比较不同类型键的性能
    use std::time::Instant;
    
    // 字符串键
    let start = Instant::now();
    let mut string_map: HashMap<String, i32> = HashMap::new();
    for i in 0..10000 {
        string_map.insert(format!("key_{}", i), i);
    }
    let string_time = start.elapsed();
    
    // 整数键
    let start = Instant::now();
    let mut int_map: HashMap<i32, i32> = HashMap::new();
    for i in 0..10000 {
        int_map.insert(i, i);
    }
    let int_time = start.elapsed();
    
    println!("字符串键插入时间: {:?}", string_time);
    println!("整数键插入时间: {:?}", int_time);
    
    // 查找性能
    let start = Instant::now();
    for i in 0..1000 {
        let _ = string_map.get(&format!("key_{}", i));
    }
    let string_lookup_time = start.elapsed();
    
    let start = Instant::now();
    for i in 0..1000 {
        let _ = int_map.get(&i);
    }
    let int_lookup_time = start.elapsed();
    
    println!("字符串键查找时间: {:?}", string_lookup_time);
    println!("整数键查找时间: {:?}", int_lookup_time);
}

fn main() {
    custom_hash_demo();
    hash_performance_analysis();
}
```

## HashSet<T> - 哈希集合

### 基础操作和集合运算
```rust
use std::collections::HashSet;

fn hashset_basic_operations() {
    println!("=== HashSet 基础操作 ===");
    
    // 创建 HashSet
    let mut set1: HashSet<i32> = HashSet::new();
    let mut set2: HashSet<&str> = HashSet::with_capacity(10);
    
    // 使用宏创建
    let set3: HashSet<i32> = [1, 2, 3, 4, 5].iter().cloned().collect();
    println!("宏创建的 HashSet: {:?}", set3);
    
    // 插入元素
    set1.insert(1);
    set1.insert(2);
    set1.insert(3);
    set1.insert(2);  // 重复元素不会被添加
    
    println!("插入后: {:?}", set1);
    println!("长度: {}", set1.len());
    
    // 检查元素是否存在
    println!("包含 2: {}", set1.contains(&2));
    println!("包含 5: {}", set1.contains(&5));
    
    // 删除元素
    let removed = set1.remove(&2);
    println!("删除 2: {}, 剩余: {:?}", removed, set1);
    
    // 清空集合
    let mut temp_set = set1.clone();
    temp_set.clear();
    println!("清空后长度: {}", temp_set.len());
}

fn hashset_set_operations() {
    println!("\n=== HashSet 集合运算 ===");
    
    let set_a: HashSet<i32> = [1, 2, 3, 4, 5].iter().cloned().collect();
    let set_b: HashSet<i32> = [4, 5, 6, 7, 8].iter().cloned().collect();
    
    println!("集合 A: {:?}", set_a);
    println!("集合 B: {:?}", set_b);
    
    // 并集
    let union: HashSet<i32> = set_a.union(&set_b).cloned().collect();
    println!("并集 A ∪ B: {:?}", union);
    
    // 交集
    let intersection: HashSet<i32> = set_a.intersection(&set_b).cloned().collect();
    println!("交集 A ∩ B: {:?}", intersection);
    
    // 差集
    let difference: HashSet<i32> = set_a.difference(&set_b).cloned().collect();
    println!("差集 A - B: {:?}", difference);
    
    // 对称差集
    let symmetric_difference: HashSet<i32> = set_a.symmetric_difference(&set_b).cloned().collect();
    println!("对称差集 A △ B: {:?}", symmetric_difference);
    
    // 子集和超集检查
    let set_c: HashSet<i32> = [2, 3].iter().cloned().collect();
    println!("集合 C: {:?}", set_c);
    println!("C 是 A 的子集: {}", set_c.is_subset(&set_a));
    println!("A 是 C 的超集: {}", set_a.is_superset(&set_c));
    println!("A 和 B 是否不相交: {}", set_a.is_disjoint(&set_b));
}

fn hashset_practical_examples() {
    println!("\n=== HashSet 实际应用 ===");
    
    // 去重
    let numbers = vec![1, 2, 3, 2, 4, 3, 5, 1, 6];
    let unique_numbers: HashSet<i32> = numbers.into_iter().collect();
    println!("去重前: [1, 2, 3, 2, 4, 3, 5, 1, 6]");
    println!("去重后: {:?}", unique_numbers);
    
    // 快速查找
    let valid_ids: HashSet<u32> = (1..=1000).collect();
    
    fn is_valid_id(id: u32, valid_set: &HashSet<u32>) -> bool {
        valid_set.contains(&id)
    }
    
    println!("ID 500 是否有效: {}", is_valid_id(500, &valid_ids));
    println!("ID 1500 是否有效: {}", is_valid_id(1500, &valid_ids));
    
    // 权限系统
    let admin_permissions: HashSet<&str> = 
        ["read", "write", "delete", "admin"].iter().cloned().collect();
    let user_permissions: HashSet<&str> = 
        ["read", "write"].iter().cloned().collect();
    
    fn check_permission(action: &str, permissions: &HashSet<&str>) -> bool {
        permissions.contains(action)
    }
    
    println!("用户可以读取: {}", check_permission("read", &user_permissions));
    println!("用户可以删除: {}", check_permission("delete", &user_permissions));
    println!("管理员可以删除: {}", check_permission("delete", &admin_permissions));
    
    // 标签系统
    let post1_tags: HashSet<&str> = ["rust", "programming", "tutorial"].iter().cloned().collect();
    let post2_tags: HashSet<&str> = ["rust", "web", "backend"].iter().cloned().collect();
    let post3_tags: HashSet<&str> = ["python", "data-science", "tutorial"].iter().cloned().collect();
    
    // 找到共同标签
    let common_tags: HashSet<&str> = post1_tags.intersection(&post2_tags).cloned().collect();
    println!("文章1和文章2的共同标签: {:?}", common_tags);
    
    // 找到所有唯一标签
    let all_tags: HashSet<&str> = post1_tags.union(&post2_tags).cloned()
        .chain(post3_tags.iter().cloned()).collect();
    println!("所有唯一标签: {:?}", all_tags);
}

fn main() {
    hashset_basic_operations();
    hashset_set_operations();
    hashset_practical_examples();
}
```

## BTreeMap 和 BTreeSet - 有序集合

### 有序映射和集合
```rust
use std::collections::{BTreeMap, BTreeSet};

fn btree_collections_demo() {
    println!("=== BTree 集合演示 ===");
    
    // BTreeMap - 有序映射
    let mut btree_map: BTreeMap<i32, &str> = BTreeMap::new();
    btree_map.insert(3, "three");
    btree_map.insert(1, "one");
    btree_map.insert(4, "four");
    btree_map.insert(2, "two");
    
    println!("BTreeMap (自动排序): {:?}", btree_map);
    
    // 范围查询
    let range: BTreeMap<i32, &str> = btree_map.range(2..=3).map(|(&k, &v)| (k, v)).collect();
    println!("范围 [2, 3]: {:?}", range);
    
    // 获取第一个和最后一个
    if let Some((&first_key, &first_value)) = btree_map.first_key_value() {
        println!("第一个: {} -> {}", first_key, first_value);
    }
    
    if let Some((&last_key, &last_value)) = btree_map.last_key_value() {
        println!("最后一个: {} -> {}", last_key, last_value);
    }
    
    // BTreeSet - 有序集合
    let mut btree_set: BTreeSet<i32> = BTreeSet::new();
    btree_set.insert(5);
    btree_set.insert(2);
    btree_set.insert(8);
    btree_set.insert(1);
    btree_set.insert(9);
    
    println!("BTreeSet (自动排序): {:?}", btree_set);
    
    // 范围查询
    let range_set: BTreeSet<i32> = btree_set.range(2..=8).cloned().collect();
    println!("范围 [2, 8]: {:?}", range_set);
    
    // 分割
    let split_set = btree_set.split_off(&5);
    println!("分割后 < 5: {:?}", btree_set);
    println!("分割后 >= 5: {:?}", split_set);
}

// 实际应用：排行榜系统
#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord)]
struct Player {
    score: u32,
    name: String,
}

fn leaderboard_system() {
    println!("\n=== 排行榜系统 ===");
    
    let mut leaderboard: BTreeSet<Player> = BTreeSet::new();
    
    // 添加玩家（按分数自动排序）
    leaderboard.insert(Player { score: 1500, name: "Alice".to_string() });
    leaderboard.insert(Player { score: 1200, name: "Bob".to_string() });
    leaderboard.insert(Player { score: 1800, name: "Charlie".to_string() });
    leaderboard.insert(Player { score: 1350, name: "David".to_string() });
    leaderboard.insert(Player { score: 1600, name: "Eve".to_string() });
    
    println!("排行榜 (按分数排序):");
    for (rank, player) in leaderboard.iter().rev().enumerate() {
        println!("  {}. {} - {} 分", rank + 1, player.name, player.score);
    }
    
    // 获取前三名
    let top_3: Vec<&Player> = leaderboard.iter().rev().take(3).collect();
    println!("前三名: {:?}", top_3);
    
    // 查找特定分数范围的玩家
    let mid_range: Vec<&Player> = leaderboard
        .range(Player { score: 1300, name: String::new() }..=Player { score: 1600, name: String::from("~") })
        .collect();
    
    println!("1300-1600 分的玩家:");
    for player in mid_range {
        println!("  {} - {} 分", player.name, player.score);
    }
}

fn main() {
    btree_collections_demo();
    leaderboard_system();
}
```

## VecDeque<T> - 双端队列

### 双端队列操作
```rust
use std::collections::VecDeque;

fn vecdeque_operations() {
    println!("=== VecDeque 操作 ===");
    
    let mut deque: VecDeque<i32> = VecDeque::new();
    
    // 从两端添加元素
    deque.push_back(1);
    deque.push_back(2);
    deque.push_front(0);
    deque.push_front(-1);
    
    println!("添加后: {:?}", deque);
    
    // 从两端删除元素
    let back = deque.pop_back();
    let front = deque.pop_front();
    
    println!("删除后: {:?}", deque);
    println!("从后面删除: {:?}, 从前面删除: {:?}", back, front);
    
    // 访问两端元素
    if let Some(&front_elem) = deque.front() {
        println!("前端元素: {}", front_elem);
    }
    
    if let Some(&back_elem) = deque.back() {
        println!("后端元素: {}", back_elem);
    }
    
    // 插入和删除
    deque.insert(1, 99);  // 在索引 1 处插入 99
    println!("插入 99 后: {:?}", deque);
    
    let removed = deque.remove(1);
    println!("删除索引 1: {}, 剩余: {:?}", removed, deque);
}

// 实际应用：滑动窗口
fn sliding_window_example() {
    println!("\n=== 滑动窗口示例 ===");
    
    let data = vec![1, 3, 2, 5, 4, 7, 6, 8, 9];
    let window_size = 3;
    
    let mut window: VecDeque<i32> = VecDeque::with_capacity(window_size);
    let mut max_values = Vec::new();
    
    for &value in &data {
        // 添加新元素
        window.push_back(value);
        
        // 保持窗口大小
        if window.len() > window_size {
            window.pop_front();
        }
        
        // 计算当前窗口的最大值
        if window.len() == window_size {
            let max = *window.iter().max().unwrap();
            max_values.push(max);
            println!("窗口 {:?} 的最大值: {}", window, max);
        }
    }
    
    println!("所有窗口最大值: {:?}", max_values);
}

// 实际应用：任务队列
#[derive(Debug, Clone)]
struct Task {
    id: u32,
    priority: u8,  // 1-10, 10 最高
    description: String,
}

fn task_queue_system() {
    println!("\n=== 任务队列系统 ===");
    
    let mut task_queue: VecDeque<Task> = VecDeque::new();
    
    // 添加普通任务到队列末尾
    task_queue.push_back(Task {
        id: 1,
        priority: 5,
        description: "处理用户请求".to_string(),
    });
    
    task_queue.push_back(Task {
        id: 2,
        priority: 3,
        description: "清理临时文件".to_string(),
    });
    
    // 添加高优先级任务到队列前端
    task_queue.push_front(Task {
        id: 3,
        priority: 9,
        description: "紧急安全更新".to_string(),
    });
    
    task_queue.push_back(Task {
        id: 4,
        priority: 7,
        description: "数据备份".to_string(),
    });
    
    // 添加最高优先级任务到最前面
    task_queue.push_front(Task {
        id: 5,
        priority: 10,
        description: "系统崩溃恢复".to_string(),
    });
    
    println!("任务队列:");
    for task in &task_queue {
        println!("  ID: {}, 优先级: {}, 描述: {}", 
                 task.id, task.priority, task.description);
    }
    
    // 处理任务
    println!("\n处理任务:");
    while let Some(task) = task_queue.pop_front() {
        println!("正在处理: ID {}, 优先级 {}, {}", 
                 task.id, task.priority, task.description);
        
        // 模拟任务处理时间
        if task.priority >= 8 {
            println!("  -> 高优先级任务，快速处理完成");
        } else {
            println!("  -> 普通任务，正常处理完成");
        }
    }
}

fn main() {
    vecdeque_operations();
    sliding_window_example();
    task_queue_system();
}
```

## String 和 &str - 字符串处理

### 字符串基础操作
```rust
fn string_basics() {
    println!("=== 字符串基础 ===");
    
    // 创建字符串的多种方式
    let s1 = String::new();
    let s2 = String::from("Hello");
    let s3 = "World".to_string();
    let s4 = "Rust".to_owned();
    
    println!("空字符串: '{}'", s1);
    println!("String::from: '{}'", s2);
    println!("to_string: '{}'", s3);
    println!("to_owned: '{}'", s4);
    
    // 字符串连接
    let mut greeting = String::from("Hello");
    greeting.push_str(", ");
    greeting.push('W');
    greeting.push_str("orld!");
    
    println!("连接后: '{}'", greeting);
    
    // 使用 + 操作符
    let hello = String::from("Hello");
    let world = String::from("World");
    let combined = hello + ", " + &world;  // hello 被移动
    
    println!("+ 操作符: '{}'", combined);
    
    // 使用 format! 宏
    let name = "Alice";
    let age = 30;
    let formatted = format!("我是 {}，今年 {} 岁", name, age);
    
    println!("格式化: '{}'", formatted);
}

fn string_methods() {
    println!("\n=== 字符串方法 ===");
    
    let text = "  Hello, Rust World!  ";
    
    // 长度和容量
    println!("原始: '{}'", text);
    println!("长度: {} 字符", text.len());
    println!("字符数: {}", text.chars().count());
    
    // 修剪空白
    let trimmed = text.trim();
    println!("修剪后: '{}'", trimmed);
    
    // 大小写转换
    println!("大写: '{}'", trimmed.to_uppercase());
    println!("小写: '{}'", trimmed.to_lowercase());
    
    // 替换
    let replaced = trimmed.replace("Rust", "Amazing Rust");
    println!("替换后: '{}'", replaced);
    
    // 分割
    let parts: Vec<&str> = trimmed.split(", ").collect();
    println!("分割: {:?}", parts);
    
    let words: Vec<&str> = trimmed.split_whitespace().collect();
    println!("按空白分割: {:?}", words);
    
    // 查找
    if let Some(pos) = trimmed.find("Rust") {
        println!("'Rust' 在位置: {}", pos);
    }
    
    println!("包含 'World': {}", trimmed.contains("World"));
    println!("以 'Hello' 开始: {}", trimmed.starts_with("Hello"));
    println!("以 '!' 结束: {}", trimmed.ends_with("!"));
    
    // 子字符串
    let substring = &trimmed[0..5];
    println!("子字符串 [0..5]: '{}'", substring);
}

fn string_unicode_handling() {
    println!("\n=== Unicode 处理 ===");
    
    let chinese = "你好，世界！";
    let emoji = "🦀 Rust 🚀";
    let mixed = "Hello 世界 🌍";
    
    println!("中文: {}", chinese);
    println!("表情符号: {}", emoji);
    println!("混合: {}", mixed);
    
    // 字节长度 vs 字符数
    println!("中文字节长度: {}, 字符数: {}", 
             chinese.len(), chinese.chars().count());
    println!("表情符号字节长度: {}, 字符数: {}", 
             emoji.len(), emoji.chars().count());
    
    // 遍历字符
    println!("逐字符遍历 '{}':", mixed);
    for (i, ch) in mixed.chars().enumerate() {
        println!("  {}: '{}' (Unicode: U+{:04X})", i, ch, ch as u32);
    }
    
    // 遍历字节
    println!("逐字节遍历 '{}':", "Hello");
    for (i, byte) in "Hello".bytes().enumerate() {
        println!("  {}: {} ('{}')", i, byte, byte as char);
    }
    
    // 安全的字符串切片
    fn safe_slice(s: &str, start: usize, len: usize) -> Option<&str> {
        let mut char_indices = s.char_indices();
        let start_byte = char_indices.nth(start)?.0;
        let end_byte = if let Some((end_byte, _)) = char_indices.nth(len.saturating_sub(1)) {
            end_byte
        } else {
            s.len()
        };
        
        Some(&s[start_byte..end_byte])
    }
    
    if let Some(slice) = safe_slice(chinese, 1, 2) {
        println!("安全切片 [1..3]: '{}'", slice);
    }
}

fn string_performance() {
    println!("\n=== 字符串性能 ===");
    
    use std::time::Instant;
    
    // 字符串连接性能比较
    let words = vec!["Hello", "beautiful", "Rust", "world", "with", "amazing", "performance"];
    
    // 方法1: 使用 + 操作符 (低效)
    let start = Instant::now();
    let mut result1 = String::new();
    for word in &words {
        result1 = result1 + word + " ";
    }
    let time1 = start.elapsed();
    
    // 方法2: 使用 push_str (高效)
    let start = Instant::now();
    let mut result2 = String::new();
    for word in &words {
        result2.push_str(word);
        result2.push(' ');
    }
    let time2 = start.elapsed();
    
    // 方法3: 使用 join (最高效)
    let start = Instant::now();
    let result3 = words.join(" ");
    let time3 = start.elapsed();
    
    // 方法4: 预分配容量
    let start = Instant::now();
    let total_len: usize = words.iter().map(|w| w.len() + 1).sum();
    let mut result4 = String::with_capacity(total_len);
    for word in &words {
        result4.push_str(word);
        result4.push(' ');
    }
    let time4 = start.elapsed();
    
    println!("+ 操作符时间: {:?}", time1);
    println!("push_str 时间: {:?}", time2);
    println!("join 时间: {:?}", time3);
    println!("预分配容量时间: {:?}", time4);
    
    println!("结果1: '{}'", result1.trim());
    println!("结果2: '{}'", result2.trim());
    println!("结果3: '{}'", result3);
    println!("结果4: '{}'", result4.trim());
}

fn main() {
    string_basics();
    string_methods();
    string_unicode_handling();
    string_performance();
}
```

### 高级字符串处理
```rust
use std::collections::HashMap;

// 字符串解析和验证
fn string_parsing_validation() {
    println!("=== 字符串解析和验证 ===");
    
    // 邮箱验证
    fn is_valid_email(email: &str) -> bool {
        email.contains('@') && 
        email.contains('.') && 
        !email.starts_with('@') && 
        !email.ends_with('@') &&
        email.chars().all(|c| c.is_ascii_alphanumeric() || "@.-_".contains(c))
    }
    
    let emails = ["user@example.com", "invalid-email", "test@domain", "@invalid.com"];
    for email in &emails {
        println!("'{}' 是有效邮箱: {}", email, is_valid_email(email));
    }
    
    // 数字解析
    let number_strings = ["123", "45.67", "invalid", "-89", "1.23e4"];
    for num_str in &number_strings {
        match num_str.parse::<f64>() {
            Ok(num) => println!("'{}' 解析为: {}", num_str, num),
            Err(_) => println!("'{}' 无法解析为数字", num_str),
        }
    }
    
    // URL 解析
    fn parse_url(url: &str) -> Option<(String, String, String)> {
        if let Some(protocol_end) = url.find("://") {
            let protocol = url[..protocol_end].to_string();
            let rest = &url[protocol_end + 3..];
            
            if let Some(path_start) = rest.find('/') {
                let domain = rest[..path_start].to_string();
                let path = rest[path_start..].to_string();
                Some((protocol, domain, path))
            } else {
                Some((protocol, rest.to_string(), "/".to_string()))
            }
        } else {
            None
        }
    }
    
    let urls = [
        "https://www.example.com/path/to/page",
        "http://localhost:8080/api/users",
        "ftp://files.example.com",
        "invalid-url"
    ];
    
    for url in &urls {
        match parse_url(url) {
            Some((protocol, domain, path)) => {
                println!("URL '{}' -> 协议: {}, 域名: {}, 路径: {}", 
                         url, protocol, domain, path);
            }
            None => println!("无效 URL: '{}'", url),
        }
    }
}

// 文本处理工具
fn text_processing_tools() {
    println!("\n=== 文本处理工具 ===");
    
    let text = "Hello World! This is a sample text with multiple words and sentences. 
               It contains various punctuation marks: commas, periods, exclamation marks!
               And even some numbers like 123 and 456.";
    
    // 单词计数
    fn word_count(text: &str) -> HashMap<String, usize> {
        let mut counts = HashMap::new();
        
        for word in text.split_whitespace() {
            let clean_word = word
                .chars()
                .filter(|c| c.is_alphabetic())
                .collect::<String>()
                .to_lowercase();
            
            if !clean_word.is_empty() {
                *counts.entry(clean_word).or_insert(0) += 1;
            }
        }
        
        counts
    }
    
    let word_counts = word_count(text);
    println!("单词计数 (前10个):");
    let mut sorted_words: Vec<_> = word_counts.iter().collect();
    sorted_words.sort_by(|a, b| b.1.cmp(a.1));
    
    for (word, count) in sorted_words.iter().take(10) {
        println!("  '{}': {}", word, count);
    }
    
    // 文本统计
    fn text_statistics(text: &str) -> (usize, usize, usize, usize) {
        let char_count = text.chars().count();
        let word_count = text.split_whitespace().count();
        let sentence_count = text.matches(&['.', '!', '?'][..]).count();
        let paragraph_count = text.split("\n\n").count();
        
        (char_count, word_count, sentence_count, paragraph_count)
    }
    
    let (chars, words, sentences, paragraphs) = text_statistics(text);
    println!("\n文本统计:");
    println!("  字符数: {}", chars);
    println!("  单词数: {}", words);
    println!("  句子数: {}", sentences);
    println!("  段落数: {}", paragraphs);
    
    // 文本清理
    fn clean_text(text: &str) -> String {
        text.lines()
            .map(|line| line.trim())
            .filter(|line| !line.is_empty())
            .collect::<Vec<_>>()
            .join(" ")
            .chars()
            .map(|c| if c.is_whitespace() { ' ' } else { c })
            .collect::<String>()
            .split_whitespace()
            .collect::<Vec<_>>()
            .join(" ")
    }
    
    let messy_text = "  Hello   World!  \n\n  This    is   messy   text.  \n  ";
    println!("\n原始文本: '{}'", messy_text);
    println!("清理后: '{}'", clean_text(messy_text));
}

// 字符串模板系统
struct StringTemplate {
    template: String,
}

impl StringTemplate {
    fn new(template: &str) -> Self {
        StringTemplate {
            template: template.to_string(),
        }
    }
    
    fn render(&self, variables: &HashMap<&str, &str>) -> String {
        let mut result = self.template.clone();
        
        for (key, value) in variables {
            let placeholder = format!("{{{}}}", key);
            result = result.replace(&placeholder, value);
        }
        
        result
    }
    
    fn render_with_defaults(&self, variables: &HashMap<&str, &str>, defaults: &HashMap<&str, &str>) -> String {
        let mut all_vars = defaults.clone();
        all_vars.extend(variables);
        self.render(&all_vars)
    }
}

fn template_system_demo() {
    println!("\n=== 字符串模板系统 ===");
    
    let template = StringTemplate::new(
        "Hello {name}! Welcome to {site}. Today is {date}."
    );
    
    let mut variables = HashMap::new();
    variables.insert("name", "Alice");
    variables.insert("site", "Rust Tutorial");
    variables.insert("date", "2024-01-15");
    
    let rendered = template.render(&variables);
    println!("渲染结果: {}", rendered);
    
    // 使用默认值
    let mut defaults = HashMap::new();
    defaults.insert("name", "Guest");
    defaults.insert("site", "My Website");
    defaults.insert("date", "Today");
    
    let mut partial_vars = HashMap::new();
    partial_vars.insert("name", "Bob");
    
    let rendered_with_defaults = template.render_with_defaults(&partial_vars, &defaults);
    println!("使用默认值: {}", rendered_with_defaults);
    
    // 邮件模板示例
    let email_template = StringTemplate::new(
        "Dear {customer_name},\n\n\
         Thank you for your order #{order_id}.\n\
         Your order total is ${total}.\n\
         Estimated delivery: {delivery_date}.\n\n\
         Best regards,\n\
         {company_name}"
    );
    
    let mut email_vars = HashMap::new();
    email_vars.insert("customer_name", "John Doe");
    email_vars.insert("order_id", "12345");
    email_vars.insert("total", "99.99");
    email_vars.insert("delivery_date", "2024-01-20");
    email_vars.insert("company_name", "Rust Store");
    
    let email = email_template.render(&email_vars);
    println!("\n邮件模板:");
    println!("{}", email);
}

fn main() {
    string_parsing_validation();
    text_processing_tools();
    template_system_demo();
}
```

## 实际应用示例

### 数据分析工具
```rust
use std::collections::{HashMap, HashSet};
use std::fs;
use std::io;

#[derive(Debug, Clone)]
struct DataRecord {
    id: u32,
    category: String,
    value: f64,
    tags: HashSet<String>,
}

struct DataAnalyzer {
    records: Vec<DataRecord>,
    category_index: HashMap<String, Vec<usize>>,
    tag_index: HashMap<String, Vec<usize>>,
}

impl DataAnalyzer {
    fn new() -> Self {
        DataAnalyzer {
            records: Vec::new(),
            category_index: HashMap::new(),
            tag_index: HashMap::new(),
        }
    }
    
    fn add_record(&mut self, record: DataRecord) {
        let index = self.records.len();
        
        // 更新分类索引
        self.category_index
            .entry(record.category.clone())
            .or_insert_with(Vec::new)
            .push(index);
        
        // 更新标签索引
        for tag in &record.tags {
            self.tag_index
                .entry(tag.clone())
                .or_insert_with(Vec::new)
                .push(index);
        }
        
        self.records.push(record);
    }
    
    fn load_from_csv(&mut self, content: &str) -> Result<(), String> {
        for (line_num, line) in content.lines().enumerate() {
            if line_num == 0 {
                continue; // 跳过标题行
            }
            
            let parts: Vec<&str> = line.split(',').collect();
            if parts.len() < 4 {
                return Err(format!("第 {} 行格式错误", line_num + 1));
            }
            
            let id = parts[0].parse::<u32>()
                .map_err(|_| format!("第 {} 行 ID 格式错误", line_num + 1))?;
            
            let category = parts[1].trim().to_string();
            
            let value = parts[2].parse::<f64>()
                .map_err(|_| format!("第 {} 行值格式错误", line_num + 1))?;
            
            let tags: HashSet<String> = parts[3]
                .split(';')
                .map(|s| s.trim().to_string())
                .filter(|s| !s.is_empty())
                .collect();
            
            self.add_record(DataRecord { id, category, value, tags });
        }
        
        Ok(())
    }
    
    fn get_by_category(&self, category: &str) -> Vec<&DataRecord> {
        if let Some(indices) = self.category_index.get(category) {
            indices.iter().map(|&i| &self.records[i]).collect()
        } else {
            Vec::new()
        }
    }
    
    fn get_by_tag(&self, tag: &str) -> Vec<&DataRecord> {
        if let Some(indices) = self.tag_index.get(tag) {
            indices.iter().map(|&i| &self.records[i]).collect()
        } else {
            Vec::new()
        }
    }
    
    fn category_statistics(&self) -> HashMap<String, (usize, f64, f64, f64)> {
        let mut stats = HashMap::new();
        
        for (category, indices) in &self.category_index {
            let values: Vec<f64> = indices.iter()
                .map(|&i| self.records[i].value)
                .collect();
            
            let count = values.len();
            let sum: f64 = values.iter().sum();
            let avg = sum / count as f64;
            let max = values.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
            let min = values.iter().cloned().fold(f64::INFINITY, f64::min);
            
            stats.insert(category.clone(), (count, sum, avg, max));
        }
        
        stats
    }
    
    fn tag_popularity(&self) -> Vec<(String, usize)> {
        let mut tag_counts: HashMap<String, usize> = HashMap::new();
        
        for record in &self.records {
            for tag in &record.tags {
                *tag_counts.entry(tag.clone()).or_insert(0) += 1;
            }
        }
        
        let mut sorted_tags: Vec<_> = tag_counts.into_iter().collect();
        sorted_tags.sort_by(|a, b| b.1.cmp(&a.1));
        
        sorted_tags
    }
    
    fn filter_records<F>(&self, predicate: F) -> Vec<&DataRecord>
    where
        F: Fn(&DataRecord) -> bool,
    {
        self.records.iter().filter(|record| predicate(record)).collect()
    }
    
    fn generate_report(&self) -> String {
        let mut report = String::new();
        
        report.push_str("=== 数据分析报告 ===\n\n");
        
        // 总体统计
        report.push_str(&format!("总记录数: {}\n", self.records.len()));
        report.push_str(&format!("分类数: {}\n", self.category_index.len()));
        report.push_str(&format!("标签数: {}\n\n", self.tag_index.len()));
        
        // 分类统计
        report.push_str("分类统计:\n");
        let category_stats = self.category_statistics();
        for (category, (count, sum, avg, max)) in category_stats {
            report.push_str(&format!(
                "  {}: {} 条记录, 总和: {:.2}, 平均: {:.2}, 最大: {:.2}\n",
                category, count, sum, avg, max
            ));
        }
        
        // 热门标签
        report.push_str("\n热门标签 (前10):\n");
        let tag_popularity = self.tag_popularity();
        for (tag, count) in tag_popularity.iter().take(10) {
            report.push_str(&format!("  {}: {} 次\n", tag, count));
        }
        
        report
    }
}

fn data_analysis_demo() -> io::Result<()> {
    println!("=== 数据分析工具演示 ===");
    
    // 创建示例 CSV 数据
    let csv_data = "\
id,category,value,tags
1,销售,1500.50,重要;客户A;Q1
2,营销,800.25,推广;在线;Q1
3,销售,2200.75,重要;客户B;Q1;大单
4,研发,1200.00,技术;创新;Q1
5,销售,950.30,客户C;Q1
6,营销,1100.80,推广;线下;Q1
7,研发,1800.60,技术;重要;Q2
8,销售,3200.90,重要;客户A;Q2;大单
9,营销,650.40,推广;在线;Q2
10,研发,2100.25,技术;创新;重要;Q2";
    
    // 创建分析器并加载数据
    let mut analyzer = DataAnalyzer::new();
    
    match analyzer.load_from_csv(csv_data) {
        Ok(()) => println!("数据加载成功"),
        Err(e) => {
            println!("数据加载失败: {}", e);
            return Ok(());
        }
    }
    
    // 按分类查询
    println!("\n销售分类的记录:");
    let sales_records = analyzer.get_by_category("销售");
    for record in sales_records {
        println!("  ID: {}, 值: {:.2}, 标签: {:?}", 
                 record.id, record.value, record.tags);
    }
    
    // 按标签查询
    println!("\n包含'重要'标签的记录:");
    let important_records = analyzer.get_by_tag("重要");
    for record in important_records {
        println!("  ID: {}, 分类: {}, 值: {:.2}", 
                 record.id, record.category, record.value);
    }
    
    // 过滤查询
    println!("\n值大于 2000 的记录:");
    let high_value_records = analyzer.filter_records(|record| record.value > 2000.0);
    for record in high_value_records {
        println!("  ID: {}, 分类: {}, 值: {:.2}", 
                 record.id, record.category, record.value);
    }
    
    // 生成报告
    println!("\n{}", analyzer.generate_report());
    
    Ok(())
}

fn main() -> io::Result<()> {
    data_analysis_demo()
}
```

### 缓存系统
```rust
use std::collections::{HashMap, VecDeque};
use std::time::{Duration, Instant};

// LRU 缓存实现
struct LRUCache<K, V> {
    capacity: usize,
    map: HashMap<K, V>,
    order: VecDeque<K>,
}

impl<K, V> LRUCache<K, V>
where
    K: Clone + Eq + std::hash::Hash,
{
    fn new(capacity: usize) -> Self {
        LRUCache {
            capacity,
            map: HashMap::with_capacity(capacity),
            order: VecDeque::with_capacity(capacity),
        }
    }
    
    fn get(&mut self, key: &K) -> Option<&V> {
        if self.map.contains_key(key) {
            // 移动到最前面
            self.order.retain(|k| k != key);
            self.order.push_front(key.clone());
            self.map.get(key)
        } else {
            None
        }
    }
    
    fn put(&mut self, key: K, value: V) {
        if self.map.contains_key(&key) {
            // 更新现有键
            self.map.insert(key.clone(), value);
            self.order.retain(|k| k != &key);
            self.order.push_front(key);
        } else {
            // 添加新键
            if self.map.len() >= self.capacity {
                // 移除最久未使用的项
                if let Some(old_key) = self.order.pop_back() {
                    self.map.remove(&old_key);
                }
            }
            
            self.map.insert(key.clone(), value);
            self.order.push_front(key);
        }
    }
    
    fn len(&self) -> usize {
        self.map.len()
    }
    
    fn capacity(&self) -> usize {
        self.capacity
    }
    
    fn clear(&mut self) {
        self.map.clear();
        self.order.clear();
    }
}

// 带过期时间的缓存
#[derive(Debug, Clone)]
struct CacheEntry<V> {
    value: V,
    expires_at: Instant,
}

struct TTLCache<K, V> {
    map: HashMap<K, CacheEntry<V>>,
    default_ttl: Duration,
}

impl<K, V> TTLCache<K, V>
where
    K: Clone + Eq + std::hash::Hash,
    V: Clone,
{
    fn new(default_ttl: Duration) -> Self {
        TTLCache {
            map: HashMap::new(),
            default_ttl,
        }
    }
    
    fn get(&mut self, key: &K) -> Option<V> {
        self.cleanup_expired();
        
        if let Some(entry) = self.map.get(key) {
            if entry.expires_at > Instant::now() {
                Some(entry.value.clone())
            } else {
                self.map.remove(key);
                None
            }
        } else {
            None
        }
    }
    
    fn put(&mut self, key: K, value: V) {
        self.put_with_ttl(key, value, self.default_ttl);
    }
    
    fn put_with_ttl(&mut self, key: K, value: V, ttl: Duration) {
        let expires_at = Instant::now() + ttl;
        let entry = CacheEntry { value, expires_at };
        self.map.insert(key, entry);
    }
    
    fn cleanup_expired(&mut self) {
        let now = Instant::now();
        self.map.retain(|_, entry| entry.expires_at > now);
    }
    
    fn len(&self) -> usize {
        self.map.len()
    }
    
    fn clear(&mut self) {
        self.map.clear();
    }
}

// 多级缓存系统
struct MultiLevelCache<K, V> {
    l1_cache: LRUCache<K, V>,  // 快速缓存
    l2_cache: TTLCache<K, V>,  // 持久缓存
    l1_hits: usize,
    l2_hits: usize,
    misses: usize,
}

impl<K, V> MultiLevelCache<K, V>
where
    K: Clone + Eq + std::hash::Hash,
    V: Clone,
{
    fn new(l1_capacity: usize, l2_ttl: Duration) -> Self {
        MultiLevelCache {
            l1_cache: LRUCache::new(l1_capacity),
            l2_cache: TTLCache::new(l2_ttl),
            l1_hits: 0,
            l2_hits: 0,
            misses: 0,
        }
    }
    
    fn get(&mut self, key: &K) -> Option<V> {
        // 先查 L1 缓存
        if let Some(value) = self.l1_cache.get(key) {
            self.l1_hits += 1;
            return Some(value.clone());
        }
        
        // 再查 L2 缓存
        if let Some(value) = self.l2_cache.get(key) {
            self.l2_hits += 1;
            // 提升到 L1 缓存
            self.l1_cache.put(key.clone(), value.clone());
            return Some(value);
        }
        
        self.misses += 1;
        None
    }
    
    fn put(&mut self, key: K, value: V) {
        // 同时放入两级缓存
        self.l1_cache.put(key.clone(), value.clone());
        self.l2_cache.put(key, value);
    }
    
    fn statistics(&self) -> (usize, usize, usize, f64) {
        let total = self.l1_hits + self.l2_hits + self.misses;
        let hit_rate = if total > 0 {
            (self.l1_hits + self.l2_hits) as f64 / total as f64
        } else {
            0.0
        };
        
        (self.l1_hits, self.l2_hits, self.misses, hit_rate)
    }
    
    fn clear(&mut self) {
        self.l1_cache.clear();
        self.l2_cache.clear();
        self.l1_hits = 0;
        self.l2_hits = 0;
        self.misses = 0;
    }
}

fn cache_system_demo() {
    println!("=== 缓存系统演示 ===");
    
    // LRU 缓存测试
    println!("LRU 缓存测试:");
    let mut lru_cache = LRUCache::new(3);
    
    lru_cache.put("a", 1);
    lru_cache.put("b", 2);
    lru_cache.put("c", 3);
    
    println!("  添加 a=1, b=2, c=3");
    println!("  获取 a: {:?}", lru_cache.get(&"a"));
    
    lru_cache.put("d", 4);  // 应该移除 b
    println!("  添加 d=4 (应该移除 b)");
    println!("  获取 b: {:?}", lru_cache.get(&"b"));
    println!("  获取 c: {:?}", lru_cache.get(&"c"));
    println!("  获取 d: {:?}", lru_cache.get(&"d"));
    
    // TTL 缓存测试
    println!("\nTTL 缓存测试:");
    let mut ttl_cache = TTLCache::new(Duration::from_millis(100));
    
    ttl_cache.put("key1", "value1");
    println!("  添加 key1=value1 (TTL: 100ms)");
    println!("  立即获取 key1: {:?}", ttl_cache.get(&"key1"));
    
    std::thread::sleep(Duration::from_millis(50));
    println!("  50ms 后获取 key1: {:?}", ttl_cache.get(&"key1"));
    
    std::thread::sleep(Duration::from_millis(60));
    println!("  110ms 后获取 key1: {:?}", ttl_cache.get(&"key1"));
    
    // 多级缓存测试
    println!("\n多级缓存测试:");
    let mut multi_cache = MultiLevelCache::new(2, Duration::from_secs(1));
    
    // 模拟数据访问
    let data = vec![
        ("user:1", "Alice"),
        ("user:2", "Bob"),
        ("user:3", "Charlie"),
        ("user:1", "Alice"),  // 重复访问
        ("user:2", "Bob"),    // 重复访问
        ("user:4", "David"),
        ("user:1", "Alice"),  // 再次访问
    ];
    
    for (key, value) in data {
        match multi_cache.get(&key) {
            Some(cached_value) => {
                println!("  缓存命中 {}: {}", key, cached_value);
            }
            None => {
                println!("  缓存未命中 {}, 加载数据: {}", key, value);
                multi_cache.put(key.to_string(), value.to_string());
            }
        }
    }
    
    let (l1_hits, l2_hits, misses, hit_rate) = multi_cache.statistics();
    println!("\n缓存统计:");
    println!("  L1 命中: {}", l1_hits);
    println!("  L2 命中: {}", l2_hits);
    println!("  未命中: {}", misses);
    println!("  命中率: {:.2}%", hit_rate * 100.0);
}

fn main() {
    cache_system_demo();
}
```

## 总结

### 集合类型选择指南
```rust
// 选择合适的集合类型
fn collection_selection_guide() {
    println!("=== 集合选择指南 ===");
    
    // Vec<T> - 当你需要：
    // - 有序的元素列表
    // - 通过索引快速访问
    // - 在末尾添加/删除元素
    let mut list = Vec::new();
    list.push(1);
    list.push(2);
    println!("Vec 适用于: 有序列表，索引访问");
    
    // HashMap<K, V> - 当你需要：
    // - 键值对映射
    // - 快速查找 O(1)
    // - 不关心顺序
    let mut map = HashMap::new();
    map.insert("key", "value");
    println!("HashMap 适用于: 键值映射，快速查找");
    
    // HashSet<T> - 当你需要：
    // - 唯一元素集合
    // - 快速成员检查
    // - 集合运算
    let mut set = HashSet::new();
    set.insert("item");
    println!("HashSet 适用于: 唯一元素，成员检查");
    
    // BTreeMap<K, V> - 当你需要：
    // - 有序的键值对
    // - 范围查询
    // - 键的排序
    let mut btree_map = BTreeMap::new();
    btree_map.insert(1, "one");
    println!("BTreeMap 适用于: 有序映射，范围查询");
    
    // VecDeque<T> - 当你需要：
    // - 双端队列
    // - 在两端高效添加/删除
    let mut deque = VecDeque::new();
    deque.push_front(1);
    deque.push_back(2);
    println!("VecDeque 适用于: 双端队列，两端操作");
}
```

### 性能考虑
1. **预分配容量** - 使用 `with_capacity` 避免重复分配
2. **选择合适的集合** - 根据使用模式选择最优的数据结构
3. **避免不必要的克隆** - 使用引用和借用
4. **批量操作** - 使用 `extend`、`append` 等批量方法

### 字符串处理最佳实践
1. **使用 `&str` 进行只读操作** - 避免不必要的分配
2. **预分配 String 容量** - 对于已知大小的字符串
3. **使用 `format!` 进行复杂格式化** - 比 `+` 操作符更高效
4. **注意 Unicode 处理** - 使用 `chars()` 而不是字节索引

### 设计原则
- **零成本抽象** - 集合操作编译后性能接近手写代码
- **内存安全** - 编译时防止缓冲区溢出和悬垂指针
- **所有权系统** - 明确的内存管理和资源控制
- **迭代器** - 函数式编程风格的数据处理

## 下一节预告

下一节我们将学习 **Rust 面向对象** - 深入了解 trait 对象、封装、继承和多态的 Rust 实现方式！

---
*记住：选择合适的集合类型和字符串处理方式是编写高效 Rust 程序的关键！*