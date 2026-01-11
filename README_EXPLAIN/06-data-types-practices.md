# 第 06 章：数据类型与最佳实践

## SQLite 数据类型详解

SQLite 支持的五种基本数据类型，以及它们在 Sqflite 中的 Dart 表示。

```mermaid
graph TD
    A["SQLite 数据类型"] --> B["NULL<br>空值"]
    A --> C["INTEGER<br>整数"]
    A --> D["REAL<br>浮点数"]
    A --> E["TEXT<br>文本"]
    A --> F["BLOB<br>二进制数据"]

    B --> G["Dart: null"]
    C --> H["Dart: int"]
    D --> I["Dart: double"]
    E --> J["Dart: String"]
    F --> K["Dart: Uint8List"]

    style G fill:#e8f5e8
    style H fill:#e8f5e8
    style I fill:#e8f5e8
    style J fill:#e8f5e8
    style K fill:#e8f5e8
```

### NULL 类型

```dart
// 创建表时定义可空字段
await db.execute('''
  CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,        -- 必填字段
    email TEXT,               -- 可空字段
    phone TEXT NULL           -- 显式可空
  )
''');

// 插入包含 null 值的数据
await db.insert('users', {
  'name': 'John Doe',
  'email': null,              // 显式 null
  'phone': null               // 显式 null
});

// 查询时处理 null 值
List<Map<String, dynamic>> users = await db.query('users');
for (var user in users) {
  String name = user['name'] as String;           // 非空
  String? email = user['email'] as String?;       // 可空
  String? phone = user['phone'] as String?;       // 可空

  print('Name: $name');
  print('Email: ${email ?? 'Not provided'}');
  print('Phone: ${phone ?? 'Not provided'}');
}
```

### INTEGER 类型

支持从 -2^63 到 2^63 - 1 的整数范围。

```dart
// 创建包含各种整数类型的表
await db.execute('''
  CREATE TABLE products (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    quantity INTEGER NOT NULL DEFAULT 0,
    price_cents INTEGER,              -- 存储价格（分）
    created_at INTEGER,               -- 时间戳（毫秒）
    is_available INTEGER DEFAULT 1    -- 布尔值（0/1）
  )
''');

// 插入数据
await db.insert('products', {
  'quantity': 100,
  'price_cents': 2999,                // $29.99
  'created_at': DateTime.now().millisecondsSinceEpoch,
  'is_available': 1                   // true
});

// 查询和转换
List<Map<String, dynamic>> products = await db.query('products');
for (var product in products) {
  int quantity = product['quantity'] as int;
  double price = (product['price_cents'] as int) / 100.0;
  DateTime createdAt = DateTime.fromMillisecondsSinceEpoch(
    product['created_at'] as int
  );
  bool isAvailable = (product['is_available'] as int) == 1;

  print('数量: $quantity, 价格: \$${price.toStringAsFixed(2)}, '
        '可用: $isAvailable, 创建时间: $createdAt');
}
```

### REAL 类型

双精度浮点数，对应 Dart 的 `double` 类型。

```dart
await db.execute('''
  CREATE TABLE measurements (
    id INTEGER PRIMARY KEY,
    temperature REAL,
    humidity REAL,
    pressure REAL,
    latitude REAL,
    longitude REAL
  )
''');

// 插入科学数据
await db.insert('measurements', {
  'temperature': 23.5,
  'humidity': 65.2,
  'pressure': 1013.25,
  'latitude': 37.7749,
  'longitude': -122.4194
});

// 数值计算查询
List<Map<String, dynamic>> results = await db.rawQuery('''
  SELECT
    AVG(temperature) as avg_temp,
    MIN(temperature) as min_temp,
    MAX(temperature) as max_temp,
    COUNT(*) as count
  FROM measurements
  WHERE temperature BETWEEN ? AND ?
''', [20.0, 30.0]);

for (var result in results) {
  double avgTemp = result['avg_temp'] as double;
  double minTemp = result['min_temp'] as double;
  double maxTemp = result['max_temp'] as double;
  int count = result['count'] as int;

  print('平均温度: ${avgTemp.toStringAsFixed(1)}°C, '
        '范围: ${minTemp.toStringAsFixed(1)}°C - ${maxTemp.toStringAsFixed(1)}°C, '
        '记录数: $count');
}
```

### TEXT 类型

存储字符串数据，支持 Unicode。

```dart
await db.execute('''
  CREATE TABLE articles (
    id INTEGER PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT,
    author TEXT,
    tags TEXT,              -- JSON 字符串
    language TEXT DEFAULT 'en'
  )
''');

// 插入文本数据
await db.insert('articles', {
  'title': 'Flutter 开发最佳实践',
  'content': '本文介绍了 Flutter 开发中的各种最佳实践...',
  'author': '张三',
  'tags': '["flutter", "dart", "mobile"]',  // JSON 字符串
  'language': 'zh'
});

// 文本搜索
List<Map<String, dynamic>> articles = await db.query(
  'articles',
  where: 'title LIKE ? OR content LIKE ?',
  whereArgs: ['%Flutter%', '%最佳实践%']
);

// 全文搜索（需要 FTS 扩展）
await db.execute('''
  CREATE VIRTUAL TABLE articles_fts USING fts5(
    title, content, author
  )
''');
```

### BLOB 类型

存储二进制数据，如图片、文件等。

```dart
import 'dart:typed_data';
import 'dart:io';

await db.execute('''
  CREATE TABLE files (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    data BLOB,
    size INTEGER,
    mime_type TEXT,
    uploaded_at INTEGER
  )
''');

// 存储文件数据
Future<void> saveFile(String filePath) async {
  File file = File(filePath);
  Uint8List bytes = await file.readAsBytes();

  await db.insert('files', {
    'name': filePath.split('/').last,
    'data': bytes,
    'size': bytes.length,
    'mime_type': _getMimeType(filePath),
    'uploaded_at': DateTime.now().millisecondsSinceEpoch,
  });
}

// 读取文件数据
Future<void> loadFile(int fileId, String outputPath) async {
  List<Map<String, dynamic>> results = await db.query(
    'files',
    where: 'id = ?',
    whereArgs: [fileId]
  );

  if (results.isNotEmpty) {
    Uint8List data = results.first['data'] as Uint8List;
    File outputFile = File(outputPath);
    await outputFile.writeAsBytes(data);
  }
}

String _getMimeType(String filePath) {
  String extension = filePath.split('.').last.toLowerCase();
  switch (extension) {
    case 'jpg':
    case 'jpeg':
      return 'image/jpeg';
    case 'png':
      return 'image/png';
    case 'pdf':
      return 'application/pdf';
    default:
      return 'application/octet-stream';
  }
}
```

## 表名和列名命名规范

### SQLite 关键字冲突

以下是 SQLite 的保留关键字，使用它们作为表名或列名时需要小心：

```dart
// 危险的关键字列表
const sqliteKeywords = [
  'add', 'all', 'alter', 'and', 'as', 'autoincrement', 'between', 'case',
  'check', 'collate', 'commit', 'constraint', 'create', 'default', 'deferrable',
  'delete', 'distinct', 'drop', 'else', 'escape', 'except', 'exists', 'foreign',
  'from', 'group', 'having', 'if', 'in', 'index', 'insert', 'intersect', 'into',
  'is', 'isnull', 'join', 'limit', 'not', 'notnull', 'null', 'on', 'or', 'order',
  'primary', 'references', 'select', 'set', 'table', 'then', 'to', 'transaction',
  'union', 'unique', 'update', 'using', 'values', 'when', 'where'
];
```

### 转义处理

```dart
// 错误的做法：使用关键字作为列名
await db.execute('CREATE TABLE table (group TEXT)');  // 'group' 是关键字

// 正确的做法：使用双引号转义
await db.execute('CREATE TABLE "table" ("group" TEXT)');

// 或者使用方括号（SQLite 扩展语法）
await db.execute('CREATE TABLE [table] ([group] TEXT)');

// 在查询中使用转义
List<Map<String, dynamic>> results = await db.query(
  '"table"',
  columns: ['"group"']
);

// 或者在 where 子句中使用转义
await db.query(
  '"table"',
  where: '"group" = ?',
  whereArgs: ['admin']
);
```

### 推荐的命名规范

```dart
// 推荐：使用下划线分隔的命名
await db.execute('''
  CREATE TABLE user_profiles (
    user_id INTEGER PRIMARY KEY,
    first_name TEXT,
    last_name TEXT,
    email_address TEXT,
    phone_number TEXT,
    date_of_birth INTEGER,
    is_active INTEGER DEFAULT 1
  )
''');

// 在代码中使用常量定义表名和列名
class UserTable {
  static const String tableName = 'user_profiles';
  static const String columnId = 'user_id';
  static const String columnFirstName = 'first_name';
  static const String columnLastName = 'last_name';
  static const String columnEmail = 'email_address';
  static const String columnPhone = 'phone_number';
  static const String columnDateOfBirth = 'date_of_birth';
  static const String columnIsActive = 'is_active';
}

// 使用示例
Future<List<Map<String, dynamic>>> getActiveUsers() async {
  return await db.query(
    UserTable.tableName,
    where: '${UserTable.columnIsActive} = ?',
    whereArgs: [1]
  );
}
```

## DateTime 处理最佳实践

### 存储策略

```dart
class DateTimeHelper {
  // 策略1：毫秒时间戳（推荐）
  static int toTimestamp(DateTime dateTime) {
    return dateTime.millisecondsSinceEpoch;
  }

  static DateTime fromTimestamp(int timestamp) {
    return DateTime.fromMillisecondsSinceEpoch(timestamp);
  }

  // 策略2：ISO 8601 字符串
  static String toIsoString(DateTime dateTime) {
    return dateTime.toIso8601String();
  }

  static DateTime fromIsoString(String isoString) {
    return DateTime.parse(isoString);
  }

  // 策略3：Unix 时间戳（秒）
  static int toUnixTimestamp(DateTime dateTime) {
    return dateTime.millisecondsSinceEpoch ~/ 1000;
  }

  static DateTime fromUnixTimestamp(int timestamp) {
    return DateTime.fromMillisecondsSinceEpoch(timestamp * 1000);
  }
}

// 使用示例
await db.execute('''
  CREATE TABLE events (
    id INTEGER PRIMARY KEY,
    title TEXT,
    start_time_ms INTEGER,    -- 毫秒时间戳
    end_time_iso TEXT,        -- ISO 字符串
    created_at_unix INTEGER   -- Unix 时间戳
  )
''');

DateTime now = DateTime.now();
await db.insert('events', {
  'title': '会议',
  'start_time_ms': DateTimeHelper.toTimestamp(now),
  'end_time_iso': DateTimeHelper.toIsoString(now.add(Duration(hours: 1))),
  'created_at_unix': DateTimeHelper.toUnixTimestamp(now),
});
```

### 时区处理

```dart
class TimeZoneHelper {
  // 存储 UTC 时间
  static DateTime toUtc(DateTime dateTime) {
    return dateTime.toUtc();
  }

  // 从 UTC 恢复本地时间
  static DateTime fromUtc(DateTime utcDateTime) {
    return utcDateTime.toLocal();
  }

  // 存储时区信息
  static String storeWithTimezone(DateTime dateTime) {
    return dateTime.toIso8601String();
  }

  static DateTime loadWithTimezone(String isoString) {
    return DateTime.parse(isoString);
  }
}
```

## 布尔值处理

```dart
// SQLite 中没有布尔类型，使用 INTEGER (0/1)
await db.execute('''
  CREATE TABLE settings (
    id INTEGER PRIMARY KEY,
    notifications_enabled INTEGER DEFAULT 1,
    dark_mode_enabled INTEGER DEFAULT 0,
    auto_sync_enabled INTEGER DEFAULT 1
  )
''');

// 扩展方法简化布尔值处理
extension BoolExtension on bool {
  int toInt() => this ? 1 : 0;
}

extension IntExtension on int {
  bool toBool() => this == 1;
}

// 使用示例
await db.insert('settings', {
  'notifications_enabled': true.toInt(),
  'dark_mode_enabled': false.toInt(),
  'auto_sync_enabled': true.toInt(),
});

// 查询时转换
List<Map<String, dynamic>> settings = await db.query('settings');
for (var setting in settings) {
  bool notifications = (setting['notifications_enabled'] as int).toBool();
  bool darkMode = (setting['dark_mode_enabled'] as int).toBool();
  bool autoSync = (setting['auto_sync_enabled'] as int).toBool();
}
```

## JSON 数据处理

```dart
import 'dart:convert';

// 存储 JSON 数据
await db.execute('''
  CREATE TABLE user_preferences (
    user_id INTEGER PRIMARY KEY,
    settings TEXT,  -- JSON 字符串
    metadata TEXT   -- JSON 字符串
  )
''');

// 存储复杂对象
class UserPreferences {
  final bool notifications;
  final String theme;
  final Map<String, dynamic> customSettings;

  UserPreferences({
    required this.notifications,
    required this.theme,
    required this.customSettings,
  });

  Map<String, dynamic> toJson() => {
    'notifications': notifications,
    'theme': theme,
    'customSettings': customSettings,
  };

  factory UserPreferences.fromJson(Map<String, dynamic> json) {
    return UserPreferences(
      notifications: json['notifications'] as bool,
      theme: json['theme'] as String,
      customSettings: json['customSettings'] as Map<String, dynamic>,
    );
  }
}

// 保存和加载 JSON 数据
Future<void> saveUserPreferences(int userId, UserPreferences prefs) async {
  await db.insert('user_preferences', {
    'user_id': userId,
    'settings': jsonEncode(prefs.toJson()),
    'metadata': jsonEncode({
      'version': '1.0',
      'lastUpdated': DateTime.now().toIso8601String(),
    }),
  });
}

Future<UserPreferences?> loadUserPreferences(int userId) async {
  List<Map<String, dynamic>> results = await db.query(
    'user_preferences',
    where: 'user_id = ?',
    whereArgs: [userId]
  );

  if (results.isNotEmpty) {
    String settingsJson = results.first['settings'] as String;
    Map<String, dynamic> settings = jsonDecode(settingsJson);
    return UserPreferences.fromJson(settings);
  }

  return null;
}
```

## 当前限制和解决方案

### 并发访问限制

```mermaid
flowchart TD
    A["Sqflite 并发限制"] --> B["同一时间只能有一个写事务"]
    A --> C["读操作可以并发"]
    A --> D["事务会阻塞其他操作"]

    B --> E["解决方案：队列化操作"]
    B --> F["解决方案：使用多个数据库文件"]
    C --> G["优势：读性能好"]
    D --> H["注意：避免长事务"]
```

### 解决方案：操作队列

```dart
class DatabaseQueue {
  final Database _database;
  final Queue<Completer> _queue = Queue();
  bool _isProcessing = false;

  DatabaseQueue(this._database);

  Future<T> enqueue<T>(Future<T> Function(Database) operation) {
    Completer<T> completer = Completer<T>();
    _queue.add(completer);

    _processQueue();

    return completer.future;
  }

  void _processQueue() {
    if (_isProcessing || _queue.isEmpty) return;

    _isProcessing = true;

    Completer completer = _queue.removeFirst();

    // 执行操作
    operation(_database).then((result) {
      completer.complete(result);
      _isProcessing = false;
      _processQueue();
    }).catchError((error) {
      completer.completeError(error);
      _isProcessing = false;
      _processQueue();
    });
  }
}

// 使用示例
final queue = DatabaseQueue(database);

// 所有数据库操作都会排队执行
await queue.enqueue((db) => db.insert('users', userData));
List<Map<String, dynamic>> users = await queue.enqueue((db) => db.query('users'));
```

### 多个数据库文件

```dart
class MultiDatabaseManager {
  Database? _mainDb;
  Database? _cacheDb;
  Database? _logsDb;

  Future<Database> get mainDb async {
    _mainDb ??= await openDatabase('main.db');
    return _mainDb!;
  }

  Future<Database> get cacheDb async {
    _cacheDb ??= await openDatabase('cache.db');
    return _cacheDb!;
  }

  Future<Database> get logsDb async {
    _logsDb ??= await openDatabase('logs.db');
    return _logsDb!;
  }

  Future<void> closeAll() async {
    await _mainDb?.close();
    await _cacheDb?.close();
    await _logsDb?.close();
  }
}
```

## 总结

本章详细介绍了 Sqflite 的数据类型处理、命名规范和最佳实践：

- **数据类型映射**：SQLite 五种基本类型与 Dart 类型的对应关系
- **命名规范**：避免关键字冲突，转义处理
- **时间处理**：多种 DateTime 存储策略
- **布尔值处理**：使用 INTEGER 模拟布尔值
- **JSON 数据**：在 TEXT 字段中存储结构化数据
- **并发限制**：理解 Sqflite 的限制并提供解决方案

掌握这些知识后，您就能充分利用 Sqflite 的功能，构建高效、可靠的 Flutter 数据库应用。这些最佳实践将帮助您避免常见的陷阱，提高代码的可维护性和性能。
