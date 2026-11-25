# 代码导航（LSP）

给 agent 增加一个只读的 `lsp` 工具，用本机语言服务器回答四类问题：

| 操作 | 用途 |
|---|---|
| `goToDefinition` | 跳到符号定义 |
| `findReferences` | 找全部引用（**总是包含声明处**，做影响分析不会漏掉定义点） |
| `goToImplementation` | 找接口/抽象方法的实现 |
| `hover` | 读悬停文档（类型、签名、注释） |

坐标是**一基的 UTF-16 行列**，指向光标所在符号；位置偏了就返回空结果，这是正常的"无结果"，不是报错。

## 已配置的服务器

| 语言 | 服务器 | 扩展名 |
|---|---|---|
| Java | `/opt/homebrew/bin/jdtls`（JAVA_HOME 固定为 openjdk@25；jdtls 1.63 要求 Java 25+） | `.java` |
| Python | `pyright-langserver --stdio` | `.py` `.pyi` |
| Go | `gopls` | `.go` |
| Rust | `rust-analyzer` | `.rs` |
| TypeScript / JavaScript | `vtsls --stdio` | `.ts` `.tsx` `.js` `.jsx` `.mjs` `.cjs` |
| Vue | `vue-language-server --stdio` | `.vue` |

服务器**按需懒启动**：第一次有查询命中某扩展名时，才为该工作区起进程，之后按「服务器 + 工作区」复用；不同工作区可并行，同一工作区串行。

## 使用边界

- 查询以**当前 Session 工作目录**为工作区根；改目录会影响后续查询，但已启动的服务器仍用它原来的根。
- 每次查询都重新读文件（`didOpen` → 请求 → `didClose`），所以永远看到磁盘上的当前内容，不会读到过期缓冲。
- 结果条数先按 `maxLocations`（默认 100）、再按 `maxResultChars`（默认 16000）截断，截断标记包含在长度上限内。
- 只读：不应用编辑、不执行命令、不回应 `workspace/applyEdit`。

## 局限

- 没有沙箱：语言服务器信任配置、以当前用户权限运行，拿到与挂载执行环境相同的文件与进程权限。
- 索引就绪度取决于服务器；同一符号可能返回空或部分结果，工具不承诺跨语言/跨服务器完整性。
- harness 被 SIGKILL 时，语言服务器进程会残留到自行退出（正常关闭才会优雅 shutdown）。
- `jdtls` 首次打开大 Java 工程需要时间建索引；此时 `findReferences` 可能不全，等索引跑完再查。

## 排查

某个扩展名查不到东西时，先确认该扩展名在 `servers` 里有映射（没有就报 `LSP_UNAVAILABLE`），再确认服务器可执行文件存在——provider 在加载时就解析可执行文件，**一条坏配置会让所有 provider 都不注册**。