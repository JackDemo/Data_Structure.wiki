ecplise点击无响应，在网上搜索了一些方法，很多问题的答案是JVM内存不足，应用解决方案之后仍然无法解决。<br>仔细回想起我升级过jdk，检查发现，在安装完新版jdk后，Oracle自动向计算机环境变量添加了<br>
`C:\Program Files (x86)\Common Files\Oracle\Java\javapath`
将这个环境变量删除后，运行正常。