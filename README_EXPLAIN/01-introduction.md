# 第 01 章：简介与概述

## Sqflite 是什么？

Sqflite 是 Flutter 生态中最受欢迎的 SQLite 数据库插件之一，它为 Flutter 应用提供了完整的本地数据库存储解决方案。通过 Sqflite，开发者可以在 Flutter 应用中轻松地执行数据库操作，包括创建表、插入数据、查询数据、更新数据和删除数据等。

## 核心特性

### 🔄 事务和批处理支持

Sqflite 提供了强大的事务处理机制，确保数据库操作的原子性和一致性。同时支持批处理操作，可以显著提高大量数据操作的性能。

```dart
// 事务示例
await database.transaction((txn) async {
  await txn.insert('users', {'name': 'Alice', 'age': 30});
  await txn.insert('users', {'name': 'Bob', 'age': 25});
});
```

### 📈 自动版本管理

在数据库打开时自动处理版本升级，这对于应用的版本迭代至关重要。

```dart
Database database = await openDatabase(
  'my_app.db',
  version: 2,
  onCreate: (db, version) async {
    // 创建数据库表
  },
  onUpgrade: (db, oldVersion, newVersion) async {
    // 处理版本升级
  }
);
```

### 🔧 便捷的 CRUD 助手

提供直观的插入、查询、更新、删除方法，无需编写复杂的 SQL 语句。

```dart
// 插入数据
int id = await db.insert('users', {'name': 'Charlie', 'age': 35});

// 查询数据
List<Map<String, dynamic>> users = await db.query('users');

// 更新数据
await db.update('users', {'age': 36}, where: 'id = ?', whereArgs: [id]);

// 删除数据
await db.delete('users', where: 'id = ?', whereArgs: [id]);
```

### ⚡ 后台线程执行

在 iOS 和 Android 平台上，数据库操作会在后台线程中执行，避免阻塞 UI 线程，提升应用性能。

## 支持的平台

### 原生平台支持

- **iOS**: 完整的 SQLite 功能支持
- **Android**: 完整的 SQLite 功能支持
- **macOS**: 完整的 SQLite 功能支持

### 扩展平台支持

- **Linux/Windows**: 通过 [sqflite_common_ffi](https://pub.dev/packages/sqflite_common_ffi) 实现
- **Web**: 通过 [sqflite_common_ffi_web](https://pub.dev/packages/sqflite_common_ffi_web) 实现（实验性）

## 在 Flutter 生态中的定位

```mermaid
flowchart TD
    A["Flutter 应用"] --> B["数据持久化层"]
    B --> C["Sqflite"]
    B --> D["其他解决方案"]
    C --> E["SQLite 数据库"]
    D --> F["Hive<br>NoSQL"]
    D --> G["SharedPreferences<br>简单键值对"]
    D --> H["Drift<br>类型安全"]

    style C fill:#e1f5fe
    style E fill:#f3e5f5
```

Sqflite 在 Flutter 数据持久化解决方案中扮演着重要角色：

1. **关系型数据库**: 与其他 NoSQL 解决方案（如 Hive）不同，Sqflite 提供了完整的 SQL 支持
2. **轻量级**: 相比 Drift 等类型安全 ORM，Sqflite 更加轻量，学习成本更低
3. **灵活性**: 支持原始 SQL 查询，也提供便捷的助手方法
4. **性能**: 原生 SQLite 性能优秀，适合大多数应用场景

## 优势与适用场景

### ✅ 主要优势

- **零配置**: 开箱即用，无需复杂配置
- **SQL 兼容**: 支持标准 SQL 语法，易于迁移现有代码
- **跨平台**: 统一的 API 接口，在所有平台上表现一致
- **资源管理**: 自动处理数据库连接和资源释放

### 🎯 适用场景

- **中小型应用**: 数据结构相对稳定，需要关系型查询的应用
- **离线存储**: 需要本地缓存大量结构化数据的应用
- **数据同步**: 作为远程数据库的本地缓存层
- **原型开发**: 快速验证数据存储需求的原型应用

### ⚠️ 不适用场景

- **超大规模数据**: 处理海量数据的应用可能需要考虑性能优化
- **复杂并发**: 需要高并发读写的应用场景
- **类型安全优先**: 对编译时类型检查要求极高的项目

## 架构设计

Sqflite 的架构设计体现了 Flutter 插件的典型模式：

```mermaid
flowchart LR
    subgraph "Dart 层"
        A["Flutter 应用"] --> B["Sqflite API"]
    end

    subgraph "平台层"
        B --> C["MethodChannel"]
        C --> D["iOS/Android 实现"]
        D --> E["SQLite 数据库"]
    end

    subgraph "扩展平台"
        B --> F["sqflite_common_ffi"]
        F --> G["SQLite FFI"]
        B --> H["sqflite_common_ffi_web"]
        H --> I["Web SQL"]
    end

    style B fill:#e8f5e8
    style D fill:#fff3e0
```

这种架构设计确保了：

- **平台一致性**: 统一的 Dart API 接口
- **性能优化**: 各平台使用最优的 SQLite 实现
- **扩展性**: 通过插件系统支持更多平台

## 总结

Sqflite 是 Flutter 开发中不可或缺的数据持久化工具，它提供了简单易用的 API 和强大的功能。通过本系列文档的学习，您将掌握 Sqflite 的所有核心概念和最佳实践，为构建高质量的 Flutter 应用奠定坚实的基础。

在下一章中，我们将详细介绍如何在项目中安装和配置 Sqflite。
