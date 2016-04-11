## Neo4j Demo ##
实现将如下的输入数据：

    String[] tagArr1 = new String[] { "A", "B", "C", "D", "K", "M" };
    String[] tagArr3 = new String[] { "D", "O", "P", "Q" };
    String[] tagArr4 = new String[] { "Q", "1", "2", "3", "4" };
    String[] tagArr5 = new String[] { "1", "2", "5", "6" };

以图的形式存储：

![demo展示效果](http://i.imgur.com/hXiFhvb.png)

也就是将每行的字母当成一个标签，做成一个无向图。
可以直接运行 src/main/java/nd.esp.com.neo4j.example 下的 UndirectedGraphForManyTagArrByBatchInsertionExample.java类。
运行效果为：

![运行结果展示](http://i.imgur.com/V5PqMj6.png)

A--12--M 表示两者之间的关系权重为12

关于Neo4j的基本操作都封装在类：src/main/java/nd.esp.com.neo4j.neo4jabstract 下的AbstractGraph.java中