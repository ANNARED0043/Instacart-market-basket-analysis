docker-compose.yml

```
services:
```

**中**：定义要运行的一组容器服务。

**EN**: Declares the set of containerized services to run.

```
 	spark-master:
```

**中**：Spark 主节点服务的名称（Compose 内部引用用）。

**EN**: Service name for the Spark master node (used within Compose).

```
    image: spark-350-py311:latest
```

**中**：使用你本地（或注册表）的 `spark-350-py311:latest` 镜像。

**EN**: Uses your local/registry image `spark-350-py311:latest`.

```
    container_name: spark-master
```

**中**：容器固定命名为 `spark-master`（方便 `docker exec`）。

**EN**: Sets a fixed container name `spark-master` (handy for `docker exec`).

```
    command: ["/opt/spark/sbin/start-master.sh", "-p", "7077", "-h", "spark-master"]
```

**中**：启动 Spark Master，并指定 RPC 端口 7077，主机名为 `spark-master`。

**EN**: Starts Spark master on port 7077 with hostname `spark-master`.

    environment:
      - SPARK_NO_DAEMONIZE=true

**中**：让 master 以前台方式运行，便于容器保持存活并把日志输出到控制台。

**EN**: Runs in foreground so the container stays alive and logs go to stdout.

    ports:
      - "8080:8080"
      - "7077:7077"

**中**：把宿主机 8080 映射到 Spark Web UI，7077 映射到 Spark 集群的 RPC 端口。

**EN**: Exposes Spark Web UI on host 8080 and cluster RPC on 7077.

```
    networks:
      - spark-net
```

**中**：让该容器加入名为 `spark-net` 的自定义网络，以便服务间用名字互联。

**EN**: Attaches the container to the `spark-net` network for name-based service discovery.

**docker-compose.yml（带中英文注释）**

```
services:  # 定义所有要启动的容器服务 / Define all containerized services
  spark-master:  # Spark 主节点 / Spark Master node
    image: spark-350-py311:latest  # 使用自定义 Spark + Python 3.11 镜像 / Use custom Spark + Py311 image
    container_name: spark-master  # 固定容器名，方便 exec / Fixed name for easier exec
    command: ["/opt/spark/sbin/start-master.sh", "-p", "7077", "-h", "spark-master"]  # 启动 Master，端口7077，主机名spark-master / Start Spark master
    environment:
      - SPARK_NO_DAEMONIZE=true  # 前台运行以保持容器活跃 / Run in foreground so container stays alive
    ports:
      - "8080:8080"  # Spark Web UI（host访问：http://IP:8080） / Web UI port
      - "7077:7077"  # Spark 集群通信端口 / Spark cluster RPC port
    networks:
      - spark-net  # 连接到自定义网络 / Join custom network for name resolution

  spark-worker-1:  # 第一个 Worker 节点 / First Spark Worker node
    image: spark-350-py311:latest  # 使用同一镜像 / Same image as master
    container_name: spark-worker-1  # 固定容器名 / Fixed name
    command: ["/opt/spark/sbin/start-worker.sh", "spark://spark-master:7077"]  # 启动Worker并连接Master / Start worker and connect to master
    environment:
      - SPARK_NO_DAEMONIZE=true  # 前台运行 / Run in foreground
    depends_on:
      - spark-master  # 确保Master先启动 / Ensure master starts first
    networks:
      - spark-net  # 同一网络以解析主机名 / Same network for hostname resolution

  spark-worker-2:  # 第二个 Worker 节点 / Second Spark Worker node
    image: spark-350-py311:latest
    container_name: spark-worker-2
    command: ["/opt/spark/sbin/start-worker.sh", "spark://spark-master:7077"]  # 同上连接Master / Connect to master
    environment:
      - SPARK_NO_DAEMONIZE=true
    depends_on:
      - spark-master
    networks:
      - spark-net

  namenode:  # Hadoop NameNode 服务 / Hadoop NameNode service
    image: bde2020/hadoop-namenode:2.0.0-hadoop3.2.1-java8  # 官方Hadoop3.2.1镜像 / Official Hadoop NN image
    container_name: namenode
    environment:
      - CLUSTER_NAME=hadoop-cluster  # 设置集群名称 / Cluster name
      - CORE_CONF_fs_defaultFS=hdfs://namenode:8020  # 默认HDFS路径 / Default HDFS URI
      - HDFS_CONF_dfs_namenode_rpc-address=namenode:8020  # RPC地址 / RPC address config
    ports:
      - "9870:9870"  # Web UI（浏览器查看HDFS状态）/ HDFS web interface
      - "8020:8020"  # NameNode RPC端口 / RPC port for client connection
    volumes:
      - ./hadoop_namenode:/hadoop/dfs/name  # 持久化NameNode元数据 / Persist NN metadata
    networks:
      - spark-net  # 同一网络 / Same network

  datanode:  # Hadoop DataNode 服务 / Hadoop DataNode service
    image: bde2020/hadoop-datanode:2.0.0-hadoop3.2.1-java8
    container_name: datanode
    environment:
      - SERVICE_PRECONDITION=namenode:9870  # 启动前检测NameNode / Wait for NN to be ready
      - CORE_CONF_fs_defaultFS=hdfs://namenode:8020  # 指定默认文件系统 / Default FS target
    volumes:
      - ./hadoop_datanode:/hadoop/dfs/data  # 持久化数据块 / Persist data blocks
    networks:
      - spark-net
    depends_on:
      - namenode  # 依赖NameNode先启动 / Depend on NameNode

  jupyter:  # Jupyter Notebook 服务 / Jupyter notebook service
    image: jupyter/pyspark-notebook  # 官方PySpark笔记本镜像 / Official PySpark notebook image
    container_name: jupyter
    ports:
      - "8888:8888"  # Notebook访问端口（http://IP:8888）/ Web UI port
    volumes:
      - ./nbs:/home/jovyan/work  # 映射本地nbs目录 / Mount local "nbs" folder as working dir
    environment:
      - JUPYTER_TOKEN=Zy2004040403  # 登录令牌 / Access token for login
    networks:
      - spark-net
    depends_on:
      - spark-master  # 确保Spark Master已启动 / Ensure master is ready first

volumes:  # 定义持久卷（这里主要是声明，不强制使用）/ Declare persistent volumes
  hadoop_namenode:
  hadoop_datanode:

networks:
  spark-net:  # 定义自定义网络，用于容器间通信 / Define custom bridge network for inter-container communication

```

 **dockerfile.spark311（带中英文注释）**

```
FROM spark:3.5.0-python3  
# 基于官方Spark3.5.0(Python3)镜像 / Use official Spark 3.5.0 base with Python3
USER root  # 切换为root用户以安装系统软件 / Switch to root user for installing packages

RUN apt-get update && apt-get install -y wget ca-certificates && rm -rf /var/lib/apt/lists/* && \  # 更新系统并安装wget/certs后清缓存 / Update apt, install wget and certs, then clean cache \
    wget -qO /tmp/miniconda.sh https://repo.anaconda.com/miniconda/Miniconda3-py311_24.5.0-0-Linux-x86_64.sh && \  # 下载Miniconda安装脚本 / Download Miniconda installer (Py311)
    bash /tmp/miniconda.sh -b -p /opt/conda && rm -f /tmp/miniconda.sh  # 静默安装到/opt/conda并删除脚本 / Install Miniconda silently to /opt/conda and clean up

ENV PATH=/opt/conda/bin:$PATH  # 把conda的路径加入系统PATH / Add Conda binaries to PATH

ENV PYSPARK_PYTHON=/opt/conda/bin/python  
# 设置Executor使用的Python解释器 / Use Conda Python for Spark executors

ENV PYSPARK_DRIVER_PYTHON=/opt/conda/bin/python  
# 设置Driver端Python解释器 / Use Conda Python for Spark driver



```

