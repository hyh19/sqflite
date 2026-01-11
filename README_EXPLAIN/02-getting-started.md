# 第 02 章：入门指南

## 环境要求

在使用 Sqflite 之前，请确保您的开发环境满足以下要求：

- **Flutter SDK**: 2.0.0 或更高版本
- **Dart SDK**: 2.12.0 或更高版本
- **Android**: API 16 (Android 4.1) 或更高版本
- **iOS**: iOS 9.0 或更高版本
- **macOS**: macOS 10.11 或更高版本

## 安装 Sqflite

### 方法一：使用 Flutter CLI（推荐）

在项目根目录打开终端，运行以下命令：

```bash
flutter pub add sqflite
```

此命令会自动：

1. 将 `sqflite` 添加到 `pubspec.yaml` 文件的依赖项中
2. 运行 `flutter pub get` 下载依赖包

添加后的 `pubspec.yaml` 文件将包含：

```yaml
dependencies:
  flutter:
    sdk: flutter
  sqflite: ^2.3.0  # 版本号可能因最新版本而异
```

### 方法二：手动添加依赖

直接在 `pubspec.yaml` 文件中的 `dependencies` 部分添加：

```yaml
dependencies:
  sqflite: ^2.3.0
```

然后运行：

```bash
flutter pub get
```

## 导入包

在需要使用 Sqflite 的 Dart 文件中导入包：

```dart
import 'package:sqflite/sqflite.dart';
```

## 平台特定配置

### Android 配置

对于 Android 平台，Sqflite 可以直接使用，无需额外配置。但是如果您的应用需要更高的数据库性能或特定功能，可以在 `android/app/build.gradle` 中进行配置：

```gradle
android {
    // ...

    defaultConfig {
        // ...
        minSdkVersion 16  // Sqflite 支持的最低版本
    }
}
```

### iOS 配置

iOS 平台同样无需额外配置，Sqflite 会自动处理所有必要的配置。

### macOS 配置

macOS 支持需要启用必要的权限。在 `macOS/Runner/DebugProfile.entitlements` 和 `macOS/Runner/Release.entitlements` 文件中添加：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- 其他权限 -->
    <key>com.apple.security.files.user-selected.read-write</key>
    <true/>
</dict>
</plist>
```

### Web 支持（可选）

如果需要 Web 支持，需要额外添加 `sqflite_common_ffi_web` 包：

```bash
flutter pub add sqflite_common_ffi_web
```

然后在 `web/index.html` 中初始化：

```html
<!DOCTYPE html>
<html>
<head>
    <!-- 其他配置 -->
    <script src="packages/sqflite_common_ffi_web/src/worker.dart.js" defer></script>
</head>
<body>
    <!-- 应用内容 -->
</body>
</html>
```

## 第一个 Sqflite 应用

让我们创建一个简单的 Sqflite 示例应用：

```dart
import 'dart:async';
import 'package:flutter/material.dart';
import 'package:sqflite/sqflite.dart';
import 'package:path/path.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Sqflite Demo',
      home: HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  @override
  _HomePageState createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  Database? _database;

  @override
  void initState() {
    super.initState();
    _initDatabase();
  }

  Future<void> _initDatabase() async {
    // 获取数据库路径
    String path = join(await getDatabasesPath(), 'demo.db');

    // 打开数据库
    _database = await openDatabase(
      path,
      version: 1,
      onCreate: (db, version) async {
        // 创建表
        await db.execute('''
          CREATE TABLE users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            age INTEGER
          )
        ''');
      },
    );

    setState(() {});
  }

  Future<void> _addUser() async {
    if (_database != null) {
      await _database!.insert('users', {
        'name': 'John Doe',
        'age': 30,
      });
    }
  }

  Future<List<Map<String, dynamic>>> _getUsers() async {
    if (_database != null) {
      return await _database!.query('users');
    }
    return [];
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: Title: 'Sqflite Demo'),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            ElevatedButton(
              onPressed: _addUser,
              child: Text('添加用户'),
            ),
            SizedBox(height: 20),
            FutureBuilder<List<Map<String, dynamic>>>(
              future: _getUsers(),
              builder: (context, snapshot) {
                if (snapshot.hasData) {
                  return Column(
                    children: snapshot.data!.map((user) {
                      return Text('ID: ${user['id']}, 姓名: ${user['name']}, 年龄: ${user['age']}');
                    }).toList(),
                  );
                }
                return CircularProgressIndicator();
              },
            ),
          ],
        ),
      ),
    );
  }

  @override
  void dispose() {
    _database?.close();
    super.dispose();
  }
}
```

## 代码详解

### 1. 数据库路径获取

```dart
String path = join(await getDatabasesPath(), 'demo.db');
```

- `getDatabasesPath()` 返回应用数据库目录的路径
- 在 Android 上是 `data/data/your.package.name/databases`
- 在 iOS 上是 `Documents` 目录

### 2. 数据库打开

```dart
_database = await openDatabase(
  path,
  version: 1,
  onCreate: (db, version) async {
    // 创建表结构
  },
);
```

关键参数：

- `path`: 数据库文件路径
- `version`: 数据库版本号，用于迁移
- `onCreate`: 数据库首次创建时的回调

### 3. 表创建

```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  age INTEGER
)
```

- `id`: 主键，自增长
- `name`: 文本类型，必填
- `age`: 整数类型，可选

## 常见问题解决

### 问题：数据库文件在哪里？

**解决方案**：

- Android: `/data/data/com.your.package.name/databases/`
- iOS: `Documents/` 目录
- 使用 `getDatabasesPath()` 获取确切路径

### 问题：如何查看数据库内容？

**解决方案**：

1. 使用 Android Studio 的 Device File Explorer
2. 使用 iOS Simulator 并访问应用沙盒
3. 使用数据库浏览器工具如 DB Browser for SQLite

### 问题：版本升级如何处理？

**解决方案**：
使用 `onUpgrade` 回调：

```dart
Database db = await openDatabase(
  path,
  version: 2,  // 升级到版本 2
  onUpgrade: (db, oldVersion, newVersion) async {
    if (oldVersion < 2) {
      // 执行升级逻辑
      await db.execute('ALTER TABLE users ADD COLUMN email TEXT');
    }
  },
);
```

## 最佳实践

### 1. 错误处理

始终使用 try-catch 包装数据库操作：

```dart
try {
  await _database!.insert('users', userData);
} catch (e) {
  print('插入用户失败: $e');
}
```

### 2. 资源管理

确保在应用退出时关闭数据库连接：

```dart
@override
void dispose() {
  _database?.close();
  super.dispose();
}
```

### 3. 异步操作

所有数据库操作都是异步的，确保在适当的地方使用 `await`：

```dart
// 正确
Future<void> saveUser() async {
  await _database!.insert('users', userData);
}

// 错误 - 缺少 await
void saveUser() {
  _database!.insert('users', userData);  // 不会等待操作完成
}
```

## 下一步

现在您已经掌握了 Sqflite 的基本安装和配置。在下一章中，我们将深入探讨数据库的基本操作，包括打开、关闭数据库以及版本管理机制。
