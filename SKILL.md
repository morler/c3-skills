---
name: c3-language
description: 编写、审查和调试 C3 语言代码（.c3 文件、project.json 项目、.c3l 库），以及用 c3c 编译、运行、测试和排查诊断。用于在 c3c/c3lang 仓库或任何 C3 项目中新增功能、修 bug、写单元测试与 test_suite 用例、查看标准库 API、处理 optionals/fault、defer、宏、泛型、位结构、C 互操作与编译期求值。
---

# C3 语言开发

C3 是 C 的现代化演进：保留 C 语法与 ABI 兼容性，加入模块、切片、optionals、defer、宏、泛型、编译期执行和契约。写代码前先确认当前 c3c 版本，以编译器行为与仓库测试为准，不要凭其他语言的直觉推断语法。

先运行 `c3c --version` 确认版本；本技能基于 c3c 0.8.7（prerelease），示例均用该版本实际编译运行验证过。不确定某个构造是否合法时，用 `c3c compile-only -C <file>` 做最快的一次语法+语义检查。

## 任务清单

- 定位代码：找 `project.json` 判定项目边界；单文件脚本可直接 `c3c compile-run`。
- 查 API 而不是猜：标准库源码在仓库 `lib/std/`（按 `module` 行找模块名），在线文档见 [c3-lang.org 标准库](https://c3-lang.org/standard-library/)。
- 改完立即验证：`c3c compile -C`（检查）→ `c3c compile-run`（运行）→ 对应的 `compile-test`/项目 `test`。
- 修 bug 要加回归测试；stdlib 变更的测试放 `test/unit/stdlib/`，语言语义用例放 `test/test_suite/`。
- 报告实际运行的命令与结果；没验证过的部分要明确说明。

## 文档导航

- 语言速查、语法与语义陷阱：[references/language-tour.md](references/language-tour.md)
- 标准库模块地图与常用 API：[references/stdlib.md](references/stdlib.md)
- c3c 命令、项目结构、测试与调试工作流：[references/workflow.md](references/workflow.md)
- 修改 c3c 编译器/标准库的贡献指南：[references/compiler-contribution.md](references/compiler-contribution.md)
- 可直接编译的完整示例：[references/examples.md](references/examples.md)

## 与 C 的关键差异：写代码前先看

C3 看起来像 C，但下面这些地方照搬 C 会直接编译失败或行为不同。

| C 习惯 | C3 写法与注意点 |
|---|---|
| 每个 `.c` 是一编译单元，靠头文件共享声明 | 每个文件用 `module foo;` 声明模块；`import foo;` 后用 `foo::name` 访问。同一模块可跨多个文件。 |
| `#include`、`#define` | 无预处理器。常量用 `const`，`#` 参数只出现在宏里；条件编译用 `$if env::LINUX:` … `$endif`。 |
| `NULL` 指针满天飞 | 用 optional 类型 `T?` 表达"可能失败/缺失"，用 `if (try x)`、`if (catch err = x)`、`x ?? default`、`x!!` 处理。 |
| 返回码 + 出参表示错误 | 函数返回 `T?`，错误用 `FAULT~` 返回；`faultdef` / `excuse` 声明错误值。 |
| `malloc`/`free` | 显式传 `Allocator`（`mem`、`tmem`、`@pool()` 临时区）。容器用 `List{T}`、`HashMap{K,V}` 等泛型模块。 |
| `int a[10]`、指针算长度 | 数组 `int[10] a`，切片 `int[] s = a[..]` 带 `.len`；类型后缀在读名前，如 `char* p`。 |
| `for (i = 0; i < n; i++)` | 同样可用，但惯用 `foreach (i, v : arr)`、`foreach (&v : arr)`（按引用）、`foreach_r`（逆序）。 |
| `switch` 默认贯穿 | C3 默认不贯穿，需要时写 `nextcase;`；`nextcase VALUE;` 跳到指定 case。 |
| 靠注释表达前置条件 | 用契约 `@require`/`@ensure`，写在函数前的 `<* ... *>` 文档块里。 |
| 结构体方法要手写 `foo_bar(&x)` | 方法写在类型上：`fn int Point.sum(&self) => ...`，调用 `p.sum()`。 |
| 命名随意 | 类型（struct/enum/接口/typedef）首字母大写，常量全大写，变量和函数 snake_case，模块名全小写。 |

一组最小可运行例子（已验证）：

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

## 核心约定

- 文件首行写 `module name;`。模块名全小写，可用 `::` 分层（`std::io`）。单文件程序可省略 `module`，但项目代码应显式声明。
- 导入：`import std::io;` 后写 `io::printn(...)`；`import libc;` 直接用 `libc::printf`；同一模块内无需导入。
- 入口：`fn int main(String[] args)` 或 `fn void main()`。退出码用返回值。
- 类型写在名字前：`int x`、`char* s`、`int[4] arr`、`fn void(int) cb`。可选类型写 `T?`。
- 字符串是 `String`（`char[]` 的别名视图），字面量不可变；拼接用 `+++`（常量）或 `DString`/`io::printf` 构建。
- 可选值必须显式处理，不能当 bool 用（`if (opt)` 会报错）；用 `@ok(opt)`/`@catch(opt)` 判断。
- 整数溢出默认按二进制回绕，不 panic；要显式检测用 `math::overflow_add(a, b, &out)`（溢出时返回 true 并写出回绕值）。项目可在 `project.json` 设 `"trap-on-wrap": true` 让溢出直接 panic。
- 越界、空指针、契约这类检查只在 safe 级别（`-O0`/`-O1`）生效，`-O2` 及以上会关掉。
- 变量默认零值；局部变量要显式跳过初始化用 `@noinit`。`@mustinit` 只用于 typedef 声明（`typedef Must @mustinit = int;`），不能标注局部变量或字段。

## 验证

- 语法/语义检查：`c3c compile-only -C file.c3`（无输出即通过；错误打印源码片段与 `file:line:col: error:`）。
- 快速运行：`c3c compile-run file.c3 -- args`；`--` 之后是程序参数。
- 内联测试：给函数加 `@test`，用 `c3c compile-test file.c3`；`assert(cond, "msg %d", v)` 失败会打印位置。
- 项目：`c3c build`、`c3c run`、`c3c test`、`c3c clean`。
- 警告可用 `--warn-unusedparam=error` 等提升为错误；只改一处时优先跑最小范围测试。

## 更新和验证本技能

当 c3c 版本升级或语言语义变化时，对照 `c3c --version`、仓库 `releasenotes.md` 与 `test/test_suite/` 更新本技能；每个示例改动后都要用 `c3c compile-run` 或 `compile-test` 实跑一遍。语言事实以当前编译器和正反例测试为准，技能不是完整规范。
