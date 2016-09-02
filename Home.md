#Elasticsearch:
      index:索引(dtlog-%{tenant_id}-%{+YYYY.MM.dd}) 必填
    
      indexTimezone: 如果索引有时间，配置时区 默认 UTC

      documentId:文档id
    
      documentType: 文档类型 默认 logs;
    
      cluster:集群名称
    
      hosts:ip地址，带的端口是tcp端口，数组结构（["172.16.1.185:9300","172.16.1.188:9300"]）必填
    
      sniff:默认true
    
      bulkActions: 默认 20000 
    
      bulkSize:默认 15

#Kafka:
    encoding:默认utf-8
    
    topic:必填

    brokerList:kafka集群地址，多个逗号隔开（12.24.36.128:9092,11.37.67.213:9092）

#Performance:
   interval:数据刷入文件的间隔时间，默认30秒

   timeZone:时区 默认UTC

   path:文件路径（home/admin/jlogserver/logs/srsyslog-performance-%{+YYYY.MM.dd}.txt）必填

#File:
   timeZone:时区 默认UTC

   path:文件路径（home/admin/jlogserver/logs/srsyslog-performance-%{+YYYY.MM.dd}.txt）必填

#Stdout:
  标准输出

  
  