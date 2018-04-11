# 系统环境变量操作
## 设置变量的三种方法
+ 方法一  
  直操作系统变量
  直接编辑/etc/profile文件  
+ 方法二  
  操作用户变量
  修改用户目录下.bash_profile文件 
+ 方法三
  临时变量,此变量只是针对于当前的shell命令，当shell命令关闭后，该变量也就失效了
  直接运行exprot命令来定义变量，例如：  
  export PATH=$PATH:/opt/test01/Gateone  
## 环境变量的查看
+ 查看单个环境变量    
  echo $PATH
+ 查看所有的环境变量  
  env
+  查看本地所有的环境变量  
  set
# Linux下查看进程操作  
## 查看进程
+  基本的用法:
  1. ps aux|grep -i 进程名称  
  2. ps -ef |grep -i 进程名称  
## 杀掉进程  
+  基本用法：
  1. kill -9 进程的pid  
  2. killall -9 进程的名称

  

