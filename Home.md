#Beats:
   codec:默认json

   prot: 端口必填没有默认值

   host: ip地址，默认 0.0.0.0

#Kafka:
   encoding:编码 默认 utf8

   codec:默认json
 
   topic:必填，map结构，需要说明分区数（{dt_all_test_log: 6}）

   consumerSettings:必填 consumer 连接kafka的属性配置，map结构 {group.id: jlogstashvvvvv,zookeeper.connect: 127.0.0.1:2181,auto.commit.interval.ms:"1000",auto.offset.reset: smallest}

#Netty:
  codec:默认json

  prot: 端口必填没有默认值

  host: ip地址，默认 0.0.0.0

  encoding:编码 默认 utf8

  codec:默认json

  receiveBufferSize:接收缓存区大小 默认值20M

  delimiter:数据的分隔符 默认是根据系统的换行分隔符

#Tcp:
  
  codec:默认json

  prot: 端口必填没有默认值

  host: ip地址，默认 0.0.0.0

  encoding:编码 默认 utf8

  bufSize: 接收缓存区大小 默认值20M

  maxLineLength:一次接收最大的数据包大小 默认1M

#Stdin:




