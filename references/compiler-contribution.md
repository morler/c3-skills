# 修改 c3c 编译器 / 标准库

面向"在 c3c 仓库里改代码"的场景（新增语法、修改标准库、修 bug）。语言用法本身见
[language-tour.md](language-tour.md)，构建与测试命令见 [workflow.md](workflow.md)。

## 1. 先分清改哪一层

| 目标 | 位置 | 验证方式 |
|---|---|---|
| 语言语法/语义、诊断 | `src/compiler/`（C 源码） | `test/test_suite/` 用 `.c3`/`.c3t` 用例 |
| 标准库 API/实现 | `lib/std/` | `test/unit/stdlib/` + `compile-test unit` |
| 编译器内建/运行时 | `lib/std/_compiler_rt/` | `test_suite` 的 compiler_rt 用例 |
| 语法文件 | `resources/grammar/grammar.y`、`c3.l` | `make -C resources/grammar` |
| C 与 LLVM 两个后端 | `c_codegen*.c`、`llvm_codegen*.c` | `#expect:` 用例 + `--backend` |

标准库风格要求（来自 `CODESTYLE.md`）：Allman 大括号（`{` 另起一行）、tab 缩进、类型 PascalCase、变量/函数 snake_case、方法第一参数叫 `self`、分配器参数叫 `allocator` 且放前面。

## 2. 编译器源码导航（`src/compiler/`）

```
lexer.c / tokens.c         词法与 token
parser.c, parse_expr.c,   语法解析 → AST
parse_stmt.c, parse_global.c
ast.c, copying.c           AST 定义与复制
sema_*.c, types.c         语义分析：名字解析、类型检查、常量、泛型、
                          cast、初始化、静态分析、契约
c_codegen*.c              C 后端（默认后端之一）
llvm_codegen*.c           LLVM 后端
linker.c, subprocess.c    链接与子进程
diagnostics.c             诊断信息输出
docgen.c                  文档生成
target.c                  目标平台信息
compiler.c / compiler.h   驱动流程与全局状态
```

- 内存用 arena 分配器，进程结束才释放；临时字符串优先用 `global_context` 的 scratch buffer。
- 动态数组：声明指针 + `vec_add`，遍历用 `VECEACH`。
- 不要引入第三方依赖（除 LLVM、libc、可选 libcurl）。

## 3. 加一个语言特性时的流程

1. **token**（若需要）：`tokens.c` 与 `compiler_internal.h` 的枚举。
2. **语法**：`parse_global.c`/`parse_stmt.c`/`parse_expr.c` 增加解析，并同步 `resources/grammar/grammar.y`。
3. **AST**：必要时在 `ast.c` 增加节点，更新复制逻辑。
4. **语义**：在对应 `sema_*.c` 增加检查；错误用 `PRINT_ERROR_HERE`/`SEMA_ERROR` 系列宏，带上可搜索的文本。
5. **两个后端**：C 与 LLVM 后端都要落地，除非特性是纯前端/编译期。
6. **测试**：`test/test_suite/<类别>/` 增加正例与反例；反例用行尾 `// #error: 文本` 断言。
7. **更新发布说明**：`releasenotes.md` 的 "Unreleased" 段。

## 4. 测试用例写法（`test/test_suite/`）

```c3
// 期望错误：行尾 #error 断言该行产生含该子串的诊断
module ccc;
fn int main()
{
    int[3] abc = {1, 2, 3};
    abc[1:3]; // #error: End index out of bounds, was 3, exceeding max index 2.
    return 0;
}
```

```c3
// #target: macos-x64        // 只在指定目标跑（跨平台差异时用）
module test;
extern fn void printf(char*, ...);
fn void main() { }
/* #expect: test.ll
   这里放期望的 LLVM IR 片段；文件名以 .c/.h 结尾则校验 C 后端输出 */
```

支持的头指令（解析见 `test/src/test_suite_runner.c3`）：`#error`、`#warning`、`#skip`、`#target`、`#safe`、`#opt`、`#debuginfo`、`#deprecation`、`#file`、`#expect`。

运行单个目录：

```bash
./build/c3c compile-run -O1 test/src/test_suite_runner.c3 -- ./build/c3c test/test_suite/<类别> --no-terminal
```

## 5. 标准库修改

- 新函数/类型放对应 `lib/std/<域>/<模块>.c3`，首部保留版权头与 `module` 行。
- 公共 API 写 `<* ... *>` 文档块，含 `@param`、`@return`、`@require`、`@return?`（可选错误返回）。
- 返回可能失败的函数用 `T?`，并对"可能被丢弃"的返回值加 `@maydiscard`。
- 需要分配的函数显式接收 `Allocator`，命名 `allocator` 放第一个普通参数。
- 新增/修改都要在 `test/unit/stdlib/<对应模块>/` 补测试：
  ```c3
  fn void my_feature_works() @test
  {
      assert(some_function(1) == 2);
  }
  ```
- 小改动：加函数 + 测试 + `releasenotes.md` 一行即可。大改动先在设计上达成一致再实现。

## 6. 完整验证

```bash
cmake --build build -j
cd test && ../build/c3c compile-test unit -O1                  # 单元测试
# 从仓库根目录跑相关 test_suite 目录：
./build/c3c compile-run -O1 test/src/test_suite_runner.c3 -- ./build/c3c test/test_suite/<类别> --no-terminal
```

CI 脚本 `scripts/tools/ci_tests.sh <path-to-c3c>` 会跑示例、CLI、动态/静态库、testproject、wasm、http 与单元测试；本地改动较大时参考它逐项跑。

## 7. 提交前自查

- 新增语法有正例 + 反例（`#error`）测试；错误文本可被用户搜索到。
- 两个后端一致；跨平台相关用例加 `#target`。
- 标准库改动有单元测试，且遵守命名/缩进/大括号风格。
- 更新了 `releasenotes.md`。
- 不要提交构建产物（`build/`、`out/`、`.cache/`）。

## 8. 合规提示（来自 CONTRIBUTING.md）

仓库对 AI 参与有明确要求：提交者必须理解并能解释自己提交的每个改动；不得把 AI 输出原样贴进 issue/PR；AI 生成比例高时要透明说明。不要用 PR review 当 AI 反馈循环。
