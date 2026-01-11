# 第 05 章：高级特性

## 事务处理

事务是数据库操作的基本单位，它确保一系列操作要么全部成功，要么全部失败。Sqflite 提供了强大的事务支持。

```mermaid
flowchart TD
    A["开始事务"] --> B["执行操作1"]
    B --> C["执行操作2"]
    C --> D["执行操作3"]
    D --> E{"所有操作成功?"}
    E -->|是| F["提交事务"]
    E -->|否| G["回滚事务"]
    F --> H["事务完成"]
    G --> H

    style F fill:#e8f5e8
    style G fill:#ffebee
```

### 基本事务使用

```dart
await database.transaction((txn) async {
  // 在事务中执行多个操作
  await txn.insert('users', {'name': 'Alice', 'age': 30});
  await txn.insert('orders', {'user_id': 1, 'amount': 100.0});

  // 如果这里抛出异常，整个事务会回滚
  if (someCondition) {
    throw Exception('事务失败');
  }
});
```

### 手动事务控制

```dart
// 开始事务
await database.execute('BEGIN TRANSACTION');

// 执行操作
try {
  await database.insert('users', {'name': 'Bob'});
  await database.insert('profiles', {'user_id': 1, 'bio': 'Developer'});

  // 提交事务
  await database.execute('COMMIT');
} catch (e) {
  // 回滚事务
  await database.execute('ROLLBACK');
  rethrow;
}
```

### 事务中的查询

```dart
await database.transaction((txn) async {
  // 在事务中查询
  List<Map<String, dynamic>> users = await txn.query('users');

  // 基于查询结果进行操作
  for (var user in users) {
    await txn.update(
      'users',
      {'last_login': DateTime.now().millisecondsSinceEpoch},
      where: 'id = ?',
      whereArgs: [user['id']]
    );
  }
});
```

### 嵌套事务

Sqflite 支持保存点（savepoint）实现嵌套事务：

```dart
await database.transaction((txn) async {
  // 外层事务
  await txn.insert('users', {'name': 'Charlie'});

  try {
    // 内层事务（保存点）
    await txn.execute('SAVEPOINT inner_txn');
    await txn.insert('orders', {'user_id': 1, 'amount': 50.0});

    if (shouldRollbackInner) {
      await txn.execute('ROLLBACK TO SAVEPOINT inner_txn');
    } else {
      await txn.execute('RELEASE SAVEPOINT inner_txn');
    }
  } catch (e) {
    await txn.execute('ROLLBACK TO SAVEPOINT inner_txn');
  }

  // 外层事务继续
  await txn.insert('logs', {'message': 'Transaction completed'});
});
```

## 批处理操作

批处理允许将多个操作组合在一起，减少 Dart 和原生平台的通信开销。

```mermaid
flowchart LR
    A["创建批处理"] --> B["添加操作"]
    B --> C["添加更多操作"]
    C --> D["提交批处理"]
    D --> E["获取结果"]

    A --> F["Batch 对象"]
    F --> G["insert<br>update<br>delete<br>query<br>execute"]
```

### 基本批处理

```dart
// 创建批处理对象
Batch batch = database.batch();

// 添加插入操作
batch.insert('users', {'name': 'Alice', 'age': 25});
batch.insert('users', {'name': 'Bob', 'age': 30});
batch.insert('users', {'name': 'Charlie', 'age': 35});

// 添加更新操作
batch.update(
  'users',
  {'status': 'active'},
  where: 'age >= ?',
  whereArgs: [18]
);

// 添加删除操作
batch.delete('users', where: 'age < ?', whereArgs: [18]);

// 提交批处理并获取结果
List<dynamic> results = await batch.commit();
print('批处理结果: $results');
```

### 批处理结果处理

```dart
Batch batch = database.batch();

// 插入操作会返回新记录的 ID
batch.insert('users', {'name': 'David'});
batch.insert('users', {'name': 'Eve'});

// 更新和删除操作返回受影响的行数
batch.update('users', {'age': 26}, where: 'name = ?', whereArgs: ['David']);
batch.delete('users', where: 'name = ?', whereArgs: ['Eve']);

// 提交并处理结果
List<dynamic> results = await batch.commit();

print('第一个插入的 ID: ${results[0]}');  // 新用户的 ID
print('第二个插入的 ID: ${results[1]}');  // 新用户的 ID
print('更新影响的行数: ${results[2]}');    // 1
print('删除影响的行数: ${results[3]}');    // 1
```

### 批处理选项

```dart
// 不返回结果（性能优化）
await batch.commit(noResult: true);

// 遇到错误时继续执行
await batch.commit(continueOnError: true);
```

### 事务中的批处理

```dart
await database.transaction((txn) async {
  Batch batch = txn.batch();

  // 在事务中执行批处理
  batch.insert('users', {'name': 'Frank'});
  batch.insert('orders', {'user_id': 1, 'amount': 75.0});

  await batch.commit();
});
```

## 数据读取和修改注意事项

### 只读结果集

Sqflite 查询返回的 Map 对象是只读的：

```dart
List<Map<String, dynamic>> users = await database.query('users');

// 错误：试图修改只读结果
// users[0]['name'] = 'New Name';  // 这会抛出异常

// 正确：创建可修改的副本
Map<String, dynamic> user = Map<String, dynamic>.from(users[0]);
user['name'] = 'New Name';

// 或者使用 Map.of()
Map<String, dynamic> user2 = Map.of(users[0]);
user2['age'] = 31;
```

### 批量读取优化

```dart
// 一次性读取所有数据到内存
List<Map<String, dynamic>> allUsers = await database.query('users');

// 对于大数据集，使用分页
const int pageSize = 100;
int offset = 0;
List<Map<String, dynamic>> allData = [];

while (true) {
  List<Map<String, dynamic>> page = await database.query(
    'users',
    limit: pageSize,
    offset: offset,
  );

  if (page.isEmpty) break;

  allData.addAll(page);
  offset += pageSize;
}
```

### 内存管理

```dart
// 对于大数据集，使用流式处理
Stream<List<Map<String, dynamic>>> getUsersStream() async* {
  const int batchSize = 50;
  int offset = 0;

  while (true) {
    List<Map<String, dynamic>> batch = await database.query(
      'users',
      limit: batchSize,
      offset: offset,
    );

    if (batch.isEmpty) break;

    yield batch;
    offset += batchSize;
  }
}

// 使用示例
await for (var batch in getUsersStream()) {
  // 处理每个批次的数据
  for (var user in batch) {
    // 处理单个用户
  }
}
```

## 并发访问控制

### Sqflite 的并发模型

Sqflite 使用排他锁确保事务的隔离性：

```mermaid
flowchart TD
    A["事务A 请求"] --> B{"数据库空闲?"}
    B -->|是| C["获取锁"]
    B -->|否| D["等待"]
    D --> E{"锁释放?"}
    E -->|是| C
    E -->|否| D
    C --> F["执行事务A"]
    F --> G["释放锁"]
    G --> H["事务B可以开始"]
```

### 并发访问示例

```dart
// 模拟并发访问
Future<void> concurrentOperations() async {
  // 操作1：读取用户
  Future<List<Map<String, dynamic>>> operation1 = database.query('users');

  // 操作2：插入新用户
  Future<int> operation2 = database.insert('users', {'name': 'Concurrent User'});

  // 并发执行
  List<dynamic> results = await Future.wait([operation1, operation2]);

  print('查询结果: ${results[0]}');
  print('插入ID: ${results[1]}');
}
```

### 死锁避免

```dart
// 错误的做法：可能导致死锁
Future<void> badConcurrentAccess() async {
  await Future.wait([
    database.transaction((txn) async {
      await txn.query('table1');
      await Future.delayed(Duration(milliseconds: 100));  // 模拟延迟
      await database.update('table2', {'data': 'value'});   // 错误：在事务中使用外部数据库对象
    }),
    database.transaction((txn) async {
      await txn.query('table2');
      await Future.delayed(Duration(milliseconds: 100));
      await database.update('table1', {'data': 'value'});   // 错误：同样问题
    }),
  ]);
}

// 正确的做法：在事务内部完成所有操作
Future<void> goodConcurrentAccess() async {
  await Future.wait([
    database.transaction((txn) async {
      await txn.query('table1');
      await txn.update('table2', {'data': 'value'});
    }),
    database.transaction((txn) async {
      await txn.query('table2');
      await txn.update('table1', {'data': 'value'});
    }),
  ]);
}
```

## 外键和约束

### 外键支持

```dart
// 启用外键约束
Database database = await openDatabase(
  'app.db',
  onConfigure: (db) async {
    await db.execute('PRAGMA foreign_keys = ON');
  },
  onCreate: (db, version) async {
    // 创建带外键的表
    await db.execute('''
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL
      )
    ''');

    await db.execute('''
      CREATE TABLE orders (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER NOT NULL,
        amount REAL NOT NULL,
        FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE
      )
    ''');
  },
);
```

### 约束处理

```dart
try {
  // 尝试插入违反外键约束的数据
  await database.insert('orders', {
    'user_id': 999,  // 不存在的用户ID
    'amount': 100.0
  });
} on DatabaseException catch (e) {
  if (e.isForeignKeyConstraintError()) {
    print('外键约束错误：引用的用户不存在');
  }
}
```

## 数据库备份和恢复

### 数据库备份

```dart
Future<void> backupDatabase(String sourcePath, String backupPath) async {
  // 关闭数据库连接
  await database.close();

  // 复制数据库文件
  File sourceFile = File(sourcePath);
  File backupFile = File(backupPath);

  await sourceFile.copy(backupPath);

  // 重新打开数据库
  database = await openDatabase(sourcePath);
}

Future<void> exportToSQL(String dbPath, String sqlPath) async {
  Database db = await openDatabase(dbPath, readOnly: true);

  // 获取所有表名
  List<Map<String, dynamic>> tables = await db.rawQuery(
    "SELECT name FROM sqlite_master WHERE type='table'"
  );

  List<String> sqlStatements = [];

  for (var table in tables) {
    String tableName = table['name'] as String;

    // 获取表结构
    List<Map<String, dynamic>> schema = await db.rawQuery(
      "PRAGMA table_info($tableName)"
    );

    // 获取表数据
    List<Map<String, dynamic>> data = await db.query(tableName);

    // 生成 INSERT 语句
    for (var row in data) {
      List<String> columns = row.keys.toList();
      List<String> values = row.values.map((value) {
        if (value is String) return "'${value.replaceAll("'", "''")}'";
        return value.toString();
      }).toList();

      sqlStatements.add(
        "INSERT INTO $tableName (${columns.join(', ')}) VALUES (${values.join(', ')})"
      );
    }
  }

  await db.close();

  // 写入 SQL 文件
  File sqlFile = File(sqlPath);
  await sqlFile.writeAsString(sqlStatements.join(';\n') + ';');
}
```

### 数据库恢复

```dart
Future<void> restoreFromSQL(String dbPath, String sqlPath) async {
  Database db = await openDatabase(dbPath);

  File sqlFile = File(sqlPath);
  String sqlContent = await sqlFile.readAsString();

  // 分割 SQL 语句
  List<String> statements = sqlContent
    .split(';')
    .map((s) => s.trim())
    .where((s) => s.isNotEmpty)
    .toList();

  await db.transaction((txn) async {
    for (String statement in statements) {
      if (statement.isNotEmpty) {
        await txn.execute(statement);
      }
    }
  });

  await db.close();
}
```

## 性能监控

### 查询性能分析

```dart
// 启用查询计时
class PerformanceMonitor {
  static Future<T> measure<T>(String operation, Future<T> Function() action) async {
    Stopwatch stopwatch = Stopwatch()..start();
    try {
      T result = await action();
      stopwatch.stop();
      print('$operation 耗时: ${stopwatch.elapsedMilliseconds}ms');
      return result;
    } catch (e) {
      stopwatch.stop();
      print('$operation 失败，耗时: ${stopwatch.elapsedMilliseconds}ms');
      rethrow;
    }
  }
}

// 使用示例
List<Map<String, dynamic>> users = await PerformanceMonitor.measure(
  '查询所有用户',
  () => database.query('users')
);
```

### 数据库统计信息

```dart
Future<void> printDatabaseStats(Database db) async {
  // 表大小统计
  List<Map<String, dynamic>> tables = await db.rawQuery('''
    SELECT name, sql FROM sqlite_master
    WHERE type='table'
  ''');

  for (var table in tables) {
    String tableName = table['name'] as String;

    // 记录数统计
    int count = Sqflite.firstIntValue(
      await db.rawQuery('SELECT COUNT(*) FROM $tableName')
    ) ?? 0;

    print('表 $tableName: $count 条记录');
  }

  // 数据库文件大小
  String dbPath = db.path;
  File dbFile = File(dbPath);
  int size = await dbFile.length();
  print('数据库文件大小: ${size} bytes (${(size / 1024 / 1024).toStringAsFixed(2)} MB)');
}
```

## 总结

本章介绍了 Sqflite 的高级特性：

- 事务处理：确保数据一致性和完整性
- 批处理操作：提高性能，减少通信开销
- 并发访问控制：理解 Sqflite 的锁定机制
- 数据读取优化：处理大数据集和内存管理
- 外键约束：维护数据引用完整性
- 备份恢复：数据安全和迁移
- 性能监控：分析和优化数据库操作

这些高级特性让 Sqflite 能够处理复杂的数据库需求，为构建健壮的 Flutter 应用提供了强大的支持。在下一章中，我们将探讨数据类型、表命名规范以及一些常见问题的解决方案。
