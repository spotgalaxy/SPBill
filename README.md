# MoneyTrace - 个人记账管理系统

> 一款基于 Java SE 的命令行个人记账工具，用最少按键完成记账，用一条命令看清收支。

## 📌 项目简介

MoneyTrace 是一个纯控制台运行的个人记账应用，支持账单增删改查、分类管理、收支统计和 CSV 导出。项目从零搭建，不依赖任何 Web 框架，专注于 Java SE 核心能力的练习与巩固。

## 🛠️ 技术栈

| 类别 | 技术 |
| :--- | :--- |
| 语言 | Java 17 |
| 构建工具 | Maven |
| 数据库 | MySQL 8.x（阶段三） |
| 文件存储 | 自定义 CSV/JSON 格式（阶段一二） |
| 测试 | JUnit 5 |
| 工具库 | Lombok（基础注解）、opencsv（可选） |
| 版本管理 | Git |

## 📁 项目结构

```text
moneytrace/
├── pom.xml
├── README.md
├── sql/
│   └── init.sql
└── src/
    ├── main/
    │   ├── java/com/moneytrace/
    │   │   ├── Main.java
    │   │   ├── controller/
    │   │   │   └── MenuController.java
    │   │   ├── service/
    │   │   │   ├── BillService.java
    │   │   │   └── CategoryService.java
    │   │   ├── dao/
    │   │   │   ├── BillDao.java
    │   │   │   ├── CategoryDao.java
    │   │   │   └── impl/
    │   │   │       ├── FileBillDao.java
    │   │   │       └── JdbcBillDao.java
    │   │   ├── model/
    │   │   │   ├── Bill.java
    │   │   │   ├── Category.java
    │   │   │   └── BillType.java
    │   │   ├── util/
    │   │   │   ├── DbUtil.java
    │   │   │   ├── DateUtil.java
    │   │   │   └── CsvUtil.java
    │   │   └── exception/
    │   │       └── BizException.java
    │   └── resources/
    │       └── db.properties
    └── test/
        └── java/com/moneytrace/
            ├── service/
            │   └── BillServiceTest.java
            └── dao/
                └── JdbcBillDaoTest.java

```

## 🚀 快速开始

### 环境要求

- JDK 17+
- Maven 3.6+
- MySQL 8.x（阶段三需要）

### 运行方式

```bash
# 编译打包
mvn clean package

# 运行
java -jar target/moneytrace-1.0.jar

```

## 📋 功能清单

- [x] 账单增删改查
- [ ] 分类管理
- [ ] 收支统计报表
- [ ] CSV 导出
- [ ] MySQL 持久化
- [ ] 单元测试覆盖

## 🗓️ 开发里程碑

| 阶段 | 状态 | 说明 |
| :--- | :--- | :--- |
| M1 - 骨架搭建 | 🔵 进行中 | 项目结构 + 实体类 + 菜单框架 |
| M2 - 核心 CRUD | ⚪ 未开始 | 账单/分类增删改查 + 文件存储 |
| M3 - 统计 + JDBC | ⚪ 未开始 | 统计报表 + MySQL 持久化 |
| M4 - 打磨交付 | ⚪ 未开始 | 单元测试 + 导出 + README 完善 |

## 📖 学习收获

> 此章节在 M4 完成后补充，记录开发过程中的关键技术点、踩坑经验和设计决策。

## 📄 License

MIT