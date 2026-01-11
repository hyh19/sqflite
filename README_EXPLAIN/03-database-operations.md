# 第 03 章：数据库操作

## 数据库生命周期

Sqflite 数据库的操作遵循特定的生命周期管理，确保资源的高效利用和数据的一致性。

```mermaid
stateDiagram-v2
    [*] --> 数据库不存在
    数据库不存在 --> 创建数据库: openDatabase()
    创建数据库 --> 数据库就绪: onCreate 执行完成
    数据库不存在 --> 打开现有数据库: openDatabase()
    打开现有数据库 --> 版本检查: 检查版本号
    版本检查 --> 数据库就绪: 版本匹配
    版本检查 --> 版本升级: 版本不匹配
    版本升级 --> 数据库就绪: onUpgrade 执行完成
    数据库就绪 --> 执行操作: CRUD 操作
    执行操作 --> 数据库就绪
    数据库就绪 --> [*]: close()
```

## 数据库路径管理

### 默认路径获取

Sqflite 提供了便捷的方法来获取数据库存储路径：

```dart
import 'package:sqflite/sqflite.dart';
import 'package:path/path.dart';

// 获取数据库存储目录
String databasesPath = await getDatabasesPath();
print('数据库目录: $databasesPath');

// 构建完整的数据库文件路径
String dbPath = join(databasesPath, 'my_app.db');
```

**平台差异**：

| 平台 | 路径位置 | 示例 |
|------|---------|------|
| Android | `data/data/com.example.app/databases/` | `/data/data/com.example.app/databases/my_app.db` |
| iOS | `Documents/` | `Documents/my_app.db` |
| macOS | `Application Support/` | `Application Support/my_app.db` |

### 自定义路径

如果需要将数据库存储在特定位置，可以直接指定完整路径：

```dart
// 存储在应用文档目录
Directory documentsDirectory = await getApplicationDocumentsDirectory();
String customPath = join(documentsDirectory.path, 'data', 'app.db');

// 或者使用外部存储（仅 Android）
Directory externalDirectory = await getExternalStorageDirectory();
String externalPath = join(externalDirectory!.path, 'backup.db');
```

## 数据库打开和配置

### 基本打开方式

最简单的数据库打开方式：

```dart
Database database = await openDatabase('my_app.db');
```

### 高级配置

完整的数据库配置选项：

```dart
Database database = await openDatabase(
  // 数据库路径
  'my_app.db',

  // 数据库版本
  version: 1,

  // 首次创建数据库时的回调
  onCreate: (Database db, int version) async {
    await db.execute('''
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT UNIQUE,
        age INTEGER,
        created_at INTEGER
      )
    ''');
  },

  // 数据库升级时的回调
  onUpgrade: (Database db, int oldVersion, int newVersion) async {
    // 处理版本升级逻辑
  },

  // 数据库降级时的回调（可选）
  onDowngrade: (Database db, int oldVersion, int newVersion) async {
    // 处理版本降级逻辑
  },

  // 数据库打开时的回调
  onOpen: (Database db) async {
    print('数据库已打开');
  },

  // 是否只读模式
  readOnly: false,

  // 单线程模式（调试用）
  singleInstance: true,
);
```

## 版本管理和迁移

### 版本控制的重要性

数据库版本管理是 Sqflite 的核心特性之一，它确保：

- 数据结构随应用版本演化
- 向后兼容性
- 数据迁移的有序进行

### 版本升级示例

```dart
Database database = await openDatabase(
  'app.db',
  version: 3,  // 当前版本
  onCreate: (db, version) async {
    // 版本 1 的初始结构
    await _createV1Tables(db);
  },
  onUpgrade: (db, oldVersion, newVersion) async {
    // 从旧版本升级到新版本
    for (int i = oldVersion + 1; i <= newVersion; i++) {
      await _upgradeToVersion(db, i);
    }
  },
);

// 版本升级函数
Future<void> _upgradeToVersion(Database db, int version) async {
  switch (version) {
    case 2:
      // 版本 2: 添加新表
      await db.execute('CREATE TABLE settings (key TEXT PRIMARY KEY, value TEXT)');
      break;
    case 3:
      // 版本 3: 修改现有表
      await db.execute('ALTER TABLE users ADD COLUMN phone TEXT');
      break;
  }
}
```

### 迁移策略

#### 策略一：增量迁移

```dart
onUpgrade: (db, oldVersion, newVersion) async {
  if (oldVersion < 2) {
    await db.execute('ALTER TABLE users ADD COLUMN email TEXT');
  }
  if (oldVersion < 3) {
    await db.execute('CREATE TABLE posts (id INTEGER PRIMARY KEY, title TEXT)');
  }
}
```

#### 策略二：重建表

对于复杂的结构变更，可能需要重建表：

```dart
onUpgrade: (db, oldVersion, newVersion) async {
  if (oldVersion < 2) {
    // 重命名原表
    await db.execute('ALTER TABLE users RENAME TO users_old');

    // 创建新表
    await db.execute('''
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT NOT NULL,
        phone TEXT
      )
    ''');

    // 迁移数据
    await db.execute('''
      INSERT INTO users (id, name, email)
      SELECT id, name, email FROM users_old
    ''');

    // 删除旧表
    await db.execute('DROP TABLE users_old');
  }
}
```

## 数据库关闭

### 正确关闭数据库

```dart
// 同步关闭
await database.close();

// 在 Widget 生命周期中
class MyDatabaseManager extends State<MyWidget> {
  Database? _database;

  @override
  void dispose() {
    _database?.close();
    super.dispose();
  }
}
```

### 资源管理最佳实践

```dart
class DatabaseHelper {
  static Database? _database;

  static Future<Database> get database async {
    if (_database != null) return _database!;
    _database = await _initDatabase();
    return _database!;
  }

  static Future<Database> _initDatabase() async {
    String path = join(await getDatabasesPath(), 'app.db');
    return await openDatabase(
      path,
      version: 1,
      onCreate: _onCreate,
    );
  }

  static Future<void> _onCreate(Database db, int version) async {
    // 创建表结构
  }

  // 应用退出时调用
  static Future<void> close() async {
    await _database?.close();
    _database = null;
  }
}
```

## 数据库状态检查

### 检查数据库是否存在

```dart
Future<bool> databaseExists(String path) async {
  return await databaseFactory.databaseExists(path);
}
```

### 获取数据库信息

```dart
// 获取数据库路径
String path = await getDatabasesPath();

// 检查数据库是否可写
bool isWritable = await File(path).exists();

// 获取数据库文件大小
int size = await File(path).length();
```

## 并发访问处理

### 单例模式

Sqflite 默认使用单例模式管理数据库连接：

```dart
class DatabaseManager {
  static Database? _instance;

  static Future<Database> get instance async {
    _instance ??= await openDatabase('app.db');
    return _instance!;
  }
}
```

### 连接池（高级用法）

对于高并发场景，可以考虑维护多个连接：

```dart
class ConnectionPool {
  final List<Database> _connections = [];
  final int maxConnections;

  ConnectionPool({this.maxConnections = 5});

  Future<Database> getConnection() async {
    if (_connections.isEmpty) {
      Database db = await openDatabase('app.db');
      _connections.add(db);
    }
    return _connections.first;
  }
}
```

## 错误处理

### 数据库操作错误处理

```dart
try {
  Database db = await openDatabase('app.db');
  // 数据库操作
} on DatabaseException catch (e) {
  print('数据库错误: ${e.message}');
} catch (e) {
  print('未知错误: $e');
}
```

### 常见错误及解决方案

| 错误类型 | 可能原因 | 解决方案 |
|---------|---------|---------|
| `DatabaseException` | SQL 语法错误 | 检查 SQL 语句语法 |
| `FileSystemException` | 权限问题 | 检查文件权限 |
| `LockException` | 数据库锁定 | 确保正确关闭连接 |
| `VersionException` | 版本冲突 | 检查版本管理逻辑 |

## 性能优化

### 1. 连接复用

避免频繁打开/关闭数据库：

```dart
// 推荐：复用连接
class DatabaseService {
  Database? _db;

  Future<Database> get db async {
    _db ??= await openDatabase('app.db');
    return _db!;
  }
}
```

### 2. 批量操作

使用事务进行批量操作：

```dart
await database.transaction((txn) async {
  for (var item in items) {
    await txn.insert('table', item);
  }
});
```

### 3. 索引优化

为常用查询字段创建索引：

```sql
-- 创建索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_name ON users(name);
```

## 总结

本章介绍了 Sqflite 数据库操作的核心概念：

- 数据库的打开、配置和关闭
- 版本管理和数据迁移策略
- 并发访问和资源管理
- 错误处理和性能优化

掌握这些基础操作后，您就可以构建健壮的数据库应用了。在下一章中，我们将深入探讨 SQL 查询和 Sqflite 提供的助手方法。
