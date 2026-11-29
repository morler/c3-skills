# C3 语言速查

本文示例均用 c3c 0.8.7 实际编译并运行验证。路径 `lib/std/...` 与 `test/...` 相对 c3c 源码仓库根目录。

## 1. 程序结构

```c3
module myapp;              // 每个文件一个模块声明，模块名全小写

import std::io;            // 导入标准库子模块，之后用 io:: 前缀
import std::collections::list;
import libc;               // C 库绑定

fn int main(String[] args) // 入口；也可 fn void main()
{
    io::printn("hello");
    return 0;
}
```

- 单文件、无 `project.json` 时可直接 `c3c compile-run file.c3`。
- 同一模块可拆多个文件，文件内无头文件概念；`import foo;` 后写 `foo::bar` 访问其它模块。
- 可见性默认模块内可见；`@private` 限制到文件，`@local` 限制到文件内（宏/函数工具）。
- 编译期条件：`$if env::LINUX:` … `$else` … `$endif`；特性开关 `@feat(LINUX)` 用于声明级筛选。

## 2. 基本类型

| 类型 | 说明 |
|---|---|
| `bool` | true/false，不是整数 |
| `char` | 无符号 8 位字节；`ichar` 有符号 |
| `short`/`ushort`、`int`/`uint`、`long`/`ulong` | 定宽整数 |
| `int128`/`uint128` | 128 位整数 |
| `sz`/`usz`、`iptr`/`uptr` | 指针宽度的有/无符号整数；`sz` 是长度类型 |
| `float`、`double` | 32/64 位浮点；还有 `float16`、`bfloat`、`float128` |
| `fault` | 错误值类型（见 optionals） |
| `any` | 动态类型（见 interfaces/any） |
| `typeid` | 类型标识，编译期为主 |
| `T?` | optional 包装，如 `int?`、`String?` |

字面量：`1_000_000`、`0x1F`、`0b1010`、`0o17`、`1.5e3`、`2.5f`、`'a'`、`"text"`、`null`、`true`/`false`。
类型属性：`int::max`、`int::min`、`Point::size`、`Point::alignment`、`Point::members`、`Color::values`（枚举值列表）。

## 3. 变量与声明

```c3
int a = 1;
int b, c;                 // 多变量声明不能带初始化，需分别写：int b = 2; int c = 3;
const int LIMIT = 10;     // 常量名必须全大写
int counter = 1;          // 模块级全局
tlocal int per_thread;    // 线程局部
fn void f()
{
    static int calls;     // 函数内静态变量
    int zero_init;        // 默认零初始化
    int raw @noinit;      // 不初始化
}
```

- 普通代码里声明必须写类型，没有 `let`/`:=`。
- `var x = expr;`（类型推断）只允许出现在宏或 lambda 内；普通函数里要用需加 `@safeinfer` 属性。
- 多个变量分别声明：`int a = 1; int b = 2;`；`int a, b;` 可以，但 `int a = 1, b = 2;` 会报错。

## 4. 函数与方法

```c3
fn int add(int a, int b) { return a + b; }          // 普通函数
fn int twice(int x) => x * 2;                        // 短函数体

struct Point { int x; int y; }

fn int Point.sum(&self) => self.x + self.y;          // 方法：&self 按引用
fn Point Point.scaled(Point self, int k) => { .x = self.x * k, .y = self.y * k };
```

- 方法名写成 `Type.method`，第一个参数是 `self`（可写 `&self`、`Point self` 或 `Point* self`）。
- 调用用点号 `p.sum()`；也可显式 `Point.sum(&p)`。
- 默认参数：`fn void log(String msg, int level = 0)`。
- 可变参数：`fn void log(String fmt, args...)`，宏中取参数用 `args...`。
- 函数指针与别名：`alias Op = fn int(int, int); Op f = &add;`。赋给函数指针类型不匹配需显式转型 `(Op)&fn`。
- 函数返回 `T?` 表示可能失败；`main` 也可返回 `void?`。

## 5. 结构体、联合、位结构

```c3
struct Point
{
    int x;
    int y;
}

struct Buffer
{
    inline Header header;   // inline 成员必须放第一个字段
    char* ptr;
    sz len;
}

union Value { int i; float f; }   // C 风格联合

bitstruct Flags : uint             // 位结构：底层是 uint
{
    bool a : 0;                    // 单个 bit
    int b : 1..4;                  // 1..4 位
}
```

初始化：`Point p = { .x = 1, .y = 2 };` 或 `Point q = { 1, 2 };`，未写字段零初始化。
拷贝是值语义；取地址用 `&p`。结构体可实现接口（见 §9），`@compact`/`@nopadding` 控制布局。

## 6. 枚举

```c3
enum Color : int { RED, GREEN }          // 基础枚举

enum State : (int code)                  // 带关联值（tagged enum）
{
    IDLE { 0 },
    BUSY { 1 },
}
State s = BUSY;
int code = s.code;                       // 访问关联值
```

- 显式整数值只用于基础枚举；带关联值时写在 `{ ... }` 内，且不能与 `= n` 混用。
- 枚举可 `switch`，case 用枚举常量名 `case RED:`；打印 `io::printfn("%s", c)` 得到枚举名。
- `Color::values` 是编译期枚举值列表（`$foreach` 遍历用）。

## 7. 数组、切片、向量

```c3
fn void demo()
{
    int[5] arr = { 1, 2, 3, 4, 5 };  // 定长数组
    int[] s = arr[1..3];             // 切片：左闭右开，len == 2
    int[] all = arr[..];             // 整个数组的切片；不要直接隐式转换数组到切片
    sz n = arr.len;
    foreach (i, v : arr) { }         // 值和下标
    foreach (&v : arr) *v += 1;      // 按引用修改
    foreach_r (v : arr) { }          // 逆序

    int[<3>] vec = { 1, 2, 3 };      // 向量（SIMD），<3> 是编译期长度
    int[<3>] vec2 = vec * 2;         // 逐元素运算
}
```

- 模块级（全局）变量初始化必须是编译期常量；切片这类运行期表达式要写进函数里。
- `arr[1..3]` 左闭右开，长度 2；`arr[1:3]` 是另一种切片写法（长度 3）。
```

- 数组转切片必须显式 `arr[..]` 或 `&arr`，否则报 "use `&arr` or `arr[..]`"。
- 切片带 `.len`，可再切片；下标越界在 safe 模式会 panic。
- 向量长度写 `int[<N>]`，支持逐元素算术、slice 的向量化操作。

## 8. Optionals 与错误（fault）

```c3
faultdef NOT_FOUND;          // 声明错误值（模块内）
faultdef BAD_INPUT;
excuse { OOPS, DAMN }        // 简写：一次声明多个

fn int? parse(int x)
{
    if (x == 0) return BAD_INPUT~;   // ~ 返回错误
    if (x < 0) return NOT_FOUND~;
    return x;                         // 成功返回普通值
}
```

处理方式（全部已验证）：

```c3
int? a = parse(1);                 // 下面这段写在函数体里
if (try a) { /* 这里是解包后的 int */ }
int? b = parse(-1);
if (catch err = b) { /* err 是 fault，可比较：err == NOT_FOUND */ }
int c = parse(0) ?? -1;      // 出错时取默认值
int d = parse(7)!!;          // 出错时 panic
if (@ok(a)) { }              // 判断是否成功
if (@catch(a)) { }           // 判断是否失败
int? e = a !!;               // 重抛（传播）给当前函数，当前函数须返回 optional
```

- 可选值不能当布尔用：`if (opt)` 报错，用 `@ok`/`@catch`/`try`。
- `null` 只适合指针类可选（`Foo*?`）；整数可选用 fault 表达，不要写 `(int?)null`。
- 三目里混用值和 fault 要显式：用 if/return 而非 `cond ? x : FAULT~`（后者类型推导会失败）。
- 调用返回 optional 的函数不能静默丢弃：加 `!`/`!!`/`(void)` 或赋值。

## 9. 接口与 any

```c3
interface Shape
{
    fn double area();          // 接口方法自带隐式 self，不要写 &self
}

struct Circle (Shape)          // 声明实现接口
{
    double r;
}

fn double Circle.area(&self) @dynamic => 3.14159 * self.r * self.r;

fn void use()
{
    Circle c = { 2.0 };
    Shape shape = &c;          // 隐式转接口（结构体声明实现了它）
    shape.area();
}
```

- 实现接口的方法要加 `@dynamic`（接口动态派发）。
- 结构体未声明 `(Shape)` 时，需要显式 `(Shape)&c`（unsafe 假定），否则报不能隐式转换。
- `any` 是动态类型，要存值需取地址：`int x = 3; any a = &x;`；直接 `any a = 3` 报错。

## 10. 泛型

```c3
// stack.c3 —— 参数化模块（文件名与模块名一致）
module stack <Type>;
struct Stack { Type* elems; sz size; }
fn void Stack.push(&self, Type e) { self.elems[self.size++] = e; }
```

```c3
// app.c3 —— 使用方
module app;
import stack;

fn Type max_of(Type a, Type b) <Type> => a > b ? a : b;   // 类型参数在 <...>

alias IntStack = Stack{int};                              // 模块参数化别名

fn int main()
{
    int m = max_of{int}(3, 9);                            // 显式参数化
    IntStack s;
    s.push(1);
    return m + (int)s.size;
}
```

- 泛型函数调用要传类型参数：`max_of{int}(3, 9)`，漏写会提示 "is a generic function, did you forget { ... }"。
- 容器模块：`List{int}`、`HashMap{String, int}` 都是泛型模块实例化。

## 11. 宏与编译期

```c3
macro square(x) => x * x;                  // 表达式宏
macro void swap(a, b)                      // 语句宏；参数按引用传 &x
{
    var tmp = *a;
    *a = *b;
    *b = tmp;
}

fn void demo()
{
    int a = 1;
    int b = 2;
    swap(&a, &b);                          // 传地址，宏体里解引用

    $if env::LINUX:
        io::printn("linux");
    $else
        io::printn("other");
    $endif

    $foreach $m : Point::members:          // 编译期遍历类型成员
        io::printfn("%s", $m.name);
    $endforeach
}
```

- 宏参数不是值传递语义：`&a` 传指针，宏体用 `*a`，以返回值/副作用工作。
- 编译期用 `$` 前缀：`$if`、`$foreach`、`$assert`、`$defined(expr)`、`$Typeof(x)`、`$reflect(...)`。
- 类型反射：`Point::size`、`Point::members`、`Color::values`、`int::max`。
- `@const` 宏与编译期求值：`const int N = 1 + 2;`。

## 12. 契约（contracts）

```c3
<*
 @require divisor != 0 : "divisor must not be zero"
 @ensure return >= 0
*>
fn int halve(int value, int divisor)
{
    return value / divisor;
}
```

- 契约写在函数声明**之前**的 `<* ... *>` 文档块里；写在函数名后的 `@require(...)` 属性形式不合法。
- 违反 `@require` 编译期就能报错（参数为常量时），否则运行期 panic 并打印消息；违反 `@ensure` 运行期 panic。
- 在契约里用 `return` 指代被检查的返回值。
- 契约只在 safe 优化级别生效：`-O0`/`-O1` 会检查，`-O2` 及以上是 unsafe 模式，契约与越界检查都会被去掉（可用 `--safe=yes` 覆盖）。
- `@param x : "说明"`、`@return "说明"` 也是同一文档块中的标签，用于文档生成。

## 13. defer

```c3
import std::io;

fn void work()
{
    defer io::printn("function exit");    // 函数返回时执行
    for (int i = 0; i < 2; i++)
    {
        defer io::printfn("loop %d", i);  // 每次循环结束执行
    }
}
```

- `defer try X;` 只在函数成功返回时执行，`defer catch X;` 只在函数以错误返回时执行，`defer X;` 总是执行。
- `defer { ... };` 是普通块形式；`defer` 在 `switch` case 中随离开 case 执行。
- 实测：`defer try`/`defer catch` 判定的是所在函数的返回路径，与是否发生 panic 无关；
  函数内 `!!` panic 不属于"错误返回"，panic 时这两者都不会被当作正常清理运行。

## 14. 控制流

```c3
if (x > 0) { } else if (x < 0) { } else { }
while (n > 0) n--;
do { n++; } while (n < 2);           // do 必须带 { }
for (int i = 0; i < n; i++) { }
switch (n)
{
    case 0:
    case 1:
        io::printn("small");
    case 2:
        io::printn("two");
        nextcase;                    // 显式贯穿
    default:
        io::printn("other");
}
```

- 条件必须是 `bool`，不像 C 那样接受整数。
- `switch` 无隐式贯穿；`nextcase;` 贯穿到下一个 case，`nextcase VALUE;` 跳到指定 case。
- 循环可用 `break`/`continue`，`defer` 会正确执行。

## 15. 字符串

```c3
import std::io;

fn void strings()
{
    String s = "abc";
    sz n = s.len;                      // 字节长度（UTF-8）
    char c = s[0];                     // 按字节索引
    String sub = s[1..];               // 切片
    if (s.contains_char('b')) { }
    sz? i = s.index_of_char('c');      // 返回 sz?（有符号）；赋给 usz? 会报窄化
    if (try i) { /* 使用 i */ }
    String up = s.to_upper_copy(tmem); // 需要 allocator 的 API 显式传
    foreach (part : "a,b,c".split(tmem, ",")) io::printn(part);
}
```

- 字符串索引/切片是字节，不是码点；遍历 Unicode 用 `StringIterator`（`lib/std/core/string_iterator.c3`）。
- 字面量是常量视图，修改前要复制，例如 `d.copy_str(tmem)` 或 `s.copy_str(allocator)`。
- 拼接常量用 `+++`（`const String A = "x"; String s = A +++ "y";`）；运行时构建用 `DString`+ `io::printf`。

## 16. 内存与分配器

```c3
import std::io;

fn void memory()
{
    int* p = mem::tnew(int);            // 临时分配器（tmem），函数/进程生命周期
    *p = 5;
    int[] arr = mem::new_array(int, 4);
    @pool()
    {
        // 这里的临时分配在块结束时统一释放
        String tmp = "abc".to_upper_copy(tmem);
    };
}
```

- 分配器是显式参数：`mem`（堆）、`tmem`（临时）、`Allocator` 接口参数。
- `@pool() { };` 建立作用域临时区，块结束回收；注意结尾的分号。
- `@pool()` 常作表达式/函数体前缀（`fn T f(...) => @pool()...`），详见 lib/std 源码。

## 17. C 互操作

```c3
import libc;
fn int main()
{
    libc::printf("hi %d\n", 42);
    return 0;
}

extern fn int puts(char* s);              // 直接声明 C 函数
extern int errno;                         // extern 变量
fn int add_c(int a, int b) @export("add_c")  // 导出给 C 调用
{
    return a + b;
}
```

- `libc` 模块绑定已随标准库提供；其它库用 `extern fn` 声明或链接 `.c3l`。
- 链接选项：`-l name`、`-L dir`、`--linker=cc`；C 源文件在 `project.json` 的 `c-sources` 里声明。
- 可变参数、指针、结构体按 C ABI 传递；C3 与 C 可同项目混编。

## 18. 运算符与转换

```c3
fn void ops()
{
    int a = 3;
    a += 1; a *= 2; a >>= 1;           // 复合赋值
    bool ok = a > 0 && a < 10;         // && || ! 逻辑运算
    uint mask = 0xFF & ~0x0F;          // 位运算
    int i = (int)3.9;                  // 显式转换，向零截断
    double d = (double)i;
    long l = 1;
    int small = (int)l;                // 窄化必须显式，否则报 cannot narrow
}
```

- 隐式加宽允许，窄化必须显式 `(T)`；`MyTypedef` 与底层类型也需显式转换。
- 不支持 `(a, b) = (b, a)` 元组解构赋值；用临时变量。
- `@bitcast` 不存在；按位重解释用 `mem::copy` 或通过整数转换（浮点→整数是数值转换）。

## 19. 常见错误对照

| 报错 | 原因与修法 |
|---|---|
| `Names of consts must be all uppercase` | 常量名改全大写，或去掉 `const` |
| `Names of structs cannot be all uppercase` | 类型名首字母大写、非全大写 |
| `An expression was expected` | 常见于 `int y = ;`、缺初值或多变量声明带初始化 |
| `A function name must be followed by '(' ` | 用了 `l.len` 之类字段语法；`len` 是方法 `l.len()` |
| `Conversions from arrays ... use &arr or arr[..]` | 显式切片 |
| `'long' cannot implicitly be narrowed to 'int'` | 显式转换 |
| `optional ... cannot be implicitly converted to ... bool` | 用 `@ok`/`@catch` |
| `You need to add a trailing '~'` | 返回错误值要写 `FAULT~` |
| `is a generic function, did you forget the parameters { ... }` | 补类型参数 `f{int}(...)` |
| `A do loop must use { } around its body` | `do { ... } while (...);` |
| `Self parameters are only allowed on methods` | 宏不要用 `&self`，用普通参数 `a` 并从调用处传 `&x` |

## 20. 已实测的易错点

- **切片是视图**：`int[] s = arr[..]` 后改 `s[0]` 会改到 `arr[0]`；需要副本时显式复制。
- **`len` 是方法**：容器用 `l.len()`；数组/切片用属性 `arr.len`（不带括号）。混用会报 "A function name must be followed by '('"。
- **`switch` 支持范围 case**：`case 1..4:`（闭区间），也支持 `case 11:`、`nextcase VALUE;`。
- **枚举能直接格式化**：`io::printfn("%s", color)` 打印枚举名；`switch` 的 case 可直接写枚举常量。
- **隐式零初始化**：未显式初始化的局部变量是零值，不是未定义；要"不初始化"必须写 `@noinit`。
- **参数是值拷贝**：修改结构体参数要传指针/用 `&self` 方法，否则改的是副本。
- **`main` 签名**：`fn int main()`、`fn int main(String[] args)`、`fn void main()` 均可；返回类型与函数体要匹配。
- **全局初始化必须是常量**：模块级 `int[] s = arr[..];` 这类运行期表达式必须写进函数。
- **`var` 受限**：普通函数体里的 `var x = ...` 会报错，宏/lambda 内可用。
