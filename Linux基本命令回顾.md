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
# Linux下文件操作  
## 文件的复制  
+ 文件复制命令cp  
   命令格式：cp [-adfilprsu] 源文件(source) 目标文件(destination)  
              cp [option] source1 source2 source3 ...  directory  
    参数说明：  
    -a:是指archive的意思，也说是指复制所有的目录  
    -d:若源文件为连接文件(link file)，则复制连接文件属性而非文件本身  
    -f:强制(force)，若有重复或其它疑问时，不会询问用户，而强制复制  
    -i:若目标文件(destination)已存在，在覆盖时会先询问是否真的操作  
    -l:建立硬连接(hard link)的连接文件，而非复制文件本身  
    -p:与文件的属性一起复制，而非使用默认属性  
    -r:递归复制，用于目录的复制操作  
    -s:复制成符号连接文件(symbolic link)，即“快捷方式”文件  
    -u:若目标文件比源文件旧，更新目标文件  
    如将/test1目录下的file1复制到/test3目录，并将文件名改为file2,可输入以下命令：  
    cp /test1/file1 /test3/file2  
+ 文件移动命令mv
   命令格式：mv [-fiv] source destination  
    参数说明：  
    -f:force，强制直接移动而不询问  
    -i:若目标文件(destination)已经存在，就会询问是否覆盖  
    -u:若目标文件已经存在，且源文件比较新，才会更新  
    如将/test1目录下的file1复制到/test3 目录，并将文件名改为file2,可输入以下命令：  
    mv /test1/file1 /test3/file2  
+ 文件删除命令rm
   命令格式：rm [fir] 文件或目录  
    参数说明：  
    -f:强制删除  
    -i:交互模式，在删除前询问用户是否操作  
    -r:递归删除，常用在目录的删除  
    如删除/test目录下的file1文件，可以输入以下命令：  
    rm -i /test/file1  
# Linux下vim命令  
- 智能提示操作  
  1.ctrl+p（或者是ctrl+n）会在本文档下搜索字符进行匹配。   
  2.ctrl+x+f用于补全路径名
- 光标移动命令
  1.w  移动光标到下一个单词开头  
  2.e  移动光标到下一个单词结尾  
  3.b  移动光标到上一单词  
  4.0  移动光标到本行的最开头  
  5.^  移动光标到本行的最开头  
  6.$  移动光标到本行的结尾处  
  7.gg  移动光标到文档首行    
  8.G   移动光标到文档尾行   

