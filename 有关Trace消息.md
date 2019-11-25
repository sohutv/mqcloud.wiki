1. MQCloud建议建立单独的trace集群，用于接收trace数据。

2. 用户申请新建topic时，如果勾选了`开启trace`选项，如下图：

   ![](images/7_trace_intro.png)

   管理员审核时会出现两个集群选项，第一个是正常的消息发送的集群，第二个是trace消息发往的集群，如下图：

   ![](images/trace_topic_create.jpg)

3. 用户申请新建消费者时，针对已经开启trace的topic，会展示`开启trace`选项，用户可以自己决定是否使用trace功能，如下图：

   ![](images/consumer_trace.jpg)

4. 针对`开启trace`的生产者或消费者，使用mq-client-open封装的api，将会自动进行trace，无需额外设置，trace消息会自动发往trace集群。


