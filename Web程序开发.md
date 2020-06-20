# Java JDK
版本 不同程序的版本不一样
https://www.oracle.com/java/technologies/javase-downloads.html


## IDEA 社区版使用tomcat
参考此链接
https://plugins.jetbrains.com/plugin/9492-smart-tomcat
或者
https://plugins.jetbrains.com/plugin/8266-tomcat-runner
# 集成开发环境 IDE
https://www.jetbrains.com/idea/  下载  Community 版本
IDE配置通常包括
* JDK设置
* Maven设置
* 应用服务器
# Tomcat服务器
Tomcat版本依赖于Java版本
# 常见编译问题
* 1. Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.1:compile (default-compile) on project apc-online-webapp: Fatal error compiling
检查JDK版本是否匹配
File->Project Structures->Project Settings->Project->Project SDK
# 运行过程及配置方法
* 1. 用Maven编译war包  clean compile package install
在IDEA中增加Maven任务，Run->Edit Configurations->+ ---->Maven  
* 2. 将war部署到tomcat 服务器上
在IDEA中增加Tomcat Server,Run->Edit Configurations->+ ---->Tomcat Server
为简化部署步骤，可在tomcat server配置下增加Maven步骤及启动浏览器，一次运行Tomcat Server即可完成编译及部署的全部过程。
# 调试方法
在Java代码中设置断点， Run->Debug XXX

# Java 调用C++
采用JNI
https://docs.oracle.com/javase/8/docs/technotes/guides/jni/spec/jniTOC.html
