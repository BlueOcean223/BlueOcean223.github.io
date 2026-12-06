---
title: 什么是lsp
pubDate: 2026-11-30T08:15:00.000Z
description: 自动补全、跳转定义、实时报错和跨文件重命名，这些功能大多不是编辑器自己实现的，而是靠 LSP（Language Server Protocol）把编辑器和语言服务器连了起来。这篇文章讲清楚为何需要 LSP、它提供了哪些能力、底层的 stdio 管道和 JSON-RPC 2.0 怎么工作，以及它和 Tree-sitter、DAP、MCP 的分工。
tags:
  - LSP
  - 编辑器
  - VS Code
  - Neovim
  - JSON-RPC
  - Agent
---

平时在 VS Code、Neovim、Zed 或 Cursor 里写代码，我们每天都在用这些功能：敲下 `user.` 自动弹出结构体字段、鼠标悬停查看函数签名和注释、`Cmd+点击` 跨文件跳到定义、重命名一个变量后全项目同步更新、写错字段名还没按 `Cmd+S` 保存下面就已经画出红波浪线。

但 VS Code 本质上是个 Electron 文本编辑器，Neovim 是个轻量级终端编辑器——它们自己并不内置 Go 编译器、Rust 类型检查器、Python 解释器或 C++ 解析器。它们之所以打开不同项目就能“看懂”各种语言，靠的是 **LSP（Language Server Protocol，语言服务器协议）**。

很多人对 LSP 一直模模糊糊，通常是因为两点：一是看到名字里的“Server”，以为要连远程服务器；二是把 LSP 当成了某个具体的插件或软件。先明确三个角色：

- **LSP 是一套通信协议（规范）**，不是具体软件或插件，由微软在 2016 年推 VS Code 时联合 Red Hat、Codenvy 等团队提出。
- 真正负责解析代码的，是各语言生态维护的独立后台程序，叫 **Language Server（语言服务器）**，比如 Go 的 `gopls`、Rust 的 `rust-analyzer`、Python 的 `pyright`、C/C++ 的 `clangd`。
- 编辑器扮演 **Language Client（语言客户端）**，负责把编辑事件和光标位置按协议发给后台进程，再把返回的结果渲染到界面上。

下面沿着“为何需要 LSP → LSP 提供的能力 → 底层通信方式 → 语言服务器内部机制 → 实操连一次 `clangd`”的顺序展开。

## 一、为何需要 LSP

要做靠谱的自动补全和跨文件跳转定义，单靠正则表达式远远不够。工具必须理解作用域、模块导入、泛型实例化、函数重载和类型推导——几乎相当于要在编辑器里重写半个编译器前端，而且比传统编译器更麻烦，因为人敲代码时文件大部分时间都是语法残缺的。

在 2016 年 LSP 出现之前，每款编辑器都有各自的插件 API 和扩展语言：Vim 用 Vimscript、Emacs 用 Emacs Lisp、Sublime 用 Python、Eclipse 用 Java、VS Code 用 TypeScript。

这就带来了 **M × N 难题**：如果有 M 款编辑器、N 种编程语言，想让每款编辑器都把每种语言支持好，社区就得写 M × N 套互不兼容的语义分析插件。最懂语言语义的编译器团队没精力同时维护十几个编辑器的插件，结果除了 IntelliJ、Visual Studio 这类重型 IDE，其他轻量编辑器大多只能靠 `ctags` 和正则凑合。

LSP 的做法很直接：**把“编辑器界面（Client）”和“语言语义分析（Server）”拆成两个独立的操作系统进程，中间通过一套统一的 JSON 协议通信。**

拖动下面的滑块增加编辑器和语言数量，再打开右上角的 LSP 开关，就能看到连线数量的变化：

<iframe class="embed" src="/lsp/patchbay.html" title="没有 LSP 与引入 LSP 后的连线复杂度" loading="lazy" style="height: 424px"></iframe>

拆分之后，维护成本从 M × N 降到了 M + N：

- **每种语言只需要维护 1 个 Language Server**：而且可以直接用这门语言自己来写（比如 Go 团队用 Go 写 `gopls`，Rust 社区用 Rust 写 `rust-analyzer`），复用官方编译器的词法、语法和类型检查能力。
- **每款编辑器只需要实现 1 套 LSP Client**：无论是 VS Code、Neovim（内置 `vim.lsp`）、Zed、Helix 还是 Emacs（内置 `Eglot`），只要把客户端协议接好，就能直接接入整个生态的语言服务器。

名字里虽然带“Server”，但绝大多数时候它并不是跑在云端的远程服务，而是编辑器在本机启动的一个普通后台子进程。在用 VS Code 或 Neovim 打开项目时，终端里跑一行 `ps` 就能看到它们：

```text
$ ps aux | grep -E 'gopls|rust-analyzer|pyright|clangd|tsserver'
```

关掉编辑器窗口后，对应的语言服务器子进程也会随之退出。

---

## 二、LSP 提供的能力

打开一个代码文件时，我们在编辑器里看到的效果其实由多层工具叠加而成：关键字配色、类型报错、风格警告、断点调试，背后通常是四个独立组件在各自工作。

点击下面四个开关，对着同一段代码可以看到每一层分别负责什么：

<iframe class="embed" src="/lsp/layers.html" title="同一段代码背后的四个能力图层" loading="lazy" style="height: 420px"></iframe>

把 LSP 提供的常用语义能力列出来，每一项在协议里都对应一个标准方法：

| 编辑器里的功能 | 对应的 LSP 方法 | 方向 | Server 返回内容 |
|---|---|---|---|
| 输入 `.` 弹出自动补全 | `textDocument/completion` | Client → Server | 候选符号列表、类型、插入片段 |
| 鼠标悬停看类型与注释 | `textDocument/hover` | Client → Server | Markdown 格式的签名与文档 |
| `Cmd+点击` / `F12` 跳定义 | `textDocument/definition` | Client → Server | 目标文件的 URI 与起止行列号 |
| 查找接口实现 / 类型定义 | `textDocument/implementation`、`typeDefinition` | Client → Server | 对应实现或类型声明的位置列表 |
| 查找全局所有引用 | `textDocument/references` | Client → Server | 全项目所有引用位置数组 |
| 实时红波浪线报错 / 警告 | `textDocument/publishDiagnostics` | **Server → Client** | 错误行列区间、严重级别、报错文案 |
| 跨文件安全重命名符号 | `textDocument/rename` | Client → Server | `WorkspaceEdit`（各文件精确替换清单） |
| 小灯泡快速修复（自动 import 等） | `textDocument/codeAction` | Client → Server | 可执行的文本修改或命令列表 |
| 括号内参数提示 / 内联类型标注 | `textDocument/signatureHelp`、`inlayHint` | Client → Server | 当前参数高亮或行内类型提示 |
| 文件大纲与全局符号搜索 | `textDocument/documentSymbol`、`workspace/symbol` | Client → Server | 类、函数、变量的层级结构与位置 |
| 按语义区分局部/常量/类型配色 | `textDocument/semanticTokens/*` | Client → Server | 压缩编码后的语义 token 数组 |

还有几类常见功能容易和 LSP 混在一起，其实并不在它的职责范围内：

1. **基础语法高亮与代码折叠，通常不靠 LSP。**
   打开文件瞬间出现的关键字配色，一般由编辑器进程内的 **TextMate 正则规则** 或 **Tree-sitter** 增量解析器在本地完成，延迟在毫秒以内，不需要等后台进程启动和建索引。LSP 后来补充的 `semanticTokens`（用来区分类型名、只读常量和普通局部变量）只是叠加在上面的语义增强层。
2. **代码格式化与风格检查（Formatter / Linter），原本是独立工具。**
   Prettier、Black、ESLint、Ruff 都是独立的 CLI 工具。为了简化编辑器接入，现在很多工具会自带一层薄薄的 LSP 封装（如 `ruff server`、`vscode-eslint-language-server`），复用 LSP 的 `publishDiagnostics` 和 `textDocument/formatting` 通道返回结果。因此一个项目里同时挂着多个 Language Server（比如 Python 同时跑 `pyright` 做类型检查、`ruff` 做 Lint 和格式化）很常见。
3. **断点与单步调试属于 DAP。**
   LSP 只做静态代码分析，不参与程序运行。调试领域有另一套同样由微软推出的协议叫 **DAP（Debug Adapter Protocol）**，用相同的思路把“M 个编辑器 × N 个调试器（`gdb`、`lldb`、`delve`、`debugpy`）”拆成 M + N。
4. **JetBrains IDE（IDEA / GoLand / PyCharm）的核心不走 LSP。**
   早在 LSP 诞生前十几年，JetBrains 就自研了深度绑定在 JVM 进程内部的语义模型 **PSI（Program Structure Interface）**。重构、调用链分析和框架级提示（如 Spring Bean 注入、ORM SQL 校验）都直接操作内存里的 PSI 树，颗粒度超出了标准 LSP 所能表达的范围。所以 JetBrains 的核心语言支持依然基于自研引擎，近年也开放了 LSP API 供插件接入其他语言。

---

## 三、编辑器和语言服务器是怎么对话的

### 1. 用 `stdio` 管道收发 JSON-RPC 2.0

很多人看到“Server”，会下意识觉得编辑器应该像调 Web 后端一样连一个 `localhost:8080` 的 HTTP 服务。

实际运行方式更轻量：编辑器直接通过系统调用（`fork/exec` 或 `spawn`）拉起 Language Server 子进程，**把子进程的标准输入（`stdin`）和标准输出（`stdout`）接成两根匿名管道**（我在 [什么是 pty](/blog/pty) 里聊过，不需要终端渲染的程序之间传结构化数据，用普通管道比伪终端干净得多）。编辑器往子进程的 `stdin` 写消息，从 `stdout` 读返回；在远程开发或容器场景下，传输层也可以换成 TCP Socket 或 Named Pipe，协议内容完全不变。

管道里传输的是 **JSON-RPC 2.0** 报文，每条消息前带一个类似 HTTP 的 `Content-Length` 头部，用来在字节流里划清消息边界：

```text
Content-Length: 153\r\n
\r\n
{"jsonrpc":"2.0","id":2,"method":"textDocument/definition","params":{"textDocument":{"uri":"file:///proj/main.go"},"position":{"line":8,"character":14}}}
```

不用普通“一问一答” HTTP 的原因也很实际：代码编辑是一个**有状态、全双工、双向发起**的交互过程：

- 编辑器向 Server 提问（**Request**，带唯一 `id`，等待对应 `id` 的 **Response**）；
- 编辑器单向同步状态，不需要回复（**Notification**，不带 `id`，如 `didOpen`、`didChange`）；
- **Server 也会随时主动给编辑器推送消息**（比如后台类型检查完成后主动推 `publishDiagnostics` 标红；甚至反向发 Request 让编辑器弹窗确认或应用修改）。

一条常驻的双向通道刚好能同时处理这三种消息。

### 2. 直接改改代码，看抓包瀑布流怎么动

一次完整的 LSP 会话分为四个阶段：**启动握手（`initialize` / `initialized`）→ 同步文档（`didOpen` / `didChange`）→ 交互与主动推送（`completion`、`hover`、`definition`、`publishDiagnostics`）→ 优雅退出（`shutdown` / `exit`）**。

下面把一个迷你编辑器和管道抓包面板摆在一起。你可以**直接编辑第 8 行的 `Name`**（删成 `Nam` 看报错，或删空触发补全），也可以悬停/点击 `formatUser`、点击 `user` 触发重命名，观察下方实时滚出的报文，点开任意一行可以查看原始 JSON-RPC：

<iframe class="embed" src="/lsp/xray.html" title="编辑器 X 光透视与 LSP 管道实时抓包" loading="lazy" style="height: 450px"></iframe>

### 3. 三个容易忽略的设计细节

这个交互过程里有三个协议细节很关键：

1. **文档以编辑器内存为准，而不是硬盘。**
   文件打开时（`didOpen`），编辑器把当前文本和 `version: 1` 发给 Server；之后每敲一个字，通过 `didChange` 发送增量改动和递增版本号。**Server 必须以这份内存副本为准，不再读取磁盘上的旧文件。** 这就是为什么还没按 `Cmd+S`，报错和补全就已经实时更新。直到文件关闭（`didClose`），Server 才重新退回读取磁盘版本。
2. **Server 只负责计算，不直接改文件，也不画界面。**
   即便是跨 30 个文件的重命名（`textDocument/rename`）或自动导入（`codeAction`），Language Server 也不会直接写硬盘。它只返回一份结构化的 `WorkspaceEdit`（哪个文件、哪几行几列、替换成什么文本），由编辑器统一应用到缓冲区。这样跨文件重构后依然可以 `Cmd+Z` 完整撤销，也不会和未保存的修改冲突。
3. **行列号从 0 开始，列号默认按 UTF-16 计算。**
   编辑器状态栏显示的 `Ln 8, Col 15`，发到 LSP 报文里是 `line: 7, character: 14`。另外因为 LSP 源自 JavaScript / TypeScript 写的 VS Code，协议历史上规定 `character` 偏移量默认按 **UTF-16 码元** 计算（中文占 1 个 UTF-16 码元，Emoji 占 2 个；而在 UTF-8 里中文占 3 字节、Emoji 占 4 字节）。如果两端编码口径不一致，一行里混了中文或 Emoji 时红波浪线就会错位。直到 **LSP 3.17**，协议才支持在 `initialize` 握手时通过 `positionEncoding` 协商统一使用 `utf-8`。

---

## 四、语言服务器内部是怎么看懂代码的

用久了会发现一个现象：明明只是查定义和标报错，`rust-analyzer`、`gopls` 或 `tsserver` 刚打开大项目时状态栏经常转好几秒圈，平时还要占几百 MB 甚至几个 GB 内存。

原因在于 Language Server 面对的场景和传统编译器不一样。

传统编译器（`go build`、`rustc`、`gcc`）是**批处理模型**：假设代码完整，从头到尾编译一次产出二进制，进程结束就释放内存，遇到语法错误直接报错退出即可。而 Language Server 面对的是**写到一半、每秒都在局部改动的代码**——比如刚敲下 `user.` 的那一刻，这行代码语法上根本不合法，但恰恰此时最需要推导出 `user` 的类型并弹出字段列表。

为了做到毫秒级响应，现代高性能 Language Server 通常具备三套机制：

1. **容错解析（Error-tolerant Parsing）**：语法残缺时不直接中断，而是构造出允许包含“错误节点”的语法树（CST/AST），保住光标附近上下文的可用结构。
2. **常驻内存的项目索引**：握手拿到项目根目录后，Server 会读取构建与依赖配置（`go.mod`、`Cargo.toml`、`tsconfig.json`、`pyproject.toml`、`compile_commands.json`），把全项目及第三方依赖的模块关系和符号表加载到内存里。刚打开项目时转圈的 `Indexing...` 就是在做这件事——用启动时的几秒和内存占用，换取后续按键的即时响应。
3. **增量计算与请求取消**：只改一个函数体内部的实现，不会影响它的对外签名，也就没必要重新分析调用它的其他文件。比如 `rust-analyzer` 底层使用 **Salsa** 增量计算框架，把类型推导拆成细粒度、可缓存、自动追踪依赖的查询（Query），改动时只重算受影响的最小范围；敲字太快时，编辑器还会发 `$/cancelRequest` 取消上一个还没算完的旧请求。

很多时候 LSP 跳不动定义或满屏误报，并不是编辑器坏了，而是 **Language Server 没拿到正确的项目配置和依赖路径**：

- **Python 满屏 `Import could not be resolved`**：`pyright` 选错了 Python 解释器，没指向当前项目的 `.venv` 虚拟环境，找不到 `site-packages` 里的依赖。
- **C/C++ 找不到头文件或宏定义错乱**：`clangd` 读不懂自定义的 Makefile/CMake 参数，需要构建系统生成 `compile_commands.json` 告诉它每个文件的 `-I` 和 `-D` 编译参数。
- **TypeScript 找不到类型**：还没 `npm install`，或者编辑器打开的目录层级太高，没定位到正确的 `tsconfig.json`。
- **Go 多模块仓库提示异常**：一个工作区下包含多个独立 `go.mod`，需要配置 `go.work`（或在各自模块目录打开），否则 `gopls` 无法确定模块边界。

排查这类问题，最直接的办法是先看编辑器的 LSP 日志（VS Code 的 `Output` 面板切到对应语言服务器，Neovim 里跑 `:LspInfo` / `:LspLog`），确认 Server 进程有没有启动、识别到的根目录和环境对不对。

---

## 五、用 50 行 Python 直接连一次 `clangd`

既然 LSP 本质上只是拉起本地子进程、通过 `stdin/stdout` 收发带 `Content-Length` 头的 JSON，完全可以绕开编辑器，写一段短小的 Python 脚本直接和本机的语言服务器对话。

macOS 只要装过 Xcode Command Line Tools 就自带 `/usr/bin/clangd`（Linux 安装 `clangd` 包同样可用）。把下面代码存成 `mini_lsp.py` 运行：

```python
# mini_lsp.py
import json
import subprocess

proc = subprocess.Popen(
    ["clangd", "--log=error"],
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
)

def send(msg):
    body = json.dumps(msg).encode("utf-8")
    header = f"Content-Length: {len(body)}\r\n\r\n".encode("ascii")
    proc.stdin.write(header + body)
    proc.stdin.flush()

def recv():
    headers = {}
    while True:
        line = proc.stdout.readline().decode("ascii")
        if line in ("\r\n", ""):
            break
        k, v = line.split(":", 1)
        headers[k.strip().lower()] = v.strip()
    length = int(headers["content-length"])
    return json.loads(proc.stdout.read(length))

# 1. 握手：initialize → initialized
send({
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {"processId": None, "rootUri": None, "capabilities": {}},
})
print("serverInfo:", recv()["result"].get("serverInfo"))
send({"jsonrpc": "2.0", "method": "initialized", "params": {}})

# 2. 把一段没写进硬盘的 C 代码通过 didOpen 交给 clangd
uri = "file:///tmp/demo.c"
code = "int add(int a, int b) { return a + b; }\nint main() { return add(1, 2); }\n"
send({
    "jsonrpc": "2.0",
    "method": "textDocument/didOpen",
    "params": {
        "textDocument": {"uri": uri, "languageId": "c", "version": 1, "text": code}
    },
})

# 3. 询问第 1 行第 20 列（0-based，即 main 里的 add）定义在哪里
send({
    "jsonrpc": "2.0",
    "id": 2,
    "method": "textDocument/definition",
    "params": {"textDocument": {"uri": uri}, "position": {"line": 1, "character": 20}},
})

# Server 在回答之前可能会推送 publishDiagnostics 通知，循环等到 id=2
while True:
    msg = recv()
    if msg.get("id") == 2:
        print("definition:", json.dumps(msg["result"], indent=2))
        break
    print("notification:", msg.get("method"))

# 4. 优雅退出：shutdown → exit
send({"jsonrpc": "2.0", "id": 3, "method": "shutdown", "params": None})
while recv().get("id") != 3:
    pass
send({"jsonrpc": "2.0", "method": "exit", "params": None})
proc.wait()
```

实际输出如下：

```text
$ python3 mini_lsp.py
serverInfo: {'name': 'clangd', 'version': 'Apple clangd version 21.0.0 ...'}
notification: textDocument/publishDiagnostics
definition: [
  {
    "range": {
      "end": {
        "character": 7,
        "line": 0
      },
      "start": {
        "character": 4,
        "line": 0
      }
    },
    "uri": "file:///private/tmp/demo.c"
  }
]
```

这段输出里有三点值得留意：

1. **`/tmp/demo.c` 在硬盘上并不存在**——只靠 `didOpen` 传过去的内存文本，`clangd` 就完成了语法和符号解析；
2. **返回 `id=2` 之前先收到了一条 `textDocument/publishDiagnostics`**——这就是 Server 主动推送诊断通知（把 `add(1, 2)` 改成 `add(1)` 再打印这条通知，就能直接看到报错内容和行列区间）；
3. **返回的坐标精确到字符**——第 0 行第 4–7 列正好对应第一行 `int add(...)` 里的 `add`。把第一行的 `["clangd", "--log=error"]` 换成 `["gopls"]` 或 `["pyright-langserver", "--stdio"]`，换一段对应语言的代码，**后面的通信逻辑一行都不用改**。

---

## 六、从 LSP 延伸到整个工具生态

### 1. 常见语言的主流语言服务器

配置 Neovim、Zed、Helix 等编辑器时经常遇到各种服务器缩写，整理一份常用对照：

| 语言 | 常见 Language Server | 说明 |
|---|---|---|
| Go | `gopls` | Go 官方团队维护，几乎是唯一标准 |
| Rust | `rust-analyzer` | Rust 官方工具链成员，基于 Salsa 增量计算 |
| TypeScript / JS | `vtsls`、`typescript-language-server` | 封装官方 `tsserver` 暴露标准 LSP（VS Code 内置 TS 扩展直接走 `tsserver` 私有协议，其他编辑器大多用这两层封装） |
| Python | `pyright` / `basedpyright`、`pylsp`、`ruff` | 常见组合是 `pyright`/`basedpyright` 做类型分析与跳转，`ruff server` 做 Lint 和格式化 |
| C / C++ | `clangd` | LLVM 项目出品，依赖 `compile_commands.json` |
| Java | `jdtls`（Eclipse JDT.LS） | 复用 Eclipse 编译器核心 |
| Lua | `lua-language-server` | 写 Neovim 配置和游戏脚本的常用选择 |

### 2. Tree-sitter、LSP、DAP 和 MCP 的分工

现代编辑器和开发工具里，这四个名词经常同时出现，放在一起对比职责更清楚：

| 技术 / 协议 | 运行位置与通信方式 | 解决的问题 | 主要职责 |
|---|---|---|---|
| **Tree-sitter** | 嵌入编辑器进程内（C 库） | 单文件毫秒级增量语法树 | 语法高亮、代码折叠、结构化选中（不做跨文件类型推导） |
| **LSP** | 独立进程 + JSON-RPC 2.0 (`stdio`/Socket) | M 个编辑器 × N 种语言 | 自动补全、跳转定义、查找引用、重命名、类型诊断 |
| **DAP** | 独立进程 + JSON 消息 (`stdio`/Socket) | M 个编辑器 × N 种调试器 | 断点、单步执行、调用栈与运行时变量查看 |
| **MCP** | 独立进程或 HTTP + JSON-RPC 2.0 | M 个 AI 应用 × N 个工具/数据源 | 让模型和 Agent 统一调用外部工具与数据源 |

Anthropic 设计 **MCP（Model Context Protocol）** 时，明确参考了 LSP 的思路——同样是把 M × N 降成 M + N，本地场景也同样采用 `JSON-RPC 2.0` 加 `stdio` 子进程的方式通信（我在[pi 的变迁：从 No MCP 到 MCP+Codemode](/blog/pi-mcp-codemode)里也写过 MCP 在 Agent 里的演进与取舍）。

### 3. 为什么 Coding Agent 也在接 LSP

现在不少 Coding Agent（如 Claude Code、Codex、OpenCode）也在直接接入 LSP。对 Agent 来说，LSP 解决的是很实际的问题：

- 靠 `grep` / `rg` 做纯文本搜索，在大代码库里噪音很大——搜一个 `User` 或 `init`，会翻出大量同名局部变量、注释和日志字符串，既费上下文 token，重构时也容易改漏或误伤；
- 接上 LSP 后，Agent 可以直接调用 `definition`、`references`、`hover` 拿到编译器级别的调用关系和类型签名；
- 改完文件也不用每次都等耗时几十秒的全量编译或测试，读一遍 Language Server 推回来的 `diagnostics`，几百毫秒内就能发现字段写错或参数漏传，当场修掉。

LSP 最初是为了让人在编辑器里写代码更顺手，如今也成了 Agent 精确理解大型代码库的基础能力。

---

## 七、小结

把整篇文章收拢成四点：

1. **定位**：LSP 是一套解耦“编辑器界面（Client）”和“语言语义分析（Server）”的标准通信协议，把生态适配成本从 M × N 降到了 M + N。
2. **边界**：它覆盖自动补全、悬停文档、跳转定义、查找引用、实时诊断、跨文件重命名等语义能力；基础语法高亮通常由 Tree-sitter 完成，运行时调试属于 DAP。
3. **机制**：编辑器在本地把 `gopls`、`rust-analyzer`、`clangd` 等语言服务器作为子进程拉起，通过 `stdin/stdout` 管道收发带 `Content-Length` 头的 **JSON-RPC 2.0** 双向消息——编辑器同步内存文本并负责渲染和落盘，Server 常驻内存维护项目索引并只返回计算结果。
4. **排障**：LSP 失灵大多不是协议本身的问题，先看编辑器日志，确认 Server 进程是否正常启动，以及虚拟环境、`tsconfig.json`、`compile_commands.json` 等项目配置是否对齐。

完整的协议方法清单与数据结构定义可以参考微软维护的官方规范站点：

https://microsoft.github.io/language-server-protocol/
