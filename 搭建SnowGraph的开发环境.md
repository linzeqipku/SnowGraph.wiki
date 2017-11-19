1. 安装 JDK (>=1.8.0).
2. 安装 Maven (>=3.2.0).
3. 在 IDE(推荐使用 IntelliJ IDEA)中从git仓库```https://github.com/linzeqipku/SnowGraph.git```处导入SnowGraph项目. 项目Facets为: maven + web.
4. 拷贝```src/main/resources/pro```文件夹至```src/main/resources/dev```文件夹.
5. 在```src/main/resources/dev/conf```文件中进行项目配置:
    * ```neo4jBoltUrl```: neo4j图数据库服务的Bolt API url, 一般使用默认的```bolt://127.0.0.1:7687/```即可.
    * ```dataPath```: 指定一个文件夹路径，作为项目的中间结果存放位置.
6. 选取项目的maven profile为: dev.