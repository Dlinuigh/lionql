# LionQL 项目速览

## 这是什么
LionQL 是一个「SQL 解析 + 数据库存储原型」项目，当前更接近一个学习型/实验型 DBMS 雏形：

- **语法层**：使用 **Flex + Bison** 解析 SQL。
- **存储层**：使用 C++ 定义页（Page）、区段（Extend）、表/库元信息等结构。
- **入口示例**：`lionql.cpp` 里演示了创建数据库、建表、插入数据的调用流程。

## 当前代码分层

### 1. SQL 词法/语法
- `lex.l`：词法规则（关键字、数据类型、标识符、字面量、比较符等）。
- `parser.y`：语法规则（SELECT / INSERT / UPDATE / DELETE / CREATE / ALTER / DROP，以及 PROCEDURE、TRIGGER 等）。

解析结果目前主要是把 SQL 重新拼接/格式化为字符串（用于验证语法路径），还没有和完整执行引擎深度打通。

### 2. 存储与对象模型（C++）
核心在 `storage.h`：

- 物理结构：`PageHeader`、`ExtendHeader`、`VarData`。
- 逻辑结构：`Column`、`TableHeader`、`DatabaseHeader`。
- 运行类：`Page`、`Space`（物理层管理）、`Table`、`Database`、`Storage`（软件层入口）。

设计目标是：
- 固定页大小（4KB）
- 以 Extend 组织 page
- 区分元信息（`.meta`）、定长数据（`.dat`）、不定长数据（`.vardat`）
- 后续加入缓存置换、落盘、事务日志等能力

### 3. 可执行入口
`lionql.cpp` 当前是最小演示：
1. 创建 `Space`
2. 创建 `Storage`
3. `createDatabase`
4. `useDatabase`
5. `createTable`
6. `insertData`

## 快速上手建议

1. 先从 SQL 解析链路入手：`lex.l` + `parser.y` + `query.sql`。
2. 再读 `storage.h` 中注释，理解作者对页式存储、扩展区、缓冲区/置换的设想。
3. 最后看 `lionql.cpp`，把 API 调用顺序串起来。

## 目前状态（重要）
项目处于**原型未收敛**阶段，存在较多未完成或待修正点，例如：

- 存储层有大量 TODO/空实现（如 `loadPage` / `storePage` / `writeFixData` / `writeVarData`）。
- 部分接口/签名不一致（如 `createDatabase` 调用参数与定义不完全匹配）。
- 语法层覆盖面很广，但执行层尚未完整承接。

结论：这不是一个“可直接生产使用”的数据库，而是一个很好的 DB 内核学习与迭代基础。

## 如果你要继续开发，建议优先级
1. **先修编译与接口一致性**（让主程序和存储头文件稳定编译）。
2. **打通最小闭环**：CREATE TABLE + INSERT + SELECT（哪怕只支持 1~2 类型）。
3. **补文件格式与序列化**：把 `.meta/.dat/.vardat` 写读做成可验证。
4. **加测试样例**：从 `query.sql` 裁剪最小 SQL 集合作回归测试。
