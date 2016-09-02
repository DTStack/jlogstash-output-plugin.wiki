#Elasticsearch:
      index:索引(dtlog-%{tenant_id}-%{+YYYY.MM.dd}) 必填
    
      indexTimezone: 如果索引有时间，配置时区 默认 UTC

      documentId:文档id
    
      documentType: 文档类型 默认 logs;
    
      cluster:集群名称
    
      hosts:ip地址，带的端口是tcp端口，数组结构（["172.16.1.185:9300","172.16.1.188:9300"]）
    
      sniff:默认true
    
      bulkActions: 默认 20000; 
    
      bulkSize:默认 15;