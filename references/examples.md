# 可直接运行的 C3 示例

每段都是完整文件，用 c3c 0.8.7 实际 `compile-run` 验证过。保存成 `x.c3` 后 `c3c compile-run x.c3`。

## 1. Hello + 命令行参数

```c3
module hello;
import std::io;

fn int main(String[] args)
{
    io::printfn("args: %d", args.len);
    foreach (i, arg : args) io::printfn("%d = %s", i, arg);
    return 0;
}
```

运行：`c3c compile-run hello.c3 -- foo bar`，`args[0]` 是程序自身路径。

## 2. Optionals 与错误处理

```c3
module optionals_demo;
import std::io;

faultdef NOT_FOUND;
faultdef BAD_INPUT;

fn int? parse_positive(int x)
{
    if (x == 0) return BAD_INPUT~;
    if (x < 0) return NOT_FOUND~;
    return x;
}

fn int main()
{
    int? a = parse_positive(5);
    if (try a) io::printfn("try: %d", a);

    int? b = parse_positive(-1);
    if (catch err = b) io::printfn("catch: %s", err);

    io::printfn("default: %d", parse_positive(0) ?? -1);
    io::printfn("unwrap: %d", parse_positive(7)!!);

    int? c = parse_positive(1);
    if (@ok(c)) io::printn("@ok");
    if (@catch(c)) io::printn("@catch");
    return 0;
}
```

输出：`try: 5` / `catch: optionals_demo::NOT_FOUND` / `default: -1` / `unwrap: 7` / `@ok`。

## 3. 结构体、方法、接口、位结构、枚举

```c3
module types_demo;
import std::io;

struct Point
{
    int x;
    int y;
}

fn int Point.sum(&self) => self.x + self.y;

bitstruct Flags : uint
{
    bool a : 0;
    int b : 1..4;
}

enum State : (int code)
{
    IDLE { 0 },
    BUSY { 1 },
}

interface Shape
{
    fn double area();
}

struct Circle (Shape)
{
    double r;
}

fn double Circle.area(&self) @dynamic => 3.14159 * self.r * self.r;

fn int main()
{
    Point p = { .x = 1, .y = 2 };
    io::printfn("sum = %d", p.sum());

    Flags f;
    f.a = true;
    f.b = 5;
    io::printfn("flags = %d %d", f.a, f.b);

    State s = BUSY;
    io::printfn("state code = %d", s.code);

    Circle c = { 2.0 };
    Shape shape = &c;
    io::printfn("area = %.2f", shape.area());
    return 0;
}
```

## 4. 容器：List 与 HashMap

```c3
module collections_demo;
import std::io;
import std::collections::list;
import std::collections::map;

fn int main()
{
    List{int} numbers;
    numbers.tinit();
    numbers.push(1);
    numbers.push(2);
    foreach (v : numbers) io::printfn("list %d", v);
    io::printfn("list len %d", numbers.len());

    HashMap{String, int} ages;
    ages.tinit();
    ages.set("ann", 30);
    ages.set("bob", 25);
    if (try age = ages.get("ann")) io::printfn("ann is %d", age);
    foreach (e : ages.iter()) io::printfn("%s = %d", e.key, e.value);
    return 0;
}
```

## 5. 泛型函数与泛型模块

```c3
module generics_demo;
import std::io;

fn Type max_of(Type a, Type b) <Type> => a > b ? a : b;

fn int main()
{
    io::printfn("max int = %d", max_of{int}(3, 9));
    io::printfn("max double = %.2f", max_of{double}(1.5, 2.5));
    return 0;
}
```

泛型调用必须显式给类型参数 `max_of{int}(...)`。

## 6. 宏与编译期

```c3
module macro_demo;
import std::io;

macro square(x) => x * x;

macro void swap(a, b)
{
    var tmp = *a;
    *a = *b;
    *b = tmp;
}

struct Point { int x; int y; }

fn int main()
{
    io::printfn("square = %d", square(4));

    int a = 1;
    int b = 2;
    swap(&a, &b);
    io::printfn("a = %d, b = %d", a, b);

    $foreach $m : Point::members:
        io::printfn("member %s", $m.name);
    $endforeach

    io::printfn("Point size = %d", Point::size);

    $if env::LINUX:
        io::printn("linux build");
    $else
        io::printn("other OS build");
    $endif
    return 0;
}
```

## 7. 切片、向量、排序、溢出检测

```c3
module data_demo;
import std::io;
import std::sort;
import std::math;

fn int main()
{
    int[5] arr = { 3, 1, 4, 1, 5 };
    int[] slice = arr[..];
    quicksort(slice);                 // 排序需要切片或按引用传入
    foreach (v : slice) io::printfn("%d", v);

    int[<3>] v1 = { 1, 2, 3 };
    int[<3>] v2 = v1 * 2;             // 向量逐元素运算
    io::printfn("vector[2] = %d", v2[2]);

    int out;
    bool overflowed = math::overflow_add(int::max, 1, &out);
    io::printfn("overflow = %s, wrapped = %d", overflowed ? "yes" : "no", out);
    return 0;
}
```

## 8. 契约与 defer

```c3
module contracts_demo;
import std::io;

<*
 @require divisor != 0 : "divisor must not be zero"
 @ensure return >= 0
*>
fn int halve(int value, int divisor)
{
    return value / divisor;
}

fn void work()
{
    defer io::printn("cleanup at function exit");
    for (int i = 0; i < 2; i++)
    {
        defer io::printfn("loop iteration %d done", i);
        io::printfn("loop body %d", i);
    }
}

fn int main()
{
    io::printfn("halve = %d", halve(10, 4));
    work();
    return 0;
}
```

## 9. 文件读写

```c3
module file_demo;
import std::io;
import std::io::file;

fn int main()
{
    file::save("demo_out.txt", "hello file")!!;
    char[]? data = file::load_temp("demo_out.txt");
    if (try data) io::printfn("read: %s", (String)data);
    file::delete("demo_out.txt")!!;
    return 0;
}
```

## 10. 内联单元测试

```c3
module tests_demo;
import std::io;

fn int add(int a, int b) => a + b;

fn void addition_works() @test
{
    assert(add(1, 1) == 2);
}

fn void negative_numbers() @test
{
    assert(add(-1, -1) == -2, "expected -2");
}

fn int main()
{
    io::printfn("add = %d", add(2, 3));
    return 0;
}
```

运行测试：`c3c compile-test tests_demo.c3`；只跑一个：`c3c compile-test --test-filter addition tests_demo.c3`。

## 11. C 互操作

```c3
module cinterop_demo;
import libc;

extern fn int puts(char* s);

fn int add_c(int a, int b) @export("add_c_exported")
{
    return a + b;
}

fn int main()
{
    libc::printf("printf from libc: %d\n", 42);
    puts("puts from extern declaration");
    return 0;
}
```

## 12. 项目骨架（`c3c init` 后的 `src/main.c3`）

```c3
module myproject;
import std::io;

fn int main(String[] args)
{
    io::printn("Hello, World!");
    return 0;
}
```

```bash
c3c init myproject
cd myproject
c3c run
c3c test
```

## 13. 线程与原子操作

```c3
module thread_demo;
import std::io;
import std::thread;
import std::atomic;

fn int worker(void* arg)
{
    atomic::fetch_add((int*)arg, 1);
    return 0;
}

fn int main()
{
    int counter = 0;
    Thread t;
    t.create(&worker, &counter)!!;   // 返回 optional
    t.join()!!;
    io::printfn("counter = %d", counter);
    return 0;
}
```

- `Thread.create(&fn, arg)` 和 `join()` 都返回 optional，需要 `!!` 或 `!`。
- 原子操作是自由函数 `atomic::fetch_add(&value, n)`，不是 `Atomic{T}` 的方法；类型写 `Atomic{T}` 表示原子存储。
