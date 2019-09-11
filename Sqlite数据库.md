##
实现对数据库版本进行管理，SQLiteOpenHelper类提供了两个重要的方法，**分别是onCreate(SQLiteDatabase db)和onUpgrade(SQLiteDatabase 

db, int oldVersion, int newVersion)，前者用于初次使用软件时生成数据库表，后者用于升级软件时更新数据库表结构**当调用

SQLiteOpenHelper的getWritableDatabase()或者getReadableDatabase()方法获取用于操作数据库的SQLiteDatabase实例的时候，如果数据库不

存在，Android系统会自动生成一个数据库，接着调用onCreate()方法，**onCreate()方法在初次生成数据库时才会被调用，在onCreate()方法里可以

生成数据库表结构及添加一些应用使用到的初始化数据。onUpgrade()方法在数据库的版本发生变化时会被调用，一般在软件升级时才需改变版本

号**Android提供了一个名为SQLiteDatabase的类，该类封装了一些操作数据库的API，使用该类可以完成对数据进行添加(Create)、查询(Retrieve)、更新(Update)和删除(Delete)操作（这些操作简称为CRUD）。

**对SQLiteDatabase的学习，我们应该重点掌握execSQL()和rawQuery()方法。 execSQL()方法可以执行insert、delete、update和CREATE TABLE之

类有更改行为的SQL语句； rawQuery()方法可以执行select语句。**

##基本的SQL语句
```1. 创建表

    primary key:主键
    autoincrement：自增型变量
    if not exists ：如果创建的表存在就不在创建

1."create table if not exists 表名 (id integer primary key autoincrement, 列名1,列名2, 列名3)"
2. 增（插入）

"insert into 表名(列名1,列名2,列名3) values(?,?,?)", new Object[]{列名1的值, 列名2的值, 列名3的值}
3. 删

"delete from person where 列名 = ?",new String[]{删除条件}
4. 改（更新）

"update person set 修改的列名 = ? where 修改的列名 = ?", new String[]{原来的值, 修改的值}
5. 查

"select * from person where 查询的列名 like ?",new String[]{条件}
6.删除表

drop table if exists 表名
7.清空表

delete from if exists 表名
基本使用
```