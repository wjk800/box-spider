# 环境快速启动

使用本项目的开发模式运行时，可通过 Docker Compose 快速启动 MongoDB 与 MySQL 依赖服务，默认账号与 `application-dev.yml` 中保持一致。

## 前提条件
- 已安装 Docker 与 Docker Compose。

## 启动数据库服务
```bash
# 启动 MongoDB 与 MySQL
docker compose up -d

# 查看容器状态
docker compose ps
```

- MySQL 默认账户：`root`，密码：`123456`，默认库：`spider`
- MongoDB 默认账户：`box`，密码：`123456`，默认库：`box`

## 初始化数据库
启动完成后，使用项目提供的脚本初始化数据：

```bash
# 初始化 MongoDB 元数据
mongo -u box -p 123456 --authenticationDatabase admin box < doc/mongoDB.sql

# 初始化 MySQL 数据表与示例数据
mysql -h 127.0.0.1 -P 3306 -uroot -p123456 spider < doc/stock.sql
```

## 验证服务是否就绪
执行以下命令确认数据库已经启动且可以接受连接：

```bash
# MySQL：返回 "1" 代表连接正常
mysql -h 127.0.0.1 -P 3306 -uroot -p123456 -e "SELECT 1" spider

# MongoDB：返回 ok: 1 代表连接正常
mongo -u box -p 123456 --authenticationDatabase admin --eval "db.runCommand({ ping: 1 })" box
```

## 启动应用进行定时爬取
确保 `application-dev.yml` 指向上面启动的数据库后，可以用以下方式启动 Spring Boot：

```bash
# 在项目根目录执行，使用 dev 配置文件
mvn -Dspring-boot.run.profiles=dev spring-boot:run
```

在 IDE（如 IntelliJ IDEA）中也可以直接运行 `com.aposs.box.spider.BoxSpiderApplication` 的 `main` 方法，并选择 `dev` 配置文件。

## 关闭与清理
```bash
# 停止并移除容器
docker compose down

# 如需删除数据卷（会清空数据）
docker compose down -v
```

> 注意：如果需要变更端口或账号密码，请同步修改 `src/main/resources/application-dev.yml` 中的配置。
