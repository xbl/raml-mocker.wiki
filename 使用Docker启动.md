#### 使用 docker-compose 启动

这部分是给不太擅长折腾nodejs环境的同学准备的。在项目中增加了 `docker-compose.yml` ，需要 Docker 环境，进入目录执行

```shell
docker-compose up
```

第一次会拉取镜像，稍稍会有些慢。

##### 停止 mock server

```shell
docker-compose down
```

##### 在 docker 中执行命令

```shell
docker-compose exec raml-mocker sh
# 退出
exit
```

