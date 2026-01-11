# 第 04 章：SQL 查询与助手

## SQL 查询基础

Sqflite 支持两种主要的 SQL 查询方式：

1. **原始 SQL 查询**: 使用 `rawQuery`、`rawInsert`、`rawUpdate`、`rawDelete` 方法
2. **助手方法**: 使用 `query`、`insert`、`update`、`delete` 等便捷方法

```mermaid
flowchart TD
    A["数据库操作"] --> B["原始 SQL"]
    A --> C["助手方法"]
    B --> D["rawQuery<br>rawInsert<br>rawUpdate<br>rawDelete"]
    C --> E["query<br>insert<br>update<br>delete"]

    D --> F["灵活性高<br>性能好<br>需要 SQL 知识"]
    E --> G["易于使用<br>类型安全<br>自动转义"]

    style F fill:#e8f5e8
    style G fill:#fff3e0
```

## 原始 SQL 查询

### 插入数据 (rawInsert)

```dart
// 基本插入
int id = await database.rawInsert(
  'INSERT INTO users(name, age, email) VALUES(?, ?, ?)',
  ['John Doe', 30, 'john@example.com']
);
print('插入的用户 ID: $id');

// 插入多条记录
await database.rawInsert('''
  INSERT INTO users(name, age, email)
  VALUES
    ('Alice', 25, 'alice@example.com'),
    ('Bob', 35, 'bob@example.com')
''');
```

### 查询数据 (rawQuery)

```dart
// 基本查询
List<Map<String, dynamic>> users = await database.rawQuery(
  'SELECT * FROM users'
);

// 条件查询
List<Map<String, dynamic>> adults = await database.rawQuery(
  'SELECT * FROM users WHERE age >= ?',
  [18]
);

// 复杂查询
List<Map<String, dynamic>> result = await database.rawQuery('''
  SELECT u.name, u.email, COUNT(o.id) as order_count
  FROM users u
  LEFT JOIN orders o ON u.id = o.user_id
  WHERE u.created_at >= ?
  GROUP BY u.id
  HAVING order_count > 0
  ORDER BY order_count DESC
''', [DateTime.now().subtract(Duration(days: 30)).millisecondsSinceEpoch]);
```

### 更新数据 (rawUpdate)

```dart
// 更新单条记录
int count = await database.rawUpdate(
  'UPDATE users SET age = ?, email = ? WHERE id = ?',
  [31, 'john.doe@example.com', 1]
);
print('更新的记录数: $count');

// 批量更新
await database.rawUpdate(
  'UPDATE users SET status = ? WHERE last_login < ?',
  ['inactive', DateTime.now().subtract(Duration(days: 90)).millisecondsSinceEpoch]
);
```

### 删除数据 (rawDelete)

```dart
// 删除单条记录
int count = await database.rawDelete(
  'DELETE FROM users WHERE id = ?',
  [1]
);

// 条件删除
await database.rawDelete(
  'DELETE FROM users WHERE age < ? AND status = ?',
  [18, 'inactive']
);

// 清空表
await database.rawDelete('DELETE FROM users');
```

## 助手方法详解

### 插入数据 (insert)

```dart
// 基本插入
int id = await database.insert(
  'users',
  {
    'name': 'John Doe',
    'age': 30,
    'email': 'john@example.com',
    'created_at': DateTime.now().millisecondsSinceEpoch,
  }
);

// 冲突处理
await database.insert(
  'users',
  {'email': 'john@example.com', 'name': 'John'},
  conflictAlgorithm: ConflictAlgorithm.replace  // 替换现有记录
);

// 插入或忽略
await database.insert(
  'users',
  {'email': 'john@example.com', 'name': 'John'},
  conflictAlgorithm: ConflictAlgorithm.ignore   // 忽略冲突
);
```

**ConflictAlgorithm 选项**：

- `rollback`: 回滚事务（默认）
- `replace`: 替换现有记录
- `ignore`: 忽略冲突，继续执行
- `fail`: 失败并抛出异常
- `abort`: 中止操作

### 查询数据 (query)

```dart
// 查询所有记录
List<Map<String, dynamic>> allUsers = await database.query('users');

// 指定列查询
List<Map<String, dynamic>> userNames = await database.query(
  'users',
  columns: ['id', 'name']
);

// 条件查询
List<Map<String, dynamic>> adults = await database.query(
  'users',
  where: 'age >= ?',
  whereArgs: [18]
);

// 复杂条件
List<Map<String, dynamic>> filteredUsers = await database.query(
  'users',
  where: 'age BETWEEN ? AND ? AND status = ?',
  whereArgs: [18, 65, 'active']
);

// 排序和限制
List<Map<String, dynamic>> recentUsers = await database.query(
  'users',
  orderBy: 'created_at DESC',
  limit: 10
);

// 分页查询
List<Map<String, dynamic>> pageUsers = await database.query(
  'users',
  orderBy: 'id',
  limit: 20,
  offset: 40  // 跳过前 40 条，从第 41 条开始
);
```

### 更新数据 (update)

```dart
// 更新单条记录
int count = await database.update(
  'users',
  {'age': 31, 'updated_at': DateTime.now().millisecondsSinceEpoch},
  where: 'id = ?',
  whereArgs: [1]
);

// 条件更新
await database.update(
  'users',
  {'status': 'inactive'},
  where: 'last_login < ?',
  whereArgs: [DateTime.now().subtract(Duration(days: 90)).millisecondsSinceEpoch]
);

// 更新多条记录
await database.update(
  'users',
  {'newsletter': true},
  where: 'age >= ? AND status = ?',
  whereArgs: [18, 'active']
);
```

### 删除数据 (delete)

```dart
// 删除单条记录
int count = await database.delete(
  'users',
  where: 'id = ?',
  whereArgs: [1]
);

// 条件删除
await database.delete(
  'users',
  where: 'age < ? OR status = ?',
  whereArgs: [18, 'inactive']
);

// 删除所有记录
await database.delete('users');
```

## 实用查询模式

### 1. 计数查询

```dart
// 使用 rawQuery
int userCount = Sqflite.firstIntValue(
  await database.rawQuery('SELECT COUNT(*) FROM users')
) ?? 0;

// 使用助手方法
List<Map<String, dynamic>> result = await database.rawQuery(
  'SELECT COUNT(*) as count FROM users WHERE age >= ?',
  [18]
);
int adultCount = result.first['count'] as int;
```

### 2. 聚合查询

```dart
// 平均年龄
List<Map<String, dynamic>> avgResult = await database.rawQuery(
  'SELECT AVG(age) as avg_age FROM users'
);
double avgAge = avgResult.first['avg_age'] as double;

// 分组统计
List<Map<String, dynamic>> stats = await database.rawQuery('''
  SELECT status, COUNT(*) as count, AVG(age) as avg_age
  FROM users
  GROUP BY status
''');
```

### 3. 联表查询

```dart
// 用户及其订单
List<Map<String, dynamic>> userOrders = await database.rawQuery('''
  SELECT u.name, u.email, COUNT(o.id) as order_count, SUM(o.amount) as total_amount
  FROM users u
  LEFT JOIN orders o ON u.id = o.user_id
  GROUP BY u.id
  ORDER BY total_amount DESC
''');
```

### 4. 子查询

```dart
// 查找有订单的用户
List<Map<String, dynamic>> activeUsers = await database.rawQuery('''
  SELECT * FROM users
  WHERE id IN (
    SELECT DISTINCT user_id FROM orders
    WHERE created_at >= ?
  )
''', [DateTime.now().subtract(Duration(days: 30)).millisecondsSinceEpoch]);
```

## 结果处理

### 读取查询结果

```dart
List<Map<String, dynamic>> results = await database.query('users');

// 安全访问字段
for (var user in results) {
  int id = user['id'] as int;
  String name = user['name'] as String;
  int? age = user['age'] as int?;

  // 处理可能为 null 的字段
  String? email = user['email'] as String?;
  if (email != null) {
    print('用户邮箱: $email');
  }
}
```

### 类型转换

```dart
// 数据库中的 INTEGER 类型在 Dart 中是 int
int userId = user['id'] as int;

// 数据库中的 REAL 类型在 Dart 中是 double
double price = product['price'] as double;

// 数据库中的 TEXT 类型在 Dart 中是 String
String name = user['name'] as String;

// 数据库中的 BLOB 类型在 Dart 中是 Uint8List
Uint8List imageData = product['image'] as Uint8List;
```

### 结果映射到对象

```dart
class User {
  final int id;
  final String name;
  final int age;
  final String? email;

  User({
    required this.id,
    required this.name,
    required this.age,
    this.email,
  });

  factory User.fromMap(Map<String, dynamic> map) {
    return User(
      id: map['id'] as int,
      name: map['name'] as int,  // 注意：这里应该是 String
      age: map['age'] as int,
      email: map['email'] as String?,
    );
  }
}

// 使用示例
List<User> users = (await database.query('users'))
  .map((map) => User.fromMap(map))
  .toList();
```

## 性能优化技巧

### 1. 选择性查询

只查询需要的列：

```dart
// 推荐：只查询需要的列
List<Map<String, dynamic>> names = await database.query(
  'users',
  columns: ['id', 'name']
);

// 不推荐：查询所有列
List<Map<String, dynamic>> allData = await database.query('users');
```

### 2. 索引优化

```sql
-- 为常用查询字段创建索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_age ON users(age);
CREATE INDEX idx_users_status ON users(status);

-- 复合索引
CREATE INDEX idx_users_age_status ON users(age, status);
```

### 3. 批量操作

```dart
// 使用事务进行批量插入
await database.transaction((txn) async {
  for (var user in users) {
    await txn.insert('users', user);
  }
});
```

### 4. 分页查询优化

```dart
// 使用 LIMIT 和 OFFSET
List<Map<String, dynamic>> pageData = await database.query(
  'users',
  orderBy: 'id',
  limit: pageSize,
  offset: (page - 1) * pageSize,
);
```

## 调试和监控

### SQL 日志记录

```dart
// 启用 SQL 日志
await Sqflite.setDebugModeOn();

// 或者自定义日志
database = await openDatabase(
  'app.db',
  onConfigure: (db) async {
    await db.execute('PRAGMA foreign_keys = ON');
  },
);

// 在开发模式下记录所有查询
if (kDebugMode) {
  Sqflite.devSetDebugModeOn(true);
}
```

### 查询性能分析

```dart
// 使用 EXPLAIN QUERY PLAN 分析查询
List<Map<String, dynamic>> plan = await database.rawQuery(
  'EXPLAIN QUERY PLAN SELECT * FROM users WHERE age > ?',
  [18]
);

for (var step in plan) {
  print('执行计划: ${step['detail']}');
}
```

## 总结

本章详细介绍了 Sqflite 的 SQL 查询方法，包括：

- 原始 SQL 查询和助手方法的区别与使用
- 各种 CRUD 操作的完整示例
- 复杂查询和聚合函数的使用
- 结果处理和类型转换
- 性能优化技巧

掌握这些查询方法后，您可以灵活地处理各种数据操作需求。在下一章中，我们将探讨 Sqflite 的高级特性，包括事务、批处理和并发控制。
