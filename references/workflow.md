# c3c 工作流：编译、项目、测试、调试

本文件命令均在 c3c 0.8.7 上实测。通用语法：`c3c [选项] <命令> [参数...]`；选项可放在命令前或后（`c3c compile -C f.c3` 与 `c3c -C compile f.c3` 均可）。

## 1. 无项目的单文件 / 多文件

```bash
c3c compile -C hello.c3          # 只做语法+语义检查，不链接（最快）
c3c compile hello.c3             # 编译并链接成可执行文件（默认 ./hello）
c3c compile-run hello.c3         # 编译并运行
c3c compile-run hello.c3 -- a b  # "--" 之后是程序参数
c3c compile-run -O1 --quiet hello.c3
c3c compile-only hello.c3        # 只生成目标文件
c3c compile-only -C bad.c3       # 检查有错的文件：打印 file:line:col: error: ...
c3c compile a.c3 b.c3 -o app     # 多个文件一起编译
c3c -  < main.c3                 # 从 stdin 读取源码
```

- `-C` 是最轻的检查；无输出表示通过，有错会打印源码片段 + 定位。
- `--lsp` 输出机器可读诊断：`> LSPERR|error|"file"|line|col|"msg"`，适合工具集成；`--lsp2` 在 col 之后多一个 span 长度字段。
- `c3c compile -P f.c3` 只解析并把 AST 以 JSON 打到 stdout；`c3c compile -E f.c3` 只做词法（输出 token 流）。两者必须跟在 `compile` 子命令后，不能写成 `c3c -P f.c3`。
- `--emit-llvm` / `--emit-asm` 输出 LLVM IR / 汇编用于排查代码生成；文件落在 `./llvm/<target>/`（asm 在 `./asm/<target>/`）。
- `--backend=llvm`（默认）或 `--backend=c` 选择后端；两个后端行为不一致时优先怀疑后端 bug 并加 `#expect:` 测试。
- 常用优化级别：`-O0`（安全、带调试、默认）、`-O1`、`-O2`（unsafe）、`-O3`~`-O5`、`-Os`、`-Oz`。

## 2. 项目（project.json）

```bash
c3c init myproject           # 生成项目骨架（含 src/main.c3、test/、lib/、build/）
c3c init-lib mylib           # 生成库骨架（mylib.c3l/）
c3c build                    # 构建 target（默认 target 名 = 项目名）
c3c build <target>
c3c run                      # 构建并运行
c3c run <target> -- args
c3c test                     # 构建并运行 @test 单元测试
c3c benchmark                # 构建并运行 @benchmark
c3c clean                    # 清理构建产物
c3c dist                     # 清理并构建发布产物
c3c docgen                   # 生成文档（默认输出 docs.html）
```

项目目录（`c3c init` 实际生成）：

```
myproject/
├─ build/         构建产物
├─ docs/          文档
├─ lib/           .c3l 依赖库
├─ resources/     非代码资源
├─ scripts/       构建期脚本
├─ src/main.c3    源码（默认 sources: ["src/**"]）
├─ test/          测试源码（test-sources: ["test/**"]）
├─ project.json   项目配置
└─ README.md / LICENSE
```

`project.json` 关键字段（`c3c --list-project-properties` 可列全部）：

| 字段 | 作用 |
|---|---|
| `sources` / `test-sources` | 参与编译的源码 / 测试源码 glob，相对 project.json |
| `targets` | 各构建目标，`{ "<name>": { "type": "executable"\|"static-lib"\|"dynamic-lib"\|"source-lib", ... } }` |
| `dependencies` / `dependency-search-paths` | .c3l 依赖与搜索路径 |
| `c-sources` / `c-include-dirs` | 混编 C 源码与头文件目录 |
| `opt` / `safe` / `debug-info` | 优化级别、安全检查、调试信息 |
| `target` | 交叉编译目标，`c3c --list-targets` 可列 |
| `warnings` | 警告集合，如 `["no-unused"]` |
| `features` | 传给 `@feat`/`$if` 的特性开关 |

## 3. 测试

### 3.1 内联 `@test`（任何文件/项目）

```c3
module demo;
import std::io;

fn void addition_works() @test
{
    assert(1 + 1 == 2);
}

fn void strings_ok() @test
{
    assert("a" ++ "b" == "ab", "concat failed");
}
```

```bash
c3c compile-test demo.c3                       # 编译运行所有 @test
c3c compile-test --test-filter addition demo.c3  # 只跑名字匹配的测试
c3c test                                        # 项目内：构建 test-sources 并运行
```

- `--test-filter <子串>` 只匹配名字含该子串的测试；`--test-quiet` 只打印失败。
- `assert(cond, "fmt %d", v)` 失败打印消息和源码位置；测试文件需要可执行入口时用 `compile-test` 自带 runner。
- 测试内不要依赖输出顺序；`--test-noleak` 可关闭分配跟踪。

### 3.2 仓库 test_suite（改 c3c 时用）

c3c 仓库用 `test/test_suite/` 的黑盒用例 + `test_suite_runner`：

```bash
# 构建并用仓库编译器跑某一类用例
./build/c3c compile-run -O1 test/src/test_suite_runner.c3 -- ./build/c3c test/test_suite/slices --no-terminal
```

用例文件是 `.c3` 或 `.c3t`，用注释指令声明期望：

```c3
// #target: macos-x64          // 只在该目标上跑
module test;
fn void main() { }
```

```c3
module ccc;
fn int main()
{
    int[3] abc = {1, 2, 3};
    abc[1:3]; // #error: End index out of bounds, was 3, exceeding max index 2.
    return 0;
}
```

- `#error: 文本`：该行必须产生包含该文本的错误。
- `#warning:`、`#skip`、`#safe:`、`#opt:`、`#debuginfo:`、`#deprecation:` 也是指令。
- `.c3t` 里用 `#file: name.c3` 切分输入文件，用 `/* #expect: name.ll */` 或 `#expect: x.c` 断言 LLVM/C 后端输出（`.c`/`.h` 校验 C 后端，其它名字校验 LLVM IR）。

### 3.3 仓库 stdlib 单元测试

```bash
cd test
../build/c3c compile-test unit -O1                     # 全部单元测试（约 2200+）
../build/c3c compile-test unit/stdlib/core -O1 --test-quiet   # 只跑某目录
```

- 新增 stdlib 功能时把测试放 `test/unit/stdlib/<模块>/`；CI 在 `scripts/tools/ci_tests.sh` 里统一跑。

## 4. 构建 c3c 编译器（仓库内）

```bash
cmake -B build -S . -DC3_FETCH_LLVM=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/c3c --version
```

需要 LLVM 19–24（默认取 23）。Rust-free；依赖 CMake、C/C++ 编译器、libcurl 开发头。在已配置好的仓库里增量编译只需 `cmake --build build -j`。

## 5. 调试与排查

- **先缩小范围**：用最小 `c3c compile-only -C` 复现，去掉无关代码。
- **看诊断上下文**：错误会打印 2~3 行源码 + `^^^` 指示，`error:` 后是可搜索的关键文本。
- **编译期打印/断言**：`$echo "message";` 编译时把字符串打到 stderr（只接受字符串字面量，不支持格式化）；`$assert cond : "msg";` 是编译期断言，失败直接报错，例如 `$assert int::size == 4 : "int must be 4 bytes";`。
- **查看展开**：`c3c compile -P f.c3` 输出 AST JSON（宏已展开），`--emit-llvm` 看生成的 IR。
- **运行期崩溃**：默认会打印 backtrace（`--show-backtrace=yes`）；`-g` 带调试信息后用 gdb/lldb。
- **越界/空指针/契约**：只在 safe 优化级别生效——`-O0`/`-O1` 默认会检查并 panic；`-O2` 及以上是 unsafe，检查被去掉（越界会静默读到垃圾数据）。可用 `--safe=yes` 在任意级别强制打开。定位越界 bug 时务必用 `-O1` 复现。
- **可选值被静默丢弃**：编译器会报 "optional ... may not be implicitly discarded"，按提示加 `!`/`!!`/`(void)`。
- **性能**：`--stats=summary` 看各阶段耗时；`--benchmarking` + `@benchmark` 做微基准。

## 6. 常见 CLI 选项速记

| 选项 | 用途 |
|---|---|
| `-C` | 只检查（compile/compile-only） |
| `-o <file>` | 输出文件名 |
| `-O0..-O5`、`-Os`、`-Oz` | 优化级别 |
| `-g` / `-g0` | 调试信息开关 |
| `--safe=yes\|no` | 安全检查（越界、契约、空指针等） |
| `--lsp` / `--lsp2` | 机器可读错误输出 |
| `--target <target>` | 交叉编译目标 |
| `--test-filter <s>`、`--test-quiet` | 测试过滤与精简输出 |
| `--stats=<none\|summary\|full\|json>` | 编译统计 |
| `-l <lib>`、`-L <dir>` | 链接库与搜索路径 |
| `--linker=cc\|builtin` | 链接器选择 |
| `-D NAME` / `-U NAME` | 增删特性开关（配合 `@feat`/`$if`） |
| `--libdir <dir>`、`--lib <name>` | 使用 .c3l 库 |
