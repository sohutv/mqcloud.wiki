1. MQCloud建议建立单独的trace集群，用于接收trace数据。

2. 用户申请新建topic时，如果勾选了`开启trace`选项，如下图：

   ![](images/7_trace_intro.png)

   管理员审核时会出现两个集群选项，第一个是正常的消息发送的集群，第二个是trace消息发往的集群，如下图：

   ![](images/trace_topic_create.jpg)

3. 用户申请新建消费者时，针对已经开启trace的topic，会展示`开启trace`选项，用户可以自己决定是否使用trace功能，如下图：

   ![](images/consumer_trace.jpg)

4. 针对`开启trace`的生产者或消费者，使用mq-client-open封装的api，将会自动进行trace，无需额外设置，trace消息会自动发往trace集群。

5. 已有集群如何支持trace？

   修改`cluster`表的`trace_enabled`字段值为1。

6. 已经存在的topic（假设名为mqcloud-test-topic）如何支持trace？

   1. 管理员需要申请建立一个trace topic，命名规则为：原topic名 + "-trace-topic"，即`mqcloud-test-topic-trace-topic`，并将该topic建立在trace集群。
   2. 修改`topic`表的mqcloud-test-topic的记录的`trace_enabled`字段值为1，生产者将自动支持trace。
   3. 修改`consumer`表的mqcloud-test-topic对应的消费者的记录的`trace_enabled`字段值为1，消费者将自动支持trace。

7. 额外说明：由于官方的DefaultMQProducer启动采用nameserver地址，默认生产者与trace都会发送到nameserver对应的集群。而MQCloud本质是通过域名发现nameserver，继而发现broker集群的方式，所以MQCloud对trace进行了部分设置，使其可以通过topic查询单独的trace集群，详细代码可以参见[initTrace()](https://github.com/sohutv/sohu-tv-mq/blob/1.5.RELEASE/mq-client-common-open/src/main/java/com/sohu/tv/mq/common/AbstractConfig.java)方法。

