# 快速上手

1. 获取镜像  
    ```
    docker pull o1si/miui-auto-tasks:latest
    ```  

2. 编辑 `config.env` 配置文件，运行并挂载到容器 `/srv/config.env`  

    ```
    docker run -d \
    -v /path/to/config.env:/srv/config.env \
    o1si/miui-auto-tasks:latest
    ```  

3. 修改定时任务时间（可选）

    ```
    docker run -d \
    -v /path/to/config.env:/srv/config.env \
    -v /path/to/crontab:/var/spool/cron/crontabs/root \
    o1si/miui-auto-tasks:latest
    ```  

  默认将于每天 04:00 进行签到，如有其它需求见 [定时任务](#定时任务)


# 定时任务

### crontab 内容格式  

  ```
  * * * * * python /srv/miuitask.py
  ```

### 修改 crontab

+ 若 自行构建镜像，修改 Dockerfile 相关内容

+ 若 使用 [Dockerhub 镜像](https://hub.docker.com/r/o1si/miui-auto-tasks)，创建 crontab 文件并挂载到容器 `/var/spool/cron/crontabs/root`

### Example

+ 每天 x点 执行

  ```
  0 x * * * python /srv/miuitask.py
  ```
### Crontab 在线工具  

+ [crontab guru](https://crontab.guru/)

### 遇到问题

+ [New Issue](../issues/new)