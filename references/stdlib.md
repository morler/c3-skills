# C3 标准库导航

标准库源码在 c3c 仓库的 `lib/std/`。**按模块名 Import，按源码查签名**，不要凭记忆猜 API。
每个 `lib/std/**.c3` 首部的 `module ...;` 行就是可导入的模块名。

```bash
grep -rn '^module std::io' lib/std --include='*.c3'          # 找模块名
grep -rn 'fn .*File.read\|fn .*File.write' lib/std/io/file.c3  # 找函数签名
c3c docgen lib/std/io/file.c3                              # 生成 docs.html（默认在 -o 目录）
```

在线文档：<https://c3-lang.org/standard-library/>（另有整站单页版 `standard-library/docs.html`）。

## 模块地图（按用途）

| 用途 | 模块 | 典型类型/函数 |
|---|---|---|
| 输出输入 | `std::io` | `io::printn`、`printf`、`printfn`、`eprintf`、`eprintfn`、`stdout()`、`stderr()` |
| 文件与路径 | `std::io::file`、`std::io::path` | `file::load_temp`、`file::save`、`file::delete`、`Path` |
| 核心容器 | `std::collections::list` | `List{T}` |
| 映射 | `std::collections::map` | `HashMap{K,V}` |
| 双向队列/环形 | `std::collections::deque`、`ringbuffer` | `Deque{T}` |
| 集合 | `std::collections::enumset`、`bitset`、`set` | `EnumSet{E}`、`BitSet{SIZE}` |
| 排序 | `std::sort` | `quicksort(list)`、`mergesort(list)`、`insertionsort`、`binarysearch` |
| 字符串 | `std::core::string` | `trim`、`split`、`index_of`、`contains`、`starts_with`、`to_upper_copy` |
| 动态字符串 | `std::core::dstring` | `DString`、`append_string`、`appendf`、`copy_str`、`str_view` |
| 字符串转换/遍历 | `std::core::string::conv`、`string::iterator`、`string::ansi` | `utf8_to_char32`、`StringIterator`、ANSI 颜色 |
| 数学 | `std::math` | `math::min`、`max`、`clamp`、`abs`、`overflow_add`、`next_power_of_2` |
| 随机数 | `std::math::random` | `random::rand`、`random::uniform` |
| 内存 | `std::core::mem`、`std::core::mem::alloc` | `mem::tnew`、`mem::new_array`、`mem`、`tmem`、`@pool` |
| 分配器 | `std::core::mem::allocators` | `tmem`、`mem`、`ArenaAllocator`、`TrackingAllocator` |
| 环境/进程 | `std::core::env`、`std::os::process`、`std::os::env` | `env::LINUX`、`process::run` |
| 时间 | `std::time`、`std::time::clock`、`std::time::datetime` | `time::now`、`clock::now` |
| 线程 | `std::thread`、`std::thread::channel`、`std::thread::pool` | `Thread`、`Channel`、`pool` |
| 原子操作 | `std::atomic` | `Atomic{T}`、`fetch_add` |
| 哈希 | `std::hash::sha256`、`md5`、`crc32` 等 | 各模块 `hash`/`sum` 函数 |
| 编码 | `std::encoding::json`、`hex`、`base64`、`csv`、`ini`、`xml` | `json::parse`、`hex::encode` |
| 压缩 | `std::compression::deflate`、`gzip`、`zip`、`qoi` | `deflate::compress`、`zip::ZipArchive` |
| 密码学 | `std::crypto::aes`、`chacha20`、`ed25519`、`entropy` | 加解密、签名 |
| 网络 | `std::net::tcp`、`net::udp`、`net::url` | `TcpSocket`、URL 解析 |
| 平台 API | `libc`、`std::os::posix`、`std::os::win32`、`std::os::linux` 等 | `libc::printf` 等 |
| 测试 | `std::core::test` | `assert`、`@test` 配置、`test::` 辅助 |
| 日志 | `std::core::log` | 日志级别与输出 |
| 反射/类型 | `std::core::types`、`std::core::values`、`std::core::cinterop` | `types::is_intlike`、`values::` 辅助 |

`import std;` 是导入整个标准库集合的便捷写法（测试与示例常用）；生产代码建议只 import 用到的子模块以便阅读。

## 容器用法（已验证）

```c3
import std::io;
import std::collections::list;
import std::collections::map;

List{int} numbers;
numbers.tinit();                 // 用临时分配器初始化
numbers.push(1);
numbers.push(2);
foreach (v : numbers) io::printfn("%d", v);
sz n = numbers.len();            // len 是方法，不是字段
List{int} popped = ...;          // pop() 返回 int?（空时可能失败）
int? top = numbers.pop();

HashMap{String, int} ages;
ages.tinit();
ages.set("ann", 30);
int? age = ages.get("ann");      // get 返回 optional
if (try age) io::printfn("ann=%d", age);
sz count = ages.len();           // 同样是方法
foreach (e : ages.iter()) io::printfn("%s=%d", e.key, e.value);  // map 不能直接 foreach
foreach (k : ages.key_iter()) io::printfn("key %s", k);            // 只遍历 key
```

- 容器方法几乎都是 `obj.method()` 形式；`len`、`is_empty` 等也带括号。
- `init(allocator, ...)` 用指定分配器，`tinit(...)` 用 `tmem`；`List` 默认未初始化。
- `pop()`、`first()`、`last()`、`index_of()` 返回 optional。

## 字符串（已验证）

```c3
String s = "  Hello World  ";
String t = s.trim();                       // 返回子串视图
String up = t.to_upper_copy(tmem);         // 需要 allocator 的 API 显式传
foreach (part : t.split(tmem, " ")) io::printfn("[%s]", part);
usz? idx = s.index_of_char('W');           // 注意返回 sz?/usz? 可选
if (s.starts_with("  ")) { }
bool has = s.contains("World");
String sub = s[2..7];                      // 字节切片
```

- `String` 是 UTF-8 字节视图，`.len` 是字节数；`s[0]` 取的是 `char`（字节）。
- 需要新内存的函数都要求`Allocator`参数（如 `split(tmem, ...)`、`copy_str(tmem)`）。
- 拼接常量用 `+++`；运行时用 `DString`：`DString d; d.append_string("a"); d.appendf("%d", 1); String s = d.copy_str(tmem);`

## IO 与文件（已验证）

```c3
io::printn("line");                       // 打印并换行
io::printfn("%5.2f %d %s", 1.5, 3, "x");  // 格式化
io::eprintn("to stderr");

import std::io::file;
file::save("out.txt", "content")!!;       // 返回 optional，用 !! 失败则 panic
char[]? data = file::load_temp("out.txt");
if (try data) io::printfn("read: %s", (String)data);
```

格式符与 C 类似：`%d`、`%u`、`%x`、`%o`、`%b`、`%f`、`%e`、`%g`、`%c`、`%s`、`%p`，支持宽度/精度/左对齐（`%-5s`、`%05d`、`%.2f`）。

## 环境变量与进程（已验证）

```c3
import std::os::env;
String? home = env::tget_var("HOME");   // 临时分配；也可 env::get_var(tmem, "HOME")
if (try home) io::printfn("HOME=%s", home);
```

## 排序与溢出检测（已验证）

```c3
import std::sort;
int[5] arr = { 3, 1, 4, 1, 5 };
int[] slice = arr[..];       // 排序函数要求列表按引用或切片
quicksort(slice);

import std::math;
int out;
bool overflowed = math::overflow_add(int::max, 1, &out);  // 溢出时 out 为回绕值
```

## 查 API 的正确方式

1. `grep -rn '^module <候选前缀>' lib/std --include='*.c3'` 定位模块。
2. 在对应文件里搜 `fn <返回类型> <类型>.<方法>`，确认参数、是否返回 optional（`?`）、是否 `@nodiscard`。
3. 看文档注释 `<* @param ... @return ... *>` 确认语义。
4. 写最小 `c3c compile-only -C` 验证再继续。

不要假定某函数存在。C3 标准库仍在演进（0.8.x 有 API 变动），以当前 `lib/std` 源码为准。
