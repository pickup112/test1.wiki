

# 关于QDecoder

高性能Oracle日志解析订阅工具QDecoder在 [docker hub](https://hub.docker.com/r/woqutech/qdecoder) 和 [github](https://github.com/woqutech/qdecoder)对外免费正式发布。

QDecoder是沃趣科技研发，基于Oracle redo日志进行二进制级别的增量解析工具，解析的结果以protobuf的形式直接写入到kafka或者socket。下游的AI、大数据平台等可以通过订阅kafka来获取oracle数据库的实时变化数据。

QDecoder社区版免费发布，功能和企业版保持一致。如果客户或者合作伙伴需要将其用于生产环境，建议购买订阅服务。如果需要定制化适配开发，需要购买定制开发人天费用。

# 适用场景及架构图
QDecoder 可以跟Debezium/CloudCanal/Confluent集成，形成多数据源数据订阅端

QDecoder可以集成到Flink/Spark中，为大数据平台、AI等提供实时流式数据

![qdecoder-scene](https://qplus-download.obs.cn-east-3.myhuaweicloud.com/client/qdecoder_scene.png)

QDecoder架构图如下

![qdecoder-arch](https://qplus-download.obs.cn-east-3.myhuaweicloud.com/client/qdecoder_arch.png)

# 性能

QDecoder单节点日志解析量约为120MB/s，RAC双节点日志解析量为200MB/s

![qdecoder-docker-demo](https://qplus-download.obs.cn-east-3.myhuaweicloud.com/client/qdecoder_performance.png)

# 配置安装

QDecoder配置安装只需要一条命令：`docker run -it --name=qdecoder -p 9191:9191 -p 9092:9092 --pull  always registry.cn-hangzhou.aliyuncs.com/woqutech/qdecoder`

![qdecoder-docker-demo](https://qplus-download.obs.cn-east-3.myhuaweicloud.com/client/qdecoder-docker-demo-kafka.gif)

QDecoder采用跟[阿里巴巴mysql日志同步工具Canal](https://github.com/alibaba/canal/wiki/Introduction)同样的protocol协议输出格式

# 兼容性

* 版本支持：支持Oracle10g，11g，12c~19c
* Docker版本仅支持日志存储在ASM中；在线或者归档日志如果存储在本地文件系统的话，需要单独在Oracle源端上部署parser组件。
* 支持number、varchar2、BLOB、Datatime、NVARCHAR、Float等字符串类型,数字类型,日期类型,LOB类型在内的绝大多数Oracle常见字段解析
* QDecoder支持行链接、行迁移；insert append；支持压缩表；支持部分回滚；支持多块undo等Oracle高级特性解析
* 支持指定表的DML和DDL的数据增量同步
* 支持Linux类小端系统(Little-endian)和AIX小机大端系统(Big-endian)
* 支持Oracle单机和RAC集群
* 支持Oracle连接池连接源库
* 支持持续时间超过2天以上的事务解析
* 支持数据直接流入kafka，支持socket方式推送日志变更 

# 类似工具区别

相比ogg/迪斯杰/英方：
* QDecoder社区版免费
* QDecoder支持定制化开发
* QDecoder只负责源端解析

相比Logminer：
* QDecoder支持断点续传，避免实时取数据时，重复读取redo 日志，导致重复无意义的IO消耗
* QDecoder日志不需要写入到alert.log，避免污染错误日志

# 联系方式

用户可以通过微信群、邮箱和github issue来联系和获取社区支持。
* 邮箱：qdecoder@woqutech.com
* [github issue](https://github.com/woqutech/qdecoder/issues)
* 微信群：QDecoder社区版交流

![二维码](https://qplus-download.obs.cn-east-3.myhuaweicloud.com/client/qdecoder_wechat_group.jpg)

# 未来
沃趣科技将结合实际场景和最佳实践，推出数据迁移和订阅的相关文章，基于QDecoder：
* Oracle到Oracle的同构数据迁移
* Oracle到MySQL的异构数据迁移
* Oracle到大数据平台的增量订阅
* Oracle数据多消费端订阅服务

您如果有基于QDecoder的相关最佳实践，欢迎投稿，我们将通过小礼物的形式奖励相关稿件
