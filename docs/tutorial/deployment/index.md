

# 运维部署

## Docker Compose 部署

Flexmodel 服务端默认使用 `cjbi/flexmodel-server:latest`。已有部署若在 `.env` 中指定了原生镜像，升级时请将
`FLEXMODEL_SERVER_IMAGE` 改为此 JVM 镜像。

首次部署时，在项目根目录执行以下命令，在启动服务前按需配置 `.env`。

```bash
cd deploy/docker-compose
cp .env.template .env
docker compose pull
docker compose up -d
```

## 从源码构建

安装 Java 25 后，在项目根目录使用 Maven Wrapper 构建。部署时需保留整个 `quarkus-app` 目录。

```bash
./flexmodel-server/mvnw clean package -pl flexmodel-server -am -DskipTests
cd flexmodel-server
java -jar target/quarkus-app/quarkus-run.jar
```

## 部署要求

1. 硬件配置要求：内存至少 2GB，磁盘 40GB

2. 运行环境要求：Linux + Docker


需要通过jdbc连接数据源

以下为已经适配，集成测试用例测试通过的数据库版本

**关系型数据库**

| 数据库名称      | 兼容版本/已验证版本    | 连接参数                   |
|------------|---------------|------------------------|
| MySQL      | 8.0           |                        |
| MariaDB    | 10.3.6        |                        |
| Oracle     | 21c           |                        |
| SQL Server | 2017-CU12     |                        |
| PostgreSQL | 16-3.4-alpine |                        |
| DB2        | 11.5.0.0a     | progressiveStreaming=2 |
| SQLite     | 3.45.3        |                        |
| Informix   | 14.10         |                        |
| GBase      | 8s            | DELIMIDENT=y;          |
| 达梦         | DM8           |                        |
| TiDB       | v7.1.5        |                        |

**文档型数据库**

| 数据库名称   | 兼容版本 | 连接参数 |
|---------|------|------|
| MongoDB | 5.0  |      |

请见Github代码仓库，以下为docker-compose部署示例：

https://github.com/flexmodel-dev/flexmodel/tree/main/deploy
