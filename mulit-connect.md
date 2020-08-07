### 多语言接入  
* sgame/lib/net/ 目录里提供了与SGAME连接服务器的协议封装库文件，目前包括GO,C,JAVA三种，主要是对符合SGAME传输协议的数据进行打解包操作    
  * net_pkg.go 以GO进行封装的API接口  
  * net_pkg.c.api 以C封装的API接口，使用时需重命名为net_pkg.c  
  * net_pkg.java.api 以JAVA封装的API接口,使用时需重命名为net_pkg.java  

* sgame/client/ 目录提供了上述几种语言编写的简单客户端，用于具体数据的打解包演示和连接测试，具体见下  

#### GO客户端