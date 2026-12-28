# 校园自习室预约管理系统

学生可以按日期和时段查找空座，在座位图上选座预约，到场后出示二维码签到。管理员负责审核学生资料、维护自习室和座位、处理违约记录，并通过统计报表了解各自习室的使用情况。

这是一个数据库课程设计项目。仓库包含 Spring Boot 3.5 后端、Vue 3 前端、MySQL 8 建表脚本与演示数据，以及设计报告和答辩资料。前端已构建到 Spring Boot 的静态资源目录，运行演示只需启动 MySQL 和后端。

[首次部署](#首次部署) · [日常启动](#日常启动) · [演示账号](#演示账号) · [预约与并发控制](#预约与并发控制) · [课程设计资料](#课程设计资料)

## 演示账号

| 角色 | 账号 | 密码 | 可以体验的功能 |
| --- | --- | --- | --- |
| 学生 | `202225220101` | `123456` | 查询空座、预约与取消、签到签退、查看信用记录和学习时长 |
| 普通管理员 | `admin` | `admin123` | 审核注册、扫码签到、维护座位、发布公告、处理反馈和查看统计 |
| 超级管理员 | `superadmin` | `super123` | 管理管理员账号、设置预约上限与信用奖惩规则 |

演示时可以用两个浏览器窗口分别登录学生和管理员账号。学生选择自习室、日期和时段后提交预约，在「我的预约」中查看记录。管理员可以在预约管理中核对该记录。签到窗口为预约开始前 15 分钟至开始后 15 分钟。

> [!NOTE]
> 默认配置会在启动时同步演示账号密码、状态和部分信用数据。需要保留对演示账号的修改时，在本地配置中设置 `app.demo.sync-accounts-on-startup=false`。

## 首次部署

以下命令适用于 Windows PowerShell。推荐使用 JDK 21 和 MySQL 8.0，确保 `JAVA_HOME` 指向 JDK，`mysql` 命令可用且 MySQL 服务正在运行。项目自带 Maven Wrapper，首次构建需要联网下载依赖。

```powershell
git clone https://github.com/diamond-RPG/-.git study-room
cd study-room
.\mvnw.cmd -version
mysql --version
```

### 1. 创建空库并导入演示数据

> [!WARNING]
> `start.bat` 每次执行都会删除并重建 `study_room_reservation` 数据库。`database-full.sql` 也包含删表语句。已有可用数据库时，直接进入连接配置或[日常启动](#日常启动)。

在项目根目录进入 MySQL 命令行，按提示输入本机数据库密码。

```powershell
mysql --host=127.0.0.1 --port=3306 --user=root --default-character-set=utf8mb4 -p
```

先执行建库语句。如果提示同名数据库已存在，请停止导入，先确认库中数据的用途。

```sql
CREATE DATABASE study_room_reservation CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

建库成功后，在同一个 MySQL 会话中执行以下命令。

```sql
USE study_room_reservation;
SOURCE docs/06-部署配置/database-full.sql;
SHOW TABLES;
EXIT;
```

### 2. 配置本机连接

在项目根目录运行以下命令，首次创建本地配置文件。

```powershell
$localConfig = 'src/main/resources/application-local.properties'
if (!(Test-Path $localConfig)) {
    Copy-Item "$localConfig.example" $localConfig
}
notepad $localConfig
```

将示例中的用户名和密码替换为本机 MySQL 凭据。应用启动时会检查表结构并维护统计视图，因此连接账号需要该库的读写及建表、修改表结构、创建与删除视图权限。`application-local.properties` 已列入 `.gitignore`。

```properties
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/study_room_reservation?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true&useSSL=false
spring.datasource.username=你的数据库用户名
spring.datasource.password=你的数据库密码
server.address=127.0.0.1
server.port=8080
```

### 3. 校验演示数据

将 `-User` 后的值改为上一步配置的用户名。校验脚本会读取本地配置中的密码。

```powershell
.\scripts\verify-v3-dictionary.ps1 -User root
```

完整演示数据应得到 `PASS=17 FAIL=0`。校验项包括 16 张业务表、24 条外键、统计视图 `v_room_daily_usage`、演示学生、上传材料和前端静态资源。

## 日常启动

确认 MySQL 服务正在运行后，在含有 `pom.xml` 的项目根目录执行以下命令。

```powershell
.\mvnw.cmd spring-boot:run
```

看到 `Tomcat started on port 8080` 并完成数据库初始化后，打开 [http://127.0.0.1:8080](http://127.0.0.1:8080)。在启动终端按 `Ctrl+C` 可停止应用。

## 预约与并发控制

一次预约由一条 `reservation` 记录和多条 `reservation_slot` 记录组成。例如，预约 09:00–10:00 会占用 6 个连续的 10 分钟时段。

1. 后端校验预约日期、时长、信用状态和个人预约冲突。
2. 在同一事务中写入预约和时段。`uk_seat_slot(seat_id, slot_start)` 唯一约束阻止两个请求同时占用同一座位的同一时段。写入冲突时，事务回滚。
3. 取消预约时释放对应时段，保留预约记录，并按规则更新信用分与信用流水。

实现见 [AppService.java](src/main/java/com/scau/campusstudyroomreservationmanagementsystem/service/AppService.java) 和 [数据库定义](docs/06-部署配置/database-full.sql)。

## 开发与测试

| 模块 | 技术与入口 |
| --- | --- |
| 后端 | Spring Boot 3.5、Spring Security、JWT。主要业务查询使用 Spring JDBC 的 `JdbcTemplate`，项目也引入了 MyBatis 依赖。[Java 源码](src/main/java/) |
| 前端 | Vue 3、Vite、Element Plus、Axios、ECharts。[前端源码](frontend/src/) |
| 数据库 | MySQL 8.0。[表结构与演示数据](docs/06-部署配置/) |
| 运行资源 | [座位布局图与材料](uploads/)、[预约与信用规则](system_config.json)、[已构建前端](src/main/resources/static/) |

### 修改前端

安装 Node.js 22.12+ 和 npm。在后端运行时，另开终端从项目根目录执行以下命令。

```powershell
cd frontend
npm ci
npm run dev
```

开发页面位于 [http://localhost:5173](http://localhost:5173)，Vite 将 `/api` 请求代理至后端 8080 端口。在 `frontend` 目录执行 `npm run build` 会重新生成 `src/main/resources/static/` 下的文件，随后重启后端即可查看打包结果。

### 验证预约流程

从项目根目录运行 [RealDataChainIntegrationTest](src/test/java/com/scau/campusstudyroomreservationmanagementsystem/RealDataChainIntegrationTest.java)。该测试使用 H2 内存数据库，检查预约写入、时段占用、取消扣分和统计结果。

```powershell
.\mvnw.cmd '-Dtest=RealDataChainIntegrationTest' test
```

## 课程设计资料

| 主题 | 资料 |
| --- | --- |
| 项目结构 | [架构与导航](架构与文档导航.md) · [目录说明](PROJECT_STRUCTURE.md) · [需求与设计](docs/05-需求与设计/) |
| 数据库设计 | [数据库完整说明](docs/06-部署配置/数据库完整说明.md) · [范式与设计说明](docs/06-部署配置/数据库范式与设计说明.md) · [业务流程图](docs/05-需求与设计/2.3.5-系统总体业务闭环流程图.png) |
| 课程报告 | [在线阅读](docs/08-课设交付/数据库课程设计报告.md) · [下载 Word 版](docs/08-课设交付/数据库课程设计报告.docx) |
| 源码与接口 | [项目理解指南](docs/09-理解与讲解/01-项目理解指南.md) · [功能问答](docs/09-理解与讲解/03-功能问答-定位环境.md) · [API 交付矩阵](docs/09-理解与讲解/DELIVERY_MATRIX.md) |
| 答辩准备 | [答辩讲解手册](docs/09-理解与讲解/02-答辩讲解手册.md) · [数据库设计答辩专章](docs/09-理解与讲解/04-数据库设计答辩专章.md) · [讲解导航](docs/09-理解与讲解/00-文档导航.md) |
| Word 讲义 | [项目理解指南](docs/09-理解与讲解/docx/01-项目理解指南.docx) · [答辩讲解手册](docs/09-理解与讲解/docx/02-答辩讲解手册.docx) |
| 部署与索引 | [安装指南](INSTALL.md) · [全部文档](docs/README.md) |

基于 [CZF312 的校园自习室预约管理系统](https://github.com/CZF312/CampusStudyRoomReservationManagementSystem) 整理，保留原项目提交历史。
